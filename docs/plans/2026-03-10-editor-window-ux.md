# Editor Window UX 개선 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** AILevelGeneratorWindow의 UX를 4가지 개선 — 생성 중 경과 시간 표시, 설정 항목 이동, 오류 로그 선택/복사 가능 TextArea, Reload In-Game Play Mode 전용 노출.

**Architecture:** 모두 `AILevelGeneratorWindow.cs` 단일 파일 수정. 각 태스크는 독립적이므로 순서 상관없이 적용 가능하나 아래 순서대로 진행한다.

**Tech Stack:** Unity 2022.3.57f1, C# Editor IMGUI, EditorGUILayout

---

### Task 1: Reload In-Game — Play Mode에서만 노출

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**현재 코드 (line ~302-311):**

```csharp
// 인게임 리로드 버튼
EditorGUILayout.Space(8);
using (new EditorGUI.DisabledScope(!_reloader.CanReload(_lastGeneratedLevel)))
{
    if (GUILayout.Button("Reload In-Game", GUILayout.Height(26)))
        DoReloadInGame();
}

if (!Application.isPlaying)
    EditorGUILayout.HelpBox("Play Mode 에서만 인게임 리로드가 활성화됩니다.", MessageType.None);
```

**Step 1: 교체**

위 블록 전체를 아래로 교체한다.

```csharp
// 인게임 리로드 버튼 — Play Mode에서만 노출
if (Application.isPlaying)
{
    EditorGUILayout.Space(8);
    using (new EditorGUI.DisabledScope(!_reloader.CanReload(_lastGeneratedLevel)))
    {
        if (GUILayout.Button("Reload In-Game", GUILayout.Height(26)))
            DoReloadInGame();
    }
}
```

**Step 2: 수동 검증**

- Unity Editor가 Play Mode가 아닐 때: 버튼이 보이지 않아야 함
- Play Mode 진입 후: 버튼이 나타나야 함 (`Application.isPlaying == true`)
- Play Mode에서 레벨 미생성 상태: 버튼이 비활성(Disabled)이어야 함

**Step 3: 커밋**

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "Reload In-Game 버튼 Play Mode에서만 노출"
```

---

### Task 2: 생성 중 경과 시간 표시

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: 필드 추가**

`_cts` 필드 바로 다음에 추가:

```csharp
private DateTime _generationStartTime; // 생성 시작 시각 (경과 시간 표시용)
```

**Step 2: StartGeneration()에서 시작 시각 기록**

`StartGeneration()` 내에서 `_isGenerating = true;` 바로 위에 추가:

```csharp
_generationStartTime = DateTime.Now;
```

**Step 3: DrawBatchProgressPanel()에 경과 시간 표시**

`DrawBatchProgressPanel()` 내 프로그레스 바 표시 코드 (`if (total > 0) { ... }`) 바로 다음에 추가:

```csharp
// 경과 시간
var elapsed = DateTime.Now - _generationStartTime;
EditorGUILayout.LabelField($"경과 시간: {(int)elapsed.TotalMinutes:00}:{elapsed.Seconds:00}");
```

**Step 4: 수동 검증**

- Generate 버튼 클릭 후 진행 패널에 "경과 시간: 00:00" 표시 확인
- 1초마다 카운터 증가 확인 (`RepaintIfGenerating`이 `EditorApplication.update`에 등록되어 매 프레임 Repaint 호출)
- 생성 완료 후 경과 시간 패널이 사라지고 완료 메시지로 전환 확인

**Step 5: 커밋**

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "생성 중 경과 시간 표시 추가"
```

---

### Task 3: Max Parallel·Sample Strategy·Sample Count — Settings 탭으로 이동

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**Step 1: DrawGenerateTab()에서 제거**

아래 블록을 `DrawGenerateTab()` 에서 찾아 **삭제**한다 (line ~230-249):

```csharp
            // 동시 요청 수
            EditorGUI.BeginChangeCheck();
            _maxConcurrency = EditorGUILayout.IntSlider("Max Parallel", _maxConcurrency, 1, 5);
            if (EditorGUI.EndChangeCheck())
                EditorPrefs.SetInt(PrefMaxConcurrency, _maxConcurrency);
            if (_maxConcurrency > 3)
                EditorGUILayout.HelpBox("LiteLLM 프록시 사용 시 3 이하를 권장합니다 (503 오류 방지)", MessageType.Warning);

            EditorGUILayout.Space(4);

            // 샘플 전략
            EditorGUI.BeginChangeCheck();
            _sampleStrategy = (SampleStrategy)EditorGUILayout.EnumPopup("Sample Strategy", _sampleStrategy);
            _sampleCount    = EditorGUILayout.IntSlider("Sample Count", _sampleCount, 1, 10);
            if (EditorGUI.EndChangeCheck())
            {
                EditorPrefs.SetInt(PrefSampleStrategy, (int)_sampleStrategy);
                EditorPrefs.SetInt(PrefSampleCount,    _sampleCount);
            }

            EditorGUILayout.Space(4);
```

**Step 2: DrawSettingsTab()에 추가**

`DrawSettingsTab()` 내 HelpBox 바로 위(`EditorGUILayout.Space(4);` 앞)에 아래 블록을 **삽입**한다:

```csharp
        EditorGUILayout.Space(8);
        EditorGUILayout.LabelField("Generation Settings", EditorStyles.boldLabel);
        EditorGUILayout.Space(4);

        // 동시 요청 수
        EditorGUI.BeginChangeCheck();
        _maxConcurrency = EditorGUILayout.IntSlider("Max Parallel", _maxConcurrency, 1, 5);
        if (EditorGUI.EndChangeCheck())
            EditorPrefs.SetInt(PrefMaxConcurrency, _maxConcurrency);
        if (_maxConcurrency > 3)
            EditorGUILayout.HelpBox("LiteLLM 프록시 사용 시 3 이하를 권장합니다 (503 오류 방지)", MessageType.Warning);

        EditorGUILayout.Space(4);

        // 샘플 전략
        EditorGUI.BeginChangeCheck();
        _sampleStrategy = (SampleStrategy)EditorGUILayout.EnumPopup("Sample Strategy", _sampleStrategy);
        _sampleCount    = EditorGUILayout.IntSlider("Sample Count", _sampleCount, 1, 10);
        if (EditorGUI.EndChangeCheck())
        {
            EditorPrefs.SetInt(PrefSampleStrategy, (int)_sampleStrategy);
            EditorPrefs.SetInt(PrefSampleCount,    _sampleCount);
        }

        EditorGUILayout.Space(4);
```

**Step 3: 수동 검증**

- Generate 탭에 Max Parallel/Sample Strategy/Sample Count 항목이 없어야 함
- Settings 탭에 해당 항목들이 "Generation Settings" 섹션으로 표시되어야 함
- 값 변경 후 Generate 탭으로 이동해 생성해도 설정값이 유지되어야 함

**Step 4: 커밋**

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "Max Parallel·Sample Strategy·Count Settings 탭으로 이동"
```

---

### Task 4: 오류 로그 — 선택/복사 가능한 SelectableLabel

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs`

**배경:** Unity IMGUI에서 "수정 불가 + 텍스트 선택 가능"은 `EditorGUILayout.SelectableLabel(text, style, options)`로 구현한다. 단일 문자열로 합쳐서 스크롤 뷰 안에 배치하면 된다.

**Step 1: 스크롤 위치 필드 추가**

`_resultScrollPos` 필드 바로 다음에 추가:

```csharp
private Vector2 _errorScrollPos;
```

**Step 2: 헬퍼 메서드 추가**

클래스 내 임의 위치에 추가 (예: `DrawBatchProgressPanel` 아래):

```csharp
/// <summary>
/// 오류 목록을 선택/복사 가능한 SelectableLabel ScrollView로 표시한다.
/// </summary>
private void DrawSelectableErrorList(List<string> errors)
{
    if (errors.Count == 0) return;

    EditorGUILayout.Space(2);
    EditorGUILayout.LabelField($"오류 ({errors.Count}건):", EditorStyles.boldLabel);

    string text = string.Join("\n", errors.Select(e => $"  · {e}"));
    float lineHeight = EditorGUIUtility.singleLineHeight + 2f;
    float maxHeight  = lineHeight * 6; // 최대 6줄 표시
    float height     = Mathf.Min(errors.Count * lineHeight + 4f, maxHeight);

    using (var scroll = new EditorGUILayout.ScrollViewScope(_errorScrollPos, GUILayout.Height(height)))
    {
        _errorScrollPos = scroll.scrollPosition;
        EditorGUILayout.SelectableLabel(text, EditorStyles.wordWrappedLabel,
            GUILayout.ExpandHeight(true));
    }
}
```

**Step 3: DrawBatchProgressPanel()의 오류 표시 교체**

`DrawBatchProgressPanel()` 내 아래 블록을 찾아:

```csharp
        // 오류 목록 (생성 중 실시간)
        List<string> errors;
        lock (_batchErrors) errors = new List<string>(_batchErrors);
        if (errors.Count > 0)
        {
            EditorGUILayout.Space(2);
            EditorGUILayout.LabelField($"오류 ({errors.Count}건):", EditorStyles.boldLabel);
            foreach (var err in errors)
                EditorGUILayout.LabelField($"  · {err}", EditorStyles.wordWrappedLabel);
        }
```

아래로 교체:

```csharp
        // 오류 목록 (생성 중 실시간)
        List<string> errors;
        lock (_batchErrors) errors = new List<string>(_batchErrors);
        DrawSelectableErrorList(errors);
```

**Step 4: DrawGenerateTab()의 오류 표시 교체**

`DrawGenerateTab()` 내 완료 후 오류 표시 블록을 찾아:

```csharp
            // 완료 후 오류 목록 표시
            List<string> errors;
            lock (_batchErrors) errors = new List<string>(_batchErrors);
            if (errors.Count > 0)
            {
                EditorGUILayout.Space(2);
                EditorGUILayout.LabelField($"오류 ({errors.Count}건):", EditorStyles.boldLabel);
                foreach (var err in errors)
                    EditorGUILayout.LabelField($"  · {err}", EditorStyles.wordWrappedLabel);
            }
```

아래로 교체:

```csharp
            // 완료 후 오류 목록 표시
            List<string> errors;
            lock (_batchErrors) errors = new List<string>(_batchErrors);
            DrawSelectableErrorList(errors);
```

**Step 5: 수동 검증**

- 의도적으로 잘못된 레벨 번호로 생성해 오류를 발생시킨다
- 오류 텍스트를 마우스로 드래그 선택 → Ctrl+C로 복사 가능 확인
- 텍스트를 클릭해도 수정되지 않음 확인 (SelectableLabel은 수정 불가)
- 6줄 초과 시 스크롤 가능 확인

**Step 6: 커밋**

```
git add Assets/ai-level-generator/Scripts/Editor/AILevelGeneratorWindow.cs
git commit -m "오류 로그 SelectableLabel으로 변경 (선택/복사 가능)"
```

---

### Task 5: 커밋 정리 (선택)

모든 태스크 완료 후 변경 파일 확인:

```bash
git log --oneline -5
```
