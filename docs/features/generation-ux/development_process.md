# Generation UX 구현 계획

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** AI 레벨 생성 시 샘플 전략 선택(Nearby/Random)과 스트리밍 출력을 지원한다.

**Architecture:** 기능 1은 `IAILevelGenerator` 데이터 모델 확장 → Window BuildRequest 분기 → UI 순으로 진행한다.
기능 2는 Best HTTP 스파이크로 스트리밍 API 확인 후 GPTLevelGenerator → Window 순으로 구현한다.
두 기능은 독립적이며 기능 1을 먼저 완료한 뒤 기능 2를 시작한다.

**Tech Stack:** C# / Unity 2022.3.57f1 Editor, Best HTTP (프로젝트 임포트 버전), EditorPrefs, EditorApplication.update

---

## 구현 완료 요약

| 태스크 | 상태 | 커밋 | 비고 |
|---|---|---|---|
| Task 1: SampleStrategy enum + 필드 | ✅ 완료 | f402a21a | |
| Task 2: BuildRequest 전략 분기 | ✅ 완료 | 991cfe73 | |
| Task 3: Sample Strategy UI | ✅ 완료 | 3f19fe59 | |
| Task 4: Best HTTP 스파이크 | ✅ 완료 | f23203b8 | Best HTTP v3.0.6 → 옵션 C (HttpClient SSE) |
| Task 5: 스레드 안전성 패턴 | ✅ 완료 | f10fcfb7 | |
| Task 6: GPTLevelGenerator 스트리밍 | ✅ 완료 | 6ab5c149, 419b8276 | HttpClient static 재사용으로 품질 개선 |
| Task 7: 스트리밍 UI 패널 | ✅ 완료 | f755bce1 | |
| Task 8: E2E 테스트 | ⏳ 대기 | — | Unity Editor에서 수동 진행 필요 |

### 설계 대비 변경 사항

- **V-1 수정**: `PatternStat`을 `allLevels` → `sampleMapData` 기반 계산으로 수정 (사전 적용)
- **스트리밍 옵션**: Best HTTP v3 스트리밍 API 불지원 확인 → `System.Net.Http.HttpClient` + `StreamReader` (옵션 C)로 확정
- **HttpClient**: 소켓 고갈 방지를 위해 `static readonly` 필드로 변경 (3분 타임아웃)
- **ParseSseDelta**: catch-all → `JsonException` 한정 catch로 개선

---

## 설계 검증 결과

현재 코드와 설계 문서를 비교한 결과, 다음 불일치를 확인했다.

### [V-1] PatternStat 계산 대상 불일치 ✅ **수정 완료**

~~현재 코드가 `LoadAllLevels()` 전체로 PatternStat을 계산~~
→ `ExtractPatternStat(sampleMapData)`로 수정, 불필요한 `allLevels` 로드 제거 완료.
Task 2에서 전략 분기 추가 시 `sampleMapData` 계산 방식만 변경하면 된다.

### [V-2] Best HTTP 버전 확인 필요

`GPTLevelGenerator.cs`에서 `Best.HTTP` 네임스페이스와 `HTTPRequest.CreatePost()` + `UploadSettings.UploadStream` + `GetAsStringAsync()` 혼재 사용 중.
v2와 v3의 스트리밍 API가 다르므로 **Task 4 스파이크에서 확인 후 Task 5로 진행**한다.

### [V-3] SampleStrategy 전략 분기 전제 조건

`LevelAnalyzer`에 `LoadLevelsInRange()` / `LoadAllLevels()` 모두 존재 → 분기 구현 가능, 추가 메서드 불필요.

---

## 기능 1 — 샘플 레벨 선택 전략

### Task 1: SampleStrategy enum + LevelGenerateRequest 필드 추가

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/Generator/IAILevelGenerator.cs`

**Step 1: 파일 확인**

`IAILevelGenerator.cs`를 열어 현재 `LevelGenerateRequest` 클래스 내용 확인.
현재 필드: `TargetLevelNumber`, `SampleLevels`, `SampleScreenshotPaths`, `SelectedLayout`, `PatternStat`, `AllowedGimmickTypes`.
`SampleStrategy`, `SampleCount`, `OnTokenReceived` 없음 → 추가 필요.

**Step 2: enum + 필드 추가**

`IAILevelGenerator.cs` 파일 최상단 (using 아래, interface 위)에 enum 추가:

```csharp
/// <summary>샘플 레벨 선택 전략</summary>
public enum SampleStrategy
{
    /// <summary>대상 레벨 번호 기준 ±10 범위에서 샘플 선택</summary>
    Nearby,
    /// <summary>전체 레벨 파일에서 무작위 선택</summary>
    Random,
}
```

`LevelGenerateRequest` 클래스 내 `AllowedGimmickTypes` 필드 다음에 추가:

```csharp
/// <summary>샘플 레벨 선택 전략 (기본값: Nearby)</summary>
public SampleStrategy SampleStrategy = SampleStrategy.Nearby;

/// <summary>로드할 최대 샘플 수 (기본값: 3)</summary>
public int SampleCount = 3;

/// <summary>스트리밍 토큰 수신 시 호출 (워커 스레드에서 호출될 수 있음). null이면 스트리밍 비활성화.</summary>
public Action<string> OnTokenReceived;
```

파일 상단에 `using System;` 이 없으면 추가 (Action 참조용).

**Step 3: 확인**

Unity Editor에서 컴파일 오류 없는지 확인 (`Assets > Refresh` 또는 파일 저장 후 Console 확인).

**Step 4: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/Generator/IAILevelGenerator.cs
git commit -m "generation-ux: SampleStrategy enum + LevelGenerateRequest 필드 추가 (SampleStrategy, SampleCount, OnTokenReceived)"
```

---

### Task 2: BuildRequest() 전략 분기 + PatternStat 수정

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: EditorPrefs 상수 추가**

`AILevelGeneratorWindow` 클래스 상단 EditorPrefs 키 섹션에 추가:

```csharp
private const string PrefSampleStrategy = "AILevelGen_SampleStrategy"; // 0=Nearby, 1=Random
private const string PrefSampleCount    = "AILevelGen_SampleCount";
```

**Step 2: 상태 필드 추가**

`// 생성 탭` 필드 영역에 추가:

```csharp
private SampleStrategy _sampleStrategy = SampleStrategy.Nearby;
private int            _sampleCount    = 3;
```

**Step 3: OnEnable에서 EditorPrefs 로드**

`OnEnable()`의 기존 EditorPrefs 로드 블록 아래에 추가:

```csharp
_sampleStrategy = (SampleStrategy)EditorPrefs.GetInt(PrefSampleStrategy, 0);
_sampleCount    = EditorPrefs.GetInt(PrefSampleCount, 3);
```

**Step 4: BuildRequest() — 샘플 로드 부분을 전략 분기로 교체**

> V-1 수정으로 PatternStat은 이미 `ExtractPatternStat(sampleMapData)` 기반.
> 여기서는 `sampleMapData` 계산 방식만 전략에 따라 분기한다.

현재 코드 (하드코딩):
```csharp
var sampleMapData = _analyzer.LoadLevelsInRange(_targetLevelNumber, 10, 3);
```

교체 후:
```csharp
// 전략에 따라 샘플 로드 (AllowedGimmickTypes 계산과 독립)
MapData[] sampleMapData;
if (_sampleStrategy == SampleStrategy.Nearby)
{
    sampleMapData = _analyzer.LoadLevelsInRange(_targetLevelNumber, range: 10, maxCount: _sampleCount);
}
else
{
    var rng = new System.Random();
    sampleMapData = _analyzer.LoadAllLevels()
        .OrderBy(_ => rng.Next())
        .Take(_sampleCount)
        .ToArray();
}
```

`PatternStat`, `AllowedGimmickTypes` 계산 코드는 변경 없음.

**Step 5: LevelGenerateRequest에 전략 필드 설정**

`return new LevelGenerateRequest { ... }` 블록에 추가:

```csharp
SampleStrategy = _sampleStrategy,
SampleCount    = _sampleCount,
```

**Step 6: 컴파일 확인**

Unity Console에서 오류 없음 확인.

**Step 7: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "generation-ux: BuildRequest 전략 분기 구현 + PatternStat 샘플 기반 계산으로 수정"
```

---

### Task 3: Window UI — Sample Strategy 드롭다운 + SampleCount 필드

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: DrawGenerateTab()에 UI 추가**

`_targetLevelNumber` IntField 아래, Generation Mode 토글 위에 추가:

```csharp
// 샘플 전략
EditorGUI.BeginChangeCheck();
_sampleStrategy = (SampleStrategy)EditorGUILayout.EnumPopup("Sample Strategy", _sampleStrategy);
_sampleCount    = EditorGUILayout.IntSlider("Sample Count", _sampleCount, 1, 10);
if (EditorGUI.EndChangeCheck())
{
    EditorPrefs.SetInt(PrefSampleStrategy, (int)_sampleStrategy);
    EditorPrefs.SetInt(PrefSampleCount,    _sampleCount);
}

EditorGUILayout.Space(4);
```

**Step 2: 동작 확인**

Unity Editor에서 창 열기 → Generate 탭에 Sample Strategy 드롭다운과 Sample Count 슬라이더 표시 확인.
창을 닫고 다시 열었을 때 설정값이 유지되는지 확인 (EditorPrefs 지속).

**Step 3: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "generation-ux: Sample Strategy 드롭다운 + Sample Count 슬라이더 UI 추가"
```

---

## 기능 2 — 스트리밍 응답 출력

> **주의:** Task 4 스파이크 결과를 확인한 뒤 Task 5로 진행한다. 스파이크 실패 시 옵션 C(수동 SSE)로 전환.

### Task 4: [스파이크] Best HTTP 버전 확인 + 스트리밍 최소 PoC

**Files:**
- Read only: `Assets/ai-level-generator/Scripts/Editor/Generator/GPTLevelGenerator.cs`
- Read only: `Packages/packages-lock.json` 또는 manifest.json (Best HTTP 버전 확인)

**Step 1: Best HTTP 버전 확인**

`Packages/packages-lock.json`에서 `best.http` 또는 `com.tivadar.best.http` 항목 버전 확인.
또는 `Assets/Plugins/BestHTTP/` 폴더 구조로 v2/v3 판별:
- v2: `BestHTTP/` 직접 폴더
- v3: `com.tivadar.best.http` 패키지 형식

현재 `GPTLevelGenerator.cs` 의 `using Best.HTTP;` 와 `HTTPRequest.CreatePost()`, `UploadSettings.UploadStream`, `GetAsStringAsync()` 확인 → 버전 기록.

**Step 2: 스트리밍 API 후보 결정**

| 확인 결과 | 사용할 API |
|---|---|
| v2 (`BestHTTP.HTTPRequest`) | `OnStreamingData` 이벤트 또는 `StreamFragmentDataReceived` |
| v3 (`Best.HTTP.HTTPRequest`) | `DownloadSettings.ReceiveAsStream = true` + `StreamFragmentDataReceived` |
| 불명확 | 옵션 C: `HttpClient` + `StreamReader` 라인 단위 읽기 |

**Step 3: 최소 PoC 코드 작성 (별도 테스트 메서드)**

`GPTLevelGenerator.cs`에 임시 스파이크 메서드 추가 (커밋 전 테스트용):

```csharp
// [SPIKE] 스트리밍 PoC — 검증 후 삭제
private static async Task<string> SpikeSendStreamingAsync(string apiKey, string endpoint, object payload)
{
    // 여기에 확인된 Best HTTP 버전 API로 SSE 스트리밍 구현
    // 각 라인을 읽어 "data: {...}" 형식인지 확인하고 delta content 추출
    // 성공 시 전체 누적 문자열 반환
    throw new NotImplementedException("Spike: 구현 필요");
}
```

**Step 4: 스파이크 결과 기록**

`design.md`의 **Best HTTP 통합 옵션** 섹션에 확정된 옵션 기록:

```markdown
→ **[스파이크 결과]** 프로젝트 Best HTTP 버전: vX.Y.Z
→ 사용 옵션: [A / B / C] — [이유]
```

**Step 5: 스파이크 코드 제거 후 커밋**

```bash
git add Assets/ai-level-generator/docs/features/generation-ux/design.md
git commit -m "generation-ux: 스파이크 결과 — Best HTTP vX 스트리밍 옵션 [A/B/C] 확정"
```

---

### Task 5: 스레드 안전성 패턴 — Window 측 큐 + lock 구현

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: 스트리밍 상태 필드 추가**

클래스 필드 섹션에 추가:

```csharp
// 스트리밍
private readonly Queue<string> _tokenQueue   = new Queue<string>();
private readonly object        _tokenLock    = new object();
private string                 _streamingBuffer = "";
private Vector2                _streamingScroll;
```

**Step 2: FlushTokenQueue 메서드 추가**

```csharp
/// <summary>EditorApplication.update에서 호출 — 메인 스레드 보장</summary>
private void FlushTokenQueue()
{
    bool dirty = false;
    lock (_tokenLock)
    {
        while (_tokenQueue.Count > 0)
        {
            _streamingBuffer += _tokenQueue.Dequeue();
            dirty = true;
        }
    }
    if (dirty) Repaint();
}
```

**Step 3: OnTokenReceived_Internal 추가**

```csharp
/// <summary>워커 스레드에서 호출됨 — UI 접근 금지, 큐에만 enqueue</summary>
private void OnTokenReceived_Internal(string token)
{
    lock (_tokenLock) _tokenQueue.Enqueue(token);
}
```

**Step 4: BeginAttempt / OnGenerationComplete 추가**

```csharp
private void BeginAttempt(int attempt, int maxRetries)
{
    _streamingBuffer = $"[시도 {attempt}/{maxRetries}]\n";
    Repaint();
}

private void OnGenerationComplete()
{
    _isGenerating = false;
    EditorApplication.update -= FlushTokenQueue;
    Repaint();
}
```

**Step 5: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "generation-ux: 스레드 안전성 패턴 구현 (Queue+lock, FlushTokenQueue, EditorApplication.update)"
```

---

### Task 6: GPTLevelGenerator 스트리밍 구현

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/Generator/GPTLevelGenerator.cs`

> Task 4 스파이크에서 확정된 API 옵션(A/B/C)에 따라 구현 방식이 달라진다.
> 아래는 옵션 C(HttpClient + StreamReader)를 기준으로 작성하며, 실제 확정된 옵션으로 대체한다.

**Step 1: using 추가**

파일 상단에 `using System.Net.Http;` 없으면 추가 (옵션 C일 때).

**Step 2: GenerateAsync에 attempt 시작 시 콜백 추가**

루프 상단:

```csharp
for (int attempt = 1; attempt <= MaxRetries; attempt++)
{
    // attempt 시작 알림 (Window에서 버퍼 초기화용)
    request.OnTokenReceived?.Invoke($"\0ATTEMPT:{attempt}/{MaxRetries}");
    ...
}
```

`\0ATTEMPT:` 접두사는 Window에서 제어 시그널로 인식해 버퍼 초기화에 사용.
(또는 Window의 `BeginAttempt()`를 직접 호출할 수 없으므로 약속된 토큰 사용.)

**Step 3: CallOpenAIAsync를 스트리밍 분기로 수정**

```csharp
string responseJson = request.OnTokenReceived != null
    ? await CallOpenAIStreamingAsync(apiKey, model, messages, endpoint, request.OnTokenReceived)
    : await CallOpenAIAsync(apiKey, model, messages, endpoint);
```

**Step 4: CallOpenAIStreamingAsync 구현 (옵션 C 기준)**

```csharp
private static async Task<string> CallOpenAIStreamingAsync(
    string apiKey, string model, List<object> messages, string endpoint, Action<string> onToken)
{
    var body = new
    {
        model,
        messages,
        response_format = new { type = "json_object" },
        temperature      = 0.7f,
        stream           = true,  // 스트리밍 활성화
    };

    byte[] bodyBytes = Encoding.UTF8.GetBytes(JsonConvert.SerializeObject(body));

    using var client = new System.Net.Http.HttpClient();
    client.DefaultRequestHeaders.Add("Authorization", $"Bearer {apiKey}");

    using var content = new System.Net.Http.ByteArrayContent(bodyBytes);
    content.Headers.ContentType =
        new System.Net.Http.Headers.MediaTypeHeaderValue("application/json");

    using var httpResponse = await client.PostAsync(endpoint, content);
    httpResponse.EnsureSuccessStatusCode();

    using var stream = await httpResponse.Content.ReadAsStreamAsync();
    using var reader = new StreamReader(stream, Encoding.UTF8);

    var sb = new StringBuilder();

    while (!reader.EndOfStream)
    {
        string line = await reader.ReadLineAsync();
        if (string.IsNullOrEmpty(line)) continue;
        if (line == "data: [DONE]") break;
        if (!line.StartsWith("data: ")) continue;

        string delta = ParseSseDeltaContent(line.Substring("data: ".Length));
        if (delta == null) continue;

        sb.Append(delta);
        onToken(delta);  // 워커 스레드 — Window의 큐에 enqueue됨
    }

    // [DONE] 후 전체 누적 JSON을 OpenAI 응답 형식으로 래핑해 반환
    string fullContent = sb.ToString();
    return WrapAsOpenAIResponse(fullContent);
}

private static string ParseSseDeltaContent(string dataJson)
{
    try
    {
        var obj = JObject.Parse(dataJson);
        return obj["choices"]?[0]?["delta"]?["content"]?.ToString();
    }
    catch { return null; }
}

/// <summary>스트리밍으로 누적한 content 문자열을 ParseResponse가 기대하는 구조로 래핑</summary>
private static string WrapAsOpenAIResponse(string content)
{
    var wrapped = new
    {
        choices = new[]
        {
            new { message = new { content } }
        }
    };
    return JsonConvert.SerializeObject(wrapped);
}
```

**Step 5: Window 쪽 제어 시그널 처리**

`AILevelGeneratorWindow.OnTokenReceived_Internal()`에서 `\0ATTEMPT:` 접두사 처리:

```csharp
private void OnTokenReceived_Internal(string token)
{
    if (token.StartsWith("\0ATTEMPT:"))
    {
        // attempt 시작 — 버퍼 초기화 (메인 스레드에서 처리하도록 큐에 넣기)
        lock (_tokenLock)
        {
            _tokenQueue.Clear();
            _tokenQueue.Enqueue(token); // FlushTokenQueue에서 처리
        }
        return;
    }
    lock (_tokenLock) _tokenQueue.Enqueue(token);
}
```

`FlushTokenQueue()`에서 제어 시그널 처리:

```csharp
private void FlushTokenQueue()
{
    bool dirty = false;
    lock (_tokenLock)
    {
        while (_tokenQueue.Count > 0)
        {
            string token = _tokenQueue.Dequeue();
            if (token.StartsWith("\0ATTEMPT:"))
            {
                // 예: "\0ATTEMPT:2/3" → "[시도 2/3]\n"
                string info = token.Substring("\0ATTEMPT:".Length);
                _streamingBuffer = $"[시도 {info}]\n";
            }
            else
            {
                _streamingBuffer += token;
            }
            dirty = true;
        }
    }
    if (dirty) Repaint();
}
```

**Step 6: StartGeneration()에서 스트리밍 등록/해제**

```csharp
private async void StartGeneration()
{
    ...
    _isGenerating    = true;
    _streamingBuffer = "";
    EditorApplication.update += FlushTokenQueue;   // ← 추가
    ...
    try
    {
        var request = await BuildRequest();

        // GPT 모드만 스트리밍 콜백 주입
        if (_useGPT)
            request.OnTokenReceived = OnTokenReceived_Internal;

        IAILevelGenerator generator = _useGPT
            ? (IAILevelGenerator)new GPTLevelGenerator()
            : BuildRuleBasedGenerator();
        ...
    }
    finally
    {
        _isGenerating = false;
        EditorApplication.update -= FlushTokenQueue;  // ← 추가
        Repaint();
    }
}
```

**Step 7: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/Generator/GPTLevelGenerator.cs
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "generation-ux: GPTLevelGenerator 스트리밍 구현 + Window 스레드 안전성 연결"
```

---

### Task 7: AILevelGeneratorWindow 스트리밍 UI 패널

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: DrawStreamingPanel() 추가**

```csharp
private void DrawStreamingPanel()
{
    if (!_isGenerating && string.IsNullOrEmpty(_streamingBuffer)) return;

    EditorGUILayout.Space(4);
    EditorGUILayout.LabelField(
        _isGenerating ? "AI 응답 스트리밍 중…" : "스트리밍 완료",
        EditorStyles.boldLabel);

    _streamingScroll = EditorGUILayout.BeginScrollView(
        _streamingScroll, GUILayout.Height(200));
    EditorGUILayout.TextArea(_streamingBuffer, GUILayout.ExpandHeight(true));
    EditorGUILayout.EndScrollView();
}
```

**Step 2: DrawGenerateTab()에서 호출**

`_resultJson` 미리보기 블록 위에 추가:

```csharp
DrawStreamingPanel();
```

**Step 3: 동작 확인 체크리스트**

- [ ] Generate 버튼 클릭 시 스트리밍 패널 표시
- [ ] 토큰이 수신될 때마다 텍스트 영역이 실시간 갱신
- [ ] `[시도 N/M]` 헤더가 각 attempt 시작 시 표시되고 버퍼 초기화
- [ ] 생성 완료 후 "스트리밍 완료" 문구로 변경
- [ ] Rule-Based 모드에서는 패널 미표시 (OnTokenReceived = null)

**Step 4: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "generation-ux: 스트리밍 UI 패널 추가 (DrawStreamingPanel, 실시간 토큰 표시)"
```

---

### Task 8: E2E 테스트

**Step 1: 기능 1 시나리오**

| 시나리오 | 설정 | 기대 결과 |
|---|---|---|
| Nearby 전략 | Strategy=Nearby, Count=3, Level=153 | ±10 범위 레벨에서 샘플 → PatternStat 계산 |
| Random 전략 | Strategy=Random, Count=3, Level=153 | 전체 레벨에서 무작위 3개 → PatternStat 계산 |
| Nearby 폴백 | Strategy=Nearby, Level=1 (초반부) | 0~1개 샘플로도 오류 없이 생성 완료 |
| 설정 유지 | 창 닫고 재오픈 | Strategy/Count 값이 이전과 동일 |

**Step 2: 기능 2 시나리오**

| 시나리오 | 기대 결과 |
|---|---|
| GPT 모드 생성 | 스트리밍 패널에 JSON 토큰이 실시간 흐름 |
| 재시도 발생 시 | `[시도 2/3]` 헤더와 함께 버퍼 초기화 후 새 스트림 |
| Rule-Based 모드 | 스트리밍 패널 표시 안 됨 |
| 생성 완료 후 | "스트리밍 완료" + 결과 미리보기 동시 표시 |

**Step 3: 확인 완료 후 최종 커밋**

```bash
git add Assets/ai-level-generator/docs/features/generation-ux/development_process.md
git commit -m "generation-ux: 구현 계획 문서 추가 (development_process.md)"
```

---

## 구현 순서 요약

병렬 가능한 태스크는 `∥` 로 표시한다.

```
START
  ├─ Task 1: IALevelGenerator.cs — SampleStrategy enum + 필드 추가   ┐ ∥ 병렬 가능
  └─ Task 4: [스파이크] Best HTTP 버전 확인 + PoC (읽기 전용)          ┘

Task 1 완료 후:
  Task 2: AILevelGeneratorWindow.cs — BuildRequest() 전략 분기
  Task 3: AILevelGeneratorWindow.cs — Sample Strategy UI
  (Task 2 → Task 3 순서 필수: Task 3이 Task 2의 필드 참조)

Task 4 완료 후:
  Task 5: AILevelGeneratorWindow.cs — 스레드 안전성 패턴

Task 5 완료 후:
  Task 6: GPTLevelGenerator.cs — 스트리밍 구현 + Window 연결

Task 6 완료 후:
  Task 7: AILevelGeneratorWindow.cs — 스트리밍 UI 패널

모든 Task 완료 후:
  Task 8: E2E 테스트
```

### 병렬 가능 근거

| 병렬 조합 | 근거 |
|---|---|
| Task 1 ∥ Task 4 | 수정 파일이 완전히 다름 (IAILevelGenerator.cs vs 읽기 전용 스파이크) |

### 순서 제약 근거

| 제약 | 이유 |
|---|---|
| Task 1 → Task 2, 3 | `SampleStrategy` 타입이 없으면 Window.cs 컴파일 불가 |
| Task 2 → Task 3 | Task 3 UI가 Task 2에서 추가하는 `_sampleStrategy`, `_sampleCount` 필드 사용 |
| Task 4 → Task 5, 6 | 스트리밍 API 결정 전에 구현 방식 확정 불가 |
| Task 5 → Task 6 | Task 6이 Window의 `OnTokenReceived_Internal` 콜백에 의존 |
| Task 6 → Task 7 | UI 패널이 Task 6에서 추가하는 `_streamingBuffer` 필드 사용 |

---

## 미결 사항

| 항목 | 상태 | 해결 시점 |
|---|---|---|
| Best HTTP 스트리밍 API 확정 | Task 4 스파이크 | Task 4 완료 후 |
| 스트리밍 UX 개선 (raw JSON → 요약) | 초기 raw로 구현 후 피드백 수집 | 추후 |
