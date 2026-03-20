# AI Level Generator

> Unity Editor 전용 AI 레벨 자동 생성 도구
> OpenAI API와 Claude CLI 두 가지 백엔드를 지원하는 Match-3 퍼즐 레벨 생성기

https://github.com/user-attachments/assets/54f4e048-d76e-4a29-8ec4-31c081ace52c

---

## 목적과 배경

매치-3 퍼즐 게임의 레벨 설계는 반복적이고 노동 집약적인 작업이다. 기믹 배치, 레이아웃 설계, 미션 구성, 난이도 조정이 얽혀 있고, 수백 개의 레벨을 일관성 있게 설계하는 데는 많은 시간이 소요된다.

이 도구는 **기존 레벨 데이터를 패턴 통계로 분석하고, 그 통계를 기반으로 AI에게 새 레벨을 생성하도록 요청한다.** 생성된 레벨은 자동 검증 → MapData JSON 변환 → 파일 저장의 파이프라인을 거쳐 즉시 게임에서 확인할 수 있다.

**핵심 가치:**
- 레벨 디자이너의 반복 작업을 자동화 — 아이디어를 검증하는 시간을 확보
- 기존 레벨 스타일과 일관된 신규 레벨 생성 (패턴 통계 기반 프롬프트)
- 최대 10,000개 레벨 번호 지정, 최대 5개 동시 요청으로 배치 생성 지원
- Play Mode 즉시 리로드로 생성 결과를 게임 안에서 바로 확인

**이식성:**
이 도구는 현재 프로젝트의 데이터 포맷과 기믹 구조에 맞게 구현되어 있다. 다른 매치-3 게임에 그대로 이식하는 것은 불가능하지만, **AI에게 레벨을 생성시키는 과정에서 만든 프롬프트 전략과 11개의 시행착오 기록을 함께 제공한다.** 미션 생성을 코드로 분리하는 방법, 대형 기믹 앵커 처리, 레이어별 배치 규칙, 검증 재시도 루프 등 AI 레벨 생성의 핵심 난관은 매치-3 장르 전반에 걸쳐 유사하다. 기믹 정보 매핑 테이블을 프로젝트에 맞게 작성하고 이 가이드를 따르면, 비슷한 레이어·기믹 구조를 가진 매치-3 프로젝트에 어렵지 않게 동일한 기능을 구현할 수 있다. ([`docs/features/ai-level-generator/level_generation_lessons.md`](docs/features/ai-level-generator/level_generation_lessons.md) 참고)

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 레벨 쿼리 파싱 | `"1,3-5,10"` 형식으로 단일/범위 레벨 번호 지정 |
| 샘플 기반 생성 | 대상 레벨 ±10 범위 또는 전체에서 무작위로 샘플 레벨 선택 |
| 이중 백엔드 | OpenAI API (GPT) 또는 Claude CLI 선택 |
| 자기수정 재시도 | 검증 실패 시 오류를 AI에 피드백하여 최대 3회 자동 재시도 |
| 배치 병렬 생성 | SemaphoreSlim으로 동시 요청 수 제어 (기본 3, 최대 5). 레벨 번호는 최대 10,000개 지정 가능 |
| 자동 백업 | 덮어쓰기 전 기존 파일 타임스탬프 백업 (최대 10개 유지) |
| 인게임 리로드 | Play Mode에서 생성된 레벨을 즉시 인게임에 반영 |

---

## 기술 스택

| 항목 | 내용 |
|------|------|
| 플랫폼 | Unity 2022.3.57f1 / .NET Standard 2.1 |
| 언어 | C# |
| AI 백엔드 | OpenAI Chat Completions API, Claude CLI (`claude --print --output-format stream-json`) |
| HTTP 클라이언트 | Best.HTTP (BestHTTP/2) |
| JSON | Newtonsoft.Json (Json.NET) |
| 테스트 | NUnit (Unity Test Runner, Editor 전용) |
| 비동기 | `async/await`, `Task.Run`, `SemaphoreSlim`, `CancellationTokenSource` |

---

## 아키텍처

```
┌──────────────────────────────────────────────┐
│           AILevelGeneratorWindow              │
│     (EditorWindow GUI + 오케스트레이션)         │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│                Service Layer                  │
│  LevelAnalyzer · LevelValidator · MissionBuilder
│  LevelPromptBuilder · LevelFileWriter · LevelReloader
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│      IAILevelGenerator (인터페이스)            │
│  ┌───────────────────┐  ┌──────────────────┐ │
│  │ GPTLevelGenerator │  │ CLILevelGenerator│ │
│  │  (OpenAI API)     │  │  (Claude CLI)    │ │
│  └───────────────────┘  └──────────────────┘ │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│                Data Layer                     │
│  LevelConverter · GimmickRegistry · AILevelSpec
│  LevelFileIndex · LayoutData · LevelQueryParser
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│           Game Framework Layer                │
│  MapData · LevelSheet · eBlockDBType · ...    │
└──────────────────────────────────────────────┘
```

전체 실행 흐름 및 클래스 목록은 [`docs/flow.md`](docs/flow.md), [`docs/overview.md`](docs/overview.md), [`docs/trd.md`](docs/trd.md) 참고.

---

## 기술적으로 주목할 점

### 1. Claude CLI stream-json 통합

`--print --output-format stream-json --verbose --dangerously-skip-permissions` 모드로 Claude CLI 프로세스를 실행한다. 이 모드에서 Claude는 `Read` 도구로 직접 파일을 읽을 수 있어 샘플 레벨 파일 내용 전체를 프롬프트에 임베딩하지 않아도 된다. 응답 스트림의 `tool_use` 이벤트를 파싱해 파일 읽기, 실행 등 도구 호출을 실시간으로 UI에 표시한다.

### 2. Windows 파이프 버퍼 데드락 방지

100~200KB 프롬프트를 CLI stdin으로 전달할 때, 순차 실행 시 Windows 파이프 버퍼(64KB) 초과로 데드락이 발생한다. `Task.Run`으로 stdin 쓰기와 stdout 읽기를 병렬 실행해 해결한다. 프로세스 kill 시 broken pipe 예외도 흡수 처리한다.

### 3. ReadLineAsync 취소 패턴

`StreamReader.ReadLineAsync()`는 `CancellationToken`을 받지 않는다. `Task.WhenAny(readTask, Task.Delay(Infinite, ct))` 패턴으로 사용자 취소와 타임아웃을 연결된 토큰으로 즉시 감지한다.

### 4. Unity Editor 비동기 I/O

EditorWindow의 메인 스레드를 차단하지 않고 수백 개 레벨 파일 I/O를 처리한다. `Task.Run`으로 무거운 파일 I/O를 스레드 풀로 분리하고, Unity API(AssetDatabase 등)는 메인 스레드에서 실행한다. `await` 포인트마다 메인 스레드가 repaint 기회를 얻어 진행 로그가 실시간으로 갱신된다. `UniTask` 없이 표준 `Task`만 사용.

### 5. 자기수정 AI 재시도 루프

AI 출력이 10개 검증 규칙(레이아웃 크기, 기믹 Ground 배치, 미션 정합성, 대형 기믹 풋프린트 충돌 등)을 통과하지 못하면, 오류 목록을 다음 요청 프롬프트에 포함해 AI가 스스로 수정하도록 유도한다. 최대 3회 재시도.

### 6. AI 중간 포맷 (AILevelSpec)

복잡한 게임 엔진 구조체 `MapData`를 AI가 이해하기 쉬운 단순 포맷으로 변환한다. 레이아웃은 문자열 2D 배열(`G`/`B`/`X`/`C`)로, 기믹은 `{type, x, y, layer}` 배열로 단순화한다. AI와 게임 데이터 구조 사이의 결합을 분리하는 변환 레이어 패턴이다.

---

## AI로 구현한 방법

이 프로젝트는 **Claude Code (claude.ai/code)** 를 사용한 바이브코딩(vibe-coding)으로 개발되었다. 모든 코드, 설계 문서, 리뷰 문서, 테스트를 AI와 협업하여 작성했다.

### 워크플로우

```
컨셉 문서 작성
    → 설계 문서 작성
        → 설계 검증 (AI 리뷰어에게 Critical/Important 항목 추출)
            → 바이브코딩 (태스크 단위 구현)
                → 코드 리뷰 (AI 리뷰어 — 심각도별 피드백)
                    → 피드백 반영
                        → 실제 환경 테스트
                            → TRD 문서 작성
```

각 피처는 이 워크플로우를 완전히 따른다. `docs/features/` 하위에 피처별 `concept.md`, `design.md`, `development_process.md`, `review/` 디렉토리가 있다.

### AI 협업의 구체적 사례

- **설계 단계 리뷰**: `docs/features/ai-level-generator/review/concept_design_review.md` — AI가 stdin 데드락, 프로세스 누수, 타임아웃 토큰 미연결 등 Critical 이슈를 설계 단계에서 선제적으로 발견
- **구현 후 코드 리뷰**: `docs/features/claude-cli-generator/review/code_review.md` — `Thread.Sleep` 테스트 잔재 발견, `maxConcurrency` 기본값 불일치, 미사용 오버로드 제거 등 즉시 적용
- **재귀적 구조**: 이 도구 자체가 Claude CLI를 호출하는 도구이다 — AI로 만든 AI 호출 도구

### 사용한 Claude Code 스킬

- `superpowers:brainstorming` — 컨셉 설계 전 요구사항 탐색
- `superpowers:writing-plans` — 구현 계획 수립
- `superpowers:requesting-code-review` — 코드/설계 리뷰 요청
- `superpowers:receiving-code-review` — 리뷰 피드백 검증 및 반영
- `superpowers:subagent-driven-development` — 태스크 단위 병렬 서브에이전트 실행
- `superpowers:verification-before-completion` — 완료 선언 전 증거 기반 검증

---

## 다른 매치-3 프로젝트에 AI 레벨 생성을 구현할 때

시행착오 전체 기록: [`docs/features/ai-level-generator/level_generation_lessons.md`](docs/features/ai-level-generator/level_generation_lessons.md)

**문서에서 다루는 항목:**

| # | 항목 | 핵심 교훈 |
|---|------|----------|
| 1 | GPT 미션 생성 금지 | GPT가 미션 수량을 자주 틀림. 기믹 배치만 맡기고 미션은 코드로 계산 |
| 2 | 미션 가능 여부 코드 구분 | 스폰 부모 기믹 등 미션 목표가 될 수 없는 기믹을 레지스트리에서 플래그로 관리 |
| 3 | 자식 기믹 미션 자동 추가 | 부모 기믹 배치 시 자식 미션을 코드에서 자동 삽입. GPT에 의존하면 누락 빈발 |
| 4 | 레이어별 NormalBlock 배치 | 바닥 레이어 기믹(카펫 등) 위에도 일반 블록 허용 필요. mid 레이어 기준으로만 제외 |
| 5 | 대형 기믹 앵커 셀 처리 | 2×2 기믹은 앵커 셀만 지정, 나머지 셀은 마커 기록. 풋프린트 겹침 검증 필수 |
| 6 | 미션 카운팅 방식 분기 | 기믹마다 카운팅 방식 다름 (바닥 색칠 기믹 vs. 수집 기믹). 레지스트리에 명시 |
| 7 | 스폰 영역 보호 | 보드 상단 블록 생성 셀에 기믹 배치 금지. 레이아웃 규칙으로 GPT에도 안내 |
| 8 | 빈도 정렬 후 통계 제공 | 딕셔너리 반복 순서에 의존하면 안 됨. 내림차순 정렬 후 Top N 제공 |
| 9 | 샘플 레벨 선택 전략 | 인접 레벨(Nearby) vs. 랜덤(Random). 배치 생성 시 레벨 번호+시간 조합 시드로 중복 방지 |
| 10 | 검증 항목 체크리스트 | 프롬프트만으로는 부족. 9개 검증 규칙 목록과 재시도 메시지 포맷 포함 |
| 11 | 재작성 필수 항목 | 기믹 정보 매핑 테이블, 레벨 데이터 변환, 미션 계산 로직, GPT system 메시지 |

> **가장 중요한 것:** 기믹 정보 매핑 테이블(이름/레이어/미션가능/크기/카운팅방식/자식기믹)을
> 구현 시작 전에 완성해야 한다. 이 테이블이 변환 로직, 미션 계산, 프롬프트 전체의 기반이다.

---

## 시작하기

### 요구사항

- Unity 2022.3.57f1 이상
- **OpenAI 백엔드**: OpenAI API Key, LiteLLM 프록시 URL (선택)
- **Claude CLI 백엔드**: [Claude Code](https://claude.ai/code) 설치, `claude` 명령어가 PATH에 등록되어 있을 것

### 열기

Unity 메뉴 `AI Level Generator > Open`

### 설정 (Settings 탭)

1. **API Key** 입력 (OpenAI 백엔드 사용 시 필수)
2. **Base URL** 설정 (LiteLLM 프록시 사용 시)
3. **Model** 선택 (Fetch Models로 목록 로드)
4. **Generation Backend**: OpenAI API 또는 Claude CLI 선택
5. **Max Parallel**: 동시 요청 수 (LiteLLM 503 방지를 위해 3 이하 권장)
6. **Sample Strategy**: Nearby (±10) 또는 Random

### 생성 (Generate 탭)

1. **Level Query** 입력: `"1"`, `"3-5"`, `"1,3-5,10"` 등
2. **Generate** 클릭
3. 진행 로그에서 실시간 상태 확인
4. Play Mode에서 **Reload In-Game**으로 즉시 확인

---

## 문서

| 문서 | 내용 |
|------|------|
| [`docs/flow.md`](docs/flow.md) | 전체 실행 흐름 (상세) |
| [`docs/overview.md`](docs/overview.md) | 디렉토리 구조 및 아키텍처 레이어 |
| [`docs/trd.md`](docs/trd.md) | 기술 참조 문서 (클래스/의존성 목록) |
| [`docs/convention/coding.md`](docs/convention/coding.md) | 코딩 컨벤션 |
| [`docs/convention/workflow_convention.md`](docs/convention/workflow_convention.md) | 개발 워크플로우 |
| [`docs/features/`](docs/features/) | 피처별 컨셉/설계/리뷰 문서 |
