# Generation UX 설계 리뷰

리뷰 대상: `concept.md`, `design.md`
작성일: 2026-03-09

---

## 전체 평가

두 기능 모두 문제 정의와 목표가 명확하고, 기존 코드 구조를 잘 파악한 설계다.
단, 기능 1은 기존 구현과의 책임 경계가 불명확한 부분이 있고,
기능 2는 기술 리스크(Best HTTP 버전, 스레드 안전성)가 미결 상태로 구현에 진입하기엔 이르다.

---

## 기능 1 — 샘플 레벨 선택 전략

### 잘된 점

- 기존 `LoadLevelsInRange()` / `LoadAllLevels()`가 이미 `LevelAnalyzer`에 존재해 구현 공수가 작다.
- `EditorPrefs` 세션 유지 언급이 명시되어 있다.
- `SampleCount` 를 별도 필드로 분리한 것은 적절하다.

### 이슈

**[중요] AllowedGimmickTypes 계산 대상 혼재**

설계 흐름도에서 "로드된 샘플 → AllowedGimmickTypes"로 표기하고 있으나,
현재 `ComputeAllowedGimmickTypes()`는 샘플 3개가 아니라 **LevelSheet.asset 전체 레벨**을 스캔한다.
샘플 전략(Nearby/Random)이 바뀌어도 `AllowedGimmickTypes`에는 영향이 없다.

두 데이터는 역할이 다르다:
- `PatternStat` (기믹 빈도/조합 통계) → 샘플 레벨에서 추출, 전략에 따라 달라짐
- `AllowedGimmickTypes` (허용 기믹 필터) → 실제 서비스 레벨 전체 기반, 전략과 무관

설계 문서에서 이 두 가지를 명확히 구분해야 한다.

**[중요] Nearby 모드 폴백 미정의**

대상 레벨 번호 ±10 범위에 레벨이 `SampleCount`개 미만인 경우(초반부 레벨, 신규 레벨 등) 동작이 정의되지 않았다.
현재 `LoadLevelsInRange()`는 후보가 부족하면 그냥 적게 반환하므로 0개도 가능하다.
→ 폴백 정책 명시 필요: "범위 내 부족 시 전체에서 추가 샘플링" 또는 "부족한 채로 진행"

**[경미] `LoadSampleLevels()` 신설 필요성 검토**

설계에서 `LevelAnalyzer.LoadSampleLevels()`를 신설하는 방향을 제시했으나,
실제로는 `AILevelGeneratorWindow.BuildRequest()`에서 전략에 따라 `LoadLevelsInRange` / `LoadAllLevels` 중 분기해도 충분하다.
별도 메서드가 필요한지 재검토 권장. 단순 분기라면 Window에서 처리하는 것이 더 응집도 높다.

**[경미] `Random.value` → `System.Random`으로 교체**

설계 코드 예시에서 `OrderBy(_ => Random.value)`를 사용했는데,
`LevelAnalyzer`는 Editor 코드로 `System.Random`을 이미 사용 중이다.
`UnityEngine.Random`은 Play Mode 상태에 따라 시드가 달라질 수 있어 일관성이 떨어진다.

---

## 기능 2 — 스트리밍 응답 출력

### 잘된 점

- SSE(`text/event-stream`) 프로토콜 이해가 정확하다.
- `[DONE]` 마커 처리, delta content 파싱 흐름이 올바르다.
- `OnTokenReceived = null`이면 기존 방식으로 동작하는 폴백 구조가 포함되어 있다.
- "미결 사항" 섹션에서 기술 리스크를 솔직하게 나열한 점이 좋다.

### 이슈

**[중요] Best HTTP 버전 불명확 — 구현 전 반드시 확인 필요**

설계에서 "Best HTTP v3 공식 방법"을 언급하지만, 프로젝트 임포트는 `Best.HTTP` 네임스페이스(v2일 가능성 있음)다.
v2와 v3는 스트리밍 API가 다르다:
- v2: `OnStreamingData` 이벤트 델리게이트 방식
- v3: `DownloadSettings.ReceiveAsStream` + `StreamFragmentDataReceived` 이벤트

버전 확인 없이 설계 코드를 그대로 구현하면 컴파일 오류가 발생한다.
→ **구현 Step 4(API 조사)를 스파이크(별도 검증 태스크)로 분리하고 결과를 설계에 반영한 뒤 Step 5로 진행할 것.**

**[중요] 스레드 안전성 해결책 미제시**

"미결 사항"으로만 남겨진 `Repaint()` 메인 스레드 보장 문제는 버그의 주요 원인이 될 수 있다.
Best HTTP 콜백은 워커 스레드에서 호출될 수 있으며, Unity Editor API는 메인 스레드에서만 안전하다.

권장 해결책:
```csharp
// 토큰 수신 시 (워커 스레드 가능)
private readonly Queue<string> _tokenQueue = new Queue<string>();

private void OnTokenReceived_Internal(string token)
{
    lock (_tokenQueue) _tokenQueue.Enqueue(token);
    // EditorApplication.update에서 Dequeue 후 Repaint()
}
```
또는 `EditorApplication.delayCall`을 통한 메인 스레드 디스패치.
설계 단계에서 이 패턴을 명시해야 구현 시 누락을 방지한다.

**[중요] 재시도 시 스트리밍 버퍼 전략 미정의**

현재 재시도 메커니즘은 실패한 응답을 `assistant` 메시지로 conversation history에 추가한다.
스트리밍에서는 중간 토큰들이 버퍼에 쌓인 상태로 재시도가 시작되므로,
버퍼를 초기화하지 않으면 이전 시도의 깨진 JSON이 UI에 남는다.

권장 설계:
- 각 attempt 시작 시 `_streamingBuffer = $"[시도 {attempt}/{MaxRetries}]\n"` 으로 초기화
- 재시도 시 이전 버퍼는 별도 로그로 보존, UI에는 현재 시도만 표시

**[경미] 스트리밍 출력의 UX 가치 재검토**

raw JSON 토큰(`{"name": "ME153", "moveCount": 30 ...`)을 그대로 보여주는 것은
"진행 중임"을 알리는 효과는 있지만 기획자에게 의미 있는 정보가 적다.
다음 대안을 검토할 것:

| 방안 | 장점 | 단점 |
|---|---|---|
| raw JSON 스트림 (현재 설계) | 구현 단순 | 기획자에게 낯선 형식 |
| 파싱된 주요 필드 요약 | 의미 있는 정보 | 파싱 실패 시 표시 불가 |
| 프로그레스 인디케이터 + 완료 시 결과 | 가장 단순한 UX | 스트리밍 장점 일부 포기 |

초기 구현은 raw JSON으로 시작하되, 피드백 후 개선하는 방식도 유효하다.

**[경미] `response_format: json_object` + `stream: true` 병용 명시**

OpenAI API는 두 옵션을 동시에 지원한다.
단, 스트리밍 중에는 전체 JSON이 완성되기 전까지 파싱할 수 없으므로,
`[DONE]` 수신 후 `StringBuilder` 전체를 파싱하는 흐름임을 설계에 명시할 것.
(현재 의사코드는 이를 암묵적으로 처리하고 있어 명확하지 않다.)

---

## 구현 순서 검토

현재 순서:

```
1. SampleStrategy 모델 추가
2. LevelAnalyzer 분기
3. Window UI (전략 드롭다운)
4. Best HTTP API 조사  ← 리스크 높음
5. 스트리밍 구현
6. 스트리밍 UI
7. E2E 테스트
```

권장 수정:

```
1. SampleStrategy 모델 추가
2. LevelAnalyzer 분기 + 폴백 정책 포함
3. Window UI (전략 드롭다운)
4. [스파이크] Best HTTP 버전 확인 + 스트리밍 최소 PoC (별도 테스트 씬)
   → 결과에 따라 설계 업데이트 후 계속 진행
5. 스레드 안전성 패턴 결정 (설계 문서 업데이트)
6. 스트리밍 구현 (재시도 버퍼 전략 포함)
7. 스트리밍 UI
8. E2E 테스트
```

기능 1은 리스크 없이 바로 구현 가능하다.
기능 2는 Step 4 스파이크 결과를 보고 진행해야 한다.

---

## 요약

| 항목 | 기능 1 | 기능 2 |
|---|---|---|
| 구현 준비도 | 바로 진행 가능 | 스파이크 후 진행 |
| 주요 보완 사항 | AllowedGimmickTypes 책임 구분, Nearby 폴백 | Best HTTP 버전 확인, 스레드 안전성 패턴 |
| 설계 문서 업데이트 필요 여부 | 선택적 | 필수 (스파이크 결과 반영) |
