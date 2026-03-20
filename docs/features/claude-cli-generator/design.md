# Claude CLI Generator — 설계 문서

## 아키텍처 개요

```
IAILevelGenerator (인터페이스)
    ├── GPTLevelGenerator      (기존, HTTP API)
    └── CLILevelGenerator      (신규, CLI 프로세스)

AILevelGeneratorWindow
    └── Settings 탭: 생성 백엔드 선택 (API / CLI)
    └── StartGeneration(): 선택에 따라 생성기 인스턴스 분기
```

기존 재시도 루프(`MaxRetries=3`), 검증(`LevelValidator`), 파일 저장(`LevelFileWriter`)은
`CLILevelGenerator` 내부에서 동일하게 동작한다.

---

## 새 파일

### `Assets/ai-level-generator/Scripts/Editor/Generator/CLILevelGenerator.cs`

```
CLILevelGenerator
├── 공개 메서드
│   └── GenerateAsync(request, onProgress) : Task<AILevelSpec>
├── 내부 메서드
│   ├── FindClaudeExecutable()      : string?     — PATH 탐색
│   ├── RunCLIAsync(prompt, onProgress, ct) : Task<string>  — 프로세스 실행
│   ├── ParseStreamLine(line)       : string?     — stream-json 이벤트 → 텍스트
│   └── ExtractJsonFromText(text)   : string      — 누적 텍스트에서 JSON 추출
└── 상수
    ├── MaxRetries = 3
    └── TimeoutSeconds = 300        — API보다 여유있게 5분
```

#### GenerateAsync 흐름

```
for attempt 1..MaxRetries:
    onProgress("시도 N/3: CLI 요청 중…")
    fullText = await RunCLIAsync(prompt, onProgress, ct)
    json = ExtractJsonFromText(fullText)
    spec = ParseResponse(json)          ← 기존 GPTLevelGenerator.ParseResponse 로직 공유
    validation = _validator.Validate(spec)
    if valid: return spec
    onProgress("시도 N/3: 검증 실패 (M건) → 재시도")
    prompt += 실패 피드백               ← 재시도 시 오류 메시지 추가

throw "3회 실패"
```

#### RunCLIAsync — 프로세스 실행

```csharp
// FindClaudeExecutable() null 시 ProcessStartInfo 내부 예외보다 명확한 메시지 제공
string claudePath = FindClaudeExecutable()
    ?? throw new InvalidOperationException(
        "claude CLI를 찾을 수 없습니다. Claude Code를 설치하고 PATH에 등록하세요.");

var psi = new ProcessStartInfo
{
    FileName               = claudePath,
    Arguments              = "--print --output-format stream-json",
    RedirectStandardInput  = true,   // 프롬프트를 stdin으로 전달
    RedirectStandardOutput = true,
    RedirectStandardError  = true,
    UseShellExecute        = false,
    CreateNoWindow         = true,
};

using var process = new Process { StartInfo = psi };
process.Start();

// stdin 쓰기와 stdout 읽기를 동시에 실행 — 순차 실행 시 파이프 버퍼(64KB) 초과로 데드락 발생
// (29k 토큰 ≈ 100~200KB > Windows 기본 파이프 버퍼)
var stdinTask = Task.Run(async () =>
{
    await process.StandardInput.WriteAsync(promptText);
    process.StandardInput.Close();
});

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
```

**stdin 방식을 선택한 이유:**
- `-p` 인자로 전달 시 Windows cmd 길이 한계(~32k 문자) 초과 가능
- stdin은 길이 제한 없음

#### ParseStreamLine — stream-json 이벤트 파싱

ai-auto-makepr의 `formatStreamEvent` C# 이식:

```csharp
private static string? ParseStreamLine(string line)
{
    if (string.IsNullOrWhiteSpace(line)) return null;
    try
    {
        var obj = JObject.Parse(line);
        string? type = obj["type"]?.ToString();

        if (type == "assistant")
        {
            var content = obj["message"]?["content"] as JArray;
            if (content == null) return null;
            var parts = content
                .Where(b => b["type"]?.ToString() == "text")
                .Select(b => b["text"]?.ToString()?.Trim())
                .Where(t => !string.IsNullOrEmpty(t));
            return string.Join("", parts);
        }
        if (type == "result")
            return obj["result"]?.ToString()?.Trim();

        return null;  // system, user 등 무시
    }
    catch
    {
        // JSON 아닌 줄 (stderr 혼입 등) — 그대로 반환
        string trimmed = line.Trim();
        return string.IsNullOrEmpty(trimmed) ? null : trimmed;
    }
}
```

#### ExtractJsonFromText — 누적 텍스트에서 JSON 추출

Claude의 응답은 Markdown 코드블록으로 감싸질 수 있음:

```csharp
private static string ExtractJsonFromText(string text)
{
    // ```json ... ``` 코드블록 추출
    var match = Regex.Match(text, @"```(?:json)?\s*([\s\S]+?)```");
    if (match.Success) return match.Groups[1].Value.Trim();

    // 코드블록 없으면 { ... } 범위 추출
    int start = text.IndexOf('{');
    int end   = text.LastIndexOf('}');
    if (start >= 0 && end > start)
        return text.Substring(start, end - start + 1);

    return text.Trim();
}
```

#### FindClaudeExecutable — CLI 설치 확인

```csharp
public static string? FindClaudeExecutable()
{
    // 1) PATH에서 찾기
    string which = RuntimeInformation.IsOSPlatform(OSPlatform.Windows)
        ? "where" : "which";
    var result = RunCommand(which, "claude");
    if (result.ExitCode == 0)
        return "claude";

    // 2) 알려진 설치 경로 확인 (Windows)
    string[] candidates = {
        Path.Combine(Environment.GetFolderPath(
            Environment.SpecialFolder.ApplicationData), "npm", "claude.cmd"),
        @"C:\Program Files\Claude\claude.exe",
    };
    return candidates.FirstOrDefault(File.Exists);
}
```

---

## UI 변경

### Settings 탭 — 생성 백엔드 선택 추가

```
[ API Settings ]
  API Key   : ••••••••
  Base URL  : https://api.openai.com
  Model     : openai/gpt-5.2  [↺]

─────────────────────────────────
[ Generation Backend ]             ← 신규
  ○ OpenAI API   ● Claude CLI
  Claude 경로: claude  (감지됨 ✓)  ← CLI 선택 시
  CLI 모델:   claude-sonnet-4-6    ← 직접 입력
```

- `GenerationBackend` enum: `OpenAI`, `ClaudeCLI`
- EditorPrefs 키: `AILevelGen_Backend`, `AILevelGen_CLIModel`
- CLI 미감지 시: "Claude CLI" 옵션 비활성화 + "claude를 PATH에서 찾을 수 없습니다" HelpBox

### Generate 탭 — 변경 없음

백엔드 분기는 `StartGeneration()`에서 내부적으로 처리.

---

## StartGeneration() 분기

```csharp
// Phase 1b (기존):
foreach (var data in requestDataList)
{
    string mapName = ResolveMapName(data.LevelNumber, mapNameCache);
    IAILevelGenerator gen = _backend == GenerationBackend.ClaudeCLI
        ? new CLILevelGenerator(_cliModel)   // 신규
        : new GPTLevelGenerator();            // 기존
    pairs.Add((data.Request, data.LevelNumber, mapName, gen));
}
```

---

## 오류 처리

| 상황 | 처리 |
|------|------|
| `claude` 미설치 | `FindClaudeExecutable()` null → `InvalidOperationException` → 오류 목록 표시 |
| 프로세스 ExitCode != 0 | stderr 내용을 오류 메시지로 래핑 |
| 타임아웃 (300초) | `CancellationTokenSource(TimeSpan.FromSeconds(300))`으로 자동 취소 |
| 사용자 취소 | 기존 `_cts` 토큰 → `ct.ThrowIfCancellationRequested()` → `process.Kill()` |
| JSON 추출 실패 | 재시도 루프의 파싱 실패 분기 처리 |

---

## 로그 출력 예시 (CLI 모드)

```
[00:00] 레벨 1: 샘플 레벨 파일들을 읽는 중…
[00:03] 레벨 1: 레벨 파일들을 분석하는 중…
[00:07] 레벨 1: 시도 1/3: CLI 요청 중…
[00:08] 레벨 1: 수신 중… (142자)
[00:15] 레벨 1: 수신 중… (1,203자)
[00:34] 레벨 1: 수신 중… (8,847자)
[00:52] 레벨 1: 시도 1/3: 완료 ✓ (검증 통과)
```

---

## 의존성

| 항목 | 현황 |
|------|------|
| `Newtonsoft.Json` | 이미 사용 중 (`JObject.Parse`) |
| `System.Diagnostics.Process` | .NET 기본 라이브러리 |
| `System.Runtime.InteropServices.RuntimeInformation` | .NET 기본 라이브러리 |
| Claude Code CLI | 외부 의존 — 감지 실패 시 graceful degradation |

---

## 파일 목록

| 파일 | 작업 |
|------|------|
| `Scripts/Editor/Generator/CLILevelGenerator.cs` | 신규 생성 |
| `Scripts/Editor/AILevelGeneratorWindow.cs` | Backend enum + UI + 분기 추가 |

---

## 미결 사항

1. **Claude CLI 모델명 목록**: CLI에서 지원 모델 목록을 동적으로 가져올 수 있는지 확인 필요 (`claude models` 서브커맨드 존재 여부)
2. **프롬프트 단일 텍스트 병합**: 현재 `LevelPromptBuilder`가 GPT 시스템 프롬프트 형식으로 작성됨. `CLILevelGenerator` 내부에서 system + user를 병합하는 어댑터 메서드(`BuildCLIPrompt`)를 두어 재시도 오류 피드백도 함께 처리하는 방향으로 구현. 실제 Claude CLI 응답 품질 확인 후 포맷 조정.
3. **`--print` 모드 도구 호출 억제**: 단순 JSON 생성 요청에서 Claude가 내부적으로 도구 호출을 시도하면 프로세스가 응답 없이 대기할 수 있음. 실제 실행 후 `--no-tools` 또는 `--dangerously-skip-permissions` 플래그 필요 여부 확인.
