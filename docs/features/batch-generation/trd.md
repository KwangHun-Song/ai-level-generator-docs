# Batch Generation TRD

작성일: 2026-03-09

---

## 구현 결과

### 신규 파일

| 파일 | 설명 |
|---|---|
| `Scripts/Editor/LevelQueryParser.cs` | 쿼리 문자열 → 정수 배열 파서 (순수 정적 클래스) |
| `Scripts/Tests/Editor/LevelQueryParserTests.cs` | NUnit EditMode 단위 테스트 (11개) |
| `Scripts/Tests/Editor/AILevelGeneratorEditorTests.asmdef` | EditMode 테스트 어셈블리 정의 |

### 수정 파일

| 파일 | 주요 변경 |
|---|---|
| `Scripts/Editor/AILevelGeneratorWindow.cs` | 배치 UI + 배치 실행 로직 추가, BuildRequest 파라미터화 |

---

## 아키텍처

### LevelQueryParser

```csharp
public static bool TryParse(string query, out int[] levels, out string error)
```

- 쉼표(`,`)와 하이픈(`-`) 파싱
- HashSet 중복 제거 + OrderBy 오름차순 정렬
- 검증: 빈 입력, 비숫자, 역방향 범위, 0 이하 번호, 범위 폭 10000 초과

### AILevelGeneratorWindow 변경

#### 새 필드

```csharp
private string _levelQuery = "1";          // EditorPrefs: AILevelGen_LevelQuery
private int    _maxConcurrency = 5;        // EditorPrefs: AILevelGen_MaxConcurrency
private volatile int _completedCount;      // Interlocked.Increment
private int          _totalCount;
private List<string> _batchErrors = new List<string>();  // lock(_batchErrors)
private readonly object _writeLock = new object();
```

#### Phase 1 / Phase 2 패턴

```
Phase 1 (메인 스레드, 순차):
  allowedGimmickTypes = ComputeAllowedGimmickTypes()  ← 1회만 계산
  foreach levelNumber:
    BuildRequest(n, allowedGimmickTypes) → request
    ResolveMapName(n) → mapName           ← AssetDatabase: 메인 스레드만
    new GPTLevelGenerator() 또는 BuildRuleBasedGenerator() → generator

Phase 2 (병렬):
  SemaphoreSlim(maxConcurrency)
  Task.WhenAll(pairs.Select(GenerateOneAsync))
```

#### GenerateOneAsync 스레드 안전성

| 데이터 | 보호 방법 |
|---|---|
| `_completedCount` | `Interlocked.Increment` + `volatile` 선언 |
| `_batchErrors` | `lock(_batchErrors)` |
| `_lastGeneratedLevel` | `Interlocked.Exchange` (비결정적, 마지막 완료 레벨) |
| `_writer.Write()` | `lock(_writeLock)` |

---

## UI

```
Level Query: [1-10              ]
             → 레벨 10개 생성 예정   ← TryParse 실시간 미리보기
Max Parallel: [━━━━━━░░░░] 5

[Generate]   ← 파싱 실패 시 비활성

// 생성 중
생성 중… 4 / 10 완료
[████████░░░░░░░░░░░░] 40%
오류 (1건):
  · 레벨 7: JSON parse error

// 완료
완료: 9개 성공, 1개 실패
```

---

## 설계 결정 사항

### 단일 생성과의 호환

쿼리 `"5"` → `levelNumbers = [5]` → `GenerateOneAsync` 1개. 단일/배치 분기 코드 없음.

### Nearby 샘플 전략

현재 저장된 파일만 샘플로 사용 (생성 중인 레벨 제외). 병렬 생성 시 샘플 불일치 없음.

### AllowedGimmickTypes 1회 계산

`ComputeAllowedGimmickTypes()`는 전체 레벨 파일을 스캔하므로 비용이 높다. Phase 1 루프 진입 전 1회만 호출하고 `BuildRequest`에 파라미터로 전달한다.

### Unity SynchronizationContext

`async void StartGeneration()`이 메인 스레드에서 시작되므로 모든 `await` continuation은 Unity SynchronizationContext(메인 스레드)에서 재개된다. `lock` / `Interlocked` / `volatile`은 Best HTTP 내부 `ConfigureAwait(false)` 사용 가능성에 대비한 defense-in-depth.

---

## 테스트

### 단위 테스트 (LevelQueryParserTests, 11개)

| 테스트 | 검증 |
|---|---|
| SingleNumber | `"5"` → `[5]` |
| MultipleNumbers | `"1,2,3"` → `[1,2,3]` |
| Range | `"3-6"` → `[3,4,5,6]` |
| MixedCommaAndRange | `"1,2,3-10,15"` → `[1..10,15]` |
| SameStartEnd | `"3-3"` → `[3]` |
| DeduplicatesAndSorts | `"5,3,3,1"` → `[1,3,5]` |
| EmptyInput | `""` → error |
| ReversedRange | `"10-5"` → error |
| NonNumericToken | `"abc"` → error |
| IncompleteRange | `"1-"` → error |
| TrailingComma | `"1,2,"` → error |
| NegativeNumber | `"-1"` → error |
| ExcessiveRange | `"1-10001"` → error |

### E2E 테스트 (Unity Editor 수동)

| 시나리오 | 방법 |
|---|---|
| 단일 생성 | 쿼리 `"5"` → Generate |
| 다중 생성 | 쿼리 `"1-3"` → Generate → 3개 파일 생성 확인 |
| 오류 포함 | 쿼리 `"1,9999"` → 오류 목록 확인 |
| 100개 초과 | 쿼리 `"1-101"` → 확인 다이얼로그 표시 확인 |
