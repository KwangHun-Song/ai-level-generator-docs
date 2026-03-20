# 기믹 설명 문서 설계

## 산출물 구조

```
Assets/ai-level-generator/docs/features/gimmick-description/
├── gimmick_mapping_table.md    ← GimmickRegistry 초기화용 마스터 테이블
└── gimmick_descriptions.md     ← GPT 프롬프트용 동작 설명
```

---

## gimmick_mapping_table.md 설계

### 포맷

마크다운 테이블 1개. 열 순서:

| 열 | 내용 | 데이터 출처 |
|----|------|------------|
| `gimmickNumber` | eBlockDBGimmick 값 / 100 (1~71) | BlockDataDBSOEnum.cs |
| `name_en` | 영문 이름 (예: Box, Sand). BlockType enum 이름에서 `Gimmick` 접미사를 제거한 형식 사용 (BoxGimmick → Box). 색상 변형 그룹(Balloon 19~24, ColorBox 25~29, Wallet 60~64, Firecracker 65~69)은 개별 색상 이름 대신 BlockType 기반 공통 이름으로 통합 (예: BalloonBox) | BlockType enum (Gimmick 접미사 제거) |
| `name_ko` | 한국어 이름 (예: 택배상자, 모래) | eBlockDBGimmick 주석 |
| `blockType` | BlockType enum 값 (정수) | Enums.cs BlockType |
| `cellLayerType` | Bottom_L1 / Bottom / Middle / Top / Top_L1 | BlockType 범위 규칙 |
| `maxLevel` | 기믹 최대 단계 수 | BlockDataItem 파일 수 카운트 (아래 설명) |
| `clearMissionType` | ClearMissionType enum 이름 (없으면 `-`) | Enums.cs ClearMissionType |
| `missionCountingType` | Gather / Crack / UpperGimmickDestroy / PaintFloor / `-` | 기믹 동작 분류 |
| `childGimmick` | 자식 기믹 영문 이름 (없으면 `-`) | BlockDataDBSO.asset childId 필드 (아래 설명) |
| `mvp` | ✓ (MVP 포함) / ✗ (MVP 제외) | 별도 딕셔너리 필요 여부 |

### CellLayerType 결정 규칙

```
BlockType    0 ~   999 → Bottom_L1
BlockType 1000 ~  1999 → Bottom
BlockType 2000 ~  9999 → Middle
BlockType 10000~ 19999 → Top
BlockType 20000+       → Top_L1
```

### MissionCountingType 결정 기준

| 타입 | 해당 기믹 특성 |
|------|--------------|
| Gather | 블록을 모아서 제거 (일반 기믹 대부분) |
| Crack | 인접 매칭으로 부수기 (Sand, Clay, Carpet 등 하단 레이어) |
| UpperGimmickDestroy | 상위 기믹이 제거될 때 함께 제거 (Chocolat, Tile, Bubble 등 상단) |
| PaintFloor | 바닥을 칠해서 완성 (PicnicBlanket) |

### MVP 제외 기준

별도 딕셔너리 또는 특수 처리가 필요한 기믹은 MVP 제외로 표기.

**코드 확인으로 MVP 제외 확정된 기믹 (StageMapData.cs):**
- gimmick037~047 (장미화단/다발 계열 → CakeGimmick/CakePieceGimmick): `cakeBlockInfoDic` 필요
- gimmick056 (돗자리 → PicnicBlanketGimmick): `picnicBlanketDic` 필요
- gimmick065~069 (폭죽 계열 → FirecrackerGimmick): `fireCrackerDic` 필요. 추가로 ClearMissionType 없음 → 미션 설정 불가

**ClearMissionType 없어 미션 설정 불가한 기믹 (MVP 제외 권장):**
- gimmick065~069 (FirecrackerGimmick, 2500): ClearMissionType enum에 Gimmick_Firecracker 없음
- gimmick071 (MysticBox, 2520): ClearMissionType enum에 Gimmick_MysticBox 없음

**추가 확인 필요:**
- gimmick060~064 (Wallet, 2490): StageMapData.cs에 `walletBlockInfo` 필드 존재. 단순 구조체인지 복잡한 처리인지에 따라 MVP 포함 여부 결정. WalletGimmickBlock.cs 확인 요

---

## gimmick_descriptions.md 설계

### 포맷

기믹별 섹션. 각 섹션 구조:

**일반 기믹 예시 (Box):**
```markdown
### Box (택배상자)
- **번호**: 001 | **레이어**: Middle | **최대 레벨**: 4
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_Box (Gather)
- **특이사항**: 없음
```

**미션 없는 기믹 예시 (MysticBox):**
```markdown
### MysticBox (마법상자)
- **번호**: 071 | **레이어**: Middle | **최대 레벨**: 3
- **제거 조건**: 인접한 매치 또는 부스터로 제거
- **미션**: 없음 (ClearMissionType 미존재, 미션 목표로 설정 불가)
- **MVP**: 제외 대상
```

### 분량 기준

- 단순 기믹 (제거 조건이 일반적인 경우): 4줄 이내
- 자식 기믹 생성형 (SandBox, SnowMan 등): 자식 기믹 생성 조건 추가 1줄
- 특수 기믹 (그룹 기믹, 별도 딕셔너리 필요 기믹): 특수 동작 추가 설명
- 미션 없는 기믹 (Firecracker, MysticBox): "미션: 없음 (ClearMissionType 미존재)" 형식으로 표기

---

## 참조 자료: 게임 스크린샷 및 맵 JSON

### 스크린샷 (ScreenShots/)

프로젝트 루트 `ScreenShots/` 폴더에 레벨 1~300의 인게임 스크린샷이 저장되어 있다.

```
ScreenShots/
  Level_1.png   ← LevelSheet.asset level:1, mapName:MWA1 에 대응
  Level_2.png   ← mapName:MWA2
  ...
  Level_300.png
```

**대응 관계:** `LevelSheet.asset`의 `level: N → mapName: MWAN` → `ScreenShots/Level_N.png`
**맵 데이터:** `Assets/StreamingAssets/JsonData/MapData/MWAN.json`

### 레벨 1-300 등장 기믹 (스크린샷 커버 범위)

코드 분석으로 확인한 결과, 레벨 1-300에서 등장하는 기믹은 **9종뿐**이다.

| gimmickNumber | name_en | 등장 레벨 수 |
|--------------|---------|------------|
| 001 | Box | 36개 레벨 (1, 2, 3, 5, 6 ...) |
| 003 | IceBox | 12개 레벨 (11, 12, 13, 15, 19 ...) |
| 005 | BeachBall | 10개 레벨 (17, 18, 19, 23, 24 ...) |
| 007 | Bear | 5개 레벨 (41, 42, 45, 48, 49) |
| 010 | Chocolat | 9개 레벨 (21, 22, 23, 26, 34 ...) |
| 049 | Carpet | 15개 레벨 (4, 5, 10, 12, 14 ...) |
| 050 | Pool | 6개 레벨 (31, 32, 33, 34, 37 ...) |
| 054 | Accordion | 13개 레벨 (7, 8, 9, 15, 18 ...) |
| 058 | TicketMachine | 3개 레벨 (20, 30, 50) |

나머지 **62종 기믹은 레벨 301+ 또는 특수 스테이지에 등장**하므로 스크린샷으로 시각 확인 불가.

### 맵 JSON 구조 (missionList)

`MWAN.json`의 최상위 `missionList` 필드 예시:
```json
"missionList": [{"countingType": 0, "upperBlockType": 0, "type": 1001, "value": 16}]
```

| 필드 | 설명 | 활용 가능 여부 |
|------|------|--------------|
| `type` | ClearMissionType 값 (예: 1001 = Gimmick_Box) | ✅ 미션 타입 확인 가능 |
| `value` | 목표 수량 | ✅ 참조 가능 |
| `countingType` | MissionCountingType 값 | ❌ **전체 레벨에서 항상 0** — 코드에서 결정됨 |

> **주의:** `missionList.countingType`은 JSON에 저장되지 않는다. `missionCountingType`은 기믹 클래스 코드에서 결정되므로 T2-1에서 코드 직접 검사가 필요하다.

---

## 작성 프로세스

### 1단계: 코드 및 에셋 기반 자동 결정 항목

아래 항목은 코드/에셋만으로 결정 가능하다:

| 항목 | 결정 방법 |
|------|----------|
| gimmickNumber | eBlockDBGimmick 값 / 100 |
| name_ko | eBlockDBGimmick 주석 |
| blockType | BlockType enum에서 이름 매칭 |
| cellLayerType | BlockType 범위 규칙 적용 |
| clearMissionType | ClearMissionType enum에서 이름 매칭 (없으면 `-`) |
| **maxLevel** | **BlockDataItem 파일 수 카운트** (아래 설명) |
| **childGimmick** | **BlockDataDBSO.asset childId 파싱** (아래 설명) |

**maxLevel 추출 방법 (Unity MCP 불필요):**

```
Assets/Asset Game/Graphics/Resources/Block/Gimmick/BlockDataItem/Gimmick{NNN}_{이름}/
  BlockDataItem_Gimmick{NNN}_01.asset  ← 레벨 1
  BlockDataItem_Gimmick{NNN}_02.asset  ← 레벨 2
  ...
  BlockDataItem_Gimmick{NNN}_{NN}.asset ← 최대 레벨
```

`BlockDataItem_Gimmick*_*.asset` 파일 수 = maxLevel.
단, gimmick059(CruiseTicket)는 파일명에 번호가 없음(`BlockDataItem_Gimmick059.asset`) → maxLevel=1.

**파일 카운트 결과 (코드 분석 완료):**

| gimmickNumber | name_en | maxLevel |
|--------------|---------|---------|
| 001 | Box | 4 |
| 002 | Sand | 2 |
| 003 | IceBox | 11 |
| 004 | JuiceMachine | 2 |
| 005 | BeachBall | 1 |
| 006 | Clam | 3 |
| 007 | Bear | 2 |
| 008 | PuppyStatue | 3 |
| 009 | SandBox | 5 |
| 010 | Chocolat | 1 |
| 011 | CruiseShipStatue | 5 |
| 012 | Octopus | 1 |
| 013 | SnowMan | 2 |
| 014 | Can | 2 |
| 015 | Matryoshka | 3 |
| 016 | Closet | 2 |
| 017 | BowlingPin | 7 |
| 018 | Snow | 1 |
| 019~024 | BalloonBox | 4 |
| 025~029 | ColorBox | 4 |
| 030 | LightBulbBox | 6 |
| 031 | Coin | 1 |
| 032 | RubyBox | 4 |
| 033 | Tile | 1 |
| 034 | PirateRoulette | 8 |
| 035 | SoapBubbles | 2 |
| 036 | Soap | 10 |
| 037,039,041,043,045,047 | RoseBed (화단) | 4 |
| 038,040,042,044,046 | RoseBundle (다발) | 1 |
| 048 | Bubble | 2 |
| 049 | Carpet | 1 |
| 050 | Pool | 1 |
| 051 | BonusSand | 2 |
| 052 | TreasureBox | 2 |
| 053 | CoinPocket | 1 |
| 054 | Accordion | 1 |
| 055 | Pipe | 1 |
| 056 | PicnicBlanket | 1 |
| 057 | IceBomb | 5 |
| 058 | TicketMachine | 2 |
| 059 | CruiseTicket | 1 |
| 060~064 | Wallet | 3 |
| 065~069 | Firecracker | 4 |
| 070 | OctopusJar | 5 |
| 071 | MysticBox | 3 |

**childGimmick 추출 방법:**

`BlockDataDBSO.asset`의 `gimmickData` 배열에서 `childId` 필드를 파싱한다.
childId 인코딩 방식은 기믹 index와 동일: `gimmickNumber * 100 + level`.

**BlockDataDBSO.asset 확인 결과:**

| id (부모 자식 상태) | comment | childId | 해석 |
|--------------------|---------|---------|------|
| 490 | 주스머신90 | 0 | JuiceMachine: 자식 없음 (FlyMissionItem 방식) |
| 990 | 모래성90 | 202 | SandBox → Sand_lv2 생성 |
| 1390 | 눈사람90 | 1801 | SnowMan → Snow_lv1 생성 |
| 1690 | 옷장90 | 0 | Closet: DB에는 자식 없음 (ClothesFly는 코드 단 처리) |

- id의 `90` suffix = `eBlockDBItemLevel.Child = 90` (자식 상태 레벨)
- childId: 0 = 자식 기믹 없음 또는 코드 단에서 별도 처리

**미확인 childId (TicketMachine 등):** BlockDataDBSO.asset에서 gimmick058(5890 id) 항목 추가 확인 필요.

### 2단계: 코드 직접 확인이 필요한 항목

에셋 분석 후 남은 미확인 항목:

| 항목 | 대상 | 확인 방법 |
|------|------|---------|
| missionCountingType | 전체 기믹 | 기믹 클래스의 미션 카운팅 로직 |
| childGimmick (Closet) | gimmick016 | ClosetGimmickBlock.cs: ClothesFly 생성 조건 확인 |
| childGimmick (TicketMachine) | gimmick058 | TicketMachineGimmickBlock.cs: FlyMissionItem vs 보드 생성 확인 |
| mvp 여부 (Wallet) | gimmick060~064 | WalletGimmickBlock.cs: walletBlockInfo 처리 복잡도 확인 |

### 3단계: 동작 설명 작성

코드와 에셋 분석을 기반으로 각 기믹의 동작 방식을 한 문단 이내로 작성한다.

---

## BlockType 매핑 테이블 (코드 분석 결과)

| gimmickNumber | name_en | BlockType 값 | cellLayerType |
|--------------|---------|-------------|--------------|
| 1 | Box | 2200 | Middle |
| 2 | Sand | 1000 | Bottom |
| 3 | IceBox | 2210 | Middle |
| 4 | JuiceMachine | 2220 | Middle |
| 5 | BeachBall | 2230 | Middle |
| 6 | Clam | 2300 | Middle |
| 7 | Bear | 2240 | Middle |
| 8 | PuppyStatue | 2250 | Middle |
| 9 | SandBox | 2260 | Middle |
| 10 | Chocolat | 10000 | Top |
| 11 | CruiseShipStatue | 2270 | Middle |
| 12 | Octopus | 2280 | Middle |
| 13 | SnowMan | 2320 | Middle |
| 14 | Can | 2310 | Middle |
| 15 | Matryoshka | 2290 | Middle |
| 16 | Closet | 2350 | Middle |
| 17 | BowlingPin | 2340 | Middle |
| 18 | Snow | 2330 | Middle |
| 19~24 | BalloonBox (색상별 gimmickNumber, 공통 BlockType) | 2360 | Middle |
| 25~29 | ColorBox (색상별 gimmickNumber, 공통 BlockType) | 2370 | Middle |
| 30 | LightBulbBox | 2380 | Middle |
| 31 | Coin | 2390 | Middle |
| 32 | RubyBox | 2400 | Middle |
| 33 | Tile | 10001 | Top |
| 34 | PirateRoulette | 2410 | Middle |
| 35 | SoapBubbles | 1001 | Bottom |
| 36 | Soap | 100 | Bottom_L1 |
| 37~47 | Rose/Cake 계열 | 2420/2430 | Middle |
| 48 | Bubble | 10002 | Top |
| 49 | Carpet | 1002 | Bottom |
| 50 | Pool | 2440 | Middle |
| 51 | BonusSand | - (BlockType enum 항목 없음. 보너스 스테이지 전용 별도 처리) | - |
| 52 | TreasureBox | 101 | Bottom_L1 |
| 53 | CoinPocket | 102 | Bottom_L1 |
| 54 | Accordion | 2450 | Middle |
| 55 | Pipe | 2460 | Middle |
| 56 | PicnicBlanket | 20000 | Top_L1 |
| 57 | IceBomb | 2480 | Middle |
| 58 | TicketMachine | 2470 | Middle |
| 59 | CruiseTicket | 103 | Bottom_L1 |
| 60~64 | Wallet (색상별 gimmickNumber, 공통 BlockType) | 2490 | Middle |
| 65~69 | Firecracker (색상별 gimmickNumber, 공통 BlockType) | 2500 | Middle |
| 70 | OctopusJar | 2510 | Middle |
| 71 | MysticBox | 2520 | Middle |

---

## GimmickRegistry와의 연계

`gimmick_mapping_table.md` 완성 후 `GimmickRegistry.cs` 구현 시 이 파일을 참조하여
하드코딩 딕셔너리를 초기화한다.

```csharp
// GimmickRegistry 초기화 예시
// gimmick_mapping_table.md 의 데이터를 기반으로 작성
_nameToRef["Sand_lv1"] = new GimmickRef {
    BlockDBType = 3,       // eBlockDBType.Gimmick
    Index = 201,           // gimmickNumber(2) * 100 + level(1)
    LayerType = (int)CellLayerType.Bottom,
};
_nameToClearMission["Sand_lv1"] = ClearMissionType.Gimmick_Sand;
_nameToCountingType["Sand_lv1"] = MissionCountingType.Crack;
```

---

## 개발 프로세스 연계

이 피쳐의 완료 기준이 ai-level-generator의 P0-1 선행 작업 완료 기준과 동일하다.

**완료 기준:**
- `gimmick_mapping_table.md`: 71개 기믹 전체 행 작성 완료, 미확인 항목 없음
- `gimmick_descriptions.md`: MVP 포함 기믹 전체 섹션 상세 작성 완료. MVP 제외 기믹은 제외 표기 및 사유만으로 인정
- GimmickRegistry 구현자가 추가 코드 조회 없이 이 문서만으로 초기화 코드 작성 가능
