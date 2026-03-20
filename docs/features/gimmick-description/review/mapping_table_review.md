# 기믹 매핑 테이블 리뷰

리뷰 일자: 2026-03-06
검토 파일: gimmick_mapping_table.md, gimmick_descriptions.md
관점: GimmickRegistry 초기화 + GPT 프롬프트 + 규칙 기반 레벨 생성

---

## 종합 평가

데이터 정확성은 매우 높다. MissionData.asset 직접 파싱으로 확인한 missionCountingType,
childGimmick 에셋 분석, MVP 제외 사유 정리 등 기존 설계에서 예상하지 못한 사실들이
잘 기록되어 있다. GimmickRegistry 초기화 데이터로서는 충분에 가깝다.

그러나 **레벨 생성(GPT + 규칙 기반) 관점**에서 몇 가지 중요한 정보가 누락되어 있으며,
이는 GimmickRegistry 구현 방식과 GPT 프롬프트 품질에 직접 영향을 준다.

---

## 긍정적인 점

- missionCountingType을 코드 추정이 아닌 MissionData.asset 직접 파싱으로 확인한 점이 신뢰도를 높임
- 직관과 다른 항목(Box=Crack, Chocolat=Crack, Soap=UpperGimmickDestroy 등) 발견사항 별도 정리 우수
- childGimmick 메커니즘(보드 스폰 vs FlyMissionItem) 구분 명확
- MVP 제외 사유를 구체적으로 기술 (Wallet의 Block_Color 반환 이슈 등)
- Can(014)의 Gimmick_Emerald 불일치 같은 레거시 이슈도 포착

---

## 레벨 생성에 필요한 누락 정보

### N-1. 색상 변형 그룹의 GimmickRegistry 키 형식 미정의 [Critical]

BalloonBox(019~024), ColorBox(025~029), Wallet(060~064), Firecracker(065~069)는
각각 별도 gimmickNumber를 가지지만 mapping_table에서는 name_en을 통합 표기한다.

**문제**: GimmickRegistry 구현 시 어떤 키 형식을 쓸지 결정하지 않으면 구현자마다 다르게 만든다.

```
선택지 A: "BalloonBox_lv1" 하나로 통합 (gimmickNumber=19 기준 index=1901 고정)
선택지 B: "BalloonBox_Red_lv1", "BalloonBox_Yellow_lv1" ... 색상별 개별 키
```

- `GetName(3, 1901)` → "BalloonBox_lv1"? "BalloonBox_Red_lv1"?
- `GetRef("BalloonBox_lv1")` → index=1901(빨강)?
- GPT가 "BalloonBox_lv1"을 응답할 때 실제 어느 색상 기믹으로 배치되는가?

**레벨 생성 영향**: GPT가 색상을 구분해 배치할 수 있는지, 같은 미션으로 묶이는지 결정됨.
모든 색상이 Gimmick_BalloonBox 하나를 공유하므로 미션 통합이 자연스럽지만
배치 시 어느 색상 gimmickNumber를 사용할지는 GimmickRegistry가 결정해야 한다.

**권장**: mapping_table 하단 또는 별도 섹션에 "색상 변형 그룹 GimmickRegistry 처리 방침" 추가.

---

### N-2. BalloonBox·PirateRoulette의 ColorSplash DamageType 미언급 [Critical]

GimmickBlock.cs 코드에서 확인:
```csharp
if (data.Type == BlockType.BalloonBoxGimmick || data.Type == BlockType.PirateRouletteGimmick)
{
    damageColor = BlockColorType.Red | BlockColorType.Yellow | BlockColorType.Green | BlockColorType.Blue;
}
```

**BalloonBox(019~024)와 PirateRoulette(034)은 DamageType=ColorSplash로**,
특정 색상 블록이 매치될 때만 데미지를 받는다.

- BalloonBox: 초기화 시 Red|Yellow|Green|Blue 색상 설정, 매치된 블록 색상이 일치해야 파괴
- PirateRoulette: 동일 패턴

**레벨 생성 영향**:
- GPT가 이 사실을 모르면 이들 기믹을 단순 Middle 기믹처럼 취급해 난이도를 잘못 설정
- 규칙 기반 생성기에서 BalloonBox 배치 시 보드의 색상 블록 구성을 고려해야 함
- 미션 목표로 설정 시 달성 가능성 계산이 일반 기믹과 다름

**권장**: mapping_table에 `damageType` 열 추가 또는 비고 열로 "ColorSplash" 표기.
gimmick_descriptions.md의 BalloonBox/PirateRoulette 특이사항에 명시.

---

### N-3. 그룹 기믹(멀티셀) 여부 미언급 [중요]

코드에서 확인된 그룹 기믹 패턴:

| 기믹 | 클래스 | 멀티셀 여부 |
|------|--------|------------|
| Accordion(054) | AccordionGimmickBlock (GroupGimmick 패턴) | 확인 필요 |
| Pipe(055) | PipeGimmickBlock (GroupGimmick 패턴) | 확인 필요 |
| IceBomb(057) | IndividualGroupGimmickBlock | 확인 필요 |

GimmickBlock.cs 코드: `if (this.type == BlockType.IceBombGimmick && this is IndividualGroupGimmickBlock)`

**레벨 생성 영향**:
- 그룹 기믹은 단일 셀 배치 불가, 인접 셀 조합 배치 필요
- GPT에게 "이 기믹은 N개의 인접 셀에 배치해야 한다"는 규칙 제공 필요
- 규칙 기반 생성기의 배치 알고리즘이 단일 셀 기준이면 그룹 기믹 처리 별도 구현 필요

**권장**: mapping_table에 `isGroup` 또는 `placementType` 열 추가 (Single/Group).

---

### N-4. OctopusJar missionCountingType=None 처리 방안 미정의 [중요]

OctopusJar(070)은 clearMissionType=Gimmick_OctopusJar (존재)지만 missionCountingType=None.

**문제**: `GimmickRegistry.GetMissionCountingType("OctopusJar_lv1")` 호출 시 반환값이
None이면 LevelConverter.ToMapData()에서 missionList를 구성할 때 어떻게 처리할지 불명확.

또한 OctopusJar → Octopus_lv1 생성 후 Octopus 미션이 별도로 필요한지도 불명확:
- OctopusJar를 미션 목표로 설정하면 → countingType 없어서 카운트 불가?
- Octopus를 미션 목표로 함께 설정해야 하는가?

**권장**: 발견사항 섹션에 "OctopusJar는 미션 목표로 설정 불가 (countingType 없음)" 추가.
GimmickRegistry에서 IsMissionTarget() 판단 기준에 countingType 존재 여부도 포함해야 함을 명시.

---

### N-5. childGimmick 스폰 시 미션 카운트 영향 미명시 [중요]

SandBox(009) → Sand_lv2 스폰, SnowMan(013) → Snow_lv1 스폰, OctopusJar(070) → Octopus_lv1 스폰.

**레벨 생성 영향**:

GPT나 규칙 기반 생성기가 미션 수량을 계산할 때:
- SandBox 5개를 배치하면 → 파괴 시 Sand 5개가 추가 생성됨
- Sand를 별도 미션으로 설정한 경우 초기 배치 수량 + 스폰 수량 합산해야 함
- SandBox만 미션으로 설정하고 Sand 미션은 없는 경우도 유효

현재 descriptions에서는 "최종 단계 파괴 시 X를 보드에 생성"만 기술하고,
이것이 미션 수량 계산에 어떤 영향을 주는지는 없다.

**권장**: mapping_table 하단 "레벨 생성 주의사항" 섹션 또는 descriptions에
"childGimmick 스폰 기믹은 미션 수량 계산 시 스폰 수량 합산 고려 필요" 추가.

---

### N-6. 레이어 공존 규칙 미정의 [중요]

같은 셀에 여러 레이어가 공존할 수 있다:
- Bottom_L1 (Soap, TreasureBox, CoinPocket, CruiseTicket)
- Bottom (Sand, SoapBubbles, Carpet)
- Middle (Box, Bear, IceBox 등 대부분)
- Top (Chocolat, Tile, Bubble)
- Top_L1 (PicnicBlanket)

**레벨 생성 영향**:
- GPT가 동일 셀에 Middle + Bottom 기믹을 함께 배치할 수 있는가?
- 실제로 가능한 조합과 불가능한 조합이 있는가?
- 예: Soap(Bottom_L1) + Sand(Bottom) + Box(Middle) + Chocolat(Top) 4중 스택 가능?

현재 문서는 각 기믹의 레이어 타입만 알려주고, 조합 제약은 없다.

**권장**: mapping_table 하단에 "레이어 공존 규칙" 섹션 추가.
예: "Bottom_L1과 Bottom은 동일 셀 공존 불가" 또는 "Top은 어느 레이어와도 공존 가능" 등.

---

## 데이터 정확성 검토 의견

### D-1. SoapBubbles(035) mvp=✓인데 clearMissionType=`-`

SoapBubbles는 MVP 포함이지만 미션 목표로 설정할 수 없다.
레벨 생성기가 IsMissionTarget() 체크 없이 무작위로 미션을 할당하면 SoapBubbles가 선택될 수 있다.
GimmickRegistry.IsMissionTarget("SoapBubbles_lv1") → false 처리를 명시적으로 문서화 필요.

현재 mapping_table의 `-` 표기만으로는 구현자가 이를 알 수 있지만,
GPT 프롬프트에서도 "이 기믹은 배치 가능하나 미션 목표 불가"임을 명시해야 한다.

---

### D-2. Closet(016) clearMissionType = Gimmick_ClothesFly 의미 불명확

ClothesFly는 보드에 생성되지 않고 코드 단 연출만 한다고 기술되어 있다.
그런데 clearMissionType이 Gimmick_ClothesFly이고 missionCountingType=Gather이면:
"무엇이 카운트되는가?" — Closet 자체가 파괴될 때 FlyMissionItem이 날아가므로
Closet 1개 파괴 = 카운트 1 증가가 맞다.

하지만 clearMissionType 이름이 "ClothesFly"이므로 구현자가 혼란스러울 수 있다.
descriptions의 특이사항에 "Closet 파괴 1회 = Gimmick_ClothesFly 카운트 1" 명시 권장.

---

### D-3. Carpet(049) missionCountingType=PaintFloor — 미션 완료 조건 미기술

Carpet은 특수한 미션 방식이다. descriptions에 "지정된 모든 셀에 색칠 완료 시 미션 클리어"라고
기술되어 있으나, 미션 value(count)의 의미가 다르다:

- 일반 기믹: count = 파괴해야 할 개수
- Carpet: count = 색칠해야 할 셀 수 (배치된 Carpet 수와 동일)

GPT가 Carpet을 미션으로 설정할 때 count 값 계산 방식이 다름을 알아야 한다.

---

### D-4. LightBulbBox clearMissionType 오타 가능성

매핑 테이블: `Gimmick_LightBlubBox` (LightBulb → LightBlub)
GimmickRegistry 초기화 코드 작성 시 이 오타 그대로 복사해야 정상 동작한다.
descriptions에도 동일하게 `Gimmick_LightBlubBox`로 기재되어 있어 일관성은 있으나,
"이것은 enum의 실제 이름(오타 포함)이므로 그대로 사용해야 함" 주석이 필요하다.

---

## GPT 프롬프트 충분성 평가

현재 문서를 GPT system 메시지에 그대로 포함할 때의 평가:

| 항목 | 충분도 | 비고 |
|------|--------|------|
| 기믹 이름 ↔ 숫자 코드 매핑 | ✓ 충분 | GimmickRegistry 초기화 가능 |
| 레이어 배치 위치 | ✓ 충분 | cellLayerType 명확 |
| 미션 설정 가능 여부 | ✓ 충분 | clearMissionType `-` 표기 |
| 미션 카운팅 방식 | △ 부분 충분 | PaintFloor 세부 규칙 미비 |
| childGimmick 스폰 미션 영향 | ✗ 불충분 | 미션 수량 계산에 반영 필요 |
| 색상 변형 그룹 배치 방식 | ✗ 불충분 | GPT가 색상 선택 기준 모름 |
| 특수 기믹 제약 (ColorSplash) | ✗ 불충분 | BalloonBox/PirateRoulette 제약 없음 |
| 그룹 기믹 배치 제약 | ✗ 불충분 | Accordion/Pipe/IceBomb 규칙 없음 |
| 레이어 공존 규칙 | ✗ 불충분 | 조합 제약 없음 |

---

## 우선순위 별 보완 권장 사항

### 즉시 추가 (구현 전 필수)

1. **색상 변형 그룹 GimmickRegistry 키 형식 결정** (N-1)
   - 통합 키 or 색상별 키 결정 후 명시

2. **BalloonBox/PirateRoulette ColorSplash DamageType 표기** (N-2)
   - mapping_table 비고 또는 descriptions 특이사항에 추가

3. **OctopusJar missionCountingType=None 처리 방침** (N-4)
   - "미션 목표 설정 불가" 명시, GimmickRegistry IsMissionTarget() 판단 기준에 반영

### 레벨 생성 품질을 위해 추가 권장

4. **그룹 기믹 여부 표기** (N-3)
   - Accordion, Pipe, IceBomb 멀티셀 여부 확인 후 isGroup 열 추가

5. **childGimmick 미션 수량 계산 주의사항** (N-5)
   - descriptions 또는 별도 "레벨 생성 주의사항" 섹션

6. **레이어 공존 규칙** (N-6)
   - 가능한 레이어 조합 명시

### 명확성 개선

7. **SoapBubbles "배치 가능, 미션 불가" 명시** (D-1)
8. **Closet 카운팅 메커니즘 명시** (D-2)
9. **Carpet PaintFloor count 의미 명시** (D-3)
10. **LightBulbBox clearMissionType 오타 주석** (D-4)
