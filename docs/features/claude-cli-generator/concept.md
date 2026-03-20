# Claude CLI Generator — 컨셉 문서

## 배경 및 문제

현재 AI 레벨 생성기는 OpenAI API를 직접 HTTP 호출하는 방식만 지원한다.

| 문제 | 현황 |
|------|------|
| 응답 대기 | 40~51초, 화면 변화 없이 대기 |
| 스트리밍 | API 스트리밍은 raw JSON 토큰만 나와 의미없음 |
| API Key | 별도 OpenAI API Key 발급·관리 필요 |
| 모델 제한 | OpenAI 모델만 사용 가능 |

## 아이디어

**Claude Code CLI를 대체 생성 백엔드로 지원한다.**

개발 머신에 Claude Code CLI(`claude`)가 설치되어 있다면, Unity Editor 안에서 CLI 프로세스를 자식 프로세스로 실행해 레벨 생성 프롬프트를 전달하고, CLI가 출력하는 `stream-json` 이벤트를 실시간으로 수신한다.

```
Unity Editor
    └─ CLILevelGenerator
           └─ System.Diagnostics.Process (claude --print --output-format stream-json)
                  ├─ stdin ← 프롬프트 (29k 토큰)
                  └─ stdout → stream-json 이벤트 → UI 실시간 표시
```

## 핵심 가치

### 1. 의미있는 스트리밍
ai-auto-makepr 프로젝트에서 검증된 방식: CLI의 `stream-json` 이벤트는 구조화된 JSON으로
어시스턴트 텍스트가 누적되므로, 응답이 생성되는 과정을 실시간 표시할 수 있다.

```
[00:07] 레벨 1: 시도 1/1: API 요청 중...
[00:08] 레벨 1: {"layout": [[0,0,1,...    ← 텍스트 누적 실시간 표시
[00:12] 레벨 1: {"layout": [[0,0,1,...,"gimmicks": [{"type": "Box"...
[00:41] 레벨 1: 완료 ✓ (JSON 파싱 성공)
```

### 2. API Key 불필요
Claude Code에 로그인된 계정을 그대로 사용.
Settings 탭에 별도 API Key를 입력할 필요가 없다.

### 3. Claude 모델 접근
claude-opus-4, claude-sonnet-4 등 Claude 계열 모델 사용 가능.
GPT 모델과 품질 비교 실험이 가능해진다.

### 4. 기존 구조 재사용
`IAILevelGenerator` 인터페이스가 이미 존재하므로,
`CLILevelGenerator` 구현체를 추가하는 것만으로 통합 가능.
기존 `GPTLevelGenerator`, 재시도 로직, 검증 로직은 변경 없음.

## 사용 시나리오

### 정상 흐름
1. Settings 탭 → 생성 백엔드: "Claude CLI" 선택
2. Generate 탭 → Generate 클릭
3. CLI 설치 확인 → 프롬프트 작성 → claude 프로세스 실행
4. stream-json 이벤트 수신 → 로그 패널에 실시간 표시
5. 완료 → JSON 파싱 → 기존 검증·파일 저장 흐름

### CLI 미설치 시
- Settings 탭에서 "Claude CLI" 옵션이 비활성화되어 표시
- `claude` 감지 실패 안내 메시지 표시

### 생성 취소 시
- "생성 중단" 버튼 → `process.Kill()` → 기존 취소 흐름

## 범위 외 (이번 구현에서 제외)

- Claude CLI 자동 설치
- 멀티턴 대화 (재시도는 단순 재실행으로 처리)
- Claude CLI 모델 목록 동적 조회 (Settings에서 직접 입력)
- 도구 호출(Read/Write/Bash) — 단순 `--print` 모드만 사용

## 참고: ai-auto-makepr 구현 방식

```typescript
// src/ai/claude-code.ts
const cp = spawn(
  'claude',
  ['-p', prompt, '--model', model,
   '--dangerously-skip-permissions',
   '--output-format', 'stream-json', '--verbose'],
  { cwd: projectPath, stdio: ['ignore', 'pipe', 'pipe'] }
);
```

우리 구현의 차이점:
- 프롬프트를 `-p` 인자 대신 **stdin**으로 전달 (29k 토큰, Windows cmd 한계 우회)
- 도구 사용 없으므로 `--dangerously-skip-permissions` 불필요
- `stream-json`의 `assistant` 이벤트에서 텍스트 누적해 부분 JSON 표시

> **주의 (구현 시 필독):** stdin으로 전달하는 프롬프트(~100~200KB)가 Windows 파이프 버퍼(64KB)를 초과하므로,
> stdin 쓰기와 stdout 읽기를 반드시 **동시에** 실행해야 한다. 순차 실행 시 데드락이 발생한다.
> 상세 구현은 설계 문서의 `RunCLIAsync` 섹션 참조.
