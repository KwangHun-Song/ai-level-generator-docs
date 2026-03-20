# 기믹 설명 문서 - 개발 프로세스

## 개요

코드 외 데이터 조사 및 문서 작성 작업이 중심이다.
산출물은 `gimmick_mapping_table.md`와 `gimmick_descriptions.md` 두 파일이다.

에셋 파일(`BlockDataDBSO.asset`, `BlockDataItem_Gimmick*` 파일들)이 YAML 텍스트 형식으로 직접 파싱 가능하여,
**Unity MCP 없이** 대부분의 데이터를 추출할 수 있다.

**추가 참조 자료 (스크린샷 + 맵 JSON):**
- `ScreenShots/Level_N.png`: 레벨 1~300 인게임 스크린샷. `LevelSheet.asset`의 `level:N → mapName:MWAN`에 대응
- `Assets/StreamingAssets/JsonData/MapData/MWAN.json`: 해당 레벨 맵 데이터 (셀 배치, 미션 목록 등)
- 레벨 1-300에서 등장하는 기믹은 9종뿐 (Box, IceBox, BeachBall, Bear, Chocolat, Carpet, Pool, Accordion, TicketMachine)
- `missionList.countingType`은 항상 0으로 저장됨 → **missionCountingType은 코드에서 결정, JSON 활용 불가**
- 스크린샷은 위 9종의 시각적 외형 확인 및 T4-1 설명 작성에 활용 가능

병렬 진행 가능한 태스크는 🔀로 표시한다.

---

## Phase 1: 코드/에셋 기반 자동 결정 항목 추출

### T1-1. gimmick_mapping_table.md 초안 작성

**작업 내용:**

코드 및 에셋 파일만으로 결정 가능한 항목을 채워 테이블 초안을 작성한다.

| 열 | 출처 | 결정 방법 |
|----|------|----------|
| `gimmickNumber` | BlockDataDBSOEnum.cs | eBlockDBGimmick 값 / 100 |
| `name_ko` | BlockDataDBSOEnum.cs | eBlockDBGimmick 주석 |
| `name_en` | Enums.cs BlockType | BlockType enum 이름에서 Gimmick 접미사 제거. 색상 변형 그룹은 공통 이름으로 통합 |
| `blockType` | Enums.cs BlockType | BlockType enum 값 (정수) |
| `cellLayerType` | 범위 규칙 자동 적용 | 0~999=Bottom_L1, 1000~1999=Bottom, 2000~9999=Middle, 10000~19999=Top, 20000+=Top_L1 |
| `clearMissionType` | Enums.cs ClearMissionType | enum 이름 매칭. 없으면 `-` |
| `maxLevel` | BlockDataItem 파일 수 카운트 | Gimmick 폴더별 `BlockDataItem_Gimmick*_*.asset` 파일 수 (design.md 파일 카운트 결과 활용) |
| `childGimmick` (일부) | BlockDataDBSO.asset | childId 필드 파싱. childId 인코딩: `gimmickNumber * 100 + level` |
| `mvp` (Wallet 제외) | MVP 제외 확정 기믹 선처리 | MVP 제외 확정 기믹은 `✗`, 나머지는 `✓` 잠정 표기. Wallet(60~64)은 T2-2 확인 후 확정 |

**에셋 분석 결과 (이미 확인된 childGimmick):**
- SandBox(009): childId=202 → Sand_lv2 생성 ✓
- SnowMan(013): childId=1801 → Snow_lv1 생성 ✓
- JuiceMachine(004): childId=0 → 보드 자식 없음 (FlyMissionItem 방식) ✓
- Closet(016): childId=0 in DB → ClothesFly는 코드 단 처리 (T2-1에서 확인)
- TicketMachine(058): BlockDataDBSO.asset에서 5890 id 항목 추가 확인 필요

**완료 기준:**
- `gimmick_mapping_table.md` 파일 생성, 71개 행 존재
- gimmickNumber, name_ko, name_en, blockType, cellLayerType, clearMissionType, maxLevel 7개 열 완성
- 확인된 childGimmick 항목 반영 (SandBox→Sand_lv2, SnowMan→Snow_lv1, JuiceMachine→`-`)
- gimmick051 BonusSand의 blockType은 `-`, gimmick059 CruiseTicket의 maxLevel은 1
- Firecracker(65~69), MysticBox(71)의 clearMissionType은 `-`
- Wallet(60~64)의 `mvp`는 `?` (T2-2 대기), 나머지 MVP 항목 잠정 표기

---

## Phase 2: 코드 직접 확인 항목

Phase 1 완료 후 진행. T2-1과 T2-2는 🔀 병렬로 진행 가능하다.

### T2-1. missionCountingType 및 미확인 childGimmick 확인 🔀

**작업 내용:**

기믹 클래스 파일을 확인하여 미션 카운팅 방식과 미확인 자식 기믹을 결정한다.

**확인 대상:**
- Closet(016): ClosetGimmickBlock.cs에서 ClothesFly 생성 방식 확인 (보드 생성형 vs 코드 처리)
- TicketMachine(058): TicketMachineGimmickBlock.cs에서 GoldTicket 처리 방식 확인 + BlockDataDBSO.asset id:5890 항목 확인
- 전체 기믹 missionCountingType: 기믹 클래스의 미션 카운팅 필드 확인

**MissionCountingType 기본 판단 기준 (확인 전 추정):**
- 하단 레이어 기믹 (Sand, Clay, Carpet, SoapBubbles): Crack
- 상단 레이어 기믹 (Chocolat, Tile, Bubble): UpperGimmickDestroy
- PicnicBlanket: PaintFloor
- JuiceMachine, TicketMachine 등 FlyMissionItem형: Gather
- 나머지 Middle 기믹 대부분: Gather

**완료 기준:**
- `gimmick_mapping_table.md`의 `missionCountingType`, `childGimmick` 열이 71개 기믹 모두 채워짐
- Closet, TicketMachine childGimmick 처리 방식 확정 후 테이블 반영

---

### T2-2. Wallet MVP 여부 확인 🔀

**작업 내용:**

`WalletGimmickBlock.cs`를 확인하여 `walletBlockInfo` 필드가 단순 구조체인지,
별도 딕셔너리처럼 복잡한 초기화가 필요한지 판단한다.

- 단순 구조체라면 → Wallet MVP 포함 가능 (`mvp=✓`)
- 별도 딕셔너리/복잡 처리라면 → MVP 제외 (`mvp=✗`)

**완료 기준:**
- Wallet(gimmick060~064)의 `mvp` 열 확정

---

## Phase 3: 매핑 테이블 완성

Phase 2 완료 후 진행.

### T3-1. gimmick_mapping_table.md 최종 완성

**작업 내용:**

Phase 1~2에서 수집한 데이터를 통합하여 모든 열을 채운다.

| 열 | Phase 완료 시점 |
|----|---------------|
| gimmickNumber, name_ko, name_en, blockType, cellLayerType, clearMissionType, maxLevel | T1-1 |
| childGimmick (SandBox, SnowMan, JuiceMachine) | T1-1 (에셋 분석 완료) |
| childGimmick (Closet, TicketMachine) | T2-1 |
| missionCountingType | T2-1 |
| mvp (Wallet 제외) | T1-1 (선처리) |
| mvp (Wallet) | T2-2 |

**완료 기준:**
- 71개 기믹 전체 행, 10개 열 모두 채워짐
- `?` 항목 없음
- GimmickRegistry 구현자가 이 파일만 보고 초기화 코드 작성 가능

---

## Phase 4: 동작 설명 작성

Phase 3 완료 후 진행.

### T4-1. gimmick_descriptions.md 작성

**작업 내용:**

design.md의 섹션 포맷에 따라 기믹 동작 설명을 작성한다.

**작성 우선순위:**
1. MVP 포함 기믹 먼저 작성 (GPT 프롬프트에 실제 사용되는 것 우선)
2. MVP 제외 기믹은 "MVP 제외" 표기 및 이유만 기재하고 상세 설명 생략 가능

**스크린샷 참조 (시각 확인 가능한 9종):**
레벨 1-300에 등장하는 기믹은 스크린샷(`ScreenShots/Level_N.png`)으로 외형 확인 가능.
- Box: Level_1, Level_2 등 / IceBox: Level_11~ / Chocolat: Level_21~ (전체 영역 덮는 Top 레이어 확인 가능)
- BeachBall: Level_17~ / Bear: Level_41~ / Carpet: Level_4 (단일 셀 하단 기믹)
- Pool: Level_31~ / Accordion: Level_7~ / TicketMachine: Level_20, 30, 50
나머지 62종은 스크린샷 미포함 → 코드/에셋 분석 기반으로 설명 작성.

**기믹 분류별 설명 패턴:**
- 단순 Gather형 (Box, Bear, IceBox 등 Middle 기믹 대부분): "인접 매치 또는 부스터로 단계별 제거"
- Crack형 (Sand, Clay, Carpet, SoapBubbles): "인접 매치로 파괴. 블록 생성 셀 하단에 위치"
- UpperGimmickDestroy형 (Chocolat, Tile, Bubble): "상단 레이어. 하위 블록이 제거될 때 함께 파괴"
- 자식 기믹 생성형 (SandBox→Sand, SnowMan→Snow): "제거 시 {자식 기믹} 생성"
- FlyMissionItem형 (JuiceMachine, TicketMachine 등): "제거 시 미션 아이템 획득. 보드에 자식 기믹 생성 없음"
- 특수 기믹 (Closet, PicnicBlanket 등): 개별 설명 필요

**완료 기준:**
- MVP 포함 기믹 전체 섹션 작성 완료
- MVP 제외 기믹은 최소 "**MVP 제외**" 및 제외 사유 표기
- 미션 없는 기믹 (Firecracker, MysticBox)은 "미션: 없음 (ClearMissionType 미존재)" 형식으로 표기

---

## 태스크 의존성 요약

```
T1-1 (코드/에셋 기반 초안 - maxLevel/childGimmick 일부 포함)
    │
    ├── T2-1 (missionCountingType, 미확인 childGimmick) 🔀
    └── T2-2 (Wallet MVP 여부) 🔀
              │
            T3-1 (매핑 테이블 완성)
              │
            T4-1 (동작 설명 작성)
```

---

## 태스크 완료 현황

| 태스크 | 설명 | 상태 |
|--------|------|------|
| T1-1 | gimmick_mapping_table.md 초안 (maxLevel + 일부 childGimmick 포함) | 완료 |
| T2-1 | missionCountingType, 미확인 childGimmick 확인 | 완료 |
| T2-2 | Wallet MVP 여부 확인 | 완료 |
| T3-1 | gimmick_mapping_table.md 완성 | 완료 |
| T4-1 | gimmick_descriptions.md 작성 | 완료 |
