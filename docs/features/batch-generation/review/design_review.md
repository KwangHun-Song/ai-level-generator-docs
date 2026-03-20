# Batch Generation 설계 리뷰

리뷰 대상: `concept.md`, `design.md`
작성일: 2026-03-09

---

## 전체 평가

컨셉과 설계 모두 탄탄하다. `LevelQueryParser` 분리, SemaphoreSlim 세마포어 패턴,
Interlocked/lock 스레드 안전성 설계가 명확하다.
수정 필요 사항 2건(Critical), 확인 권장 사항 3건이 있다.

---

## 확인된 사항

- `SemaphoreSlim` + `using` 패턴 정확 — Task.WhenAll await 완료 후 Dispose
- `Interlocked.Increment(_completedCount)` / `lock(_batchErrors)` 패턴 정확
- 단일 쿼리 "5" → 배치 흐름 통합 — 별도 분기 불필요, 설계 단순성 우수
- `EditorApplication.update` 등록/해제를 `finally`에서 처리 — 예외 시에도 안전 해제

---

## 수정 필요 사항

### [C-1] `GenerateOneAsync` 내 Unity API 호출 — 메인 스레드 위반 위험

**문제:**
`GenerateOneAsync` 구조에서 `ResolveMapName(levelNumber)`를 호출한다.
현재 `ResolveMapName` 구현은 내부에서 `AssetDatabase.LoadAssetAtPath<LevelSheet>()`를 호출한다.
`GenerateOneAsync`는 `await sem.WaitAsync()` 이후 워커 스레드에서 실행될 수 있으며,
Unity API(`AssetDatabase`)는 메인 스레드에서만 호출 가능 → **스레드 위반 런타임 오류 발생**.

**현재 설계 코드:**
```csharp
private async Task GenerateOneAsync(LevelGenerateRequest request, int levelNumber, SemaphoreSlim sem)
{
    await sem.WaitAsync();
    try
    {
        var spec = await new GPTLevelGenerator().GenerateAsync(request);
        string mapName = ResolveMapName(levelNumber);  // ← AssetDatabase 호출!
        ...
    }
}
```

**수정 방향:**
Phase 1(메인 스레드, 순차)에서 `mapName`을 미리 계산하여 `GenerateOneAsync`에 전달한다.

```csharp
// Phase 1 (메인 스레드)
var mapNames = levelNumbers.Select(n => ResolveMapName(n)).ToArray();

// Phase 2 GenerateOneAsync 시그니처 변경
private async Task GenerateOneAsync(
    LevelGenerateRequest request, int levelNumber,
    string mapName,               // ← Phase 1에서 전달
    SemaphoreSlim sem)
```

---

### [C-2] GPT/RuleBased 모드 처리 누락

**문제:**
설계의 `GenerateOneAsync`에서 `new GPTLevelGenerator()`가 하드코딩되어 있다.
현재 `AILevelGeneratorWindow`에는 `_useGPT` 플래그가 있어 RuleBased 모드도 지원한다.
배치 생성 시 RuleBased 모드가 무시된다.

**수정 방향:**
`GenerateOneAsync`에서 generator 인스턴스를 직접 생성하는 대신, 배치 시작 시
`BuildRuleBasedGenerator()` 또는 `new GPTLevelGenerator()`를 팩토리 패턴으로 분리한다.

```csharp
// 옵션 A: Func<IAILevelGenerator> 팩토리를 GenerateOneAsync에 주입
Func<IAILevelGenerator> factory = _useGPT
    ? () => (IAILevelGenerator)new GPTLevelGenerator()
    : () => BuildRuleBasedGenerator();

// Phase 2
await Task.WhenAll(pairs.Select(p => GenerateOneAsync(p.request, p.levelNumber, p.mapName, factory, sem)));
```

---

## 확인 권장 사항

### [m-1] `_batchErrors` / `_completedCount` 배치 실행 간 초기화

설계에서 배치 시작 시 초기화 코드가 명시되지 않았다.
이전 배치의 오류 목록과 카운터가 남아있으면 UI에 잘못된 정보가 표시된다.

```csharp
// StartGeneration() 시작 시 명시적 초기화 필요
_completedCount = 0;
_totalCount     = levelNumbers.Length;
lock (_batchErrors) _batchErrors.Clear();
```

---

### [m-2] 스트리밍(generation-ux)과 배치의 `_streamingBuffer` 충돌

generation-ux 설계에서 `_streamingBuffer`는 단일 레벨의 스트리밍 출력을 담는다.
배치에서 5개 레벨을 동시 생성하면 5개의 `onToken` 콜백이 동시에 큐에 들어와
`_streamingBuffer`에 뒤섞인다.

**권장 처리 방향** (우선순위 낮음, 초기 구현 시 생략 가능):
- 배치 모드에서는 `OnTokenReceived`를 `null`로 설정(스트리밍 비활성화)하거나,
- 레벨 번호별 버퍼를 분리하여 표시

---

### [m-3] 대량 쿼리 상한 없음

`TryParse("1-9999")`는 성공하여 9999개의 API 호출을 트리거한다.
상한(예: 100개) 초과 시 확인 대화상자 표시를 권장한다.

```csharp
if (levels.Length > 100)
{
    bool confirmed = EditorUtility.DisplayDialog(
        "대량 생성 확인",
        $"{levels.Length}개의 레벨을 생성합니다. 계속하시겠습니까?",
        "생성", "취소");
    if (!confirmed) return;
}
```

---

## Phase 1/2 연결 명확화 권장

설계의 Phase 2 코드 `await Task.WhenAll(levelNumbers.Select(GenerateOneAsync))`는
`requests[]`와 `levelNumbers[]`를 함께 전달하는 방법을 명시하지 않는다.
구현 시 아래 패턴을 권장한다:

```csharp
// Phase 1
var pairs = levelNumbers
    .Select((n, i) => (request: requests[i], levelNumber: n, mapName: mapNames[i]))
    .ToList();

// Phase 2
var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
await Task.WhenAll(pairs.Select(p => GenerateOneAsync(p.request, p.levelNumber, p.mapName, sem)));
```

---

## 구현 진행 판단

| 항목 | 상태 | 비고 |
|---|---|---|
| LevelQueryParser.cs 작성 | 즉시 진행 가능 | Unity/UI 의존 없음, 단위 테스트 가능 |
| BuildRequest(int) 파라미터화 | 즉시 진행 가능 | 기계적 변경 |
| Phase 1 mapName 사전 계산 | **C-1 수정 필요** | ResolveMapName을 Phase 1로 이동 |
| GenerateOneAsync 팩토리 주입 | **C-2 수정 필요** | GPT/RuleBased 모드 반영 |
| 배치 실행 로직 | 위 수정 반영 후 진행 | |
| 진행 상황 UI | 배치 로직 완료 후 | |
