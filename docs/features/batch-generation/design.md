# Batch Generation 설계

## 관련 파일

| 파일 | 역할 |
|---|---|
| `Scripts/Editor/LevelQueryParser.cs` | **신규** — 쿼리 문자열 파싱 (순수 로직, 테스트 가능) |
| `Scripts/Editor/AILevelGeneratorWindow.cs` | 기존 — UI 수정, 배치 실행 오케스트레이션 |
| `Scripts/Editor/Generator/IAILevelGenerator.cs` | 기존 — `BuildRequest(int levelNumber)` 시그니처 변경 없음 (Window에서 처리) |

---

## 1. LevelQueryParser

### 책임

쿼리 문자열 → 정수 배열 변환. 순수 정적 클래스. UI/Unity 의존 없음.

### 파싱 규칙

```
"1,2,3-10,15"  →  [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15]
"5"            →  [5]
"3-3"          →  [3]
"10-5"         →  error (역방향 범위)
"abc"          →  error (숫자 아님)
""             →  error (빈 입력)
```

- 쉼표(`,`)로 항목 구분
- 하이픈(`-`)으로 범위 지정
- 중복 제거, 오름차순 정렬
- 유효하지 않은 토큰이 하나라도 있으면 전체 실패 (부분 성공 없음)

### API

```csharp
public static class LevelQueryParser
{
    /// <summary>파싱 성공 시 정렬된 중복 없는 배열 반환. 실패 시 error에 메시지, levels에 null.</summary>
    public static bool TryParse(string query, out int[] levels, out string error);
}
```

---

## 2. AILevelGeneratorWindow 변경

### 2-1. 필드

```csharp
// 기존 제거
private int _targetLevelNumber = 1;

// 신규 추가
private string _levelQuery = "1";          // EditorPrefs: AILevelGen_LevelQuery

// 배치 진행 상황 (thread-safe)
private int          _completedCount;      // Interlocked.Increment
private int          _totalCount;          // 배치 시작 시 설정
private List<string> _batchErrors = new List<string>();  // lock(_batchErrors) 사용
private int          _maxConcurrency = 5;  // EditorPrefs: AILevelGen_MaxConcurrency
```

### 2-2. UI (DrawGenerateTab)

```
Level Query:  [1-10              ]
              → 레벨 10개 생성 예정     ← 파싱 결과 실시간 표시
Max Parallel: [5  ]                    ← 동시 요청 수 제한

[Generate]

// 생성 중
생성 중… 4 / 10 완료
오류 (1건):
  · 레벨 7: JSON parse error after 3 retries
```

- `_levelQuery` 변경 시마다 `LevelQueryParser.TryParse()` 호출 → 유효하면 "N개 생성 예정", 유효하지 않으면 빨간 오류 문구
- `Generate` 버튼: 파싱 실패 시 비활성화
- Reload In-Game 버튼: 배치 완료 후 `_lastGeneratedLevel`에 마지막 성공 레벨 번호 저장 → 단일 레벨과 동일하게 작동

### 2-3. BuildRequest 시그니처 변경

현재 `BuildRequest()`는 `_targetLevelNumber`를 직접 읽음 → 파라미터로 받도록 변경.

```csharp
// 변경 전
private async Task<LevelGenerateRequest> BuildRequest()

// 변경 후
private async Task<LevelGenerateRequest> BuildRequest(int levelNumber)
```

내부에서 `_targetLevelNumber` 참조를 `levelNumber`로 교체.

### 2-4. 배치 실행 흐름

```
[Generate 클릭]
  │
  ├─ LevelQueryParser.TryParse() → levelNumbers[]
  ├─ 100개 초과 시 확인 다이얼로그 (m-3)
  │
  ├─ 배치 상태 초기화 (m-1)
  │    _completedCount = 0
  │    _totalCount     = levelNumbers.Length
  │    lock(_batchErrors) _batchErrors.Clear()
  │
  ├─ Phase 1: 메인 스레드에서 순차 처리
  │    foreach levelNumber in levelNumbers
  │      BuildRequest(levelNumber)   → request
  │      ResolveMapName(levelNumber) → mapName    ← Unity API는 여기서만 호출 (C-1)
  │    → pairs[] (request, levelNumber, mapName)
  │
  ├─ Phase 2: 병렬 생성 (Task.WhenAll + SemaphoreSlim)
  │    factory = _useGPT ? () => new GPTLevelGenerator()     ← C-2
  │                      : () => BuildRuleBasedGenerator()
  │    EditorApplication.update += RepaintIfGenerating
  │    using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency)
  │    await Task.WhenAll(pairs.Select(p => GenerateOneAsync(p, factory, sem)))
  │    EditorApplication.update -= RepaintIfGenerating
  │
  └─ 완료: _statusMessage = "완료: N개 성공, M개 실패"
```

### 2-5. Phase 1/2 연결 패턴

`BuildRuleBasedGenerator()`는 `AssetDatabase.LoadAssetAtPath`를 사용하므로 메인 스레드에서만 호출 가능.
`Func<IAILevelGenerator>` factory를 background thread에서 실행하면 UnityException이 발생한다.
→ **Phase 1에서 generator 인스턴스를 레벨당 미리 생성**해 pairs에 포함한다.

```csharp
// Phase 1 — 메인 스레드, 순차
var pairs = new List<(LevelGenerateRequest request, int levelNumber, string mapName, IAILevelGenerator generator)>();
foreach (int n in levelNumbers)
{
    var req       = await BuildRequest(n);
    string name   = ResolveMapName(n);         // AssetDatabase — 메인 스레드에서만 호출
    // generator도 메인 스레드에서 생성 (BuildRuleBasedGenerator는 AssetDatabase 호출)
    var generator = _useGPT
        ? (IAILevelGenerator)new GPTLevelGenerator()
        : BuildRuleBasedGenerator();
    pairs.Add((req, n, name, generator));
}

// Phase 2 — 병렬
using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
await Task.WhenAll(pairs.Select(p =>
    GenerateOneAsync(p.request, p.levelNumber, p.mapName, p.generator, sem)));
```

### 2-6. GenerateOneAsync 구조

`mapName`, `generator` 모두 Phase 1에서 전달됨. Unity API 호출 없음.

```csharp
private async Task GenerateOneAsync(
    LevelGenerateRequest request,
    int levelNumber,
    string mapName,               // Phase 1에서 전달 (C-1)
    IAILevelGenerator generator,  // Phase 1에서 생성 (V-1 수정)
    SemaphoreSlim sem)
{
    await sem.WaitAsync();
    try
    {
        var spec = await generator.GenerateAsync(request);
        spec.name = mapName;
        _writer.Write(mapName, spec);

        _lastGeneratedLevel = levelNumber;
    }
    catch (Exception e)
    {
        lock (_batchErrors)
            _batchErrors.Add($"레벨 {levelNumber}: {e.Message}");
    }
    finally
    {
        Interlocked.Increment(ref _completedCount);
        sem.Release();
    }
}
```

### 2-7. 대량 쿼리 확인 다이얼로그 (m-3)

```csharp
// StartGeneration() 내부, Task.WhenAll 전
if (levelNumbers.Length > 100)
{
    bool confirmed = EditorUtility.DisplayDialog(
        "대량 생성 확인",
        $"{levelNumbers.Length}개의 레벨을 생성합니다. 계속하시겠습니까?",
        "생성", "취소");
    if (!confirmed) return;
}
```

### 2-8. 진행 상황 Repaint

```csharp
private void RepaintIfGenerating()
{
    if (_isGenerating) Repaint();
}
```

등록: `StartGeneration()` 시작 시 (`EditorApplication.update += RepaintIfGenerating`)
해제: `finally` 블록

---

## 3. 스레드 안전성

| 데이터 | 쓰기 위치 | 보호 방법 |
|---|---|---|
| `_completedCount` | 각 GenerateOneAsync (백그라운드 가능) | `Interlocked.Increment` |
| `_batchErrors` | 각 GenerateOneAsync (백그라운드 가능) | `lock (_batchErrors)` |
| `_lastGeneratedLevel` | 각 GenerateOneAsync | 마지막 완료 레벨이면 충분, lock 불필요 (int 단일 쓰기) |
| `_writer.Write()` | 각 GenerateOneAsync | 파일명이 다르므로 충돌 없음 |
| `Repaint()` | `RepaintIfGenerating` (EditorApplication.update = 메인 스레드) | 항상 메인 스레드 |
| `ResolveMapName()` / `AssetDatabase` | Phase 1만 (메인 스레드) | GenerateOneAsync에서 호출하지 않음 |

> **스트리밍 버퍼 충돌 (m-2)**: 해당 없음 — 스트리밍 기능이 이미 제거됨.

---

## 4. 세마포어 범위

```csharp
using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
// ... await Task.WhenAll(tasks) ...
// using 블록 종료 시 자동 Dispose → 잔여 슬롯 누수 없음
```

생성 실행마다 새 인스턴스 생성 → 이전 배치 상태 오염 없음.

---

## 5. 기존 단일 생성과의 호환

쿼리 "5" → `levelNumbers = [5]` → `GenerateOneAsync` 1개 → 기존과 동일하게 동작.
별도 단일/배치 분기 코드 없음. 모든 경로가 배치 흐름을 사용.

---

## 6. EditorPrefs 키

| 키 | 기본값 | 설명 |
|---|---|---|
| `AILevelGen_LevelQuery` | `"1"` | 마지막 쿼리 문자열 |
| `AILevelGen_MaxConcurrency` | `5` | 동시 API 요청 수 |

---

## 구현 순서

```
1. LevelQueryParser.cs 신규 작성 + 단위 테스트
2. AILevelGeneratorWindow: BuildRequest(int) 파라미터화
3. AILevelGeneratorWindow: 쿼리 입력 UI 교체 + 파싱 미리보기 + 대량 확인 다이얼로그
4. AILevelGeneratorWindow: 배치 실행 로직 (GenerateOneAsync, Phase 1/2 pairs 패턴)
5. AILevelGeneratorWindow: 진행 상황 UI
6. E2E 테스트: 단일(쿼리 "5"), 다중(쿼리 "1-3"), 오류 포함("1,999")
```
