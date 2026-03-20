# AI Level Generator 코드 리뷰

- 작성일: 2026-03-06
- 리뷰 대상: `Assets/ai-level-generator/Scripts/Editor/` 전체
- 리뷰어: Claude Code (Sonnet 4.6)

---

## 개요

구현된 9개 파일 전체를 읽고 설계 문서와의 정합성, 로직 버그, 코드 품질을 검토했다.
전반적으로 설계 문서를 충실하게 구현했으며, 책임 분리(SRP)와 의존성 주입 패턴이 잘 적용되어 있다.

---

## 심각도 분류

| 심각도 | 설명 |
|--------|------|
| **C (Critical)** | 게임 데이터 오류를 유발하는 버그 |
| **M (Major)** | 의도한 동작을 방해하는 설계 문제 |
| **m (Minor)** | 코드 품질 및 유지보수 이슈 |

---

## Critical

### C-1: RuleBasedLevelGenerator — 미션 폴백이 IsMissionTarget 무시
**파일:** `RuleBasedLevelGenerator.cs:236-239`

```csharp
// 미션이 없으면 첫 번째 기믹을 강제로 미션에 포함
if (missions.Count == 0 && gimmicks.Count > 0)
{
    var first = gimmicks[0];
    missions.Add(new AIMissionSpec { type = first.type, count = 1 });
}
```

`BuildMissions`가 IsMissionTarget=true 기믹만 필터링하다가 결과가 0개이면, IsMissionTarget 여부를 확인하지 않고 `gimmicks[0]`를 강제로 미션에 추가한다.
`SoapBubbles`, `OctopusJar` 같은 non-mission 기믹이 첫 번째에 있으면 유효하지 않은 미션 데이터가 만들어진다.
`LevelValidator`도 IsMissionTarget을 검증하지 않아 이 레벨이 저장까지 통과할 수 있다.

**수정 방향:** 폴백 코드에서 `IsMissionTarget(first.type)` 확인 추가, 또는 레벨 생성 자체를 재시도로 처리.

---

### C-2: LevelPromptBuilder — GimmickTypeFrequency 정렬 없이 출력
**파일:** `LevelPromptBuilder.cs:213-220`

```csharp
sb.AppendLine("- Top gimmicks by frequency:");
int n = 0;
foreach (var kv in request.PatternStat.GimmickTypeFrequency)
{
    sb.AppendLine($"  - {kv.Key}: {kv.Value:P0}");
    if (++n >= 5) break;
}
```

`GimmickTypeFrequency`는 `Dictionary<string, float>`이므로 반복 순서가 보장되지 않는다.
"Top 5 by frequency"라고 프롬프트에 설명되어 있지만 실제로는 임의 순서로 5개가 출력된다.
GPT에게 빈도 상위 기믹을 우선 사용하도록 유도하는 효과가 사라진다.

**수정 방향:** `OrderByDescending(kv => kv.Value).Take(5)`로 정렬 후 출력.

---

## Major

### M-1: GPTLevelGenerator — 네트워크 오류는 재시도 없이 즉시 실패
**파일:** `GPTLevelGenerator.cs:68-77`

```csharp
try
{
    responseJson = await CallOpenAIAsync(apiKey, model, messages);
}
catch (Exception e)
{
    throw new InvalidOperationException($"OpenAI API call failed: {e.Message}", e);
}
```

재시도 루프 안에 있지만 API 호출 실패(네트워크 오류, 타임아웃)는 즉시 rethrow한다.
파싱/검증 실패만 최대 3회 재시도의 혜택을 받는다.
일시적 네트워크 문제가 있을 때 사용자가 버튼을 다시 눌러야 한다.

**수정 방향:** 네트워크 오류도 루프 내에서 재시도하거나, 재시도 범위를 주석으로 명시.

---

### M-2: LevelValidator — IsMissionTarget 미검증
**파일:** `LevelValidator.cs:110-135`

`CheckMissionGimmickExists`는 미션에 명시된 기믹이 gimmicks 배열에 있는지만 확인한다.
`SoapBubbles_lv1`, `OctopusJar_lv1` 같이 IsMissionTarget=false인 기믹이 미션에 포함되어도 검증을 통과한다.
GPT 모드에서 프롬프트로만 이를 막고 있으므로, GPT가 지시를 무시하면 잘못된 파일이 저장된다.

**수정 방향:** `GimmickRegistry`를 Validator에 주입하고 `IsMissionTarget` 체크 추가.
현재 설계에서 Validator는 GimmickRegistry에 의존하지 않으므로 인터페이스 정의 필요.

---

### M-3: LevelValidator — Path 셀 위 기믹 허용
**파일:** `LevelValidator.cs:96-107`

```csharp
if (rowData[x] == " ")
{
    result.AddError($"Gimmick '{gimmick.type}' at ({x},{y}) is placed on non-ground cell");
}
```

"P" (Path) 셀에 기믹이 배치되어도 오류를 발생시키지 않는다.
Path 셀은 블록이 통과하는 셀이며 기믹 배치 불가능하지만 현재 검증에서 누락되어 있다.

**수정 방향:** `rowData[x] == " " || rowData[x] == "P"` 조건으로 확장.

---

### M-4: GimmickRegistry.GetRepresentativeName — 비결정적 반환
**파일:** `GimmickRegistry.cs:357-363`

```csharp
foreach (var kv in _nameToClearMission)
{
    if (kv.Value == missionType) return kv.Key;
}
```

`Dictionary` 반복 순서가 보장되지 않아 같은 ClearMissionType을 가진 기믹 중 어느 레벨이 반환될지 예측 불가능하다.
예를 들어 `Gimmick_Box`에 대해 `"Box_lv1"` ~ `"Box_lv4"` 중 임의 항목이 반환된다.
`ToAISpec`의 미션 타입 이름 결정에 사용되므로 샘플 레벨 변환 시 비일관적 결과가 생긴다.

**수정 방향:** `_nameToClearMission` 등록 순서를 lv1 우선으로 보장하거나, 결과에서 level 번호 최솟값 기준 정렬 후 반환.

---

## Minor

### m-1: LevelPromptBuilder — 기믹 목록 하드코딩
**파일:** `LevelPromptBuilder.cs:98-138`

기믹 목록과 레이어 정보가 `GimmickRegistry`와 별도로 하드코딩되어 있다.
`GimmickRegistry`가 업데이트되어도 프롬프트 기믹 목록이 자동으로 반영되지 않아 두 곳을 동시에 수정해야 한다.

---

### m-2: LevelFileWriter — PruneBackups의 정렬 기준 불안정
**파일:** `LevelFileWriter.cs:87-88`

```csharp
.OrderBy(f => File.GetCreationTime(f))
```

파일 복사(Copy) 시 생성 시간이 원본 파일의 시간으로 설정되는 플랫폼이 있다.
백업 파일명에 이미 `yyyyMMdd_HHmmss` 타임스탬프가 포함되어 있으므로 파일명 알파벳 순으로 정렬하면 더 안정적이다.

---

### m-3: RuleBasedLevelGenerator — 묵시적 예외 처리
**파일:** `RuleBasedLevelGenerator.cs:163-164`

```csharp
try { layerType = _registry.GetCellLayerType(gimmickName); }
catch { continue; }
```

GimmickRegistry에 등록되지 않은 기믹을 조용히 건너뛴다.
빈 레벨이 생성되어도 원인을 알기 어렵다. 최소한 `Debug.LogWarning`으로 기록해야 한다.

---

### m-4: LevelReloader — FindObjectOfType 구 API 사용
**파일:** `LevelReloader.cs:42`

```csharp
var getter = UnityEngine.Object.FindObjectOfType<TGTaskGameBoard_Play>();
```

Unity 2022.2+에서 `FindObjectOfType`은 deprecated이고 `FindFirstObjectByType`이 권장된다.
Editor 전용 도구이므로 즉각적인 문제는 없지만, 업그레이드 시 경고 발생 가능.

---

### m-5: LevelConverter — startCellInfoList 4색 균등 분포 하드코딩
**파일:** `LevelConverter.cs:274-291`

모든 생성 레벨에서 4색 균등 25% 분포로 블록 스폰이 설정된다.
실제 기존 레벨들은 다양한 색상 분포를 사용하지만 이 정보는 변환 시 무시된다.
MVP에서는 허용 가능한 단순화이나 주석으로 명시하는 것을 권장한다.

---

### m-6: AILevelSpec — name 필드 주석 오타
**파일:** `AILevelSpec.cs:6`

```csharp
public string name;  // 레벨명 (예: MWA1)
```

실제 레벨명 포맷은 `ME153`이지만 주석은 `MWA1`을 예시로 사용하고 있다.

---

### m-7: LevelValidator — 중복 미션 타입 미검증

같은 gimmick type이 missions 배열에 두 번 들어와도 에러가 발생하지 않는다.
GPT가 동일 기믹을 두 개의 미션 항목으로 분리하면 MapData에 중복 미션이 생성된다.

---

### m-8: LevelValidator — column/row 범위 미검증

`spec.column <= 0` 또는 `spec.row <= 0`인 경우 검증 오류가 없다.
`CheckLayoutSize`가 0x0 레이아웃을 잡지만, column/row 필드 자체가 음수이면 감지하지 못한다.

---

## 잘 구현된 부분

- **의존성 주입 패턴**: 모든 서비스 클래스가 생성자 주입을 지원해 테스트 용이성이 높다.
- **GPT 재시도 전략**: 이전 실패 응답과 에러를 대화 히스토리에 포함하는 방식이 효과적이다.
- **GimmickRegistry**: 양방향 조회, IsMissionTarget 판단, childGimmick 지원이 명확한 데이터 구조로 구현되었다.
- **LevelFileWriter 백업**: 타임스탬프 이름 + 최대 10개 프루닝으로 안전한 덮어쓰기를 보장한다.
- **LevelReloader 라이브 서버 보호**: `IsLiveServer()` 실패 시 보수적으로 `true` 반환하는 패턴이 안전하다.
- **Best.HTTP async/await**: TCS 콜백 방식에서 `GetAsStringAsync()`로 전환되어 가독성이 크게 향상되었다.

---

## 우선 수정 권고

| 우선순위 | 항목 | 파일 |
|----------|------|------|
| 1 | C-1: 미션 폴백 IsMissionTarget 미검증 | RuleBasedLevelGenerator.cs:236 |
| 2 | C-2: GimmickTypeFrequency 정렬 누락 | LevelPromptBuilder.cs:213 |
| 3 | M-2: Validator IsMissionTarget 미검증 | LevelValidator.cs |
| 4 | M-3: Path 셀 위 기믹 허용 | LevelValidator.cs:101 |
| 5 | M-4: GetRepresentativeName 비결정적 반환 | GimmickRegistry.cs:357 |
