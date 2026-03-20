# Generation UX 구현 계획 설계 검증 리뷰

리뷰 대상: `development_process.md`
작성일: 2026-03-09

---

## 전체 평가

계획 전반이 탄탄하다. 태스크 분리, 커밋 단위, 스파이크 선행 요구 등 구조가 명확하다.
수정 필요 사항 3건이 있으며, 그 중 [1]번은 Task 6 코드 전체를 영향하는 항목이다.

---

## 확인된 사항

### Best HTTP v3.0.0 확정

`Packages/packages-lock.json`에서 `com.tivadar.best.http: 3.0.0` 확인.
Task 4 스파이크의 "버전 확인" 단계가 이미 완료된 셈이다.
→ **Task 4 스파이크 범위가 "Option A PoC 구현 + 검증"으로 축소된다.**

### `using` 선언 사전 확인

`AILevelGeneratorWindow.cs` 상단에 이미 존재:
- `using System.Net.Http` ✓ (Task 6 Option C용 추가 불필요)
- `using System.Linq` ✓ (Task 2 LINQ 사용 가능)
- `using System.IO` ✓

`GPTLevelGenerator.cs` 상단에 이미 존재:
- `using System.IO` ✓

### V-1 PatternStat 불일치 지적 정확

현재 코드 (`AILevelGeneratorWindow.cs`, line 285~286):
```csharp
var allLevels   = _analyzer.LoadAllLevels();
var patternStat = _analyzer.ExtractPatternStat(allLevels);  // 전체 레벨 기반
```
설계 의도는 샘플 기반이므로 Task 2에서 반드시 수정해야 한다.

---

## 수정 필요 사항

### [1] Task 6 기본 구현이 Option C(HttpClient)로 작성됨 — Option A로 변경 필요

**문제:**
Best HTTP v3.0.0이 확정됐으나, Task 6의 `CallOpenAIStreamingAsync` 구현이
`System.Net.Http.HttpClient`(Option C) 기준으로 작성되어 있다.
`GPTLevelGenerator`의 비스트리밍 요청은 Best HTTP v3를 사용하므로 라이브러리 혼용이 발생한다.

**수정 방향:**
Task 6 코드를 Best HTTP v3 Option A 기준으로 교체한다.
Best HTTP v3 스트리밍 기본 패턴:

```csharp
var request = HTTPRequest.CreatePost(endpoint);
request.AddHeader("Authorization", $"Bearer {apiKey}");
request.AddHeader("Content-Type", "application/json");
request.UploadSettings.UploadStream = new MemoryStream(bodyBytes);
request.DownloadSettings.ReceiveAsStream = true;
// StreamFragmentDataReceived 또는 OnStreamingData 콜백에서 SSE 라인 파싱
```

정확한 콜백 이름(이벤트 시그니처)은 Task 4 PoC에서 확인 후 Task 6에 반영한다.
**Option C는 Task 4 PoC 실패 시 폴백으로만 유지.**

**영향 범위:** Task 6 Step 1, Step 4 코드 전체, design.md의 "Best HTTP 통합 옵션" 표.

---

### [2] Task 2 — 빈 샘플(0개)일 때 동작 미검증

**문제:**
`Nearby` 전략 + 초반부 레벨(예: Level 1)에서 `LoadLevelsInRange`가 0개를 반환하면
`ExtractPatternStat([])` 에 빈 배열이 전달된다.
현재 `LevelAnalyzer.ExtractPatternStat`이 빈 배열을 처리하는지 계획에서 검증하지 않는다.

**수정 방향:**
Task 2 Step 6 "컴파일 확인"에 아래 항목을 추가한다:

```
- [ ] sampleMapData가 0개일 때 ExtractPatternStat이 빈 PatternStat 객체를 반환하고
      GPT/RuleBased 생성이 오류 없이 폴백 동작으로 진행되는지 확인
```

---

### [3] Task 6 Step 1 — `using System.Net.Http` 추가 지시 불필요

**문제:**
Task 6 Step 1에 "파일 상단에 `using System.Net.Http;` 없으면 추가 (옵션 C일 때)"라고 명시되어 있다.
Option A(Best HTTP v3)로 변경하면 `GPTLevelGenerator.cs`에 이 using이 필요 없다.
혼선을 방지하기 위해 해당 지시를 삭제하거나 "Option C 선택 시에만 추가" 조건으로 수정한다.

---

## 구현 진행 판단

| 태스크 | 상태 | 비고 |
|---|---|---|
| Task 1 | 즉시 진행 가능 | 코드 변경 최소, 리스크 없음 |
| Task 2 | 즉시 진행 가능 | V-1 수정 포함, 빈 샘플 검증 항목 추가 후 |
| Task 3 | 즉시 진행 가능 | Task 2 완료 후 |
| Task 4 | 진행 가능 (범위 축소) | "버전 확인" 생략, Option A PoC만 수행 |
| Task 5 | Task 4 완료 후 | 설계 그대로 진행 가능 |
| Task 6 | Task 4 완료 후 | **Option A 기준 코드로 재작성 필요** |
| Task 7 | Task 6 완료 후 | 설계 그대로 진행 가능 |
| Task 8 | Task 7 완료 후 | 설계 그대로 진행 가능 |
