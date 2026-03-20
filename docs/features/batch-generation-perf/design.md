# Batch Generation 성능 개선 설계

## 관련 파일

| 파일 | 역할 | 변경 유형 |
|---|---|---|
| `Scripts/Editor/LevelFileIndex.cs` | 디렉토리 스캔 결과 캐시 | **신규** |
| `Scripts/Editor/LevelAnalyzer.cs` | `LoadLevelsInRange` — LevelFileIndex 사용 | 수정 |
| `Scripts/Editor/AILevelGeneratorWindow.cs` | Phase 1 캐싱 + 병렬화 | 수정 |

---

## 1. LevelFileIndex (신규)

### 책임

MapData 폴더의 `.json` 파일 목록을 1회 스캔하여
`Dictionary<int, string>` (레벨 번호 → 절대 파일 경로)으로 빌드한다.
배치 실행 시작 시 `Refresh()`를 호출해 갱신한다.

### API

```csharp
public class LevelFileIndex
{
    /// <summary>
    /// MapData 폴더를 스캔하여 인덱스를 갱신한다.
    /// 배치 실행 시작 시 1회 호출.
    /// </summary>
    public void Refresh();

    /// <summary>
    /// centerLevel ± range 범위에 속하는 파일 경로 목록을 반환한다.
    /// Directory.GetFiles() 없이 딕셔너리 조회만 수행.
    /// </summary>
    public List<string> GetFilesInRange(int centerLevel, int range);

    /// <summary>현재 인덱싱된 파일 수</summary>
    public int Count { get; }
}
```

### 구현 메모

```csharp
public void Refresh()
{
    _index.Clear();
    if (!Directory.Exists(MapDataDir)) return;

    foreach (var file in Directory.GetFiles(MapDataDir, "*.json", SearchOption.TopDirectoryOnly))
    {
        string mapName = Path.GetFileNameWithoutExtension(file);
        if (TryParseLevelNumber(mapName, out int levelNum))
            _index[levelNum] = file;
    }
}

public List<string> GetFilesInRange(int centerLevel, int range)
{
    int min = centerLevel - range;
    int max = centerLevel + range;
    var result = new List<string>();
    foreach (var kv in _index)
        if (kv.Key >= min && kv.Key <= max)
            result.Add(kv.Value);
    return result;
}
```

`LevelAnalyzer.LoadLevelsInRange`는 `LevelFileIndex`를 주입받아 사용한다.
기존 `Directory.GetFiles` 루프를 `GetFilesInRange` 호출로 교체.

---

## 2. LevelSheet 배치 캐시

### 변경 위치

`AILevelGeneratorWindow.StartGeneration()` 내부 — Phase 1 루프 진입 전.

### 현재 코드 (문제)

```csharp
// ResolveMapName: 레벨마다 호출됨 (N회)
private static string ResolveMapName(int levelNumber)
{
    var sheet = AssetDatabase.LoadAssetAtPath<LevelSheet>(LevelSheetAssetPath);  // ← N회
    ...
}
```

### 변경 후

`StartGeneration()`에서 LevelSheet를 1회 로드 후 딕셔너리로 빌드.
`ResolveMapName`에 캐시 딕셔너리를 전달하는 오버로드 추가.

```csharp
// StartGeneration() 내 Phase 1 진입 전
var mapNameCache = BuildMapNameCache();  // AssetDatabase 1회 호출

// Phase 1 루프 내
string name = ResolveMapName(n, mapNameCache);  // 딕셔너리 조회만

// 신규 헬퍼
private static Dictionary<int, string> BuildMapNameCache()
{
    var dict = new Dictionary<int, string>();
    var sheet = AssetDatabase.LoadAssetAtPath<LevelSheet>(LevelSheetAssetPath);
    if (sheet?.dataArray == null) return dict;
    foreach (var entry in sheet.dataArray)
        if (entry != null && !string.IsNullOrEmpty(entry.MapName))
            dict[entry.Level] = entry.MapName;
    return dict;
}

private static string ResolveMapName(int levelNumber, Dictionary<int, string> cache)
{
    if (cache.TryGetValue(levelNumber, out string mapName)) return mapName;
    Debug.LogWarning($"[AILevelGeneratorWindow] Level {levelNumber} not found in LevelSheet. Falling back to ME{levelNumber}.");
    return $"ME{levelNumber}";
}
```

기존 `private static string ResolveMapName(int levelNumber)` 시그니처는 유지하고
내부에서 `BuildMapNameCache()`를 호출하는 형태로 폴백 — 단일 생성 경로(외부 직접 호출)와 하위 호환.

---

## 3. AllowedGimmickTypes 정적 캐시

### 변경 위치

`AILevelGeneratorWindow.ComputeAllowedGimmickTypes()`

### 캐시 구조

```csharp
// 정적 캐시 필드
private static HashSet<string> _cachedAllowedGimmickTypes;
private static int             _cachedFileCount = -1;
```

### 무효화 조건

`LevelFileIndex.Count`와 캐시 시점의 파일 수가 다를 경우 재계산.
파일이 추가(새 레벨 생성)되거나 삭제되면 자동 갱신.

```csharp
private HashSet<string> ComputeAllowedGimmickTypes(LevelFileIndex fileIndex)
{
    if (_cachedAllowedGimmickTypes != null && _cachedFileCount == fileIndex.Count)
    {
        Debug.Log("[AILevelGeneratorWindow] AllowedGimmickTypes: using cache.");
        return _cachedAllowedGimmickTypes;
    }

    // 기존 계산 로직 실행
    var result = ComputeAllowedGimmickTypesInternal();

    _cachedAllowedGimmickTypes = result;
    _cachedFileCount           = fileIndex.Count;
    return result;
}
```

---

## 4. Phase 1 병렬화

### 현재 구조 (문제)

```
foreach n in levelNumbers:          ← 직렬
    await BuildRequest(n, ...)      ← 디렉토리 조회 + 파일 읽기 + AES + JSON
    ResolveMapName(n)               ← AssetDatabase
    new GPTLevelGenerator()         ← 메모리만
```

### 개선 방향

Phase 1을 두 단계로 분리한다.

```
Phase 1a (스레드 풀, 병렬):
    Task.WhenAll(levelNumbers.Select(n => Task.Run(() => BuildRequestData(n))))
    → 각 레벨의 샘플 로딩(캐시 사용) + ExtractPatternStat 병렬 실행

Phase 1b (메인 스레드, 순차):
    foreach n in levelNumbers:
        mapName   = ResolveMapName(n, mapNameCache)    ← AssetDatabase 불필요 (캐시)
        generator = _useGPT ? new GPTLevelGenerator() : BuildRuleBasedGenerator()
```

### Phase 1a 구조

```csharp
// 스레드 풀에서 실행 가능한 순수 데이터 준비
private LevelRequestData BuildRequestData(int levelNumber, LevelFileIndex fileIndex,
    HashSet<string> allowedGimmickTypes)
{
    // 캐시 사용 → Unity API 없음
    var candidateFiles = fileIndex.GetFilesInRange(levelNumber, range: 10);
    var rng = new System.Random();
    var selectedFiles = candidateFiles.OrderBy(_ => rng.Next()).Take(_sampleCount).ToList();

    var sampleMapData = selectedFiles
        .Select(f => _analyzer.LoadMapDataFromFile(f))
        .Where(d => d != null)
        .ToArray();

    var sampleSpecs = sampleMapData.Select(md => _converter.ToAISpec(md)).ToList();
    var patternStat = _analyzer.ExtractPatternStat(sampleMapData);
    var screenshotPaths = ResolveScreenshotPaths(sampleMapData);  // File.Exists만 사용

    return new LevelRequestData
    {
        LevelNumber       = levelNumber,
        Request           = new LevelGenerateRequest
        {
            TargetLevelNumber     = levelNumber,
            SampleLevels          = sampleSpecs.ToArray(),
            SampleScreenshotPaths = screenshotPaths,
            PatternStat           = patternStat,
            AllowedGimmickTypes   = allowedGimmickTypes,
            SampleStrategy        = _sampleStrategy,
            SampleCount           = _sampleCount,
        }
    };
}
```

### Phase 1b 구조 (메인 스레드)

```csharp
// Phase 1a 결과를 받아 Unity API 필요 작업만 순차 처리
var pairs = new List<(LevelGenerateRequest, int, string, IAILevelGenerator)>();
foreach (var data in requestDataList)
{
    string mapName = ResolveMapName(data.LevelNumber, mapNameCache);
    IAILevelGenerator gen = _useGPT
        ? (IAILevelGenerator)new GPTLevelGenerator()
        : BuildRuleBasedGenerator();
    pairs.Add((data.Request, data.LevelNumber, mapName, gen));
}
```

### Phase 1 전체 흐름

```
[StartGeneration]
    │
    ├─ fileIndex.Refresh()                                    ← 디렉토리 스캔 1회
    ├─ mapNameCache = BuildMapNameCache()                     ← LevelSheet 1회
    ├─ allowedTypes = ComputeAllowedGimmickTypes(fileIndex)   ← 캐시 재사용 가능
    │
    ├─ Phase 1a: Task.WhenAll(levelNumbers.Select(n =>
    │     Task.Run(() => BuildRequestData(n, fileIndex, allowedTypes))))
    │   → 병렬로 샘플 로딩 + 패턴 분석 (스레드 풀)
    │
    ├─ Phase 1b: foreach requestData in results
    │     mapName   = ResolveMapName(n, mapNameCache)         ← 딕셔너리 조회
    │     generator = _useGPT ? GPT : RuleBased              ← BuildRuleBasedGenerator 포함
    │   → pairs[] 완성
    │
    └─ Phase 2: Task.WhenAll(pairs.Select(GenerateOneAsync))  ← 기존과 동일
```

---

## 5. 스레드 안전성

| 데이터 | 접근 위치 | 보호 방법 |
|---|---|---|
| `LevelFileIndex._index` | Phase 1a 읽기 (병렬), `Refresh()` 쓰기 (메인 스레드, Phase 1a 이전) | Refresh가 완료된 후 Phase 1a 시작 → 쓰기/읽기 중첩 없음 |
| `_analyzer.LoadMapDataFromFile` | Phase 1a 병렬 호출 | 파일별 독립 읽기, 공유 상태 없음 → 안전 |
| `_cachedAllowedGimmickTypes` | 메인 스레드에서만 읽기/쓰기 (Phase 1a 이전, `ComputeAllowedGimmickTypes`) | 메인 스레드 단독 접근 |
| `LevelAnalyzer._registry` | Phase 1a에서 `ExtractPatternStat` 병렬 호출 | `_registry`는 읽기 전용(생성자에서만 초기화) → 안전 |

> `Task.Run`으로 디스패치하는 모든 코드에서 `AssetDatabase`, `EditorPrefs`, `Application.*` 등 Unity/Editor API를 호출하지 않는다.
> `Application.streamingAssetsPath`는 `LevelFileIndex` 초기화 시점(메인 스레드)에 한 번 읽어 필드로 저장한다.

---

## 6. 예상 개선 효과

| 단계 | 개선 전 | 개선 후 |
|---|---|---|
| 디렉토리 스캔 | N회 | 1회 (LevelFileIndex) |
| LevelSheet 로드 | N회 | 1회 (mapNameCache) |
| AllowedGimmickTypes 계산 | 배치마다 전체 파일 직렬 로딩 | 세션 내 캐시 재사용 |
| 샘플 로딩 + 패턴 분석 | N × T (직렬) | ≈ max(T) (병렬) |
| Phase 1 전체 (10개 기준) | ~10초 이상 (파일 I/O 지배) | ~1-2초 (캐시 + 병렬) |

---

## 7. 구현 순서

```
Task 1. LevelFileIndex 신규 작성
    - Refresh(), GetFilesInRange(), Count
    - LevelAnalyzer.LoadLevelsInRange를 LevelFileIndex 주입 방식으로 수정

Task 2. LevelSheet 캐시 (BuildMapNameCache + ResolveMapName 오버로드)
    - StartGeneration()에서 캐시 빌드
    - 기존 ResolveMapName 시그니처 유지 (하위 호환)

Task 3. AllowedGimmickTypes 정적 캐시
    - _cachedAllowedGimmickTypes / _cachedFileCount 필드
    - ComputeAllowedGimmickTypes(LevelFileIndex) 시그니처 변경

Task 4. Phase 1 병렬화
    - BuildRequestData() 메서드 추출 (Unity API 없음 검증)
    - Task.WhenAll(Task.Run(...)) Phase 1a 구성
    - Phase 1b로 mapName / generator 결합
    - pairs[] 기존 Phase 2와 연결

Task 5. 통합 검증
    - 단일 쿼리 "5" 정상 동작
    - 배치 쿼리 "1-10" 생성 결과 품질 동일
    - 연속 배치 실행 시 AllowedGimmickTypes 캐시 재사용 로그 확인
```
