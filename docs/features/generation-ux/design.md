# Generation UX 설계

## 관련 파일

| 파일 | 역할 |
|---|---|
| `Scripts/Editor/AILevelGeneratorWindow.cs` | UI 진입점 — 전략 선택 UI, 스트리밍 출력 패널 |
| `Scripts/Editor/Generator/GPTLevelGenerator.cs` | API 호출 — 스트리밍 모드 전환, 콜백 처리 |
| `Scripts/Editor/Generator/IAILevelGenerator.cs` | `LevelGenerateRequest` — 샘플 전략 필드 추가 |
| `Scripts/Editor/LevelAnalyzer.cs` | 샘플 레벨 로드 — 기존 메서드 활용 |

---

## 기능 1 — 샘플 레벨 선택 전략

### 데이터 구분 (중요)

두 데이터의 역할과 계산 출처를 명확히 구분한다.

| 데이터 | 역할 | 계산 출처 | 전략 영향 |
|---|---|---|---|
| `PatternStat` | 기믹 빈도/조합 통계 | 선택된 샘플 레벨 | **전략에 따라 달라짐** |
| `AllowedGimmickTypes` | 허용 기믹 필터 | LevelSheet.asset **전체** 레벨 스캔 | **전략과 무관** |

→ `AllowedGimmickTypes`는 `BuildRequest()` 시점에 전체 레벨을 기반으로 별도 계산하며,
샘플 전략(Nearby/Random)이 바뀌어도 영향을 받지 않는다.

### 데이터 모델

```csharp
// IAILevelGenerator.cs
public enum SampleStrategy
{
    Nearby,  // 대상 레벨 번호 기준 ±N 범위
    Random,  // 전체 레벨 파일에서 무작위
}

public class LevelGenerateRequest
{
    // 기존 필드 유지 ...
    public SampleStrategy SampleStrategy = SampleStrategy.Nearby;
    public int            SampleCount    = 3;  // 최대 샘플 수
}
```

### AILevelGeneratorWindow UI

```
[ Generate 탭 ]
  Sample Strategy: [Nearby ▼]   (Nearby / Random 드롭다운)
  Sample Count:    [3      ]
```

- `EditorPrefs` 키 `AILevelGen_SampleStrategy`, `AILevelGen_SampleCount`로 세션 간 유지.

### 샘플 로드 분기 (Window에서 처리)

별도 `LoadSampleLevels()` 메서드 신설 없이, `AILevelGeneratorWindow.BuildRequest()`에서
기존 `LoadLevelsInRange()` / `LoadAllLevels()`를 전략에 따라 직접 분기한다.

```csharp
// AILevelGeneratorWindow.cs (BuildRequest 내부)
MapData[] samples = request.SampleStrategy == SampleStrategy.Nearby
    ? _analyzer.LoadLevelsInRange(targetLevel, range: 10, count: request.SampleCount)
    : _analyzer.LoadAllLevels()
              .OrderBy(_ => _rng.Next())   // System.Random — UnityEngine.Random 사용 안 함
              .Take(request.SampleCount)
              .ToArray();
```

> **`System.Random` 사용**: `LevelAnalyzer`는 Editor 전용 코드이므로 `UnityEngine.Random` 대신
> `System.Random`을 사용한다. `UnityEngine.Random`은 Play Mode 시드에 의존해 일관성이 떨어진다.

### Nearby 모드 폴백 정책

`±10` 범위에 샘플이 `SampleCount`개 미만인 경우 (초반부 레벨, 신규 레벨 등):
→ **"부족한 채로 진행"** 정책 채택. 0개도 허용하며, 샘플 없이 PatternStat만으로 생성한다.
이유: 억지로 원거리 레벨을 포함하면 스타일 불일치가 발생할 수 있다.

### 흐름 변경

```
[생성 버튼 클릭]
  └─ AllowedGimmickTypes ← 전체 레벨 스캔 (전략 무관)
  └─ strategy == Nearby  → LoadLevelsInRange(±10)
  └─ strategy == Random  → LoadAllLevels().OrderBy(System.Random).Take(count)
  └─ 샘플 → LevelAnalyzer.Analyze() → PatternStat
  └─ LevelGenerateRequest { PatternStat, AllowedGimmickTypes, SampleStrategy, ... }
  └─ GPTLevelGenerator.GenerateAsync(request) 호출
```

---

## 기능 2 — 스트리밍 응답 출력

### OpenAI Streaming 프로토콜

`POST /v1/chat/completions` 에 `stream: true` 와 `response_format: {"type": "json_object"}` 를 함께 전달한다.

두 옵션은 병용 가능하다. 단, 스트리밍 중에는 JSON이 토큰 단위로 쪼개져 수신되므로
**중간 단계에서 파싱할 수 없다.** `[DONE]` 수신 후 `StringBuilder` 전체를 한 번에 파싱한다.

```
data: {"choices":[{"delta":{"content":"{"}}]}
data: {"choices":[{"delta":{"content":"\"name\""}}]}
...
data: [DONE]
   └─ 이 시점에 StringBuilder 전체를 JSON.Parse
```

### IAILevelGenerator 콜백 인터페이스

```csharp
// IAILevelGenerator.cs
public class LevelGenerateRequest
{
    // 기존 필드 유지 ...
    /// <summary>스트리밍 토큰 수신 시 호출 (워커 스레드에서 호출될 수 있음). null이면 스트리밍 비활성화.</summary>
    public Action<string> OnTokenReceived;
}
```

### 스레드 안전성 패턴

Best HTTP 콜백은 워커 스레드에서 호출될 수 있으며, Unity Editor API(`Repaint()` 등)는
메인 스레드에서만 안전하다. **큐 + lock 패턴**으로 스레드 경계를 격리한다.

```csharp
// AILevelGeneratorWindow.cs
private readonly Queue<string> _tokenQueue  = new Queue<string>();
private readonly object        _tokenLock   = new object();

// 워커 스레드에서 호출됨 — UI 접근 금지
private void OnTokenReceived_Internal(string token)
{
    lock (_tokenLock) _tokenQueue.Enqueue(token);
}

// EditorApplication.update 에서 호출됨 — 메인 스레드 보장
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

`EditorApplication.update += FlushTokenQueue` 로 등록, 생성 완료 시 해제한다.

### 재시도 시 버퍼 전략

각 attempt 시작 시 버퍼를 초기화하여 이전 시도의 깨진 JSON이 UI에 남지 않게 한다.

```csharp
// GPTLevelGenerator.cs — 각 attempt 시작 시
request.OnTokenReceived?.Invoke($"\n[시도 {attempt}/{MaxRetries}]\n");
// → Window에서 새 attempt 텍스트가 이전 내용 위에 구분되어 표시됨
// → _streamingBuffer는 Window 측에서 attempt 시작 시 초기화
```

### GPTLevelGenerator 스트리밍 구현

```csharp
// GPTLevelGenerator.cs
private async Task<string> SendRequestAsync(object payload, Action<string> onToken)
{
    if (onToken == null)
        return await SendPlainRequestAsync(payload);   // 기존 방식 폴백

    return await SendStreamingRequestAsync(payload, onToken);
}

private async Task<string> SendStreamingRequestAsync(object payload, Action<string> onToken)
{
    var sb = new StringBuilder();

    // [Step 4 스파이크 후 Best HTTP 버전에 맞게 구체화]
    // SSE 라인 단위 읽기 → delta content 추출 → sb.Append + onToken 호출
    await foreach (var line in ReadSseLines(endpoint, payload))
    {
        if (line == "data: [DONE]") break;
        if (!line.StartsWith("data: ")) continue;

        string delta = ParseDeltaContent(line["data: ".Length..]);
        if (delta == null) continue;

        sb.Append(delta);
        onToken(delta);  // 워커 스레드에서 호출 — Window의 큐에 enqueue됨
    }

    return sb.ToString();  // [DONE] 후 전체 누적 문자열 반환 → JSON 파싱
}
```

**Best HTTP 통합 옵션 (Step 4 스파이크에서 결정)**

| 옵션 | 방법 | 비고 |
|---|---|---|
| A. v3 스트리밍 | `DownloadSettings.ReceiveAsStream = true` + `StreamFragmentDataReceived` | v3에 해당 API 없음 |
| B. v2 스트리밍 | `OnStreamingData` 이벤트 델리게이트 | v2 전용, 해당 없음 |
| C. HttpClient SSE | `System.Net.Http.HttpClient` + `StreamReader` 라인 단위 읽기 | **채택** |

→ **[스파이크 결과]** 프로젝트 Best HTTP 버전: **v3.0.6** (`com.tivadar.best.http`, embedded)
→ 사용 옵션: **C** — 이유:
  - v3에는 `DownloadSettings.ReceiveAsStream`, `StreamFragmentDataReceived` 속성이 존재하지 않음
  - v3 스트리밍 패턴은 `DownloadSettings.DownloadStreamFactory`로 `BlockingDownloadContentStream`을 주입 후 `OnDownloadStarted` 콜백에서 워커 스레드에서 `TryTake()` 루프를 도는 구조 — Editor 전용 코드에 비해 복잡도가 불필요하게 높음
  - `System.Net.Http.HttpClient` + `StreamReader`는 Unity 2022.3(`.NET Standard 2.1`)에서 완전 지원되며 라이브러리 의존 없이 SSE를 처리할 수 있음
→ 구체적인 API:
  ```csharp
  // GPTLevelGenerator.cs — SendStreamingRequestAsync
  using var client = new System.Net.Http.HttpClient();
  client.DefaultRequestHeaders.Add("Authorization", $"Bearer {apiKey}");

  var httpRequest = new System.Net.Http.HttpRequestMessage(
      System.Net.Http.HttpMethod.Post, endpoint);
  httpRequest.Content = new System.Net.Http.StringContent(
      JsonConvert.SerializeObject(payload),
      System.Text.Encoding.UTF8, "application/json");

  using var response = await client.SendAsync(
      httpRequest, System.Net.Http.HttpCompletionOption.ResponseHeadersRead);
  response.EnsureSuccessStatusCode();

  using var stream = await response.Content.ReadAsStreamAsync();
  using var reader = new System.IO.StreamReader(stream);

  while (!reader.EndOfStream)
  {
      string line = await reader.ReadLineAsync();
      if (line == "data: [DONE]") break;
      if (string.IsNullOrEmpty(line) || !line.StartsWith("data: ")) continue;

      string delta = ParseDeltaContent(line["data: ".Length..]);
      if (delta == null) continue;

      sb.Append(delta);
      onToken(delta);   // 워커 스레드 → Window 큐로 전달
  }
  ```

### 스트리밍 UX 방향

초기 구현은 **raw JSON 스트림 그대로 표시**로 시작한다.
기획자에게 낯선 형식이지만 구현이 단순하고, "생성이 진행 중"임을 즉시 전달하는 데 충분하다.
피드백 수집 후 주요 필드 요약 또는 프로그레스 인디케이터로 개선을 검토한다.

### AILevelGeneratorWindow 스트리밍 UI

```csharp
// AILevelGeneratorWindow.cs
private string  _streamingBuffer = "";
private Vector2 _streamingScroll;
private bool    _isGenerating    = false;

private void DrawStreamingPanel()
{
    if (!_isGenerating) return;
    EditorGUILayout.LabelField("AI 응답 스트리밍 중...", EditorStyles.boldLabel);
    _streamingScroll = EditorGUILayout.BeginScrollView(_streamingScroll, GUILayout.Height(200));
    EditorGUILayout.TextArea(_streamingBuffer, GUILayout.ExpandHeight(true));
    EditorGUILayout.EndScrollView();
}

// attempt 시작 시
private void BeginAttempt(int attempt, int maxRetries)
{
    _streamingBuffer = $"[시도 {attempt}/{maxRetries}]\n";
    Repaint();
}

// 생성 완료 시
private void OnGenerationComplete()
{
    _isGenerating = false;
    EditorApplication.update -= FlushTokenQueue;
    Repaint();
}
```

---

## 구현 순서

```
[기능 1 — 리스크 없음, 바로 진행]
1. SampleStrategy enum + LevelGenerateRequest 필드 추가 (IAILevelGenerator.cs)
2. BuildRequest() 전략 분기 구현 (AILevelGeneratorWindow.cs)
   - Nearby: LoadLevelsInRange(±10)
   - Random: LoadAllLevels().OrderBy(System.Random).Take(count)
   - 폴백: 샘플 부족 시 그대로 진행
   - AllowedGimmickTypes는 전략과 무관하게 전체 레벨 스캔으로 계산
3. Window UI — Sample Strategy 드롭다운 + SampleCount 필드 + EditorPrefs 유지

[기능 2 — Step 4 스파이크 결과 후 진행]
4. [스파이크] Best HTTP 버전 확인 + 스트리밍 최소 PoC
   → 성공 시: 사용할 API 옵션 확정, 이 문서 업데이트
   → 실패 시: 옵션 C(수동 SSE 파싱)로 폴백 결정
5. 스레드 안전성 패턴 구현 (큐 + lock + EditorApplication.update)
6. GPTLevelGenerator 스트리밍 구현 (재시도 버퍼 초기화 포함)
7. AILevelGeneratorWindow 스트리밍 UI (패널, BeginAttempt, OnGenerationComplete)
8. E2E 테스트: 두 전략 각각 생성, 스트리밍 출력, 재시도 시나리오
```

---

## 미결 사항

| 항목 | 상태 | 해결 시점 |
|---|---|---|
| Best HTTP 버전 및 스트리밍 API | **완료** — v3.0.6, 옵션 C(HttpClient SSE) 채택 | Step 4 완료 |
| 스트리밍 UX 개선 (raw JSON → 요약) | 초기 raw JSON으로 구현 후 피드백 수집 | 추후 |
