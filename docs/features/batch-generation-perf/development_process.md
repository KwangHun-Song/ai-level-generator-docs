# Batch Generation 성능 개선 구현 계획

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 배치 생성의 Phase 1 반복 I/O를 캐싱하고 병렬화하여, 10개 레벨 배치 생성 시 Phase 1 소요 시간을 O(N)에서 O(1)+병렬로 단축한다.

**Architecture:** `LevelFileIndex`로 디렉토리 스캔을 1회로 줄이고, LevelSheet·AllowedGimmickTypes를 배치 단위로 캐싱한다. `BuildRequestData`를 Unity API 없는 순수 메서드로 분리하여 `Task.Run`으로 레벨 간 병렬 실행(Phase 1a)하고, Unity API가 필요한 작업만 이후 메인 스레드에서 순차 처리(Phase 1b)한다.

**Tech Stack:** C# async/await, Task.Run (스레드 풀), Unity Editor API (AssetDatabase, EditorPrefs), NUnit (EditMode 테스트)

---

## 파일 맵

| 파일 | 역할 | 변경 유형 |
|---|---|---|
| `Scripts/Editor/LevelFileIndex.cs` | MapData 디렉토리 스캔 결과 캐시 | **신규** |
| `Scripts/Tests/Editor/LevelFileIndexTests.cs` | LevelFileIndex 단위 테스트 | **신규** |
| `Scripts/Editor/LevelAnalyzer.cs` | `LoadLevelsInRange` LevelFileIndex 오버로드 추가 | 수정 |
| `Scripts/Editor/AILevelGeneratorWindow.cs` | Phase 1 캐싱 + 병렬화, BuildRequest 교체 | 수정 |

---

## Task 1: LevelFileIndex 신규 작성

**Files:**
- Create: `Assets/ai-level-generator/Scripts/Editor/LevelFileIndex.cs`
- Create: `Assets/ai-level-generator/Scripts/Tests/Editor/LevelFileIndexTests.cs`

### 배경

`LevelAnalyzer.LoadLevelsInRange`는 매 호출마다 `Directory.GetFiles(MapDataDir, "*.json")`를 실행한다.
10개 레벨 배치 시 같은 폴더를 10번 스캔한다. `LevelFileIndex`는 이 스캔 결과를
`Dictionary<int, string>` (레벨 번호 → 파일 경로)으로 캐싱한다.

생성자에서 디렉토리 경로를 주입받으므로 `Application.streamingAssetsPath`(Unity API) 없이 테스트 가능하다.

- [ ] **Step 1: 실패하는 테스트 작성**

`Assets/ai-level-generator/Scripts/Tests/Editor/LevelFileIndexTests.cs` 생성:

```csharp
using System.IO;
using NUnit.Framework;
using System.Collections.Generic;

public class LevelFileIndexTests
{
    private string _tmpDir;
    private LevelFileIndex _index;

    [SetUp]
    public void SetUp()
    {
        _tmpDir = Path.Combine(
            Path.GetTempPath(),
            "LevelFileIndexTest_" + System.Guid.NewGuid().ToString("N"));
        Directory.CreateDirectory(_tmpDir);
        _index = new LevelFileIndex(_tmpDir);
    }

    [TearDown]
    public void TearDown()
    {
        if (Directory.Exists(_tmpDir))
            Directory.Delete(_tmpDir, true);
    }

    private void CreateFile(string mapName) =>
        File.WriteAllText(Path.Combine(_tmpDir, mapName + ".json"), "{}");

    [Test]
    public void Refresh_CountMatchesNumericSuffixFiles()
    {
        CreateFile("ME10");
        CreateFile("ME20");
        CreateFile("notlevel");  // 숫자 접미사 없음 → 제외
        _index.Refresh();
        Assert.AreEqual(2, _index.Count);
    }

    [Test]
    public void GetFilesInRange_ReturnsSubset()
    {
        CreateFile("ME10");
        CreateFile("ME15");
        CreateFile("ME25");
        _index.Refresh();

        // centerLevel=15, range=5 → 10~20 범위 → ME10, ME15 포함 / ME25 제외
        var files = _index.GetFilesInRange(centerLevel: 15, range: 5);
        Assert.AreEqual(2, files.Count);
    }

    [Test]
    public void GetFilesInRange_EmptyDir_ReturnsEmpty()
    {
        _index.Refresh();
        Assert.AreEqual(0, _index.GetFilesInRange(5, 10).Count);
    }

    [Test]
    public void Refresh_ClearsStaleData()
    {
        CreateFile("ME10");
        _index.Refresh();
        Assert.AreEqual(1, _index.Count);

        File.Delete(Path.Combine(_tmpDir, "ME10.json"));
        _index.Refresh();
        Assert.AreEqual(0, _index.Count);
    }

    [Test]
    public void GetAllFiles_ReturnsAllIndexed()
    {
        CreateFile("ME1");
        CreateFile("ME2");
        CreateFile("ME3");
        _index.Refresh();
        Assert.AreEqual(3, _index.GetAllFiles().Count);
    }

    [Test]
    public void NonExistentDir_DoesNotThrow()
    {
        var idx = new LevelFileIndex("/nonexistent/path/xyz");
        Assert.DoesNotThrow(() => idx.Refresh());
        Assert.AreEqual(0, idx.Count);
    }
}
```

- [ ] **Step 2: 테스트 실패 확인**

Unity Editor → Window → General → Test Runner → EditMode → `LevelFileIndexTests` 실행.
`LevelFileIndex` 클래스가 없으므로 컴파일 오류 또는 FAIL 확인.

- [ ] **Step 3: LevelFileIndex 구현**

`Assets/ai-level-generator/Scripts/Editor/LevelFileIndex.cs` 생성:

```csharp
using System.Collections.Generic;
using System.IO;

/// <summary>
/// MapData 폴더의 .json 파일 목록을 캐싱한다.
/// Refresh() 1회 호출로 디렉토리를 스캔하고, 이후 GetFilesInRange/GetAllFiles는
/// Dictionary 조회만 수행하여 반복 I/O를 제거한다.
/// </summary>
public class LevelFileIndex
{
    private readonly string _mapDataDir;
    private readonly Dictionary<int, string> _index = new Dictionary<int, string>();

    /// <summary>현재 인덱싱된 파일 수</summary>
    public int Count => _index.Count;

    public LevelFileIndex(string mapDataDir)
    {
        _mapDataDir = mapDataDir;
    }

    /// <summary>
    /// 디렉토리를 스캔하여 인덱스를 갱신한다.
    /// 배치 실행 시작 시 메인 스레드에서 1회 호출.
    /// </summary>
    public void Refresh()
    {
        _index.Clear();
        if (!Directory.Exists(_mapDataDir)) return;

        foreach (var file in Directory.GetFiles(_mapDataDir, "*.json", SearchOption.TopDirectoryOnly))
        {
            string mapName = Path.GetFileNameWithoutExtension(file);
            if (TryParseLevelNumber(mapName, out int levelNum))
                _index[levelNum] = file;
        }
    }

    /// <summary>
    /// centerLevel ± range 범위에 속하는 파일 경로 목록을 반환한다.
    /// Directory.GetFiles 없이 딕셔너리 조회만 수행.
    /// </summary>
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

    /// <summary>인덱스된 모든 파일 경로를 반환한다.</summary>
    public List<string> GetAllFiles()
    {
        return new List<string>(_index.Values);
    }

    private static bool TryParseLevelNumber(string mapName, out int levelNum)
    {
        levelNum = 0;
        if (string.IsNullOrEmpty(mapName)) return false;

        int i = mapName.Length - 1;
        while (i >= 0 && char.IsDigit(mapName[i])) i--;
        if (i == mapName.Length - 1) return false;  // 숫자 접미사 없음

        return int.TryParse(mapName.Substring(i + 1), out levelNum);
    }
}
```

- [ ] **Step 4: 테스트 통과 확인**

Test Runner → `LevelFileIndexTests` 전체 실행 → 6개 PASS 확인.

- [ ] **Step 5: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/LevelFileIndex.cs
git add Assets/ai-level-generator/Scripts/Editor/LevelFileIndex.cs.meta
git add Assets/ai-level-generator/Scripts/Tests/Editor/LevelFileIndexTests.cs
git add Assets/ai-level-generator/Scripts/Tests/Editor/LevelFileIndexTests.cs.meta
git commit -m "Task1 LevelFileIndex 추가: 디렉토리 스캔 결과 캐싱
- Refresh(): Directory.GetFiles 1회 스캔 → Dictionary<int,string> 빌드
- GetFilesInRange(centerLevel, range): 딕셔너리 조회만 수행
- GetAllFiles(): 전체 파일 목록 반환
- 단위 테스트 6개 (Refresh, GetFilesInRange, 엣지 케이스)"
```

---

## Task 2: LevelAnalyzer — LevelFileIndex 오버로드 추가

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/LevelAnalyzer.cs`

### 배경

`LoadLevelsInRange`에 `LevelFileIndex`를 받는 오버로드를 추가한다.
기존 시그니처(`Directory.GetFiles` 사용)는 그대로 유지하여 기존 코드와 하위 호환을 보장한다.
이 오버로드는 Task 5의 `BuildRequestData`(Nearby 분기)에서 직접 호출된다.

`System.Random` 씨드에 `centerLevel`을 포함하여, 병렬 호출 시 서로 다른 시퀀스로 다양한 샘플이 선택되도록 한다.

- [ ] **Step 1: 오버로드 추가**

`LevelAnalyzer.cs`에서 `LoadLevelsInRange` 메서드 직후에 아래를 추가:

```csharp
/// <summary>
/// LevelFileIndex 캐시를 사용하여 centerLevel ± range 범위 레벨을 로드한다.
/// Directory.GetFiles 호출 없음.
/// </summary>
public MapData[] LoadLevelsInRange(int centerLevel, int range, int maxCount, LevelFileIndex fileIndex)
{
    var candidates = fileIndex.GetFilesInRange(centerLevel, range);
    var rng = new System.Random(centerLevel ^ Environment.TickCount);  // 레벨별 다른 씨드 (병렬 호출 시 동일 샘플 방지)
    var selected = candidates.OrderBy(_ => rng.Next()).Take(maxCount);

    var result = new List<MapData>();
    foreach (var file in selected)
    {
        var data = LoadMapDataFromFile(file);
        if (data != null) result.Add(data);
    }
    return result.ToArray();
}
```

- [ ] **Step 2: 컴파일 확인**

Unity Editor 콘솔에서 컴파일 오류 없음 확인.
기존 테스트(`LevelQueryParserTests`, `LevelFileIndexTests`) 여전히 PASS 확인.

- [ ] **Step 3: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/LevelAnalyzer.cs
git commit -m "Task2 LevelAnalyzer: LevelFileIndex 오버로드 추가
- LoadLevelsInRange(centerLevel, range, maxCount, LevelFileIndex): 캐시 조회만 수행
- 씨드 new System.Random(centerLevel ^ Environment.TickCount): 병렬 호출 시 동일 샘플 방지
- 기존 시그니처 유지 (하위 호환)"
```

---

## Task 3: LevelSheet 배치 캐시

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### 배경

`ResolveMapName(int levelNumber)`는 내부에서 `AssetDatabase.LoadAssetAtPath<LevelSheet>()`를 호출한다.
배치 시 N번 호출되므로 AssetDatabase 접근이 N회 발생한다.
`BuildMapNameCache()`로 Sheet를 1회 로드하여 Dictionary로 빌드하고,
오버로드 `ResolveMapName(int, Dictionary<int,string>)`에서 딕셔너리 조회만 수행한다.

- [ ] **Step 1: `BuildMapNameCache` 메서드 추가**

`AILevelGeneratorWindow.cs`의 "내부 유틸리티" 섹션에 추가:

```csharp
/// <summary>
/// LevelSheet를 1회 로드하여 Level → MapName 딕셔너리를 반환한다.
/// 배치 시작 시 메인 스레드에서 1회 호출.
/// </summary>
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
```

- [ ] **Step 2: `ResolveMapName` 캐시 오버로드 추가**

기존 `ResolveMapName(int levelNumber)` 바로 아래에 추가:

```csharp
/// <summary>
/// BuildMapNameCache() 결과를 사용하는 캐시 기반 오버로드.
/// AssetDatabase 호출 없음.
/// </summary>
private static string ResolveMapName(int levelNumber, Dictionary<int, string> cache)
{
    if (cache != null && cache.TryGetValue(levelNumber, out string mapName))
        return mapName;

    Debug.LogWarning(
        $"[AILevelGeneratorWindow] Level {levelNumber} not found in LevelSheet. " +
        $"Falling back to ME{levelNumber}.");
    return $"ME{levelNumber}";
}
```

- [ ] **Step 3: 컴파일 확인**

Unity 콘솔 오류 없음 확인. (아직 StartGeneration에서는 사용 안 함 — Task 5에서 연결)

- [ ] **Step 4: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "Task3 LevelSheet 배치 캐시: BuildMapNameCache + ResolveMapName 오버로드
- BuildMapNameCache(): LevelSheet 1회 로드 → Dictionary<int,string>
- ResolveMapName(int, Dictionary): AssetDatabase 호출 없는 캐시 오버로드"
```

---

## Task 4: AllowedGimmickTypes 정적 캐시

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### 배경

`ComputeAllowedGimmickTypes()`는 전체 레벨 파일을 직렬로 로드·복호화·역직렬화한다.
같은 세션에서 배치를 여러 번 실행하면 매번 이 비용이 반복된다.
계산 결과를 정적 필드에 캐싱하고, LevelFileIndex.Count가 변동된 경우에만 재계산한다.

- [ ] **Step 1: 정적 캐시 필드 추가**

클래스 상단 `// 서비스` 섹션 아래에 추가:

```csharp
// AllowedGimmickTypes 정적 캐시
private static HashSet<string> _cachedAllowedGimmickTypes;
private static int             _cachedAllowedGimmickFileCount = -1;
```

- [ ] **Step 2: `ComputeAllowedGimmickTypes` 시그니처 변경 및 캐시 로직 추가**

기존 `ComputeAllowedGimmickTypes()` 메서드를 아래와 같이 교체:

```csharp
/// <summary>
/// 실제 레벨에서 사용된 기믹 이름 집합을 반환한다.
/// fileIndex.Count가 변동되지 않으면 캐시된 결과를 반환한다.
/// </summary>
private HashSet<string> ComputeAllowedGimmickTypes(LevelFileIndex fileIndex)
{
    int currentCount = fileIndex.Count;
    if (_cachedAllowedGimmickTypes != null
        && _cachedAllowedGimmickFileCount == currentCount)
    {
        Debug.Log($"[AILevelGeneratorWindow] AllowedGimmickTypes cache hit ({currentCount} files).");
        return _cachedAllowedGimmickTypes;
    }

    // 캐시 미스: 전체 계산
    var sheet = AssetDatabase.LoadAssetAtPath<LevelSheet>(LevelSheetAssetPath);
    if (sheet?.dataArray == null) return null;

    var mapDataList = new List<MapData>();
    foreach (var entry in sheet.dataArray)
    {
        if (string.IsNullOrEmpty(entry.MapName)) continue;
        string filePath = Path.Combine(
            Application.streamingAssetsPath, "JsonData", "MapData", entry.MapName + ".json");
        var mapData = _analyzer.LoadMapDataFromFile(filePath);
        if (mapData != null) mapDataList.Add(mapData);
    }

    if (mapDataList.Count == 0) return null;

    var used = _analyzer.GetUsedGimmickNames(mapDataList.ToArray());
    if (used.Count == 0) return null;

    Debug.Log($"[AILevelGeneratorWindow] AllowedGimmickTypes: {used.Count} types from {mapDataList.Count} levels. Caching.");
    _cachedAllowedGimmickTypes      = used;
    _cachedAllowedGimmickFileCount  = currentCount;
    return used;
}
```

> **주의**: 기존 `ComputeAllowedGimmickTypes()` (파라미터 없는 버전)는 Task 5에서 `StartGeneration`을 수정할 때 함께 제거한다. 이 시점에서 기존 호출부가 남아 있으면 컴파일 오류가 발생한다. Task 4에서는 메서드만 교체하고, `StartGeneration` 내의 기존 호출(`ComputeAllowedGimmickTypes()`)을 임시로 `ComputeAllowedGimmickTypes(_fileIndex)` (아직 `_fileIndex` 없음)로 바꾸지 말고, Task 5에서 한꺼번에 연결한다.

- [ ] **Step 3: `_fileIndex` 필드 추가 및 OnEnable 초기화**

서비스 필드 섹션에 추가:

```csharp
private LevelFileIndex _fileIndex;   // OnEnable에서 초기화
```

`OnEnable()` 메서드 맨 끝에 추가:

```csharp
_fileIndex = new LevelFileIndex(
    Path.Combine(Application.streamingAssetsPath, "JsonData", "MapData"));
```

- [ ] **Step 4: 컴파일 확인**

`ComputeAllowedGimmickTypes(LevelFileIndex)`가 추가되었지만 아직 `StartGeneration`에서 연결하지 않았으므로 기존 `ComputeAllowedGimmickTypes()` 호출이 남아 있으면 오류가 난다. 기존 `ComputeAllowedGimmickTypes()` 호출부를 찾아 임시로 `ComputeAllowedGimmickTypes(_fileIndex)`로 변경하여 컴파일 통과. (파라미터 없는 버전은 삭제)

```bash
# 기존 호출 위치 확인
grep -n "ComputeAllowedGimmickTypes" Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
```

- [ ] **Step 5: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "Task4 AllowedGimmickTypes 정적 캐시 + LevelFileIndex 필드
- _cachedAllowedGimmickTypes / _cachedAllowedGimmickFileCount 정적 필드
- ComputeAllowedGimmickTypes(LevelFileIndex): Count 변동 시만 재계산
- _fileIndex 필드, OnEnable 초기화"
```

---

## Task 5: Phase 1 병렬화

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### 배경

기존 `BuildRequest(int, HashSet<string>)`는 `async Task`이며 `_statusMessage` 업데이트와
`await Task.Yield()`를 포함한다. 이를 순수 동기 메서드 `BuildRequestData`로 교체하여
`Task.Run`으로 스레드 풀에서 레벨 간 병렬 실행한다.
Unity API를 사용하지 않으므로 스레드 풀 실행이 안전하다.

기존 `BuildRequest` 메서드는 완전히 제거한다.

- [ ] **Step 1: `LevelRequestData` 구조체 추가**

클래스 내 (필드 섹션 아래)에 추가:

```csharp
private struct LevelRequestData
{
    public int LevelNumber;
    public LevelGenerateRequest Request;
}
```

- [ ] **Step 2: `BuildRequestData` 메서드 추가**

기존 `BuildRequest` 메서드를 아래로 교체 (기존 메서드 삭제 후 추가):

```csharp
/// <summary>
/// 레벨 1개의 샘플 로딩 + 패턴 분석을 수행한다.
/// Unity API 호출 없음 → Task.Run (스레드 풀) 에서 안전하게 실행 가능.
/// </summary>
private LevelRequestData BuildRequestData(
    int levelNumber,
    LevelFileIndex fileIndex,
    HashSet<string> allowedGimmickTypes,
    SampleStrategy sampleStrategy,
    int sampleCount)
{
    MapData[] sampleMapData;
    if (sampleStrategy == SampleStrategy.Nearby)
    {
        // Task 2에서 추가한 오버로드 사용 — Directory.GetFiles 호출 없음
        // 내부에서 new System.Random(centerLevel ^ Environment.TickCount) 사용
        sampleMapData = _analyzer.LoadLevelsInRange(levelNumber, range: 10, maxCount: sampleCount, fileIndex);
    }
    else
    {
        var allFiles = fileIndex.GetAllFiles();
        var rng = new System.Random(levelNumber ^ Environment.TickCount);  // 레벨별 다른 씨드 (병렬 호출 시 동일 샘플 방지)
        sampleMapData = allFiles
            .OrderBy(_ => rng.Next())
            .Take(sampleCount)
            .Select(f => _analyzer.LoadMapDataFromFile(f))
            .Where(d => d != null)
            .ToArray();
    }

    var sampleSpecs   = sampleMapData.Select(md => _converter.ToAISpec(md)).ToList();
    var patternStat   = _analyzer.ExtractPatternStat(sampleMapData);
    var screenshots   = ResolveScreenshotPaths(sampleMapData);

    return new LevelRequestData
    {
        LevelNumber = levelNumber,
        Request = new LevelGenerateRequest
        {
            TargetLevelNumber     = levelNumber,
            SampleLevels          = sampleSpecs.ToArray(),
            SampleScreenshotPaths = screenshots,
            SelectedLayout        = null,
            PatternStat           = patternStat,
            AllowedGimmickTypes   = allowedGimmickTypes,
            SampleStrategy        = sampleStrategy,
            SampleCount           = sampleCount,
        }
    };
}
```

> `_analyzer`와 `_converter`는 readonly 인스턴스 필드로 생성 후 변경되지 않는다.
> `_analyzer._registry`(GimmickRegistry)는 생성자 이후 읽기 전용이므로 병렬 읽기 안전.
> Nearby 분기는 Task 2 오버로드를 호출하며, 씨드는 `centerLevel ^ Environment.TickCount`로 레벨별 분산된다.
> Random 분기도 동일 패턴(`levelNumber ^ Environment.TickCount`)으로 씨드를 설정한다.
> `SampleStrategy`, `sampleCount`는 캡처된 로컬 값을 전달하여 스레드 안전성 보장.

- [ ] **Step 3: `StartGeneration` 재작성**

기존 Phase 1 루프를 아래로 교체:

```csharp
private async void StartGeneration()
{
    if (_isGenerating) return;

    if (!LevelQueryParser.TryParse(_levelQuery, out int[] levelNumbers, out string parseError))
    {
        EditorUtility.DisplayDialog("Invalid Query", parseError, "OK");
        return;
    }

    if (_useGPT && string.IsNullOrEmpty(EditorPrefs.GetString(PrefApiKey, "")))
    {
        EditorUtility.DisplayDialog(
            "API Key Required",
            "OpenAI API key is not set.\nGo to the Settings tab and enter your API key.",
            "OK");
        return;
    }

    if (levelNumbers.Length > 100)
    {
        bool confirmed = EditorUtility.DisplayDialog(
            "대량 생성 확인",
            $"{levelNumbers.Length}개의 레벨을 생성합니다. 계속하시겠습니까?",
            "생성", "취소");
        if (!confirmed) return;
    }

    // 배치 상태 초기화
    _completedCount = 0;
    _totalCount     = levelNumbers.Length;
    lock (_batchErrors) _batchErrors.Clear();

    _isGenerating  = true;
    _statusMessage = $"생성 중… 0 / {_totalCount} 완료";
    _resultJson    = "";
    Repaint();

    EditorApplication.update += RepaintIfGenerating;
    try
    {
        // ── 준비: 메인 스레드에서 1회 수행 ──────────────────────────
        _fileIndex.Refresh();
        var mapNameCache    = BuildMapNameCache();
        var allowedTypes    = ComputeAllowedGimmickTypes(_fileIndex);
        var capturedStrategy = _sampleStrategy;
        var capturedCount    = _sampleCount;

        // ── Phase 1a: 스레드 풀에서 레벨 간 병렬 요청 준비 ─────────
        _statusMessage = "요청 준비 중…";
        Repaint();

        var requestTasks = levelNumbers
            .Select(n => Task.Run(() =>
                BuildRequestData(n, _fileIndex, allowedTypes, capturedStrategy, capturedCount)))
            .ToArray();

        var requestDataList = await Task.WhenAll(requestTasks);

        // ── Phase 1b: 메인 스레드에서 Unity API 작업 ────────────────
        var pairs = new List<(LevelGenerateRequest request, int levelNumber, string mapName, IAILevelGenerator generator)>();
        foreach (var data in requestDataList)
        {
            string mapName = ResolveMapName(data.LevelNumber, mapNameCache);
            IAILevelGenerator gen = _useGPT
                ? (IAILevelGenerator)new GPTLevelGenerator()
                : BuildRuleBasedGenerator();
            pairs.Add((data.Request, data.LevelNumber, mapName, gen));
        }

        // ── Phase 2: 병렬 생성 ───────────────────────────────────────
        _statusMessage = $"생성 중… 0 / {_totalCount} 완료";
        Repaint();

        using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
        await Task.WhenAll(pairs.Select(p =>
            GenerateOneAsync(p.request, p.levelNumber, p.mapName, p.generator, sem)));

        // ── 완료 요약 ────────────────────────────────────────────────
        int successCount = _totalCount - _batchErrors.Count;
        _statusMessage = $"완료: {successCount}개 성공, {_batchErrors.Count}개 실패";
        _resultJson    = _batchErrors.Count > 0 ? string.Join("\n", _batchErrors) : "";
        Debug.Log($"[AILevelGeneratorWindow] {_statusMessage}");
    }
    catch (Exception e)
    {
        _statusMessage = $"Error: {e.Message}";
        EditorUtility.DisplayDialog("Generation Failed", e.Message, "OK");
        Debug.LogError($"[AILevelGeneratorWindow] {e}");
    }
    finally
    {
        EditorApplication.update -= RepaintIfGenerating;
        _isGenerating = false;
        Repaint();
    }
}
```

- [ ] **Step 4: 기존 `BuildRequest` 메서드 삭제**

기존 `private async Task<LevelGenerateRequest> BuildRequest(int levelNumber, HashSet<string> allowedGimmickTypes)` 메서드 전체를 제거한다.

- [ ] **Step 5: 컴파일 확인**

Unity 콘솔에서 컴파일 오류 없음 확인.
`_fileIndex`, `mapNameCache`, `BuildRequestData`, `LevelRequestData` 모두 인식되는지 확인.

- [ ] **Step 6: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "Task5 Phase1 병렬화: BuildRequestData(Task.Run) + 캐시 연결
- LevelRequestData 구조체 추가
- BuildRequestData: Unity API 없는 순수 메서드 (스레드 풀 안전)
- StartGeneration: Refresh+MapNameCache+AllowedTypes 1회 준비 → Phase1a Task.WhenAll(Task.Run) → Phase1b 순차 pairs 구성 → Phase2 기존 동일
- BuildRequest(async) 제거"
```

---

## Task 6: 통합 검증

**Files:** 없음 (실행 검증)

- [ ] **Step 1: 단일 쿼리 동작 확인**

Level Query에 `"5"` 입력 → Generate 클릭.
기존과 동일하게 레벨 1개 생성되고 파일이 저장되는지 확인.
콘솔에 `AllowedGimmickTypes cache hit` 로그 없음 (첫 실행이므로).

- [ ] **Step 2: 배치 쿼리 동작 확인**

Level Query에 `"1-5"` 입력 → Generate 클릭.
생성 중 "요청 준비 중…" → "생성 중… 0 / 5 완료" → "완료: N개 성공" 순서 확인.
5개 레벨 파일이 모두 저장되는지 확인.

- [ ] **Step 3: 캐시 재사용 확인**

같은 세션에서 동일 쿼리를 한 번 더 실행.
콘솔에 `AllowedGimmickTypes cache hit (N files).` 로그 출력 확인.
Phase 1a 응답이 첫 실행보다 빠른지 체감 확인.

- [ ] **Step 4: 기존 테스트 전체 통과 확인**

Test Runner → EditMode → 전체 실행 → `LevelQueryParserTests` (11개) + `LevelFileIndexTests` (6개) 모두 PASS.

---

## 태스크 의존성

```
Task 1 (LevelFileIndex)
    └─ Task 2 (LevelAnalyzer 오버로드)
    └─ Task 4 (정적 캐시, _fileIndex 필드)
         └─ Task 3 (LevelSheet 캐시)
              └─ Task 5 (Phase 1 병렬화, StartGeneration 재작성)
                   └─ Task 6 (통합 검증)
```

Task 1이 완료되어야 Task 2, 4를 시작할 수 있다.
Task 3, 4는 Task 1 완료 후 병렬 진행 가능.
Task 5는 Task 2, 3, 4 모두 완료 후 시작.
