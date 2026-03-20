# 기믹 동작 설명

GPT 프롬프트 생성을 위한 기믹별 동작 설명 문서.
`gimmick_mapping_table.md`의 데이터를 기반으로 각 기믹의 제거 조건과 미션 방식을 기술한다.

**표기 규칙:**
- `Crack`: 인접 매치 또는 부스터로 파괴될 때 미션 카운트
- `Gather`: 제거 시 미션 카운트 (FlyMissionItem형 포함)
- `UpperGimmickDestroy`: 상단 블록/기믹이 제거될 때 카운트 및 하단 레이어 단계 해제
- `PaintFloor`: 해당 셀에 색칠 완료 시 카운트

---

## MVP 포함 기믹

### Box (택배상자)
- **번호**: 001 | **레이어**: Middle | **최대 레벨**: 4
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_Box (Crack)
- **특이사항**: 없음

### Sand (모래)
- **번호**: 002 | **레이어**: Bottom | **최대 레벨**: 2
- **제거 조건**: 블록이 배치된 셀 하단에 위치. 인접 매치로 단계별 파괴
- **미션**: Gimmick_Sand (Crack)
- **특이사항**: 없음

### IceBox (아이스박스)
- **번호**: 003 | **레이어**: Middle | **최대 레벨**: 11
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_IceBox (Crack)
- **특이사항**: 없음

### JuiceMachine (주스머신)
- **번호**: 004 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_Juice (Gather)
- **특이사항**: 제거 시 미션 아이템(주스)이 카운터로 날아감. 보드에 자식 기믹 생성 없음 (FlyMissionItem)

### BeachBall (고무공)
- **번호**: 005 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 파괴
- **미션**: Gimmick_BeachBall (Crack)
- **특이사항**: 없음

### Clam (보석함/조개)
- **번호**: 006 | **레이어**: Middle | **최대 레벨**: 3
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_Clam (Crack)
- **특이사항**: 없음

### Bear (곰인형)
- **번호**: 007 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_Bear (Gather)
- **특이사항**: 없음

### PuppyStatue (강아지석상)
- **번호**: 008 | **레이어**: Middle | **최대 레벨**: 3
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_PuppyStatue (Crack)
- **특이사항**: 없음

### SandBox (모래성)
- **번호**: 009 | **레이어**: Middle | **최대 레벨**: 5
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_SandBox (Crack)
- **특이사항**: 최종 단계 파괴 시 Sand_lv2를 보드에 생성 (childGimmick). Sand 미션을 함께 설정할 경우 초기 배치 Sand 수 + 스폰 수량 합산 필요

### Chocolat (쇼콜라)
- **번호**: 010 | **레이어**: Top | **최대 레벨**: 1
- **제거 조건**: 셀 최상단 레이어. 해당 셀의 블록이 인접 매치로 제거될 때 함께 파괴
- **미션**: Gimmick_Chocolat (Crack)
- **특이사항**: 없음

### CruiseShipStatue (크루즈동상)
- **번호**: 011 | **레이어**: Middle | **최대 레벨**: 5
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_CruiseShipStatue (Gather)
- **특이사항**: 없음

### Octopus (문어)
- **번호**: 012 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 제거
- **미션**: Gimmick_Octopus (Gather)
- **특이사항**: OctopusJar(070) 파괴 시 보드에 생성되는 자식 기믹이기도 함

### SnowMan (눈사람)
- **번호**: 013 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_SnowMan (Crack)
- **특이사항**: 최종 단계 파괴 시 Snow_lv1을 보드에 생성 (childGimmick). Snow 미션을 함께 설정할 경우 초기 배치 Snow 수 + 스폰 수량 합산 필요

### Can (간식캔)
- **번호**: 014 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_Emerald (Crack)
- **특이사항**: clearMissionType이 Gimmick_Emerald로 등록됨 (에셋명과 현재 기믹 명칭 불일치)

### Matryoshka (산양조각상)
- **번호**: 015 | **레이어**: Middle | **최대 레벨**: 3
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_Matryoshka (Crack)
- **특이사항**: 없음

### Closet (옷장)
- **번호**: 016 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_ClothesFly (Gather)
- **특이사항**: 제거 시 미션 아이템(옷)이 카운터로 날아감. ClothesFly는 코드 단 연출 처리만, 보드 자식 기믹 없음 (FlyMissionItem). Closet 파괴 1회 = Gimmick_ClothesFly 카운트 1 증가

### BowlingPin (볼링핀)
- **번호**: 017 | **레이어**: Middle | **최대 레벨**: 7
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_BowlingPin (Crack)
- **특이사항**: 없음

### Snow (눈)
- **번호**: 018 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 파괴
- **미션**: Gimmick_Snow (Crack)
- **특이사항**: 독립 배치 가능. SnowMan(013) 파괴 시 보드에 Snow_lv1으로 생성되기도 함

### BalloonBox (풍선)
- **번호**: 019-024 (빨간/노란/초록/파란/분홍/혼합) | **레이어**: Middle | **최대 레벨**: 4
- **제거 조건**: Red/Yellow/Green/Blue 색상 블록 매치 또는 부스터로 단계별 파괴. Violet(분홍) 블록 매치로는 파괴 불가 (DamageType=ColorSplash)
- **미션**: Gimmick_BalloonBox (Crack)
- **특이사항**: 6가지 색상 변형 (gimmick019~024). 동일 BlockType(2360), 공통 clearMissionType 공유. 레벨 생성 시 보드의 색상 블록 구성 고려 필요

### ColorBox (색상 택배상자)
- **번호**: 025-029 (빨간/노란/초록/파란/분홍) | **레이어**: Middle | **최대 레벨**: 4
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_ColorBox (Crack)
- **특이사항**: 5가지 색상 변형 (gimmick025~029). 동일 BlockType(2370), 공통 clearMissionType 공유

### LightBulbBox (전구박스)
- **번호**: 030 | **레이어**: Middle | **최대 레벨**: 6
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_LightBlubBox (Crack)
- **특이사항**: clearMissionType enum 이름이 `Gimmick_LightBlubBox` (LightBulb → LightBlub 오타). GimmickRegistry 초기화 시 이 오타 그대로 사용해야 정상 동작

### Coin (동전)
- **번호**: 031 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 제거
- **미션**: Gimmick_Coin (Gather)
- **특이사항**: 없음

### RubyBox (보석함/루비)
- **번호**: 032 | **레이어**: Middle | **최대 레벨**: 4
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_RubyBox (Gather)
- **특이사항**: 없음

### Tile (기와)
- **번호**: 033 | **레이어**: Top | **최대 레벨**: 1
- **제거 조건**: 셀 최상단 레이어. 해당 셀의 블록이 인접 매치로 제거될 때 함께 파괴
- **미션**: Gimmick_Tile (Crack)
- **특이사항**: 없음

### PirateRoulette (해적 룰렛)
- **번호**: 034 | **레이어**: Middle | **최대 레벨**: 8
- **제거 조건**: Red/Yellow/Green/Blue 색상 블록 매치 또는 부스터로 단계별 파괴. Violet 블록 매치로는 파괴 불가 (DamageType=ColorSplash)
- **미션**: Gimmick_PirateRoulette (Crack)
- **특이사항**: BalloonBox와 동일한 ColorSplash 규칙 적용. 레벨 생성 시 보드 색상 구성 고려 필요

### SoapBubbles (비누거품)
- **번호**: 035 | **레이어**: Bottom | **최대 레벨**: 2
- **제거 조건**: 블록이 배치된 셀 하단에 위치. 인접 매치로 단계별 파괴
- **미션**: 없음 (ClearMissionType 미등록, 미션 목표로 설정 불가)
- **특이사항**: 레벨 배치는 가능하나 미션 카운트 불가. 장애물 역할만 수행. `GimmickRegistry.IsMissionTarget("SoapBubbles_lv1")` → false

### Soap (비누)
- **번호**: 036 | **레이어**: Bottom_L1 | **최대 레벨**: 10
- **제거 조건**: 블록 생성 셀 최하단 레이어. 상단 블록/기믹이 제거될 때 카운트 및 단계 해제
- **미션**: Gimmick_Soap (UpperGimmickDestroy)
- **특이사항**: 없음

### Bubble (버블)
- **번호**: 048 | **레이어**: Top | **최대 레벨**: 2
- **제거 조건**: 셀 최상단 레이어. 해당 셀의 블록이 인접 매치로 제거될 때 함께 파괴
- **미션**: Gimmick_Bubble (Crack)
- **특이사항**: 없음

### Carpet (카펫)
- **번호**: 049 | **레이어**: Bottom | **최대 레벨**: 1
- **제거 조건**: 블록이 배치된 셀 하단에 위치. 인접 매치 발생 시 해당 셀에 색칠
- **미션**: Gimmick_Carpet (PaintFloor)
- **특이사항**: 파괴 개념이 아닌 바닥 페인팅 방식. 지정된 모든 셀에 색칠 완료 시 미션 클리어. 미션 value(count)는 색칠해야 할 셀 수 = 배치된 Carpet 수 (일반 기믹의 파괴 개수와 의미 동일)

### Pool (수영장)
- **번호**: 050 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 파괴
- **미션**: Gimmick_Pool (Crack)
- **특이사항**: 없음

### TreasureBox (보너스 상자)
- **번호**: 052 | **레이어**: Bottom_L1 | **최대 레벨**: 2
- **제거 조건**: 블록 생성 셀 최하단 레이어. 상단 블록/기믹이 제거될 때 카운트 및 단계 해제
- **미션**: Gimmick_Treasure (UpperGimmickDestroy)
- **특이사항**: 없음

### CoinPocket (코인 주머니)
- **번호**: 053 | **레이어**: Bottom_L1 | **최대 레벨**: 1
- **제거 조건**: 블록 생성 셀 최하단 레이어. 인접 매치로 파괴
- **미션**: Gimmick_CoinPocket (Crack)
- **특이사항**: 없음

### Accordion (아코디언)
- **번호**: 054 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 파괴
- **미션**: Gimmick_Accordion (Crack)
- **특이사항**: 그룹 기믹 (LinkedGroupGimmickBlock). 인접 복수 셀에 방향성(수평/수직)으로 연결 배치. 단일 셀 배치 불가

### Pipe (닻/파이프)
- **번호**: 055 | **레이어**: Middle | **최대 레벨**: 1
- **제거 조건**: 인접한 매치 또는 부스터로 파괴
- **미션**: Gimmick_Pipe (Crack)
- **특이사항**: 그룹 기믹 (LinkedGroupGimmickBlock). Accordion과 동일한 연결형 멀티셀 배치 구조. 단일 셀 배치 불가

### IceBomb (얼음폭탄)
- **번호**: 057 | **레이어**: Middle | **최대 레벨**: 5
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_IceBomb (Crack)
- **특이사항**: 그룹 기믹 (IndividualGroupGimmickBlock). 인접 복수 셀에 걸쳐 배치되며 각 셀이 독립적으로 상태(eBlockGroupStateType)를 가짐. 단일 셀 배치 불가

### TicketMachine (티켓머신)
- **번호**: 058 | **레이어**: Middle | **최대 레벨**: 2
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 제거
- **미션**: Gimmick_GoldTicket (Gather)
- **특이사항**: 제거 시 미션 아이템(골드티켓)이 카운터로 날아감. 보드에 자식 기믹 생성 없음 (FlyMissionItem)

### CruiseTicket (크루즈티켓)
- **번호**: 059 | **레이어**: Bottom_L1 | **최대 레벨**: 1
- **제거 조건**: 블록 생성 셀 최하단 레이어. 인접 매치로 파괴
- **미션**: Gimmick_CruiseTicket (Crack)
- **특이사항**: 없음

### OctopusJar (문어항아리)
- **번호**: 070 | **레이어**: Middle | **최대 레벨**: 5
- **제거 조건**: 인접한 매치 또는 부스터로 단계별 파괴
- **미션**: Gimmick_OctopusJar — **미션 목표 설정 불가** (clearMissionType 존재하나 MissionData.asset 미등록으로 missionCountingType=None, 카운트 불가)
- **특이사항**: 최종 단계 파괴 시 Octopus_lv1을 보드에 생성 (childGimmick). Octopus 미션을 함께 설정할 경우 초기 배치 Octopus 수 + 스폰 수량 합산 필요. `GimmickRegistry.IsMissionTarget("OctopusJar_lv1")` → false

---

## MVP 제외 기믹

### RoseBed / RoseBundle (장미화단 / 장미다발)
- **번호**: 037-047 (색상별 화단 6종 + 다발 5종) | **레이어**: Middle | **최대 레벨**: 4(화단) / 1(다발)
- **MVP**: 제외 — `cakeBlockInfoDic` 별도 딕셔너리 처리 필요
- **미션**: Gimmick_Cake / Gimmick_CakePiece (각각 Crack / Gather)
- **특이사항**: 화단(RoseBed)이 파괴되면 다발(RoseBundle)로 변환되는 구조

### BonusSand (보너스 흙)
- **번호**: 051 | **레이어**: - | **최대 레벨**: 2
- **MVP**: 제외 — 보너스 스테이지 전용. BlockType enum 항목 없음, 일반 레벨 배치 불가
- **미션**: 없음

### PicnicBlanket (돗자리)
- **번호**: 056 | **레이어**: Top_L1 | **최대 레벨**: 1
- **MVP**: 제외 — `picnicBlanketDic` 별도 딕셔너리 처리 필요. MissionData.asset 미등록
- **미션**: Gimmick_PicnicBlanket (countingType 없음)

### Wallet (지갑)
- **번호**: 060-064 (빨간/노란/초록/파란/분홍) | **레이어**: Middle | **최대 레벨**: 3
- **MVP**: 제외 — `GetClearMissionType()`이 Gimmick_Wallet 대신 Block_Color(색상 블록 타입) 반환. `walletNormalCount`·`isWalletCreate` 별도 상태 관리 필요
- **미션**: Gimmick_Wallet (clearMissionType 등록됨, 실제로는 미사용)

### Firecracker (폭죽)
- **번호**: 065-069 (빨간/노란/초록/파란/분홍) | **레이어**: Middle | **최대 레벨**: 4
- **MVP**: 제외 — `fireCrackerDic` 별도 딕셔너리 처리 필요. ClearMissionType 미존재
- **미션**: 없음 (ClearMissionType 미존재, 미션 목표로 설정 불가)

### MysticBox (마법상자)
- **번호**: 071 | **레이어**: Middle | **최대 레벨**: 3
- **MVP**: 제외 — ClearMissionType 미존재
- **미션**: 없음 (ClearMissionType 미존재, 미션 목표로 설정 불가)
