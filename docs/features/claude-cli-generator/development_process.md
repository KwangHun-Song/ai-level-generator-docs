# Claude CLI Generator — 구현 계획

## 전체 구조

```
Task 1 ──────────────────────────────────────┐
  CLILevelGenerator.cs 신규 구현              │
                                              ├─► Task 3
Task 2 ──────────────────────────────────────┘   Window 분기
  Settings UI (백엔드 선택)                       + 애니메이션 라벨
```

Task 1 · Task 2는 독립적이므로 병렬 구현 가능.
Task 3은 Task 1 · 2 완료 후 진행.

---

## 현재 코드 상태 (변경 기준점)

- `IAILevelGenerator` — `GenerateAsync(request, onProgress)` 인터페이스
- `GPTLevelGenerator` — OpenAI HTTP API 구현체
  - `AutoFixLayout()` — 빈 행 제거 후처리
  - `ParseResponse(apiJson)` — OpenAI envelope (`choices[0].message.content`) 파싱
  - `_registry`, `_promptBuilder`, `_validator`, `_missionBuilder` — 공유 의존성
- `AILevelGeneratorWindow.StartGeneration()` Phase 1b에서 `new GPTLevelGenerator()` 하드코딩

---

## Task 1: CLILevelGenerator.cs 신규 구현

**파일**: `Assets/ai-level-generator/Scripts/Editor/Generator/CLILevelGenerator.cs`

### 1-1. 클래스 골격

```csharp
using System;
using System.Diagnostics;
using System.IO;
using System.Runtime.InteropServices;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading;
using System.Threading.Tasks;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using UnityEditor;
using UnityEngine;

public class CLILevelGenerator : IAILevelGenerator
{
    private const int MaxRetries     = 3;
    private const int TimeoutSeconds = 300;

    private readonly string              _cliModel;
    private readonly GimmickRegistry     _registry;
    private readonly LevelPromptBuilder  _promptBuilder;
    private readonly LevelValidator      _validator;
    private readonly MissionBuilder      _missionBuilder;

    public CLILevelGenerator(string cliModel)
    {
        _cliModel       = cliModel;
        _registry       = new GimmickRegistry();
        _promptBuilder  = new LevelPromptBuilder(_registry);
        _validator      = new LevelValidator(_registry);
        _missionBuilder = new MissionBuilder(_registry);
    }
}
```

### 1-2. FindClaudeExecutable() — 정적 유틸

```csharp
/// <summary>
/// PATH 또는 알려진 설치 경로에서 claude 실행파일을 찾는다.
/// 찾지 못하면 null 반환.
/// </summary>
public static string FindClaudeExecutable()
{
    // 1) PATH에서 탐색
    string whichCmd  = RuntimeInformation.IsOSPlatform(OSPlatform.Windows) ? "where" : "which";
    try
    {
        var psi = new ProcessStartInfo(whichCmd, "claude")
        {
            RedirectStandardOutput = true,
            UseShellExecute        = false,
            CreateNoWindow         = true,
        };
        using var p = Process.Start(psi);
        string output = p.StandardOutput.ReadLine()?.Trim();
        p.WaitForExit();
        if (p.ExitCode == 0 && !string.IsNullOrEmpty(output))
            return "claude";
    }
    catch { /* PATH 탐색 실패 → 아래 경로 시도 */ }

    // 2) Windows 알려진 설치 경로
    if (RuntimeInformation.IsOSPlatform(OSPlatform.Windows))
    {
        string[] candidates = {
            Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                "npm", "claude.cmd"),
            @"C:\Program Files\Claude\claude.exe",
        };
        foreach (var c in candidates)
            if (File.Exists(c)) return c;
    }

    return null;
}
```

### 1-3. ParseStreamLine() — stream-json 이벤트 파서

ai-auto-makepr `formatStreamEvent` C# 이식.

```csharp
/// <summary>
/// stream-json 한 줄을 파싱해 표시할 텍스트를 반환한다.
/// 관련 없는 이벤트(system, user 등)는 null 반환.
/// </summary>
private static string ParseStreamLine(string line)
{
    if (string.IsNullOrWhiteSpace(line)) return null;
    try
    {
        var obj  = JObject.Parse(line);
        string type = obj["type"]?.ToString();

        if (type == "assistant")
        {
            var content = obj["message"]?["content"] as JArray;
            if (content == null) return null;
            var sb = new StringBuilder();
            foreach (var block in content)
            {
                if (block["type"]?.ToString() == "text")
                {
                    string text = block["text"]?.ToString() ?? "";
                    sb.Append(text);
                }
            }
            return sb.Length > 0 ? sb.ToString() : null;
        }
        if (type == "result")
            return obj["result"]?.ToString()?.Trim();

        return null;
    }
    catch
    {
        // JSON이 아닌 줄 (stderr 혼입 등) — 그대로 반환
        return line.Trim().Length > 0 ? line.Trim() : null;
    }
}
```

### 1-4. ExtractJsonFromText() — 누적 텍스트에서 JSON 추출

```csharp
private static string ExtractJsonFromText(string text)
{
    // ```json ... ``` 또는 ``` ... ``` 코드블록 우선 추출
    var match = Regex.Match(text, @"```(?:json)?\s*([\s\S]+?)```");
    if (match.Success) return match.Groups[1].Value.Trim();

    // 코드블록 없으면 첫 { ~ 마지막 } 추출
    int start = text.IndexOf('{');
    int end   = text.LastIndexOf('}');
    if (start >= 0 && end > start)
        return text.Substring(start, end - start + 1);

    return text.Trim();
}
```

### 1-5. BuildCLIPrompt() — 시스템+유저 메시지 단일 프롬프트 병합

Claude CLI `--print` 모드는 단일 텍스트 stdin을 받는다.
`LevelPromptBuilder`가 반환하는 system 메시지와 user 메시지를 하나로 합친다.

```csharp
private string BuildCLIPrompt(LevelGenerateRequest request, string retryErrors = null)
{
    string system = _promptBuilder.BuildSystemMessage(request.AllowedGimmickTypes);
    var    userParts = retryErrors == null
        ? _promptBuilder.BuildUserMessage(request)
        : _promptBuilder.BuildRetryUserMessage(retryErrors);

    // user 파트가 텍스트 배열(멀티모달)일 수 있으므로 텍스트만 추출
    string userText = ExtractTextFromParts(userParts);

    return $"{system}\n\n---\n\n{userText}";
}

private static string ExtractTextFromParts(object parts)
{
    // string이면 그대로, 배열(이미지 포함 멀티파트)이면 text 타입만 추출
    if (parts is string s) return s;
    try
    {
        var json  = JsonConvert.SerializeObject(parts);
        var array = JArray.Parse(json);
        var texts = array
            .Where(p => p["type"]?.ToString() == "text")
            .Select(p => p["text"]?.ToString() ?? "");
        return string.Join("\n", texts);
    }
    catch { return parts?.ToString() ?? ""; }
}
```

### 1-6. RunCLIAsync() — 프로세스 실행 + 스트리밍

```csharp
private async Task<string> RunCLIAsync(
    string promptText,
    string cliPath,
    Action<string> onProgress,
    CancellationToken ct)
{
    var psi = new ProcessStartInfo
    {
        FileName               = cliPath,
        Arguments              = $"--print --output-format stream-json --model {_cliModel}",
        RedirectStandardInput  = true,
        RedirectStandardOutput = true,
        RedirectStandardError  = true,
        UseShellExecute        = false,
        CreateNoWindow         = true,
    };

    using var process = new Process { StartInfo = psi };
    process.Start();

    // stdin 쓰기와 stdout 읽기를 동시에 실행
    // — 순차 실행 시 100~200KB 프롬프트가 Windows 파이프 버퍼(64KB)를 초과해 데드락 발생
    var stdinTask = Task.Run(async () =>
    {
        await process.StandardInput.WriteAsync(promptText);
        process.StandardInput.Close();
    });

    // stdout 줄 단위 비동기 읽기
    var accumulated = new StringBuilder();
    using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(TimeoutSeconds));
    using var linked     = CancellationTokenSource.CreateLinkedTokenSource(ct, timeoutCts.Token);

    try
    {
        string line;
        while ((line = await process.StandardOutput.ReadLineAsync()) != null)
        {
            linked.Token.ThrowIfCancellationRequested();
            string text = ParseStreamLine(line);
            if (text != null)
            {
                accumulated.Append(text);
                onProgress?.Invoke($"수신 중… ({accumulated.Length:N0}자)");
            }
        }

        await stdinTask;
        process.WaitForExit();   // WaitForExitAsync는 .NET 5+ 전용 — Unity 2022.3 미지원

        // stderr 수집 (오류 진단용)
        string stderr = process.StandardError.ReadToEnd();

        if (process.ExitCode != 0)
            throw new InvalidOperationException(
                $"claude 종료 코드 {process.ExitCode}" +
                (string.IsNullOrEmpty(stderr) ? "" : $": {stderr.Trim()}"));
    }
    catch
    {
        if (!process.HasExited) process.Kill();   // 취소/예외 시 orphan 프로세스 방지
        throw;
    }

    return accumulated.ToString();
}
```

### 1-7. GenerateAsync() — 재시도 루프

GPTLevelGenerator 패턴과 동일 구조.

```csharp
public async Task<AILevelSpec> GenerateAsync(
    LevelGenerateRequest request,
    Action<string> onProgress = null)
{
    string cliPath = FindClaudeExecutable()
        ?? throw new InvalidOperationException(
            "claude CLI를 찾을 수 없습니다. Claude Code를 설치하고 PATH에 등록하세요.");

    string lastErrors = null;

    for (int attempt = 1; attempt <= MaxRetries; attempt++)
    {
        onProgress?.Invoke($"시도 {attempt}/{MaxRetries}: CLI 요청 중…");

        string fullText;
        try
        {
            string prompt = BuildCLIPrompt(request, attempt > 1 ? lastErrors : null);
            // request.CancellationToken — Window의 _cts.Token을 IAILevelGenerator 인터페이스
            // 변경 없이 전달하기 위해 LevelGenerateRequest에 필드로 추가 (Task 3 참조)
            fullText = await RunCLIAsync(prompt, cliPath, onProgress, request.CancellationToken);
        }
        catch (Exception e)
        {
            throw new InvalidOperationException($"Claude CLI 호출 실패: {e.Message}", e);
        }

        // 누적 텍스트에서 JSON 추출
        string jsonText = ExtractJsonFromText(fullText);

        AILevelSpec spec;
        try
        {
            spec = JsonConvert.DeserializeObject<AILevelSpec>(jsonText)
                   ?? throw new InvalidOperationException("Deserialized AILevelSpec is null.");
        }
        catch (Exception e)
        {
            lastErrors = $"JSON parse error: {e.Message}";
            onProgress?.Invoke($"시도 {attempt}/{MaxRetries}: 파싱 실패");
            Debug.LogError($"[CLILevelGenerator] Attempt {attempt} parse failed: {e.Message}");
            continue;
        }

        onProgress?.Invoke($"시도 {attempt}/{MaxRetries}: 응답 수신 ({fullText.Length:N0}자), 검증 중…");

        // GPTLevelGenerator와 동일 후처리
        AutoFixLayout(spec);
        spec.missions = _missionBuilder.Build(spec.gimmicks, spec.layout);

        var validation = _validator.Validate(spec);
        if (validation.IsValid)
        {
            onProgress?.Invoke($"시도 {attempt}/{MaxRetries}: 완료 ✓");
            return spec;
        }

        lastErrors = string.Join("\n", validation.Errors);
        onProgress?.Invoke($"시도 {attempt}/{MaxRetries}: 검증 실패 ({validation.Errors.Count}건) → 재시도");
        Debug.LogError($"[CLILevelGenerator] Attempt {attempt} validation failed:\n{lastErrors}");
    }

    throw new InvalidOperationException(
        $"Claude CLI level generation failed after {MaxRetries} attempts.\nLast errors:\n{lastErrors}");
}

// AutoFixLayout은 GPTLevelGenerator와 동일한 로직.
// 이번 구현에서 LevelSpecUtils.cs(static)로 추출하고 두 생성기에서 공유한다.
// — 별도 파일: Assets/ai-level-generator/Scripts/Editor/Generator/LevelSpecUtils.cs
private static void AutoFixLayout(AILevelSpec spec) => LevelSpecUtils.AutoFixLayout(spec);
```

---

## Task 2: Settings UI — 백엔드 선택

**파일**: `AILevelGeneratorWindow.cs`

### 2-1. 상수 · 열거형 · 필드 추가

```csharp
// EditorPrefs 키
private const string PrefBackend  = "AILevelGen_Backend";
private const string PrefCliModel = "AILevelGen_CliModel";
private const string DefaultCliModel = "claude-sonnet-4-6";

// 열거형
private enum GenerationBackend { OpenAI, ClaudeCLI }

// 필드
private GenerationBackend _backend    = GenerationBackend.OpenAI;
private string            _cliModel   = DefaultCliModel;
private string            _cliPath    = null;   // null = 미감지
```

### 2-2. OnEnable() — 로드 + CLI 감지

```csharp
_backend  = (GenerationBackend)EditorPrefs.GetInt(PrefBackend,  0);
_cliModel = EditorPrefs.GetString(PrefCliModel, DefaultCliModel);
_cliPath  = CLILevelGenerator.FindClaudeExecutable();
```

### 2-3. DrawSettingsTab() — Generation Backend 섹션 추가

API Settings 섹션 아래에 추가:

```
EditorGUILayout.Space(8);
EditorGUILayout.LabelField("Generation Backend", EditorStyles.boldLabel);
EditorGUILayout.Space(4);

// 라디오 버튼 (Toolbar)
bool cliAvailable = _cliPath != null;

// OpenAI API 버튼 — 항상 활성
if (GUILayout.Toggle(_backend == GenerationBackend.OpenAI, "OpenAI API", EditorStyles.radioButton))
{
    if (_backend != GenerationBackend.OpenAI)
    {
        _backend = GenerationBackend.OpenAI;
        EditorPrefs.SetInt(PrefBackend, (int)_backend);
    }
}

// Claude CLI 버튼 — CLI 미감지 시 비활성
using (new EditorGUI.DisabledScope(!cliAvailable))
{
    if (GUILayout.Toggle(_backend == GenerationBackend.ClaudeCLI, "Claude CLI", EditorStyles.radioButton))
    {
        if (_backend != GenerationBackend.ClaudeCLI)
        {
            _backend = GenerationBackend.ClaudeCLI;
            EditorPrefs.SetInt(PrefBackend, (int)_backend);
        }
    }
}

// CLI 미감지 안내
if (!cliAvailable)
    EditorGUILayout.HelpBox("claude CLI를 PATH에서 찾을 수 없습니다. Claude Code를 설치하세요.", MessageType.Warning);

// CLI 선택 시 모델 입력
if (_backend == GenerationBackend.ClaudeCLI)
{
    EditorGUI.BeginChangeCheck();
    _cliModel = EditorGUILayout.TextField("CLI Model", _cliModel);
    if (EditorGUI.EndChangeCheck())
        EditorPrefs.SetString(PrefCliModel, _cliModel);

    EditorGUILayout.LabelField($"경로: {_cliPath ?? "(없음)"}", EditorStyles.miniLabel);
}

// API Settings는 OpenAI 선택 시에만 표시
// (기존 API Settings 섹션을 if (_backend == GenerationBackend.OpenAI) 로 감쌈)
```

---

## Task 3: Window 분기 + 애니메이션 라벨 업데이트

**파일**: `AILevelGeneratorWindow.cs`

### 3-1. StartGeneration() — API Key 체크 조건 변경

현재 코드는 API Key 미설정 시 CLI 모드에서도 생성을 막음. 백엔드 조건부로 수정:

```csharp
// 기존:
if (string.IsNullOrEmpty(EditorPrefs.GetString(PrefApiKey, "")))
{
    EditorUtility.DisplayDialog("API Key Required", ...);
    return;
}

// 변경:
if (_backend == GenerationBackend.OpenAI &&
    string.IsNullOrEmpty(EditorPrefs.GetString(PrefApiKey, "")))
{
    EditorUtility.DisplayDialog("API Key Required", ...);
    return;
}
```

### 3-2. StartGeneration() Phase 1b — 생성기 분기 + CancellationToken 전달

```csharp
// 기존:
IAILevelGenerator gen = new GPTLevelGenerator();

// 변경:
IAILevelGenerator gen = _backend == GenerationBackend.ClaudeCLI
    ? (IAILevelGenerator)new CLILevelGenerator(_cliModel)
    : new GPTLevelGenerator();

// request.CancellationToken에 _cts.Token 전달 — CLILevelGenerator가 사용자 취소를 인식
data.Request.CancellationToken = ct;
```

> **참고**: `IAILevelGenerator` 인터페이스를 변경하지 않고 취소 토큰을 전달하기 위해
> `LevelGenerateRequest.CancellationToken` 필드(이미 `IAILevelGenerator.cs`에 선언됨)를 사용.
> GPTLevelGenerator는 이 필드를 무시하고 내부 90초 타임아웃을 사용한다.

### 3-3. DrawBatchProgressPanel() — 애니메이션 라벨 백엔드별 텍스트

```csharp
// 기존:
EditorGUILayout.LabelField($"API 요청 중{dots}", EditorStyles.boldLabel);

// 변경:
string callLabel = _backend == GenerationBackend.ClaudeCLI ? "CLI 요청 중" : "API 요청 중";
EditorGUILayout.LabelField($"{callLabel}{dots}", EditorStyles.boldLabel);
```

---

## 구현 순서 및 병렬 여부

| 순서 | 태스크 | 병렬 가능 | 예상 규모 |
|------|--------|-----------|-----------|
| 1a | Task 1: CLILevelGenerator.cs | Task 2와 병렬 | 신규 ~200줄 |
| 1b | Task 2: Settings UI 추가 | Task 1과 병렬 | 기존 파일 ~50줄 |
| 2  | Task 3: Window 분기 | Task 1·2 완료 후 | 기존 파일 ~10줄 |

---

## 검증 포인트

- [ ] `FindClaudeExecutable()` — `claude` 설치된 환경에서 경로 반환 확인
- [ ] `FindClaudeExecutable()` — 미설치 환경에서 `null` 반환 + UI에 HelpBox 표시
- [ ] Settings에서 Claude CLI 선택 후 Generate → `CLILevelGenerator` 사용 확인
- [ ] stream-json 이벤트 수신 시 로그 패널에 실시간 `"수신 중… (N자)"` 갱신
- [ ] `ExtractJsonFromText()` — 코드블록 있는 응답 / 없는 응답 모두 정상 파싱
- [ ] 취소 버튼 클릭 시 CLI 프로세스 종료 확인
- [ ] Settings에서 OpenAI 선택으로 전환 후 정상 동작 확인

---

## 미결 사항 (구현 중 확인 필요)

1. **`LevelPromptBuilder.BuildUserMessage()`의 반환 타입**: 현재 멀티모달 배열(이미지 포함 가능)인 경우 `ExtractTextFromParts()`로 텍스트만 추출 — 스크린샷 없이도 동작하는지 확인
2. **`--print` 모드에서 도구 호출 발생 여부**: 발생 시 `--dangerously-skip-permissions` 추가 필요
3. **`process.WaitForExitAsync()` Unity .NET 버전 지원 여부**: Unity 2022.3은 .NET Standard 2.1 — `WaitForExitAsync` 미지원 시 `Task.Run(() => process.WaitForExit())` 대체
