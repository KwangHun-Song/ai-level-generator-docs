# 기믹 설명 문서 - 설계 일관성 검증 리뷰

리뷰 일자: 2026-03-05
검토 문서: concept.md, design.md, development_process.md

---

## 요약

| 심각도 | 건수 |
|--------|------|
| Major (문서 간 내용 충돌) | 2 |
| Minor (세부 불일치) | 3 |
| Info (정합 확인) | 1 |

전반적으로 세 문서의 흐름은 잘 연결되어 있다.
concept → design의 일관성은 양호하고, development_process는 이전 리뷰 피드백을 상당 부분
반영했다. 다만 design.md가 development_process의 수정 사항을 역반영하지 않아 내용이 벌어진
부분이 있다.

---

## Major: 문서 간 내용 충돌

### M-1. JuiceMachine 자식 기믹 처리: design.md ↔ development_process.md 불일치

**충돌 내용:**

| 문서 | 내용 |
|------|------|
| design.md (2단계 코드 확인 항목) | "gimmick004 JuiceMachine → JuiceGimmick (2221) 생성" |
| development_process.md (T2-2) | "JuiceMachine: FlyMissionItem 방식 확인됨 → childGimmick=`-`, missionCountingType=Gather" |

development_process.md가 이전 리뷰(concept_design_review.md E-3) 피드백을 반영하여
JuiceMachine이 보드에 자식 기믹을 생성하지 않음을 명시했으나,
design.md의 "확인이 필요한 생성형 기믹" 목록에는 여전히 JuiceMachine이 JuiceGimmick을
생성한다고 기술되어 있다.

**영향:** 이 내용을 보고 gimmick_mapping_table을 작성할 경우 development_process와 design.md
중 어느 것을 따라야 하는지 혼란이 발생한다.

**권장:** design.md의 "2단계 코드 확인 항목" 중 JuiceMachine 설명을
"JuiceMachine: FlyMissionItem 방식. 보드에 자식 기믹 생성 없음 → childGimmick=`-`"로 수정.

---

### M-2. gimmick_descriptions.md 완성 범위 기준 불일치

**충돌 내용:**

| 문서 | 완료 기준 |
|------|----------|
| concept.md | "gimmick_descriptions.md: 71개 기믹 전체 섹션 작성 완료" |
| design.md (개발 프로세스 연계) | "71개 기믹 전체 섹션 작성 완료" |
| development_process.md (T4-1) | "MVP 포함 기믹 전체 섹션 작성 완료. MVP 제외 기믹은 최소 '미완료' 표기" |

concept.md와 design.md는 71개 전체 작성을 요구하지만,
development_process.md는 MVP 제외 기믹(약 15개 추정)의 상세 설명을 생략할 수 있도록 완화하고 있다.

또한 T4-1 완료 기준에 "MVP 제외 기믹은 최소 '미완료' 표기"라는 표현이 있으나,
이는 오탈자 또는 잘못된 표현으로 보인다. 의도는 "MVP 제외" 표기일 것이다.

**영향:** ai-level-generator의 P0-1 선행 작업 완료 기준이 이 피처의 완료와 연동되어 있으므로,
완료 기준이 어디에 맞춰져야 하는지 팀 간 혼선이 생길 수 있다.

**권장:**
- T4-1 완료 기준의 "최소 '미완료' 표기"를 "최소 '**MVP 제외**' 표기"로 수정
- concept.md 및 design.md의 완료 기준에 "MVP 제외 기믹은 표기만으로 인정" 조건 추가하거나,
  또는 T4-1을 "71개 전체"로 다시 강화할지 결정 필요

---

## Minor: 세부 불일치

### Mi-1. development_process.md T1-1의 `mvp` 열 처리 시점 불명확

**내용:**

T1-1 완료 기준에 기재된 6개 열 목록에는 `mvp`가 없다:
```
gimmickNumber, name_ko, name_en, blockType, cellLayerType, clearMissionType
```

그런데 Phase 3의 T3-1 완성 기준표에는 다음과 같이 기재되어 있다:
```
| mvp (Wallet 제외) | T1-1 (MVP 확정 기믹) |
| mvp (Wallet)      | T2-3                |
```

즉 `mvp` 열을 T1-1 단계에서 일부 채워야 한다고 암시하고 있으나,
T1-1 작업 정의 본문에는 mvp 열 작성이 명시되어 있지 않다.

**권장:** T1-1의 작업 내용 및 완료 기준에 "mvp: Wallet 제외 기믹에 한해 사전 확정 항목 표기"
한 줄 추가.

---

### Mi-2. design.md에 "미션 없는 기믹" 포맷 예시 미정의

**내용:**

development_process.md T4-1 완료 기준:
> "미션: 없음" 기믹(Firecracker, MysticBox)은 해당 형식으로 표기

그러나 design.md의 gimmick_descriptions.md 섹션 포맷 예시에는 미션이 없는 케이스가 없다:
```markdown
### Box (택배상자)
- **미션**: Gimmick_Box (Gather)   ← 미션 있는 경우만 예시
```

Firecracker, MysticBox 작성 시 포맷 참고 기준이 없다.

**권장:** design.md 포맷 예시에 미션 없는 케이스 추가:
```markdown
### Firecracker (폭죽) — 빨강/노랑/초록/파랑/분홍
- **번호**: 065~069 | **레이어**: Middle | **최대 레벨**: N
- **제거 조건**: ...
- **미션**: 없음 (ClearMissionType 미존재)
- **MVP**: 제외 (fireCrackerDic 별도 딕셔너리 필요)
```

---

### Mi-3. TicketMachine 자식 기믹 처리가 development_process에서 미결 상태

**내용:**

design.md는 TicketMachine을 "확인이 필요한 생성형 기믹"으로 분류하여
"GoldTicketGimmick (2471) 생성"이라고 기술하고 있다.

development_process.md T2-2에서는:
> "TicketMachine: GoldTicketGimmick(2471) 생성 방식이 FlyMissionItem인지 확인 필요"

JuiceMachine(E-3)과 같은 패턴일 가능성이 높으나 development_process에서도 미결로 남아 있다.
TicketMachineGimmickBlock.cs 코드 분석이 T2-2의 필수 작업임에도 명시적 결론이 없다.

**권장:** TicketMachineGimmickBlock.cs 확인 후 T2-2 작업 내용에 결론을 명시.
(JuiceMachine과 동일한 FlyMissionItem 방식일 경우 design.md도 동시에 수정 필요)

---

## Info: 정합 확인

### I-1. concept.md ↔ design.md ↔ development_process.md 핵심 항목 정합 현황

| 항목 | concept.md | design.md | development_process.md | 정합 여부 |
|------|------------|-----------|----------------------|----------|
| 산출물 2개 (mapping_table + descriptions) | ✓ | ✓ | ✓ | 일치 |
| 기믹 수 71개 | ✓ | ✓ | ✓ | 일치 |
| gimmick051~053 MVP 제외 | ✓ | ✓ | ✓ (T1-1 완료기준에 명시) | 일치 |
| Firecracker/MysticBox clearMissionType 없음 | 미명시 | ✓ (테이블) | ✓ (T1-1 완료기준) | design~dp 일치, concept 미반영 |
| CellLayerType 결정 규칙 | 미명시 | ✓ | ✓ | 일치 |
| MVP 제외 기준 (별도 딕셔너리) | ✓ | ✓ | ✓ | 일치 |
| GimmickRegistry 연계 코드 예시 | 없음 | ✓ | 없음 (참조만) | 허용 범위 |
| JuiceMachine 자식기믹 | 없음 | 잘못됨 | 수정됨 | **불일치** (M-1) |
| descriptions 완성 범위 | 71개 전체 | 71개 전체 | MVP 포함만 | **불일치** (M-2) |

---

## 전체 흐름 평가

```
concept.md ──→ design.md ──→ development_process.md
   (목적/범위)    (포맷/규칙)      (실행 태스크)

concept↔design: 대체로 일관성 있음
design↔dp:      JuiceMachine 불일치(M-1), 완성 범위 불일치(M-2),
                mvp 열 처리 시점 불명확(Mi-1)
dp 자체:        TicketMachine 미결(Mi-3)
```

**핵심 문제**: development_process.md가 이전 리뷰 피드백을 일부 반영했으나,
그 내용이 design.md에 역반영되지 않아 두 문서 간 격차가 발생했다.
M-1(JuiceMachine)은 구현 시 직접적인 오류로 이어질 수 있으므로
design.md 수정이 우선 필요하다.
