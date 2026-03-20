# AI 레벨 생성 — 시행착오 모음

> **목적:** 다른 매치3 프로젝트에 AI 레벨 생성 기능을 구현할 때
> 이 프로젝트에서 겪은 시행착오를 반복하지 않기 위한 기록이다.
> 클래스·함수 이름 대신 **개념**과 **이유**를 중심으로 기술하며,
> 각 항목에는 **GPT 프롬프트에 어떤 내용을 추가했는지**도 함께 기록한다.

---

## 1. GPT가 생성한 미션을 그대로 믿지 말 것

**문제:**
처음에는 GPT가 기믹 배치와 미션을 함께 생성하도록 맡겼다.
그런데 GPT는 미션 수량 계산을 자주 틀렸다. 예를 들어:
- 기믹을 3개 배치했는데 미션 목표 수량을 10으로 설정
- 미션이 필요 없는 기믹을 미션 목표로 설정
- 같은 기믹을 미션 목록에 두 번 추가

**해결 방향:**
GPT가 생성한 미션 데이터를 그대로 쓰지 않는다.
**GPT는 기믹 배치(어떤 기믹을 어디에 놓을지)만 담당**하고,
미션 목록과 수량은 배치된 기믹을 분석해서 코드로 계산한다.

**프롬프트에 추가한 내용:**
GPT가 미션을 아예 생성하지 않도록 스키마 설명에 명시했다.
```
Note: Do NOT include a missions field.
Missions are computed automatically from gimmick placements.
```
출력 스키마에서 `missions` 필드 자체를 제거하여 GPT가 미션 값을 채울 여지를 없앴다.

---

## 2. 미션 가능 여부를 코드로 구분해야 함

**문제:**
모든 기믹이 미션 목표가 될 수 있는 것이 아니다.
일부 기믹은 다른 기믹을 생성하는 "스폰 부모" 역할만 하며, 자체적으로 미션 목표가 될 수 없다.
프롬프트에서만 안내하면 GPT가 무시하는 경우가 있고,
검증에서도 걸러지지 않으면 잘못된 레벨 파일이 저장된다.

**해결 방향:**
기믹 등록 정보에 "미션 목표 가능 여부" 플래그를 포함시킨다.
미션 계산 코드, 규칙 기반 생성기의 폴백 로직, 검증 단계 모두에서 이 플래그를 확인한다.

**프롬프트에 추가한 내용:**
기믹 목록 테이블에 `MissionTarget` 컬럼을 추가했다.

```
| Gimmick         | Layer   | MissionTarget | Size |
|-----------------|---------|---------------|------|
| Box_lv1~lv4     | mid     | yes           | 1x1  |
| SoapBubbles_lv1 | bottom  | no            | 1x1  |
| OctopusJar_lv1  | mid     | no            | 2x2  |
...
```

GPT가 `MissionTarget: no`인 기믹을 미션 목표로 삼지 않도록 명시적으로 안내한다.

---

## 3. 자식 기믹 스폰 부모 배치 시 자식 미션을 자동으로 추가해야 함

**문제:**
일부 기믹은 클리어될 때 다른 기믹(자식 기믹)을 보드에 생성한다.
예: 모래상자를 클리어하면 모래가 생성됨 → 실제로 클리어해야 할 미션은 모래임.
GPT 프롬프트에서 이 관계를 설명해도 자식 미션을 빠뜨리는 경우가 잦았다.

**해결 방향:**
부모 기믹이 배치되어 있으면 자식 기믹 미션을 코드에서 **자동으로 추가**한다.
GPT에 의존하지 않고 이 관계를 코드로 강제하는 것이 훨씬 안정적이다.

**프롬프트에 추가한 내용:**
`Child-Spawning Gimmick Rules` 섹션을 system 메시지에 추가했다.
GPT가 기믹을 배치할 때 미션 슬롯 수를 올바르게 계획하도록 안내하기 위해서다.

```
## Child-Spawning Gimmick Rules
Some gimmicks spawn a child gimmick on the board when destroyed. Key pairings:
- SandBox (any level) → spawns Sand_lv2 when fully destroyed.
  - Sand_lv2 is automatically added as a mission whenever SandBox is placed.
  - Placing SandBox counts as 2 missions (SandBox + Sand). Keep total missions ≤ 4.
- SnowMan_lv2 (final level) → spawns Snow_lv1 when destroyed.
  - Snow_lv1 is automatically added as a mission when SnowMan is placed.
- OctopusJar_lv5 (final level) → spawns Octopus_lv1 when destroyed.
  - OctopusJar is NOT a mission target itself, but Octopus_lv1 becomes a mission.
Missions for spawned child gimmicks are computed automatically —
you do not need to specify them.
```

핵심은 "자식 기믹 미션은 네가 직접 쓰지 않아도 된다"는 점과,
"이 기믹을 배치하면 미션 슬롯을 2개 소비한다"는 제약을 GPT에게 알리는 것이다.

---

## 4. 기믹 레이어 구조를 정확히 이해하고 NormalBlock 배치를 구분해야 함

**문제:**
셀은 여러 레이어(바닥, 중간, 상단 등)로 구성된다.
처음에 "기믹이 있는 셀에는 일반 블록을 놓지 않는다"는 로직으로 구현하면,
**바닥 레이어 기믹(카펫 등) 위에도 일반 블록이 배치되지 않아** 레벨 클리어가 불가능해진다.
카펫 위에 일반 블록이 있어야 매치가 되고 카펫이 제거되는 구조이기 때문이다.

**해결 방향:**
일반 블록 배치 제외 대상은 **중간(mid) 레이어 기믹이 있는 셀**로만 한정한다.
바닥 레이어 기믹이 있어도 중간 레이어가 비어있으면 일반 블록 배치를 허용한다.

**프롬프트에 추가한 내용:**
레이어 값 설명 섹션을 system 메시지에 추가했다.
GPT가 각 기믹을 올바른 레이어에 배치하고, 레이어별 의미를 이해하도록 안내한다.

```
## Layer Values
- "bottom_l1" : lowest layer (e.g. Soap, TreasureBox, CoinPocket, CruiseTicket)
- "bottom"    : bottom layer (e.g. Sand, SoapBubbles, Carpet)
- "mid"       : middle layer (most gimmicks, e.g. Box, IceBox, Bear)
- "top"       : top layer (e.g. Chocolat, Tile, Bubble)
- "top_l1"    : top-most layer
```

GPT 출력의 기믹 배치 스키마에 `"layer"` 필드를 포함시키고,
기믹 목록 테이블에도 각 기믹의 레이어 값을 명시했다.

---

## 5. 2×2 이상 대형 기믹의 비-앵커 셀 처리

**문제:**
2×2 크기 기믹은 4개 셀을 점유한다.
앵커 셀(좌상단 대표 셀)에만 기믹 데이터를 기록하고 나머지 3개 셀을 비워두면,
게임이 나머지 셀을 "빈 일반 셀"로 인식해서 블록이 잘못 드랍되는 버그가 발생한다.

GPT에게 2×2 기믹을 배치하도록 요청할 때도 이 규칙을 모르면
GPT가 4개 셀 각각에 기믹을 하나씩 배치하거나, 겹치는 위치에 다른 기믹을 배치하는 경우가 생겼다.

**해결 방향 (코드):**
대형 기믹 배치 시 앵커 이외의 셀에 "이 셀은 앵커 기믹의 하위 셀"임을 나타내는 마커를 기록한다.
프로젝트의 기존 레벨 파일에서 2×2 기믹의 데이터 포맷을 직접 비교 분석해서 동일하게 구현한다.

검증 코드에서도 2×2 기믹의 풋프린트 전체가 배치 가능한 셀인지, 다른 기믹과 겹치지 않는지 검사한다.

**프롬프트에 추가한 내용:**
`Multi-Cell Gimmick Placement Rules` 섹션을 system 메시지에 추가했다.

```
## Multi-Cell Gimmick Placement Rules
Some gimmicks have Size=2x2 or 3x3. These are Square group gimmicks.
IMPORTANT rules for multi-cell gimmicks:
- Specify only the TOP-LEFT anchor cell (x, y).
  The game engine expands to the full NxN area automatically.
- Do NOT place the other cells of the same gimmick manually.
- Two 2x2 gimmick anchors must NOT have overlapping footprints:
  - Same column: |y1-y2| >= 2
  - Same row: |x1-x2| >= 2
  - Diagonal: both |x1-x2| >= 2 AND |y1-y2| >= 2
- For 3x3 gimmicks: minimum spacing is 3 in both x and y.
- The full NxN footprint must lie entirely within G or B cells.
- Do NOT place any other gimmick in the "mid" layer at any cell
  within the NxN footprint (including non-anchor cells).
  Example: IceBox at (3,2) occupies (3,2),(4,2),(3,3),(4,3) —
  placing Box at (4,3) with layer="mid" is invalid.
```

또한 기믹 목록 테이블에 `Size` 컬럼을 추가해서 GPT가 어떤 기믹이 2×2인지 바로 알 수 있게 했다.

---

## 6. 미션 카운트 계산 방식이 기믹마다 다름

**문제:**
기믹 종류에 따라 미션 목표 수량을 계산하는 방식이 다르다.
"배치된 기믹 수 = 미션 목표 수량"으로 단순하게 구현하면 일부 기믹에서 수량이 틀린다.

- **바닥 색칠 기믹(카펫류):** 목표는 "아직 색칠되지 않은 칸 수". `전체 Ground 셀 수 - 이미 카펫이 깔린 셀 수`
- **수집 기믹(박스류):** 각 박스를 1회 터트리면 제거되므로 배치 수 기준이 맞음. 하지만 카운팅 방식 설정이 잘못되어 있으면 수량이 달라짐

**해결 방향:**
기믹 등록 정보에 "미션 카운팅 방식" 항목을 추가한다.
미션 계산 코드에서 기믹별 카운팅 방식을 분기해서 처리한다.
프로젝트의 실제 게임 로직에서 각 기믹의 카운팅 방식을 확인 후 등록해야 한다.

**프롬프트 관련:**
미션 수량은 코드로 계산하므로 GPT 프롬프트에는 별도 안내가 필요하지 않다.
(항목 1 참고: GPT는 미션을 출력하지 않음)

---

## 7. 스폰 영역 보호

**문제:**
기믹 배치 코드가 보드 상단 셀들(블록 생성 입구)까지 기믹으로 채워서,
새 블록이 생성되지 않아 막히는 레벨이 만들어졌다.

**해결 방향:**
블록 생성 셀로 사용되는 영역을 기믹 배치 대상에서 제외한다.
상단 일정 수의 Ground 셀을 예약하는 방식이 단순하고 효과적이다.

**프롬프트에 추가한 내용:**
GPT에게도 레이아웃 규칙으로 안내했다.

```
## Layout Rules
- y=0 is the top spawn row: set active columns to "C" (isCreateBlock),
  or leave as " " if that column has no spawn.
- y=10 and y=11 (bottom rows) are typically empty (" ").
- Gimmicks must be placed ONLY on G or B cells.
  Do NOT place gimmicks on C cells (C = invisible spawn point, not a board tile).
```

GPT 출력 레이아웃에서 C 셀(생성 셀)에 기믹을 배치하는 경우를 방지한다.

---

## 8. GPT 프롬프트에서 빈도 상위 기믹을 올바르게 안내하기

**문제:**
"이 레벨 범위에서 자주 등장하는 기믹 Top 5"를 GPT에게 제공하는 코드가
딕셔너리를 반복 순서 보장 없이 그대로 5개 출력했다.
실제로는 빈도가 낮은 기믹이 상위에 출력되어 GPT가 잘못된 기준으로 기믹을 선택했다.

**해결 방향 + 프롬프트 수정:**
빈도 내림차순 정렬 후 상위 5개를 출력한다.

```
## Pattern Statistics
- Average move count: 28.3
- Top gimmicks by frequency:
  - Box_lv1: 85%
  - Sand_lv1: 72%
  - IceBox_lv1: 45%
  ...
```

딕셔너리 반복 순서에 의존하면 안 된다는 교훈이다.

---

## 9. 샘플 레벨 선택 전략이 생성 품질에 영향을 줌

**배경:**
GPT에게 참고할 기존 레벨 샘플을 함께 제공하면 생성 품질이 크게 향상된다.

**인접 레벨 샘플 전략(Nearby):**
생성하려는 레벨 번호와 가까운 기존 레벨을 샘플로 제공한다.
같은 레벨 구간은 난이도·기믹 구성이 유사하기 때문에 자연스러운 흐름의 레벨이 만들어진다.

**랜덤 샘플 전략(Random):**
전체 레벨 중에서 랜덤으로 선택한다. 특정 구간의 레벨이 부족할 때 활용한다.

**주의사항:**
배치 생성(여러 레벨 동시 생성) 시 각 레벨마다 다른 샘플이 선택되어야 한다.
단순한 난수 시드를 사용하면 병렬 실행 시 여러 레벨이 동일한 샘플을 받아서
비슷한 레이아웃이 반복될 수 있다.
레벨 번호와 실행 시간을 조합한 시드를 사용하면 이를 방지할 수 있다.

**프롬프트에 추가한 내용:**
user 메시지에 샘플 레벨과 패턴 통계를 포함했다.

```
## Sample Levels (for reference style and difficulty)
### ME150
moveCount: 30, column: 9, row: 12
layout:
  CCCCCCCCC
  GGGGGGGGG
  ...
gimmicks (4):
  (2,3) Box_lv1 [mid]
  (5,4) Sand_lv1 [bottom]
  ...

## Pattern Statistics
- Average move count: 28.3
- Top gimmicks by frequency:
  - Box_lv1: 85%
  ...

## Request
Generate a level named ME153.
Use the board layout provided above exactly.
```

샘플 레벨은 기믹 배치와 레이아웃을 포함한 전체 스펙을 텍스트로 변환해서 제공한다.
스크린샷이 있으면 이미지도 함께 제공하면 공간 패턴 이해도가 향상된다.

---

## 10. 레벨 검증 항목 체크리스트

GPT 응답 수신 후 반드시 코드로 검증해야 한다.
프롬프트로만 안내하는 것은 불충분하다.
검증 실패 시 오류 내용을 다음 GPT 재시도 메시지에 포함하면 수정 성공률이 높아진다.

**프롬프트에 추가한 재시도 메시지 형식:**
```
The previous response was invalid. Errors:
- Gimmick 'Box_lv1' at (2,5) is placed on non-ground cell
- Mission type 'SoapBubbles_lv1' is not a valid mission target

Please fix the errors and respond with ONLY valid JSON.
```

**검증 항목:**

| 검증 항목 | 이유 |
|---|---|
| 기믹이 배치 가능한 셀에만 위치하는지 | GPT가 벽, 빈 공간, 통로 셀에 기믹을 배치하는 경우 있음 |
| 미션에 등록된 기믹이 실제로 배치되어 있는지 | 미션 목표 기믹이 보드에 없으면 클리어 불가 |
| 미션 기믹이 미션 목표 가능한 기믹인지 | non-mission 기믹이 미션으로 들어오는 경우 방지 |
| 미션 목록에 같은 기믹 타입이 중복되지 않는지 | 중복 미션은 데이터 오류 |
| 미션 수가 허용 범위 내인지 | 대부분의 매치3는 미션 슬롯이 최대 3~4개 |
| 무브 수가 0 이상인지 | GPT가 간혹 0으로 설정하는 경우 있음 |
| 보드 크기(열, 행)가 0보다 큰지 | 음수나 0 방지 |
| 2×2 기믹의 풋프린트 전체가 배치 가능한 셀인지 | 기믹 일부가 벽 위에 걸쳐 배치되는 경우 방지 |
| 2×2 기믹 풋프린트 내에 다른 mid 레이어 기믹이 없는지 | 기믹 겹침 방지 |

---

## 11. 레벨 생성에서 다른 프로젝트에 맞게 재작성이 필요한 핵심 부분

이 기능의 핵심은 **GPT가 프로젝트 고유의 데이터 포맷으로 레벨을 생성**하는 것이다.
아래 항목들은 각 프로젝트의 데이터 구조와 기믹 시스템에 맞게 처음부터 작성해야 한다.

| 항목 | 설명 |
|---|---|
| **기믹 정보 매핑 테이블** | 기믹 이름, 숫자 코드, 레이어 위치, 미션 가능 여부, 미션 카운팅 방식, 자식 기믹 관계를 모두 포함. 가장 먼저, 가장 꼼꼼하게 작성해야 함 |
| **레벨 데이터 변환** | AI 중간 표현 → 실제 게임 레벨 파일 변환. 프로젝트의 실제 레벨 JSON 포맷을 분석해서 구현 |
| **미션 계산 로직** | 배치된 기믹 목록에서 미션 목록과 수량 자동 계산. 기믹별 카운팅 방식 분기 포함 |
| **GPT system 메시지** | 기믹 목록(이름/레이어/미션가능/크기), 레이아웃 규칙, 대형 기믹 배치 규칙, 자식 기믹 스폰 규칙이 프로젝트 고유 내용이므로 재작성 필요 |

> **권장:** 기믹 정보 매핑 테이블을 구현 시작 전에 완성해야 한다.
> 이 테이블이 기반이 되어야 변환 로직, 미션 계산, GPT system 메시지를 모두 올바르게 구현할 수 있다.
