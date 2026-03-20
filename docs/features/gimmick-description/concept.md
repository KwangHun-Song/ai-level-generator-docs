# 기믹 설명 문서 컨셉

## 개요

게임 내 71개 기믹 각각의 속성과 동작 방식을 마크다운 문서로 정리한다.
이 문서는 두 가지 목적으로 활용된다:

1. **GimmickRegistry 초기화 데이터**: AI Level Generator의 `GimmickRegistry`가 이 문서를 참조하여 기믹 이름 ↔ 숫자 코드 매핑, 레이어 타입, 미션 타입 등을 로드한다.
2. **GPT 프롬프트 참고 자료**: GPT가 기믹의 동작 방식과 특성을 이해하고 적절한 레벨을 생성할 수 있도록 프롬프트에 포함한다.

## 핵심 산출물

- `gimmick_mapping_table.md`: 71개 기믹의 속성을 정리한 마스터 테이블 (GimmickRegistry 초기화용)
- `gimmick_descriptions.md`: 기믹별 동작 방식 설명 (GPT 프롬프트 참고용). MVP 포함 기믹은 상세 설명 작성, MVP 제외 기믹은 제외 표기 및 사유만으로 인정

## 정리할 항목

각 기믹에 대해 다음을 확인한다:

| 항목 | 설명 |
|------|------|
| 영문 이름 | 코드에서 사용하는 이름 (예: Box, Sand, Bear) |
| 한국어 이름 | 게임 내 실제 이름 (예: 택배상자, 모래) |
| gimmickNumber | eBlockDBGimmick 값 / 100 |
| BlockType | Enums.cs의 BlockType enum 값 |
| CellLayerType | BlockType 범위로 자동 결정 |
| 최대 레벨 수 | 기믹의 단계 수 |
| ClearMissionType | 미션 목표로 설정 가능한 경우의 타입 값 |
| MissionCountingType | 미션 카운팅 방식 |
| 자식 기믹 | 이 기믹이 제거될 때 생성하는 기믹 (있는 경우) |
| MVP 포함 여부 | 별도 딕셔너리 처리 없이 생성 가능한지 여부 |
| 동작 설명 | 기믹의 제거 조건, 특수 동작 요약 |

## 범위

- 대상: `eBlockDBGimmick` enum의 gimmick001 ~ gimmick071 (71개)
- 보너스 스테이지 전용 기믹(gimmick051~053)도 포함하되 MVP 제외로 표기
- 자식 기믹(eBlockDBType.ChildGimmick)은 별도 항목으로 다루지 않고 부모 기믹 설명에 포함

## 제한사항

- 게임 밸런스 수치(HP, 점수 등)는 포함하지 않음
- 기믹 스프라이트/아트 설명은 포함하지 않음
- 튜토리얼 전용 기믹 설명은 범위 외
