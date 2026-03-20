# Batch Generation 구현 계획

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 레벨 번호 쿼리(`1,2,3-10`)를 입력하면 복수 레벨을 병렬로 생성하고 저장한다.

**Architecture:** `LevelQueryParser` 순수 로직 클래스 신설 → `AILevelGeneratorWindow` 입력 UI 교체 → `BuildRequest(int)` 파라미터화 → `Task.WhenAll + SemaphoreSlim` 배치 실행 → 진행 상황 UI 순으로 진행한다. Task 1(LevelQueryParser)과 Task 2(BuildRequest 파라미터화)는 독립적이므로 병렬 진행 가능하다.

**Tech Stack:** C# / Unity 2022.3.57f1 Editor, NUnit (Unity Test Runner), System.Threading.Tasks, System.Threading (SemaphoreSlim, Interlocked), EditorApplication.update

---

## 설계 검증 결과

### [V-1] `BuildRuleBasedGenerator()` factory — background thread AssetDatabase 호출 위험 ✅ **설계 수정 완료**

~~설계 C-2의 `Func<IAILevelGenerator>` factory가 `GenerateOneAsync` 내부(background thread 가능)에서 호출되면 `BuildRuleBasedGenerator()`의 `AssetDatabase.LoadAssetAtPath`가 메인 스레드 위반.~~

→ design.md 수정: factory 패턴 제거. Phase 1(메인 스레드, 순차)에서 generator 인스턴스를 레벨당 미리 생성하여 pairs 튜플에 포함.

```csharp
// Phase 1 — 메인 스레드에서 generator 인스턴스 생성
var generator = _useGPT
    ? (IAILevelGenerator)new GPTLevelGenerator()
    : BuildRuleBasedGenerator();   // AssetDatabase — 메인 스레드 ✓
pairs.Add((req, n, name, generator));
```

### [V-2] `LevelFileWriter.Write()` thread safety — 문제 없음 ✅

레벨마다 mapName이 다르므로 `PruneBackups` 호출 시 파일명 충돌 없음. `EnsureDirectoryExists`는 `Directory.CreateDirectory`(idempotent) 사용 → 안전.

### [V-3] 테스트 인프라 미존재

`.asmdef` 파일이 없음. `LevelQueryParser` 단위 테스트를 위해 Editor Test 어셈블리 신설 필요.
→ Task 1에서 `Scripts/Tests/Editor/` 폴더와 `.asmdef` 생성 포함.

---

## Task 1 ∥ Task 2 (병렬 진행 가능)

---

## Task 1: LevelQueryParser 구현 + 단위 테스트

**Files:**
- Create: `Assets/ai-level-generator/Scripts/Editor/LevelQueryParser.cs`
- Create: `Assets/ai-level-generator/Scripts/Tests/Editor/LevelQueryParserTests.cs`
- Create: `Assets/ai-level-generator/Scripts/Tests/Editor/AILevelGeneratorEditorTests.asmdef`

### Step 1: 테스트 어셈블리 설정

`Assets/ai-level-generator/Scripts/Tests/Editor/` 폴더 생성 후 `.asmdef` 작성:

```json
{
    "name": "AILevelGeneratorEditorTests",
    "references": [],
    "includePlatforms": [ "Editor" ],
    "testPlatforms": [ "EditMode" ]
}
```

Unity 메뉴 Window > General > Test Runner > EditMode 탭에서 어셈블리가 인식되면 완료.

### Step 2: 실패하는 테스트 작성

```csharp
using NUnit.Framework;

public class LevelQueryParserTests
{
    [Test] public void SingleNumber_ReturnsSingleElement()
    {
        bool ok = LevelQueryParser.TryParse("5", out int[] levels, out string error);
        Assert.IsTrue(ok);
        Assert.AreEqual(new[] { 5 }, levels);
    }

    [Test] public void Range_ReturnsExpandedArray()
    {
        bool ok = LevelQueryParser.TryParse("3-5", out int[] levels, out _);
        Assert.IsTrue(ok);
        Assert.AreEqual(new[] { 3, 4, 5 }, levels);
    }

    [Test] public void MixedQuery_DeduplicatesAndSorts()
    {
        bool ok = LevelQueryParser.TryParse("5,1,3-4,1", out int[] levels, out _);
        Assert.IsTrue(ok);
        Assert.AreEqual(new[] { 1, 3, 4, 5 }, levels);
    }

    [Test] public void ReversedRange_ReturnsError()
    {
        bool ok = LevelQueryParser.TryParse("10-5", out _, out string error);
        Assert.IsFalse(ok);
        Assert.IsNotNull(error);
    }

    [Test] public void NonNumeric_ReturnsError()
    {
        bool ok = LevelQueryParser.TryParse("abc", out _, out string error);
        Assert.IsFalse(ok);
        Assert.IsNotNull(error);
    }

    [Test] public void EmptyString_ReturnsError()
    {
        bool ok = LevelQueryParser.TryParse("", out _, out string error);
        Assert.IsFalse(ok);
        Assert.IsNotNull(error);
    }

    [Test] public void SameStartEnd_ReturnsSingle()
    {
        bool ok = LevelQueryParser.TryParse("3-3", out int[] levels, out _);
        Assert.IsTrue(ok);
        Assert.AreEqual(new[] { 3 }, levels);
    }
}
```

Test Runner에서 실행 → 모두 FAIL (LevelQueryParser 미존재) 확인.

### Step 3: LevelQueryParser 구현

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

/// <summary>
/// 레벨 번호 쿼리 문자열을 정수 배열로 파싱한다.
/// 예: "1,2,3-10,15" → [1,2,3,4,5,6,7,8,9,10,15]
/// Unity/Editor 의존 없음.
/// </summary>
public static class LevelQueryParser
{
    public static bool TryParse(string query, out int[] levels, out string error)
    {
        levels = null;
        if (string.IsNullOrWhiteSpace(query))
        {
            error = "쿼리가 비어 있습니다.";
            return false;
        }

        var result = new HashSet<int>();
        foreach (string token in query.Split(','))
        {
            string t = token.Trim();
            if (t.Contains('-'))
            {
                string[] parts = t.Split('-');
                if (parts.Length != 2
                    || !int.TryParse(parts[0].Trim(), out int from)
                    || !int.TryParse(parts[1].Trim(), out int to))
                {
                    error = $"잘못된 범위 토큰: '{t}'";
                    return false;
                }
                if (from > to)
                {
                    error = $"역방향 범위: '{t}' (시작 > 끝)";
                    return false;
                }
                for (int i = from; i <= to; i++) result.Add(i);
            }
            else
            {
                if (!int.TryParse(t, out int n))
                {
                    error = $"숫자가 아닌 토큰: '{t}'";
                    return false;
                }
                result.Add(n);
            }
        }

        levels = result.OrderBy(x => x).ToArray();
        error  = null;
        return true;
    }
}
```

### Step 4: 테스트 통과 확인

Test Runner에서 실행 → 모두 PASS 확인.

### Step 5: 커밋

```
git add Assets/ai-level-generator/Scripts/Editor/LevelQueryParser.cs
git add Assets/ai-level-generator/Scripts/Tests/
git commit -m "batch-generation Task 1: LevelQueryParser 구현 + 단위 테스트"
```

---

## Task 2: BuildRequest(int) 파라미터화 ∥ Task 1

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### Step 1: 현재 코드 확인

`BuildRequest()` 메서드에서 `_targetLevelNumber` 참조 위치를 파악한다.
참조 위치: `LoadLevelsInRange(_targetLevelNumber, ...)`, `TargetLevelNumber = _targetLevelNumber`,
`AllowedGimmickTypes` 계산 내부.

### Step 2: 시그니처 변경

```csharp
// 변경 전
private async Task<LevelGenerateRequest> BuildRequest()

// 변경 후
private async Task<LevelGenerateRequest> BuildRequest(int levelNumber)
```

메서드 내부의 `_targetLevelNumber` 참조를 모두 `levelNumber`로 교체.

### Step 3: 기존 호출부 수정

`StartGeneration()` 내 `await BuildRequest()` → `await BuildRequest(_targetLevelNumber)`.
(`_targetLevelNumber` 필드는 아직 유지 — Task 3에서 쿼리 필드로 교체)

### Step 4: Unity 컴파일 확인

Unity Console에 컴파일 오류 없음 확인.

### Step 5: 커밋

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "batch-generation Task 2: BuildRequest(int levelNumber) 파라미터화"
```

---

## Task 3: 쿼리 입력 UI 교체 (Task 1 완료 후)

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### Step 1: 필드 추가

EditorPrefs 로드/저장 상수 및 신규 필드 추가:

```csharp
private const string PrefLevelQuery      = "AILevelGen_LevelQuery";
private const string PrefMaxConcurrency  = "AILevelGen_MaxConcurrency";

private string _levelQuery       = "1";
private int    _maxConcurrency   = 5;
```

`OnEnable()`에서 로드:
```csharp
_levelQuery      = EditorPrefs.GetString(PrefLevelQuery, "1");
_maxConcurrency  = EditorPrefs.GetInt(PrefMaxConcurrency, 5);
```

`_levelQuery`/`_maxConcurrency` 변경 시 `EditorPrefs.Set*` 호출.

### Step 2: DrawGenerateTab UI 교체

기존 `IntField("Target Level Number", _targetLevelNumber)` 제거.
신규 UI 추가:

```csharp
// 쿼리 입력
EditorGUI.BeginChangeCheck();
_levelQuery = EditorGUILayout.TextField("Level Query", _levelQuery);
if (EditorGUI.EndChangeCheck())
    EditorPrefs.SetString(PrefLevelQuery, _levelQuery);

// 파싱 미리보기
if (LevelQueryParser.TryParse(_levelQuery, out int[] preview, out string parseError))
    EditorGUILayout.HelpBox($"레벨 {preview.Length}개 생성 예정", MessageType.Info);
else
    EditorGUILayout.HelpBox($"쿼리 오류: {parseError}", MessageType.Error);

EditorGUILayout.Space(4);

// 동시 요청 수
EditorGUI.BeginChangeCheck();
_maxConcurrency = EditorGUILayout.IntSlider("Max Parallel", _maxConcurrency, 1, 10);
if (EditorGUI.EndChangeCheck())
    EditorPrefs.SetInt(PrefMaxConcurrency, _maxConcurrency);
```

Generate 버튼: 파싱 실패 시 비활성화:

```csharp
using (new EditorGUI.DisabledScope(
    _isGenerating || !LevelQueryParser.TryParse(_levelQuery, out _, out _)))
{
    if (GUILayout.Button("Generate", GUILayout.Height(30)))
        StartGeneration();
}
```

### Step 3: Unity Editor에서 UI 동작 확인

- 유효한 쿼리 입력 → 파란 HelpBox에 "N개 생성 예정"
- 잘못된 쿼리 입력 → 빨간 HelpBox에 오류 메시지
- Generate 버튼 비활성화 동작 확인

### Step 4: 커밋

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "batch-generation Task 3: 레벨 쿼리 입력 UI + 파싱 미리보기"
```

---

## Task 4: 배치 실행 로직 (Task 1, 2 완료 후)

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### Step 1: 배치 상태 필드 추가

```csharp
private int          _completedCount;
private int          _totalCount;
private List<string> _batchErrors = new List<string>();
```

### Step 2: StartGeneration() 리팩터

기존 단일 레벨 로직을 배치 흐름으로 교체:

```csharp
private async void StartGeneration()
{
    if (_isGenerating) return;

    if (!LevelQueryParser.TryParse(_levelQuery, out int[] levelNumbers, out string parseError))
    {
        EditorUtility.DisplayDialog("쿼리 오류", parseError, "OK");
        return;
    }

    // 대량 생성 확인
    if (levelNumbers.Length > 100)
    {
        bool confirmed = EditorUtility.DisplayDialog(
            "대량 생성 확인",
            $"{levelNumbers.Length}개의 레벨을 생성합니다. 계속하시겠습니까?",
            "생성", "취소");
        if (!confirmed) return;
    }

    // 배치 상태 초기화
    _isGenerating  = true;
    _completedCount = 0;
    _totalCount     = levelNumbers.Length;
    lock (_batchErrors) _batchErrors.Clear();
    _statusMessage = $"0 / {_totalCount} 완료…";
    _resultJson    = "";
    Repaint();

    EditorApplication.update += RepaintIfGenerating;

    try
    {
        // Phase 1: 메인 스레드에서 순차 처리
        var pairs = new List<(LevelGenerateRequest req, int num, string name, IAILevelGenerator gen)>();
        foreach (int n in levelNumbers)
        {
            _statusMessage = $"요청 빌드 중… ({pairs.Count + 1}/{_totalCount})";
            var req  = await BuildRequest(n);
            string mapName  = ResolveMapName(n);
            var gen  = _useGPT
                ? (IAILevelGenerator)new GPTLevelGenerator()
                : BuildRuleBasedGenerator();
            pairs.Add((req, n, mapName, gen));
        }

        // Phase 2: 병렬 생성
        _statusMessage = $"생성 중… 0 / {_totalCount}";
        using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
        await Task.WhenAll(pairs.Select(p =>
            GenerateOneAsync(p.req, p.num, p.name, p.gen, sem)));

        int successCount = _totalCount - _batchErrors.Count;
        _statusMessage = $"완료: {successCount}개 성공" +
                         (_batchErrors.Count > 0 ? $", {_batchErrors.Count}개 실패" : "");
    }
    catch (Exception e)
    {
        _statusMessage = $"오류: {e.Message}";
        Debug.LogError($"[AILevelGeneratorWindow] Batch error: {e}");
    }
    finally
    {
        _isGenerating = false;
        EditorApplication.update -= RepaintIfGenerating;
        Repaint();
    }
}
```

### Step 3: GenerateOneAsync 추가

```csharp
private async Task GenerateOneAsync(
    LevelGenerateRequest request,
    int levelNumber,
    string mapName,
    IAILevelGenerator generator,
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
        Debug.LogError($"[AILevelGeneratorWindow] Level {levelNumber} failed: {e.Message}");
    }
    finally
    {
        Interlocked.Increment(ref _completedCount);
        sem.Release();
    }
}
```

### Step 4: RepaintIfGenerating 추가

```csharp
private void RepaintIfGenerating()
{
    if (_isGenerating) Repaint();
}
```

### Step 5: `using System.Threading` 추가 확인

`Interlocked` 사용을 위해 `using System.Threading;` 필요. 파일 상단에 추가.

### Step 6: Unity 컴파일 확인

Console에 오류 없음 확인.

### Step 7: 커밋

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "batch-generation Task 4: 배치 실행 로직 (Task.WhenAll + SemaphoreSlim)"
```

---

## Task 5: 진행 상황 UI (Task 4 완료 후)

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

### Step 1: DrawBatchProgressPanel() 추가

```csharp
private void DrawBatchProgressPanel()
{
    if (!_isGenerating && _completedCount == 0) return;

    EditorGUILayout.Space(4);

    // 진행 바 텍스트
    EditorGUILayout.LabelField(
        $"진행 상황: {_completedCount} / {_totalCount}",
        EditorStyles.boldLabel);

    // 오류 목록
    List<string> errors;
    lock (_batchErrors) errors = _batchErrors.ToList();
    if (errors.Count > 0)
    {
        EditorGUILayout.LabelField($"오류 ({errors.Count}건):", EditorStyles.boldLabel);
        foreach (string err in errors)
            EditorGUILayout.HelpBox(err, MessageType.Warning);
    }
}
```

### Step 2: DrawGenerateTab()에 호출 추가

기존 Result Preview 바로 위에:

```csharp
DrawBatchProgressPanel();
```

### Step 3: Unity Editor에서 UI 확인

- 단일 레벨 쿼리 "5" 생성 → "진행 상황: 1 / 1" 표시 후 결과 표시
- 오류 시 오류 목록 표시 확인

### Step 4: 커밋

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "batch-generation Task 5: 진행 상황 UI 패널"
```

---

## Task 6: E2E 테스트 (모든 태스크 완료 후)

Unity Editor에서 수동 실행.

### 시나리오 1: 단일 레벨 (하위 호환)

- 쿼리: `5`
- 결과: `ME5.json` (또는 해당 mapName) 생성, "완료: 1개 성공"

### 시나리오 2: 범위 생성

- 쿼리: `1-3`
- 결과: 레벨 1, 2, 3에 해당하는 json 파일 3개 생성

### 시나리오 3: 혼합 쿼리

- 쿼리: `1,3,5-7`
- 결과: 레벨 1, 3, 5, 6, 7 — 5개 파일 생성

### 시나리오 4: 오류 포함

- 쿼리: `1,99999`
- 레벨 1 성공, 레벨 99999 실패(존재 안 함)
- 오류 패널에 "레벨 99999: …" 표시, 레벨 1 파일은 정상 생성

### 시나리오 5: 잘못된 쿼리

- 쿼리: `abc`
- Generate 버튼 비활성화, 빨간 오류 HelpBox 표시
