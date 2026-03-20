# Gimmick Footprint Validation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 1x1 초과 기믹(IceBox 2x2, LightBulbBox 3x3 등)의 풋프린트 셀 전체가 Ground인지, 그리고 해당 셀에 다른 mid 레이어 기믹이 배치되지 않았는지 검증하고, GPT 프롬프트에도 동일 규칙을 명시한다.

**Architecture:** LevelValidator에 2개의 체크 메서드를 추가하고 Validate() 호출 체인에 등록. LevelPromptBuilder의 Multi-Cell 규칙 섹션에 풋프린트 mid 레이어 충돌 규칙을 추가. RuleBasedLevelGenerator는 이미 두 조건을 만족하므로 수정 없음.

**Tech Stack:** Unity 2022.3.57f1, C#, Editor-only

---

### Task 1: LevelValidator — CheckLargeGimmickFootprintOnGround

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/LevelValidator.cs`

**Step 1: 메서드 추가**

`CheckColumnRowBounds` 다음에 아래 메서드를 추가한다.

```csharp
/// <summary>
/// 1x1 초과 기믹의 풋프린트 전체가 G 또는 B 셀인지 확인한다.
/// </summary>
private void CheckLargeGimmickFootprintOnGround(AILevelSpec spec, ValidationResult result)
{
    if (spec.gimmicks == null || spec.layout == null || _registry == null) return;

    foreach (var gimmick in spec.gimmicks)
    {
        if (gimmick == null) continue;

        (int w, int h) fp;
        try { fp = _registry.GetFootprint(gimmick.type); }
        catch { continue; }

        if (fp.w <= 1 && fp.h <= 1) continue; // 1x1 기믹은 CheckGimmicksOnGroundOnly에서 처리

        for (int dx = 0; dx < fp.w; dx++)
        {
            for (int dy = 0; dy < fp.h; dy++)
            {
                int cx = gimmick.x + dx;
                int cy = gimmick.y + dy;

                if (cy < 0 || cy >= spec.layout.Count ||
                    spec.layout[cy] == null || cx < 0 || cx >= spec.layout[cy].Count)
                {
                    result.AddError(
                        $"Gimmick '{gimmick.type}' at ({gimmick.x},{gimmick.y}): " +
                        $"footprint cell ({cx},{cy}) is out of layout bounds");
                    continue;
                }

                string cell = spec.layout[cy][cx];
                if (cell == " " || cell == "P" || cell == "C")
                {
                    result.AddError(
                        $"Gimmick '{gimmick.type}' at ({gimmick.x},{gimmick.y}): " +
                        $"footprint cell ({cx},{cy}) is non-ground ('{cell}')");
                }
            }
        }
    }
}
```

**Step 2: Validate()에 호출 추가**

`CheckColumnRowBounds(spec, result);` 다음 줄에 추가:

```csharp
CheckLargeGimmickFootprintOnGround(spec, result);
```

**Step 3: 검증 방법**

Unity 콘솔에서 다음 케이스를 수동 확인:
- 2x2 기믹(IceBox)을 레이아웃 경계 근처 셀에 배치 → 풋프린트 일부가 빈 셀이면 에러 발생 확인
- 정상 G 셀에만 배치하면 에러 없음 확인

---

### Task 2: LevelValidator — CheckLargeGimmickFootprintConflict

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/LevelValidator.cs`

**Step 1: 메서드 추가**

`CheckLargeGimmickFootprintOnGround` 다음에 아래 메서드를 추가한다.

```csharp
/// <summary>
/// 1x1 초과 기믹의 풋프린트 셀에 다른 mid 레이어 기믹이 배치되어 있는지 확인한다.
/// </summary>
private void CheckLargeGimmickFootprintConflict(AILevelSpec spec, ValidationResult result)
{
    if (spec.gimmicks == null || _registry == null) return;

    foreach (var large in spec.gimmicks)
    {
        if (large == null) continue;

        (int w, int h) fp;
        try { fp = _registry.GetFootprint(large.type); }
        catch { continue; }

        if (fp.w <= 1 && fp.h <= 1) continue;

        // 풋프린트 셀 집합 구성
        var footprint = new HashSet<(int, int)>();
        for (int dx = 0; dx < fp.w; dx++)
            for (int dy = 0; dy < fp.h; dy++)
                footprint.Add((large.x + dx, large.y + dy));

        // 다른 mid 레이어 기믹과 충돌 확인
        foreach (var other in spec.gimmicks)
        {
            if (other == null || ReferenceEquals(other, large)) continue;
            if (other.layer != "mid") continue;

            if (footprint.Contains((other.x, other.y)))
            {
                result.AddError(
                    $"Gimmick '{other.type}' (mid) at ({other.x},{other.y}) conflicts with " +
                    $"'{large.type}' footprint at ({large.x},{large.y})");
            }
        }
    }
}
```

**Step 2: Validate()에 호출 추가**

`CheckLargeGimmickFootprintOnGround(spec, result);` 다음 줄에 추가:

```csharp
CheckLargeGimmickFootprintConflict(spec, result);
```

최종 Validate() 호출 순서:
```csharp
CheckLayoutSize(spec, result);
CheckMoveCount(spec, result);
CheckMissionCount(spec, result);
CheckGimmicksOnGroundOnly(spec, result);
CheckMissionGimmickExists(spec, result);
CheckMissionCountMatchesPlaced(spec, result);
CheckDuplicateMissions(spec, result);
CheckColumnRowBounds(spec, result);
CheckLargeGimmickFootprintOnGround(spec, result);   // 신규
CheckLargeGimmickFootprintConflict(spec, result);   // 신규
```

**Step 3: 검증 방법**

Unity 콘솔에서 다음 케이스를 수동 확인:
- IceBox(2x2)를 (3,2)에 배치하고 Box_lv1(mid)을 (4,3)에 배치 → 충돌 에러 발생 확인
- 서로 다른 셀에 배치하면 에러 없음 확인

---

### Task 3: LevelPromptBuilder — 풋프린트 mid 레이어 충돌 규칙 추가

**Files:**
- Modify: `Assets/ai-level-generator/Scripts/Editor/Prompt/LevelPromptBuilder.cs`

**Step 1: Multi-Cell 규칙 섹션에 규칙 추가**

`BuildSystemMessage`의 Multi-Cell 섹션(line ~96) 끝에 다음 줄을 추가한다.

현재 마지막 줄:
```csharp
sb.AppendLine("- The full NxN footprint must lie entirely within G or B cells (not P, C, or empty).");
```

그 다음 줄에 추가:
```csharp
sb.AppendLine("- Do NOT place any other gimmick in the \"mid\" layer at any cell within the NxN footprint (including non-anchor cells).");
sb.AppendLine("  Example: IceBox_lv1 at (3,2) occupies (3,2),(4,2),(3,3),(4,3) — placing Box_lv1 at (4,3) with layer=\"mid\" is invalid.");
```

**Step 2: 검증 방법**

GPT 생성 시 시스템 메시지에 새 규칙이 포함되었는지 콘솔 로그 확인.

---

### Task 4: 커밋

**Step 1: 변경 파일 확인**

```bash
git diff --stat Assets/ai-level-generator/Scripts/Editor/LevelValidator.cs Assets/ai-level-generator/Scripts/Editor/Prompt/LevelPromptBuilder.cs
```

**Step 2: 커밋**

```bash
git add Assets/ai-level-generator/Scripts/Editor/LevelValidator.cs
git add Assets/ai-level-generator/Scripts/Editor/Prompt/LevelPromptBuilder.cs
git commit -m "대형 기믹 풋프린트 검증 추가: Non-Ground 점유 및 mid 레이어 충돌
- LevelValidator: CheckLargeGimmickFootprintOnGround — 풋프린트 셀 전체 Ground 여부 확인
- LevelValidator: CheckLargeGimmickFootprintConflict — 풋프린트 내 mid 레이어 기믹 충돌 확인
- LevelPromptBuilder: Multi-Cell 규칙에 mid 레이어 충돌 금지 항목 추가"
```
