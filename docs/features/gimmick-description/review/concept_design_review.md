# 기믹 설명 문서 - 컨셉 & 설계 리뷰

리뷰 일자: 2026-03-05
검토 파일: concept.md, design.md
코드 검증: BlockDataDBSOEnum.cs, Enums.cs, GimmickBlock.cs, BoxGimmickBlock.cs,
           JuiceMachineGimmickBlock.cs, ClosetGimmickBlock.cs, StageMapData.cs

---

## 종합 평가

문서 구조와 목적이 명확하다. design.md의 BlockType 매핑 테이블은 실제 코드(Enums.cs)와 대조해본
결과 대부분 정확하다. 다만 코드 분석 중 설계 문서에 반영되지 않은 중요한 사실이 몇 가지 발견되었으며,
이를 반영하지 않으면 GimmickRegistry 초기화 시 오류가 발생할 수 있다.

---

## 긍정적인 점

- **2개 산출물 분리가 적절**: mapping_table(코드 데이터)과 descriptions(GPT용 설명)를 분리하여
  용도에 맞게 관리하는 구조가 명확하다.
- **작성 프로세스 3단계가 실용적**: 자동 결정 → 코드 확인 → 설명 작성 순서로 인력 낭비를 최소화한다.
- **BlockType 매핑 테이블이 대부분 정확**: Enums.cs와 대조 결과 gimmick001~071의 BlockType 값이
  실제 코드와 일치한다.
- **CellLayerType 결정 규칙 정확**: Enums.cs의 BlockType 범위(0/1000/2000/10000/20000)와
  CellLayerType 매핑이 코드 주석과 일치한다.
- **MVP 제외 기준(별도 딕셔너리) 근거 있음**: StageMapData.cs 확인 결과 `cakeBlockInfoDic`,
  `picnicBlanketDic`, `fireCrackerDic` 세 개가 실제 존재하므로 해당 기믹의 MVP 제외 판단이 타당하다.
- **ai-level-generator P0-1 선행 작업과 연계**: 완료 기준이 명확하고 GimmickRegistry 초기화 코드
  예시까지 제공하여 구현자 입장에서 바로 활용 가능하다.

---

## 설계 오류 및 누락 (코드 검증 결과)

### E-1. Gimmick_Firecracker, Gimmick_MysticBox가 ClearMissionType에 없음 [중요]

**발견 내용:**

Enums.cs의 ClearMissionType enum을 전수 확인한 결과 아래 두 기믹에 대응하는 값이 없다:

| 기믹 | gimmickNumber | BlockType | ClearMissionType |
|------|--------------|-----------|-----------------|
| Firecracker (빨/노/초/파/분홍 폭죽) | 65~69 | 2500 | **없음** |
| MysticBox (마법상자) | 71 | 2520 | **없음** |

이 두 기믹은 미션 목표로 설정할 수 없다. mapping_table의 `clearMissionType` 열에 `-`로,
`mvp` 열에 `✗`로 표기해야 한다.

**ClearMissionType 마지막 항목 (참고):**
```
Gimmick_Wallet = 1060,
Gimmick_OctopusJar = 1070,
// Gimmick_Firecracker → 없음
// Gimmick_MysticBox → 없음
Max
```

---

### E-2. gimmick051 (BonusSand)의 BlockType이 BlockType enum에 없음 [중요]

**발견 내용:**

design.md의 BlockType 매핑 테이블에 gimmick051은 `-`로 표기되어 있으나 그 이유가 설명되어 있지 않다.
Enums.cs의 BlockType enum에 BonusSandGimmick에 해당하는 항목이 없다.

보너스 스테이지 기믹(gimmick051)은 별도 BlockType 없이 별도 처리될 가능성이 있으므로
mapping_table에 "보너스 스테이지 전용, 별도 처리" 주석이 필요하다.

gimmick052(TreasureBox=101)와 gimmick053(CoinPocket=102)은 BlockType이 확인되므로
보너스 스테이지임에도 불구하고 매핑 가능하다.

---

### E-3. JuiceMachine의 "자식 기믹" 개념이 실제 코드와 다름 [중요]

**발견 내용:**

design.md는 `JuiceMachine → JuiceGimmick (2221) 생성`이라고 설명하고 있으나,
`JuiceMachineGimmickBlock.cs` 코드를 확인한 결과 JuiceMachine은 보드 위에 JuiceGimmick 블록을
새로 생성하는 것이 아니라 `FlyMissionItem(this, 1)`을 호출하여 미션 아이템을 날린다.

즉, JuiceMachine은 "자식 기믹을 보드에 생성"하는 기믹이 아니라 "미션 아이템을 획득"하는 기믹이다.

- ClearMissionType.Gimmick_Juice = 1004 가 JuiceMachine 자체의 미션 타입
- JuiceGimmick(2221)은 BlockType enum에는 존재하나 독립적으로 배치되는 기믹이 아닐 수 있음

**결론**: mapping_table의 `childGimmick` 열에서 JuiceMachine의 자식 기믹을 `-`로 처리하거나,
"미션 획득형(FlyMissionItem)"으로 별도 표기할 것을 권장한다.
TicketMachine(gimmick058)도 동일한 패턴인지 추가 확인이 필요하다.

---

### E-4. Wallet(gimmick060~064)의 특수 딕셔너리 누락 [보통]

**발견 내용:**

StageMapData.cs에 `walletBlockInfo`라는 별도 필드가 존재한다:

```csharp
public WalletBlockInfo walletBlockInfo;
```

design.md의 MVP 제외 기준에는 cakeBlockInfoDic, picnicBlanketDic, fireCrackerDic 세 가지만
언급되어 있고 Wallet은 포함되어 있지 않다. `walletBlockInfo`가 단순 구조체인지 복잡한 처리가
필요한지에 따라 Wallet(gimmick060~064)도 MVP 제외 대상이 될 수 있다.

**권장**: WalletGimmickBlock.cs를 확인하여 별도 딕셔너리/특수 처리 여부를 결정하고
mapping_table에 반영해야 한다.

---

## 구현 가능성 평가

### 1단계: 코드 기반 데이터 추출 — 가능성 높음 ✓

| 항목 | 결론 |
|------|------|
| gimmickNumber | eBlockDBGimmick 값/100으로 기계적 계산 가능 |
| name_ko | eBlockDBGimmick 주석에서 직접 추출 가능 |
| blockType | BlockType enum 이름 매칭으로 가능 (gimmick051 제외) |
| cellLayerType | BlockType 범위 규칙으로 자동 결정 가능 |
| clearMissionType | ClearMissionType enum 이름 매칭으로 가능 (Firecracker/MysticBox는 없음 확인) |

총 71개 기믹 중 약 60개는 코드만으로 5개 열 모두 채울 수 있다.

### 2단계: 코드 확인 필요 항목 — 가능성 보통 (공수 주의)

| 항목 | 현황 | 위험 |
|------|------|------|
| maxLevel | BlockDataDB ScriptableObject에 저장 → 에디터에서 확인 필요 | 중간: SO 파일을 직접 열어야 함 |
| missionCountingType | GimmickBlock 베이스 코드에 `missionCountingType` 필드 존재 → 각 기믹 클래스 확인 필요 | 낮음: 패턴이 명확함 |
| childGimmick | GimmickChildId 필드로 관리됨 → BlockMapData SO 또는 클래스 확인 필요 | 중간: 일부 기믹은 코드에 명시되지 않음 (위 E-3 참조) |
| mvp 여부 | StageMapData.cs 딕셔너리 3종 확인됨, Wallet 추가 확인 필요 | 낮음 |

`maxLevel` 확인은 코드가 아닌 BlockDataDB ScriptableObject(Unity 에디터)에서 해야 한다.
이를 스크립트로 읽으려면 에디터 코드가 필요하므로 수동 확인이 현실적이다.

### 3단계: 동작 설명 작성 — 가능성 높음 ✓

71개 중 약 50개는 단순 제거형(인접 매칭으로 단계별 제거)이므로 설명 작성이 빠르다.
특수 기믹(CakeGimmick 그룹, FirecrackerGimmick, PicnicBlanket 등) 10여 개는
게임 플레이 이해가 필요하므로 기획자 협업이 필요할 수 있다.

### 전체 구현 가능성 요약

| 단계 | 가능성 | 예상 공수 |
|------|--------|----------|
| P0-1 1단계: 코드 추출 | 높음 | 2~3시간 |
| P0-1 2단계: 코드 확인 (maxLevel, childGimmick) | 보통 | 4~6시간 (SO 파일 71개 확인 포함) |
| P0-1 3단계: 동작 설명 작성 | 높음 | 3~4시간 |
| **전체** | **높음** | **하루 내 완료 가능** |

---

## 마이너 의견

- **색상 변형 그룹 기믹 처리 방식 미명시**: Balloon(19~24), ColorBox(25~29), Wallet(60~64),
  Firecracker(65~69)는 각각 다른 eBlockDBGimmick 번호를 갖지만 동일한 BlockType을 공유한다.
  GimmickRegistry에서 `"Balloon_Red_lv1"`, `"Balloon_Yellow_lv1"` 식으로 개별 등록할지,
  `"BalloonBox_lv1"` 하나로 통합할지 명시가 필요하다.

- **name_en 출처 명확화**: design.md에서 `name_en`을 "BlockType enum 이름에서 추출"한다고 했으나,
  BlockType에는 `BoxGimmick`, `SandGimmick` 처럼 `Gimmick` 접미사가 붙어 있다.
  최종 이름 형식이 `Box` (접미사 제거)인지 `BoxGimmick` (그대로)인지 명시해야 한다.
  GimmickRegistry의 키 형식과 일치해야 한다.

- **gimmick_descriptions.md 샘플 형식**: 제안된 포맷이 간결하고 GPT 프롬프트에 적합하다.
  단, 미션이 없는 기믹(Firecracker, MysticBox)의 "미션:" 줄 처리 방식을 예시에 포함하면 좋다.

---

## 요약

| 항목 | 상태 |
|------|------|
| 문서 목적/범위 정의 | 양호 |
| BlockType 매핑 테이블 정확도 | 양호 (일부 보완 필요) |
| CellLayerType 결정 규칙 | 코드와 일치 ✓ |
| MVP 제외 기준 근거 | 코드로 확인됨 ✓ |
| Firecracker/MysticBox ClearMissionType 누락 | 보완 필요 |
| gimmick051 BlockType 누락 이유 | 보완 필요 |
| JuiceMachine 자식 기믹 오류 | 수정 필요 |
| Wallet 특수 처리 여부 | 추가 확인 필요 |
| 색상 변형 그룹 기믹 GimmickRegistry 등록 방식 | 미명시 |
| 전체 구현 가능성 | 높음 (하루 내 완료 가능) |
