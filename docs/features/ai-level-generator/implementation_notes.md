# AI Level Generator - 구현 고려사항 및 선행 작업

## 개요

설계 리뷰 및 코드베이스 분석(Enums.cs, BlockDataDBSOEnum.cs, StageMapData.cs 등)을 통해
파악된 선행 작업과 설계 보완 사항을 정리한다.

---

## 선행 작업 (구현 전 완료 필요)

### 1. 기믹 매핑 테이블 작성 [최우선]

**왜 필요한가:**
GimmickRegistry, LevelConverter, GPT 프롬프트 모두 이 테이블에 의존한다.
이 테이블 없이는 레벨 파일의 정확한 생성/복원이 불가능하다.

**작성해야 할 내용 (기믹별 71개):**

| 항목 | 설명 | 출처 |
|------|------|------|
| gimmickNumber | eBlockDBGimmick / 100 (1~71) | BlockDataDBSOEnum.cs |
| 기믹 이름 (한/영) | 예: Box, Sand, Bear | BlockDataDBSOEnum.cs 주석 |
| BlockType | 예: BoxGimmick=2200, SandGimmick=1000 | Enums.cs BlockType enum |
| CellLayerType | BlockType 범위로 결정됨 (아래 규칙 참조) | Enums.cs CellLayerType enum |
| ClearMissionType | 예: Gimmick_Box=1001, Gimmick_Sand=1002 | Enums.cs ClearMissionType enum |
| MissionCountingType | Gather/Crack/UpperGimmickDestroy/PaintFloor | Enums.cs |
| 자식 기믹 여부 | JuiceMachine→Juice, Closet→ClothesFly 등 | 기믹 클래스 코드 |
| 최대 레벨 수 | 기믹별 단계 수 (eBlockDBItemLevel 참조) | 레벨 파일 분석 |
| 미션 대상 여부 | 미션으로 설정 가능한지 여부 | ClearMissionType 존재 여부 |

**CellLayerType 결정 규칙 (코드에서 확인됨):**
```
BlockType    0 ~   999 → CellLayerType.Bottom_L1 (레이어[1])
BlockType 1000 ~  1999 → CellLayerType.Bottom    (레이어[2])  예: Sand, Clay, Carpet, SoapBubbles
BlockType 2000 ~  9999 → CellLayerType.Middle     (레이어[3])  예: Box, Bear, IceBox 등 대부분
BlockType 10000~ 19999 → CellLayerType.Top        (레이어[4])  예: Chocolat, Tile, Bubble
BlockType 20000+       → CellLayerType.Top_L1     (레이어[5])  예: PicnicBlanket
```

**기믹 인덱스 인코딩 규칙 (코드에서 확인됨):**
```
index = gimmickNumber * 100 + level
예) index=201 → gimmickNumber=2(Sand), level=1
예) index=702 → gimmickNumber=7(Bear),  level=2
예) index=101 → gimmickNumber=1(Box),   level=1
```

**기믹 설명 문서 피쳐와 연계:**
이 매핑 테이블은 별도 피쳐로 진행 예정인 기믹 설명 문서 작업과 동일 범위다.
기믹 설명 문서 피쳐를 먼저 진행하거나 병행하여 이 테이블을 완성하는 것을 권장한다.
완성된 매핑 테이블은 GimmickRegistry의 초기화 데이터로 직접 사용된다.

---

### 2. startCellInfoList 구조 파악

**왜 필요한가:**
`MapData.startCellInfoList`는 게임 중 새 블록이 생성되는 셀의 확률과 색상을 정의한다.
이것이 잘못 설정되면 레벨 진행이 불가하거나 블록이 생성되지 않는다.

**확인된 구조 (StartCellInfo.cs):**
```csharp
public class StartCellInfo
{
    public bool IsOn;                        // 활성 여부
    public float ProbabilityValue;           // 블록 생성 확률
    public BlockColorType BlockColorType;    // 블록 색상 타입
    public BoardCreateBlockInfo CreateBoardBlockInfo; // 추가 생성 정보
}
```

**확인해야 할 사항:**
- 기존 레벨 JSON에서 `startCellInfoList` 항목과 `isCreateBlock=true` 셀의 실제 대응 관계
- `ProbabilityValue`의 일반적인 기본값 (대부분의 레벨에서 동일한 값인지)
- `BlockColorType`이 셀별로 다른지, 레벨 전체에서 동일한지
- `ToMapData` 변환 시: isCreateBlock 셀에서 startCellInfoList를 자동 생성할 수 있는지, 아니면 기존 레벨 값을 복사해야 하는지

**조사 방법:** 기존 레벨 JSON 3~5개를 열어 `startCellInfoList` 배열과 cells의 `isCreateBlock` 셀을 비교 분석

---

### 3. 레벨 스크린샷 일괄 생성

**왜 필요한가:**
GPT 프롬프트에 샘플 레벨의 스크린샷을 함께 전달하면 AI가 공간적 패턴과 기믹 배치를 시각적으로 이해한다.
기존 배치 스크린샷 툴이 이미 존재하므로 실행만 하면 된다.

**작업 내용:**
- 기존 배치 스크린샷 툴로 전체 레벨 스크린샷 생성
- 저장 위치: GPTLevelGenerator에서 참조 가능한 경로에 `{mapName}.png` 형식으로 저장
- 기믹 설명 문서와 함께 AI 참고 자료로 활용

---

## 현재 설계의 보완 필요 사항

### 1. GimmickRegistry — 매핑 항목 3개 추가 필요

현재 설계에는 "기믹명 ↔ 숫자코드" 매핑만 있으나 다음이 추가로 필요하다:

```csharp
public class GimmickRegistry
{
    // 기존 설계에 있는 것
    string GetName(int blockDBType, int index);
    GimmickRef GetRef(string name);

    // 추가 필요
    ClearMissionType GetClearMissionType(string gimmickName);   // 미션 목록 생성용
    MissionCountingType GetMissionCountingType(string name);    // MissionInfo 구성용
    int GetCellLayerType(string gimmickName);                   // ToMapData 레이어 배치용
    // (GetSpawnedGimmick은 기존 GetChildGimmick과 동일)
}
```

---

### 2. LevelConverter.ToMapData — 미처리 항목

`AILevelSpec → MapData` 변환 시 현재 설계에서 처리되지 않은 필드:

| 필드 | 처리 방법 (제안) |
|------|----------------|
| `startCellInfoList` | isCreateBlock=true 셀에서 자동 생성. 기본값(ProbabilityValue, BlockColorType)은 기존 레벨 분석 후 결정 |
| `missionList[].type` | GimmickRegistry.GetClearMissionType()으로 변환 |
| `missionList[].countingType` | GimmickRegistry.GetMissionCountingType()으로 변환 |
| `missionList[].upperBlockType` | 자식 기믹의 경우 부모 BlockType 설정 필요 |
| `readyBlockList` | MVP에서는 빈 리스트로 처리 (기존 레벨 분석 후 재검토) |
| `gimmickCreateBoosterInfoList` | MVP에서는 빈 리스트로 처리 |

---

### 3. LevelValidator — 신규 컴포넌트 추가 필요

현재 설계에 완전히 누락되어 있다. GPT 재시도 로직이 JSON 파싱 오류만 감지하고,
논리적 오류(클리어 불가 레벨 등)는 통과시킨다.

**최소 검증 항목:**

```csharp
public class LevelValidator
{
    public ValidationResult Validate(AILevelSpec spec, LayoutData layout)
    {
        // 필수 검증
        CheckGimmicksOnGroundOnly()       // isGround=false 셀에 기믹 배치 여부
        CheckMissionCount()               // 미션 수 1~4개
        CheckMissionGimmickExists()       // 미션 기믹이 실제 배치되어 있는지
        CheckMissionCountMatchesPlaced()  // 미션 수량 <= 배치된 기믹 수량
        CheckMoveCount()                  // limitCount > 0
        CheckLayoutSize()                 // totalColumn, totalRow가 레이아웃과 일치
    }
}
```

GPT 재시도 흐름에 통합:
```
GPT 응답 수신
  → JSON 파싱 시도 (실패 시 재시도)
  → AILevelSpec 스키마 검증 (실패 시 재시도)
  → LevelValidator 검증 (실패 시 재시도, 에러 내용 다음 프롬프트에 포함)
  → 통과 시 LevelConverter.ToMapData → 파일 저장
```

---

### 4. GPTLevelGenerator — Vision API 지원 추가

샘플 레벨 스크린샷이 존재하는 경우 이미지를 함께 전달하면 생성 품질이 크게 향상된다.

**동작 방식:**
- 샘플 레벨의 `{mapName}.png`가 존재하면 → 이미지 + AILevelSpec JSON 쌍으로 전달
- 스크린샷이 없으면 → AILevelSpec JSON만 전달 (graceful fallback)

**토큰 비용 비교:**

| 방식 | 샘플 3개 기준 토큰 |
|------|-----------------|
| 원본 MapData JSON | ~90,000 토큰 |
| AILevelSpec JSON만 | ~4,500 토큰 |
| AILevelSpec JSON + 이미지 3장 | ~10,500 토큰 |

이미지 포함 시 약 6,000 토큰 추가되지만 공간 패턴 이해도가 크게 향상된다.

**프롬프트 메시지 구성 변경:**
```
[user 메시지]
샘플 레벨 1:
  content[0]: image_url → {mapName1}.png
  content[1]: text → AILevelSpec JSON (ME153)

샘플 레벨 2:
  content[0]: image_url → {mapName2}.png
  content[1]: text → AILevelSpec JSON (ME160)
```

---

### 5. LevelReloader — Play Mode 조건 명시 필요

`GoLevelAsync`는 인게임 씬의 살아있는 컴포넌트(`ContentsPart`, `Dispatcher` 등)에 의존한다.
Play Mode가 아닌 상태에서 호출하면 NullReferenceException이 발생한다.

**에디터 Window에서 처리:**
```csharp
// 인게임 리로드 버튼 활성화 조건
bool canReload = Application.isPlaying                          // Play Mode
              && 비라이브 서버                                  // 기존 GoLevelAsync 정책
              && lastGeneratedLevelNumber > 0;                  // 생성된 레벨이 있을 때
```

---

### 4. MapData JSON 원본 포맷 참조

`LevelConverter.ToAISpec()` / `ToMapData()` 구현 시 참조. 실제 JSON 파싱 결과 기준.

#### 최상위 필드

```json
{
  "mapDataVersion": 1,
  "stageName": "MWA1",
  "stageType": 0,
  "mapPlayType": 0,
  "limitCount": 30,
  "totalColumn": 9,
  "totalRow": 12,
  "fowardIndex": null,
  "readyBoardTotalColumn": 0,
  "readyBoardTotalRow": 0,
  "boosterCreateLimitedTurn": 0
}
```

| 필드 | 설명 | LevelConverter 처리 |
|------|------|-------------------|
| `stageName` | 맵 이름 (예: MWA1) | mapName 파라미터로 직접 설정 |
| `limitCount` | 무브 수 | AILevelSpec.moveCount와 1:1 대응 |
| `totalColumn` / `totalRow` | 보드 크기 | AILevelSpec.column/row와 1:1 대응 |
| `readyBoard*` | 레디 보드 크기 | MVP: 0으로 고정 |
| `stageType`, `mapPlayType` | 스테이지/플레이 타입 | MVP: 0으로 고정 |

#### missionList

```json
"missionList": [
  {"countingType": 0, "upperBlockType": 0, "type": 1001, "value": 16}
]
```

| 필드 | 설명 | LevelConverter 처리 |
|------|------|-------------------|
| `type` | ClearMissionType 정수값 (1001 = Gimmick_Box) | `GimmickRegistry.GetClearMissionType(name)` |
| `value` | 목표 수량 | AIMissionSpec.count와 1:1 대응 |
| `countingType` | **항상 0으로 저장** (실제값은 코드에서 결정) | `GimmickRegistry.GetMissionCountingType(name)` |
| `upperBlockType` | 자식 기믹의 경우 부모 BlockType. 대부분 0 | MVP: 0으로 고정 |

#### startCellInfoList

**중요**: 셀별 설정이 아닌 **색상별 전역 설정**이다. 보드 전체에서 어느 색상 블록이 몇 % 확률로 생성될지를 결정한다.

```json
"startCellInfoList": [
  {"CreateBoardBlockInfo": null, "IsOn": true,  "ProbabilityValue": 25, "BlockColorType": 1},
  {"CreateBoardBlockInfo": null, "IsOn": true,  "ProbabilityValue": 25, "BlockColorType": 2},
  {"CreateBoardBlockInfo": null, "IsOn": true,  "ProbabilityValue": 25, "BlockColorType": 4},
  {"CreateBoardBlockInfo": null, "IsOn": true,  "ProbabilityValue": 25, "BlockColorType": 8},
  {"CreateBoardBlockInfo": null, "IsOn": false, "ProbabilityValue": 0,  "BlockColorType": 16}
]
```

| 필드 | 설명 |
|------|------|
| `BlockColorType` | 1=Red, 2=Yellow, 4=Green, 8=Blue, 16=Violet (비트플래그) |
| `ProbabilityValue` | 생성 비율. 4색 기준 각 25 (합산 100) |
| `IsOn` | 해당 색상 활성 여부 |
| `CreateBoardBlockInfo` | null (기본값, 특수 경우에만 사용) |

`ToMapData()` 처리 방침: 기존 레벨의 startCellInfoList를 그대로 복사하거나, 4색 균등(각 25) 기본값 적용.

#### cells[row][col]

2D 배열. `cells[row][col]` 접근.

```json
{
  "index": [2, 5],
  "isGround": true,
  "isCreateBlock": false,
  "isGoal": false,
  "isPath": false,
  "isBlockGenerator": false,
  "isSwitch": false,
  "flowFlag": 14,
  "blockDataItemRefs": [ ... ],
  "blockGeneratorKey": 0,
  "lightBulbBoxBlockColorType": 0,
  "cakeBlockKey": 0,
  "picnicBlanketKey": 0,
  "isStringedLightBulbGroupAlive": 0,
  "fireCrackerKey": 0
}
```

| 필드 | 설명 | AILevelSpec 대응 |
|------|------|----------------|
| `isGround` | 기믹/블록 배치 가능 셀 | layout "G" |
| `isCreateBlock` | 블록 생성 셀 (블록이 낙하 시작하는 셀) | layout "C" |
| `isGoal` | 목표 셀 (일부 레벨 타입) | - |
| `isPath` | 통과 가능 셀 (구슬 경로 등) | layout "P" |
| `isBlockGenerator` | 블록 생성기 기믹 셀 | layout "B" |
| `cakeBlockKey` / `picnicBlanketKey` / `fireCrackerKey` | MVP 제외 기믹 딕셔너리 키 | MVP: 0 |

#### blockDataItemRefs (7개 레이어)

셀당 7개 레이어 슬롯. `type=-1`이면 빈 레이어.

```json
"blockDataItemRefs": [
  {"type": 0,  "index": 10002, "groupIndex": 0},  // 레이어[0]
  {"type": -1, "index": 0,     "groupIndex": 0},  // 레이어[1] 빈
  {"type": -1, "index": 0,     "groupIndex": 0},  // 레이어[2] 빈
  {"type": 3,  "index": 101,   "groupIndex": 0},  // 레이어[3] → Gimmick, Box_lv1
  {"type": -1, "index": 0,     "groupIndex": 0},  // 레이어[4] 빈
  {"type": -1, "index": 0,     "groupIndex": 0},  // 레이어[5] 빈
  {"type": -1, "index": 0,     "groupIndex": 0}   // 레이어[6] 빈
]
```

| 필드 | 값 | 의미 |
|------|-----|------|
| `type` | -1 | 빈 레이어 |
| `type` | 0 | 일반 블록 (eBlockDBType.Normal) |
| `type` | 3 | 기믹 (eBlockDBType.Gimmick) |
| `index` | type=3일 때 `gimmickNumber*100+level` | 예: 101=Box_lv1, 201=Sand_lv1 |
| `groupIndex` | 그룹 기믹의 그룹 내 순서 | 단일 기믹: 0 |

레이어 슬롯 배열 인덱스와 CellLayerType 매핑은 `CellLayerType` enum 값 기준 (추가 확인 필요).

#### 특수 딕셔너리 필드 (MVP 제외 기믹)

```json
"cakeBlockInfoDic": {},
"picnicBlanketDic": {},
"fireCrackerDic": {},
"walletBlockInfo": {"Count": 0},
"lightBulbBoxUseColors": 15,
"gimmickCreateBoosterInfoList": [
  {"IsOn": false, "ProbabilityValue": 0, "BlockType": 2001},
  ...
  {"IsOn": true, "ProbabilityValue": 100, "BlockType": 2007}
]
```

MVP에서는 모두 기본값(빈 딕셔너리, Count=0)으로 고정. `gimmickCreateBoosterInfoList`는 부스터 랜덤 생성 설정으로 기존 레벨 값 복사 권장.

---

## 설계 문서 반영 현황

| 보완 항목 | 상태 |
|----------|------|
| GimmickRegistry 3개 매핑 추가 | design.md 업데이트 완료 |
| LevelConverter startCellInfoList 처리 | design.md 업데이트 완료 |
| LevelConverter missionList 변환 | design.md 업데이트 완료 |
| LevelValidator 신규 컴포넌트 | design.md 업데이트 완료 |
| GPTLevelGenerator Vision 지원 | design.md 업데이트 완료 |
| LevelReloader Play Mode 조건 | design.md 업데이트 완료 |
| 기믹 매핑 테이블 선행 작업 | 본 문서에 기록 |
| startCellInfoList 구조 파악 | 본 문서에 기록 |
| 레벨 스크린샷 일괄 생성 | 기존 툴 활용 (실행 필요) |
