# 기믹 매핑 테이블

GimmickRegistry 초기화 및 GPT 프롬프트 생성을 위한 71개 기믹 마스터 데이터.

**표기 규칙:**
- `-` — 해당 없음 (enum 항목 없음, 적용 불가, 또는 특수 처리)
- `✓` — MVP 포함 / `✗` — MVP 제외

**데이터 출처:**
- `gimmickNumber`: `eBlockDBGimmick` 값 / 100
- `name_ko`: `eBlockDBGimmick` 주석 (현재 명칭 기준)
- `name_en`: `BlockType` enum 이름에서 `Gimmick` 접미사 제거. 색상 변형 그룹은 공통 이름으로 통합
- `blockType`: `BlockType` enum 정수값
- `cellLayerType`: BlockType 범위 규칙
- `maxLevel`: `BlockDataItem_Gimmick*` 파일 수 카운트
- `clearMissionType`: `ClearMissionType` enum 이름 매칭
- `missionCountingType`: `MissionData.asset` (`_missionDataDB`) 파싱 결과
- `childGimmick`: `BlockDataDBSO.asset` childId + 기믹 클래스 코드 확인
- `mvp`: MVP 제외 확정 기믹 선처리 + WalletGimmickBlock.cs 코드 확인

---

| gimmickNumber | name_en | name_ko | blockType | cellLayerType | maxLevel | clearMissionType | missionCountingType | childGimmick | mvp |
|:---:|---|---|:---:|---|:---:|---|:---:|---|:---:|
| 001 | Box | 택배상자 | 2200 | Middle | 4 | Gimmick_Box | Crack | - | ✓ |
| 002 | Sand | 모래 | 1000 | Bottom | 2 | Gimmick_Sand | Crack | - | ✓ |
| 003 | IceBox | 아이스박스 | 2210 | Middle | 11 | Gimmick_IceBox | Crack | - | ✓ |
| 004 | JuiceMachine | 주스머신 | 2220 | Middle | 2 | Gimmick_Juice | Gather | - | ✓ |
| 005 | BeachBall | 고무공 | 2230 | Middle | 1 | Gimmick_BeachBall | Crack | - | ✓ |
| 006 | Clam | 보석함(조개) | 2300 | Middle | 3 | Gimmick_Clam | Crack | - | ✓ |
| 007 | Bear | 곰인형 | 2240 | Middle | 2 | Gimmick_Bear | Gather | - | ✓ |
| 008 | PuppyStatue | 강아지석상 | 2250 | Middle | 3 | Gimmick_PuppyStatue | Crack | - | ✓ |
| 009 | SandBox | 모래성 | 2260 | Middle | 5 | Gimmick_SandBox | Crack | Sand_lv2 | ✓ |
| 010 | Chocolat | 쇼콜라 | 10000 | Top | 1 | Gimmick_Chocolat | Crack | - | ✓ |
| 011 | CruiseShipStatue | 크루즈동상 | 2270 | Middle | 5 | Gimmick_CruiseShipStatue | Gather | - | ✓ |
| 012 | Octopus | 문어 | 2280 | Middle | 1 | Gimmick_Octopus | Gather | - | ✓ |
| 013 | SnowMan | 눈사람 | 2320 | Middle | 2 | Gimmick_SnowMan | Crack | Snow_lv1 | ✓ |
| 014 | Can | 간식캔 | 2310 | Middle | 2 | Gimmick_Emerald | Crack | - | ✓ |
| 015 | Matryoshka | 산양조각상 | 2290 | Middle | 3 | Gimmick_Matryoshka | Crack | - | ✓ |
| 016 | Closet | 옷장 | 2350 | Middle | 2 | Gimmick_ClothesFly | Gather | - | ✓ |
| 017 | BowlingPin | 볼링핀 | 2340 | Middle | 7 | Gimmick_BowlingPin | Crack | - | ✓ |
| 018 | Snow | 눈 | 2330 | Middle | 1 | Gimmick_Snow | Crack | - | ✓ |
| 019 | BalloonBox | 빨간풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 020 | BalloonBox | 노란풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 021 | BalloonBox | 초록풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 022 | BalloonBox | 파란풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 023 | BalloonBox | 분홍풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 024 | BalloonBox | 혼합풍선 | 2360 | Middle | 4 | Gimmick_BalloonBox | Crack | - | ✓ |
| 025 | ColorBox | 빨간택배상자 | 2370 | Middle | 4 | Gimmick_ColorBox | Crack | - | ✓ |
| 026 | ColorBox | 노란택배상자 | 2370 | Middle | 4 | Gimmick_ColorBox | Crack | - | ✓ |
| 027 | ColorBox | 초록택배상자 | 2370 | Middle | 4 | Gimmick_ColorBox | Crack | - | ✓ |
| 028 | ColorBox | 파란택배상자 | 2370 | Middle | 4 | Gimmick_ColorBox | Crack | - | ✓ |
| 029 | ColorBox | 분홍택배상자 | 2370 | Middle | 4 | Gimmick_ColorBox | Crack | - | ✓ |
| 030 | LightBulbBox | 전구박스 | 2380 | Middle | 6 | Gimmick_LightBlubBox | Crack | - | ✓ |
| 031 | Coin | 동전 | 2390 | Middle | 1 | Gimmick_Coin | Gather | - | ✓ |
| 032 | RubyBox | 보석함(루비) | 2400 | Middle | 4 | Gimmick_RubyBox | Gather | - | ✓ |
| 033 | Tile | 기와 | 10001 | Top | 1 | Gimmick_Tile | Crack | - | ✓ |
| 034 | PirateRoulette | 해적 룰렛 | 2410 | Middle | 8 | Gimmick_PirateRoulette | Crack | - | ✓ |
| 035 | SoapBubbles | 비누거품 | 1001 | Bottom | 2 | - | - | - | ✓ |
| 036 | Soap | 비누 | 100 | Bottom_L1 | 10 | Gimmick_Soap | UpperGimmickDestroy | - | ✓ |
| 037 | RoseBed | 빨간장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 038 | RoseBundle | 빨간장미다발 | 2430 | Middle | 1 | Gimmick_CakePiece | Gather | - | ✗ |
| 039 | RoseBed | 노란장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 040 | RoseBundle | 노란장미다발 | 2430 | Middle | 1 | Gimmick_CakePiece | Gather | - | ✗ |
| 041 | RoseBed | 초록장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 042 | RoseBundle | 초록장미다발 | 2430 | Middle | 1 | Gimmick_CakePiece | Gather | - | ✗ |
| 043 | RoseBed | 파란장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 044 | RoseBundle | 파란장미다발 | 2430 | Middle | 1 | Gimmick_CakePiece | Gather | - | ✗ |
| 045 | RoseBed | 분홍장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 046 | RoseBundle | 분홍장미다발 | 2430 | Middle | 1 | Gimmick_CakePiece | Gather | - | ✗ |
| 047 | RoseBed | 혼합장미화단 | 2420 | Middle | 4 | Gimmick_Cake | Crack | - | ✗ |
| 048 | Bubble | 버블 | 10002 | Top | 2 | Gimmick_Bubble | Crack | - | ✓ |
| 049 | Carpet | 카펫 | 1002 | Bottom | 1 | Gimmick_Carpet | PaintFloor | - | ✓ |
| 050 | Pool | 수영장 | 2440 | Middle | 1 | Gimmick_Pool | Crack | - | ✓ |
| 051 | BonusSand | 보너스 흙 | - | - | 2 | - | - | - | ✗ |
| 052 | TreasureBox | 보너스 상자 | 101 | Bottom_L1 | 2 | Gimmick_Treasure | UpperGimmickDestroy | - | ✓ |
| 053 | CoinPocket | 코인 주머니 | 102 | Bottom_L1 | 1 | Gimmick_CoinPocket | Crack | - | ✓ |
| 054 | Accordion | 아코디언 | 2450 | Middle | 1 | Gimmick_Accordion | Crack | - | ✓ |
| 055 | Pipe | 닻(파이프) | 2460 | Middle | 1 | Gimmick_Pipe | Crack | - | ✓ |
| 056 | PicnicBlanket | 돗자리 | 20000 | Top_L1 | 1 | Gimmick_PicnicBlanket | - | - | ✗ |
| 057 | IceBomb | 얼음폭탄 | 2480 | Middle | 5 | Gimmick_IceBomb | Crack | - | ✓ |
| 058 | TicketMachine | 티켓머신 | 2470 | Middle | 2 | Gimmick_GoldTicket | Gather | - | ✓ |
| 059 | CruiseTicket | 크루즈티켓 | 103 | Bottom_L1 | 1 | Gimmick_CruiseTicket | Crack | - | ✓ |
| 060 | Wallet | 빨간지갑 | 2490 | Middle | 3 | Gimmick_Wallet | - | - | ✗ |
| 061 | Wallet | 노란지갑 | 2490 | Middle | 3 | Gimmick_Wallet | - | - | ✗ |
| 062 | Wallet | 초록지갑 | 2490 | Middle | 3 | Gimmick_Wallet | - | - | ✗ |
| 063 | Wallet | 파란지갑 | 2490 | Middle | 3 | Gimmick_Wallet | - | - | ✗ |
| 064 | Wallet | 분홍지갑 | 2490 | Middle | 3 | Gimmick_Wallet | - | - | ✗ |
| 065 | Firecracker | 빨간폭죽 | 2500 | Middle | 4 | - | - | - | ✗ |
| 066 | Firecracker | 노란폭죽 | 2500 | Middle | 4 | - | - | - | ✗ |
| 067 | Firecracker | 초록폭죽 | 2500 | Middle | 4 | - | - | - | ✗ |
| 068 | Firecracker | 파란폭죽 | 2500 | Middle | 4 | - | - | - | ✗ |
| 069 | Firecracker | 분홍폭죽 | 2500 | Middle | 4 | - | - | - | ✗ |
| 070 | OctopusJar | 문어항아리 | 2510 | Middle | 5 | Gimmick_OctopusJar | None | Octopus_lv1 | ✓ |
| 071 | MysticBox | 마법상자 | 2520 | Middle | 3 | - | - | - | ✗ |

---

## 주요 발견사항 (코드/에셋 분석 결과)

### missionCountingType 실제값 vs 예상

MissionData.asset 직접 파싱으로 확인. 직관과 다른 항목:

| 기믹 | 실제값 | 예상(설계 초기) |
|------|--------|---------------|
| Box(001) | Crack | Gather |
| Chocolat(010), Tile(033), Bubble(048) | Crack | UpperGimmickDestroy |
| Soap(036) | UpperGimmickDestroy | Crack |
| TreasureBox(052) | UpperGimmickDestroy | Crack/Gather |
| Carpet(049) | PaintFloor | Crack |

> `Crack`은 "파괴 시 카운트", `UpperGimmickDestroy`는 "이 레이어 위의 기믹이 제거될 때 카운트"(하단 레이어 해제 방식).

### childGimmick 확정 결과

| 기믹 | childGimmick | 메커니즘 |
|------|-------------|---------|
| SandBox(009) | Sand_lv2 | BlockDataDBSO.asset childId=202 → 보드 스폰 |
| SnowMan(013) | Snow_lv1 | BlockDataDBSO.asset childId=1801 → 보드 스폰 |
| JuiceMachine(004) | - | FlyMissionItem (보드 스폰 없음) |
| Closet(016) | - | FlyMissionItem (ClothesFly는 코드 단 연출만) |
| TicketMachine(058) | - | FlyMissionItem (GoldTicket은 미션 아이템으로 처리) |
| OctopusJar(070) | Octopus_lv1 | 보드에 OctopusGimmick 직접 스폰 |

### MVP 제외 기믹 사유 정리

| gimmickNumber | name_en | 제외 사유 |
|:---:|---|---|
| 037~047 | RoseBed / RoseBundle | `cakeBlockInfoDic` 별도 처리 필요 |
| 051 | BonusSand | 보너스 스테이지 전용, BlockType enum 없음 |
| 056 | PicnicBlanket | `picnicBlanketDic` 별도 처리 필요, countingType DB 미등록 |
| 060~064 | Wallet | `walletNormalCount`·`isWalletCreate` 별도 상태, `GetClearMissionType()`이 Block_Color 반환 (Gimmick_Wallet 미사용) |
| 065~069 | Firecracker | `fireCrackerDic` 별도 처리 + ClearMissionType 없음 |
| 071 | MysticBox | ClearMissionType 없음 (미션 목표 설정 불가) |

---

### ColorSplash DamageType 기믹 (코드 확인)

`GimmickBlock.cs` 코드에서 확인된 특수 damageColor 초기화:

| gimmickNumber | name_en | damageColor | 의미 |
|:---:|---|---|---|
| 019~024 | BalloonBox | Red\|Yellow\|Green\|Blue | 해당 4색 블록 매치 시에만 데미지. Violet 블록 매치로는 파괴 불가 |
| 034 | PirateRoulette | Red\|Yellow\|Green\|Blue | 동일. Violet 블록 매치로는 파괴 불가 |

> `DamageType.ColorSplash`: `checkDamageColor & colorType != 0` 조건 만족 시에만 데미지 인정.
> 혼합풍선(024)은 배치 색상이 Random이지만 코드상 `damageColor`는 4색 고정으로 초기화됨.

---

### 그룹 기믹 (멀티셀 배치) (코드 확인)

단일 셀이 아닌 **인접 복수 셀에 걸쳐 배치되는 기믹**. GimmickBlock.cs의 `groupMainBlock`, `groupList` 필드로 관리.

| gimmickNumber | name_en | 클래스 | 그룹 유형 |
|:---:|---|---|---|
| 054 | Accordion | `LinkedGroupGimmickBlock` | 연결형: 인접 셀들이 방향(eFourDirection)으로 연결, 함께 반응 |
| 055 | Pipe | `LinkedGroupGimmickBlock` | 연결형: 동일 패턴 |
| 057 | IceBomb | `IndividualGroupGimmickBlock` | 개별형: 각 셀이 독립적으로 `eBlockGroupStateType` 상태 보유 |

> 레벨 생성 시 이들 기믹은 단일 셀 배치 불가. 인접 셀 조합 배치 필요.

---

### 색상 변형 그룹 GimmickRegistry 처리 방침

BalloonBox(019~024), ColorBox(025~029)는 색상별로 별도 gimmickNumber를 가지지만 동일 BlockType/clearMissionType을 공유한다.

**결정**: GimmickRegistry에서 **색상별 개별 키**로 등록한다.

- 각 gimmickNumber가 고유 index(gimmickNumber×100+level)를 가지므로 보드 배치 시 색상 구분이 필요
- 미션 집계는 공통 clearMissionType(예: Gimmick_BalloonBox)으로 통합되므로 모든 색상 변형이 동일 미션 카운터에 기여
- 키 형식 예: `"BalloonBox_Red_lv1"`, `"BalloonBox_Yellow_lv1"` ... `"BalloonBox_Mixed_lv1"`

색상 이름 매핑:

| gimmickNumber | name_ko | 색상 키 접미사 |
|:---:|---|---|
| 019 | 빨간풍선 | `_Red` |
| 020 | 노란풍선 | `_Yellow` |
| 021 | 초록풍선 | `_Green` |
| 022 | 파란풍선 | `_Blue` |
| 023 | 분홍풍선 | `_Pink` |
| 024 | 혼합풍선 | `_Mixed` |
| 025 | 빨간택배상자 | `_Red` |
| 026 | 노란택배상자 | `_Yellow` |
| 027 | 초록택배상자 | `_Green` |
| 028 | 파란택배상자 | `_Blue` |
| 029 | 분홍택배상자 | `_Pink` |

---

### 레벨 생성 주의사항

**OctopusJar 미션 목표 설정 불가:**
OctopusJar(070)은 clearMissionType=Gimmick_OctopusJar가 존재하지만, MissionData.asset에 미등록으로 missionCountingType=None. 카운트 방식이 없어 미션 목표로 설정 불가. `GimmickRegistry.IsMissionTarget()` 판단 시 countingType 존재 여부도 포함해야 함.

**childGimmick 스폰 기믹의 미션 수량 계산:**
SandBox→Sand, SnowMan→Snow, OctopusJar→Octopus 스폰 기믹 배치 시 미션 수량 계산에 스폰 수량 합산 고려 필요.
예: SandBox 5개 배치 시 파괴 후 Sand 5개 추가 생성 → Sand 미션 설정 시 초기 Sand 수 + 5 합산.

**SoapBubbles 배치 가능, 미션 목표 불가:**
SoapBubbles(035)는 MVP 포함이지만 clearMissionType=`-`로 미션 목표 설정 불가. 장애물 역할만 수행.

**LightBulbBox clearMissionType 오타:**
`Gimmick_LightBlubBox` (LightBulb → LightBlub)는 ClearMissionType enum의 실제 이름(오타 포함)임. GimmickRegistry 초기화 시 오타 그대로 사용해야 정상 동작.

**레이어 공존 규칙:**
동일 셀에 여러 레이어(Bottom_L1, Bottom, Middle, Top, Top_L1) 공존 가능 여부는 추가 코드 조사 필요. 현재 미확인 상태.
