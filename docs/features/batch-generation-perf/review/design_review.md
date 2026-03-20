# Batch Generation 성능 개선 설계 리뷰

리뷰 대상: `concept.md`, `design.md`, `development_process.md`
작성일: 2026-03-10

---

## 전체 평가

설계 방향과 캐싱 전략은 정확하다. 스레드 안전성 분석도 대부분 맞다.
수정 필요 사항 2건(Critical/Minor)이 있고, 나머지는 확인 완료.

---

## 확인된 사항

### 스레드 안전성 — 실제 코드 검증 결과

`BuildRequestData`는 `_converter.ToAISpec()`, `_analyzer.ExtractPatternStat()`, `_analyzer.LoadMapDataFromFile()`을
스레드 풀에서 병렬 호출한다. 각 메서드를 실제 구현 기준으로 검증했다.

| 호출 | 공유 쓰기 | 판정 |
|---|---|---|
| `LevelConverter.ToAISpec()` | 없음 (`_registry` 읽기 전용) | **안전** |
| `LevelAnalyzer.ExtractPatternStat()` | 없음 (`_registry` 읽기 전용) | **안전** |
| `LevelAnalyzer.LoadMapDataFromFile()` | 없음 (파일별 독립 I/O) | **안전** |
| `LevelFileIndex.GetFilesInRange()` | 없음 (Refresh 완료 후 읽기 전용) | **안전** |
| `ResolveScreenshotPaths()` | 없음 (`static`, `File.Exists`만 호출) | **안전** |

`LevelConverter`에 `using UnityEngine;` 임포트가 있으나, `ToAISpec()` 경로(`BuildLayout`,
`ExtractGimmicks`, `BuildMissions`)에서는 `Debug.Log` 등 Unity API를 호출하지 않는다.
Unity API 호출(`Debug.Log`, `BlockColorType` 등)은 `ToMapData()` 경로에만 존재한다. ✓

### 캐싱 설계 타당성

- `LevelFileIndex` 인덱스는 `Refresh()` 완료 후 Phase 1a가 시작되므로 쓰기/읽기 중첩 없음 ✓
- `Dictionary<K,V>` 병렬 읽기는 .NET에서 안전 ✓
- `AllowedGimmickTypes` 캐시 무효화 조건(파일 수 변동)은 생성 파일 추가 시 자동 갱신됨 ✓
- `BuildMapNameCache()`가 LevelSheet를 1회 로드하는 구조 정확 ✓

---

## 수정 필요 사항

### [C-1] `System.Random()` 씨드 충돌 — 병렬 태스크가 동일 샘플 선택

**문제:**

`BuildRequestData` 내부에서 `new System.Random()`을 호출한다.
`System.Random()`의 기본 씨드는 `Environment.TickCount` 기반이다.
여러 `Task.Run` 태스크가 같은 밀리초에 시작되면 **동일한 씨드 → 동일한 난수 시퀀스**가 만들어져
모든 레벨이 같은 샘플 파일을 선택한다.

10개 레벨이 모두 같은 샘플로 GPT에 요청되면 생성 결과가 매우 유사해진다.

**수정 방향:**

씨드에 `levelNumber`를 포함하여 레벨마다 다른 시퀀스를 보장한다.

```csharp
// 변경 전
var rng = new System.Random();

// 변경 후 — levelNumber를 씨드에 포함
var rng = new System.Random(levelNumber ^ Environment.TickCount);
```

`Random.Shared` (.NET 6+)는 Unity 2022.3 (.NET Standard 2.1)에서 사용 불가. 위 패턴 사용.

**적용 위치:** `development_process.md` Task 5 Step 2의 `BuildRequestData` 내 양쪽 분기
(Nearby 전략, Random 전략 모두).

---

### [m-1] Task 2 (LevelAnalyzer 오버로드)가 실제로 사용되지 않음

**문제:**

`development_process.md` Task 2는 `LevelAnalyzer.LoadLevelsInRange(int, int, int, LevelFileIndex)` 오버로드를 추가한다.
그러나 Task 5의 `BuildRequestData`는 이 오버로드를 호출하지 않는다.
`fileIndex.GetFilesInRange()` + `LoadMapDataFromFile()` 루프를 직접 수행한다.

결과적으로 Task 2에서 작성된 코드는 데드 코드가 된다.

**수정 방향 (두 가지 중 선택):**

- **Option A (권장):** `BuildRequestData`에서 새 오버로드를 직접 호출한다.

```csharp
// Nearby 분기
sampleMapData = _analyzer.LoadLevelsInRange(levelNumber, range: 10, maxCount: sampleCount, fileIndex);
```

이렇게 하면 Task 2의 오버로드가 실제로 사용되고, `BuildRequestData` 코드도 간결해진다.

- **Option B:** Task 2를 계획에서 제거하고 `BuildRequestData`에서 인라인으로 처리한다(현재 상태).

---

## 추가 확인 사항

### `LevelConverter.GetRepresentativeName` 병렬 반복 안전성

`GetRepresentativeName`은 `_nameToClearMission` 딕셔너리를 `foreach`로 순회한다.
`BuildRequestData` 병렬 호출 중 딕셔너리에 쓰기가 발생하지 않으므로 안전하다. ✓

### `BuildRuleBasedGenerator()`는 Phase 1b(메인 스레드)에서만 호출

`AssetDatabase.LoadAssetAtPath`를 포함하는 `BuildRuleBasedGenerator()`가
Phase 1b(foreach 루프, 메인 스레드)에서만 호출되는 구조가 올바르게 설계되어 있다. ✓

### Task 4 중간 컴파일 상태

`ComputeAllowedGimmickTypes()` 파라미터 없는 버전을 `ComputeAllowedGimmickTypes(LevelFileIndex)` 로 교체하는 Task 4와,
`StartGeneration` 전체 재작성이 Task 5에서 이루어지는 순서는 문서에 명시적으로 안내되어 있다.
Task 4 Step 4의 "임시로 `_fileIndex` 호출로 변경" 지침이 중간 컴파일 오류를 방지한다. ✓

---

## 구현 전 반영 필요 사항

| 항목 | 우선순위 | 적용 위치 |
|---|---|---|
| `new System.Random(levelNumber ^ Environment.TickCount)` | **Critical** | Task 5 `BuildRequestData` 양쪽 분기 |
| Task 2 오버로드 사용 여부 결정 (Option A 또는 B) | Minor | Task 2 또는 Task 5 |
