# AI Level Generator - 설계 일관성 검증 리뷰

리뷰 일자: 2026-03-05
검토 문서: concept.md, design.md, implementation_notes.md, development_process.md

---

## 요약

| 심각도 | 건수 |
|--------|------|
| Critical (구현 시 충돌) | 2 |
| Major (설계 문서 불일치) | 3 |
| Minor (세부 불일치) | 4 |
| Info (진화된 내용, 문서 반영 필요) | 2 |

---

## Critical: 구현 시 직접 충돌 발생

### C-1. IAILevelGenerator 반환 타입 불일치

**충돌 지점:**

| 문서 | 내용 |
|------|------|
| design.md | `UniTask<MapData> GenerateAsync(LevelGenerateRequest)` |
| development_process.md (T1-4) | `Task<AILevelSpec> GenerateAsync(LevelGenerateRequest)` |

두 가지가 동시에 불일치한다:
1. 반환 데이터 타입: `MapData` vs `AILevelSpec`
2. 비동기 래퍼 타입: `UniTask` vs `Task`

`AILevelSpec`은 implementation_notes에서 도입된 중간 표현 계층(GPT와 MapData 사이)으로,
생성기가 `MapData`를 직접 반환하는 것이 아니라 `AILevelSpec`을 반환하고
이후 `LevelConverter.ToMapData()`로 변환하는 흐름이 development_process에 반영되어 있다.
어떤 설계가 최종 결정인지 통일이 필요하다.

**권장:** `AILevelSpec` 기반 설계를 채택 + 비동기 타입 결정 후 design.md 업데이트

---

### C-2. GPTLevelGenerator 비동기 방식 불일치

**충돌 지점:**

| 문서 | 내용 |
|------|------|
| design.md 기술 스택 | UniTask - "에디터 비동기에 활용 가능" |
| development_process.md (T4-2) | `async/await Task` 기반 |

design.md는 UniTask를 명시적으로 선택했으나,
development_process는 `Task`(C# 네이티브)로 구현하도록 지시한다.
에디터 비동기 환경에서 UniTask의 실제 호환성 검증 결과에 따라 한쪽을 채택해야 한다.

**권장:** 에디터 비동기 호환성 테스트 결과를 implementation_notes에 기록하고
기술 스택 결정을 design.md에 반영. (이전 리뷰 C-6 항목과 연관)

---

## Major: 설계 문서 간 구조적 불일치

### M-1. design.md에 신규 컴포넌트 4개 미반영

implementation_notes.md의 "설계 문서 반영 현황" 표는 `design.md 업데이트 완료`라고 명시하지만,
실제 design.md에는 아래 컴포넌트들이 없다.

| 컴포넌트 | 도입 문서 | design.md 현황 |
|----------|-----------|---------------|
| `AILevelSpec` (+ AIGimmickPlacement, AIMissionSpec) | implementation_notes | 없음 |
| `GimmickRegistry` | implementation_notes | 없음 |
| `LevelConverter` | implementation_notes | 없음 |
| `LevelValidator` | implementation_notes | 없음 |

이 4개 컴포넌트는 development_process의 Phase 1~3에서 핵심 역할을 담당하므로
설계 아키텍처 다이어그램과 API 설계 섹션에 반드시 추가되어야 한다.

**권장:** design.md의 시스템 아키텍처 다이어그램 및 API 설계 섹션에 4개 컴포넌트 추가

---

### M-2. design.md 디렉토리 구조 불일치

design.md에 정의된 구조와 development_process가 가정하는 구조가 다르다.

**design.md 현재:**
```
Scripts/Editor/
├── AILevelGeneratorWindow.cs
├── LevelAnalyzer.cs
├── LevelFileWriter.cs
├── LevelReloader.cs
├── Generator/
├── Prompt/
└── Layout/
```

**development_process.md가 요구하는 추가 경로:**
```
Scripts/Editor/
├── LevelValidator.cs          ← 누락
└── Converter/                 ← 폴더 자체 누락
    ├── AILevelSpec.cs
    ├── GimmickRegistry.cs
    └── LevelConverter.cs
```

**권장:** design.md 디렉토리 구조 섹션에 `Converter/` 폴더와 `LevelValidator.cs` 추가

---

### M-3. concept.md 구성 요소 테이블에 신규 컴포넌트 누락

concept.md의 "주요 구성 요소" 표는 7개 항목만 있으며,
implementation_notes를 통해 추가된 핵심 컴포넌트들이 반영되지 않았다.

| 기존 (concept.md) | 추가 필요 |
|-------------------|-----------|
| AILevelGeneratorWindow | AILevelSpec |
| LevelAnalyzer | GimmickRegistry |
| LevelLayoutDatabase | LevelConverter |
| GPTLevelGenerator | LevelValidator |
| RuleBasedLevelGenerator | |
| LevelPromptBuilder | |
| LevelReloader | |

**권장:** concept.md 구성 요소 표에 4개 항목 추가 및 역할 설명 기재

---

## Minor: 세부 불일치

### Mi-1. LevelValidator.Validate() 시그니처 불일치

| 문서 | 시그니처 |
|------|---------|
| implementation_notes.md | `Validate(AILevelSpec spec)` |
| development_process.md (T1-3) | `Validate(AILevelSpec spec, LayoutData layout)` |

`LayoutData`가 별도 파라미터로 필요한지(`CheckLayoutSize` 검증 목적),
아니면 `AILevelSpec` 내부에 포함되어야 하는지 결정이 필요하다.

**권장:** `AILevelSpec`이 레이아웃 정보를 포함하는지 여부에 따라 시그니처 통일

---

### Mi-2. T2-2 LevelAnalyzer의 병렬 진행 불가 문제

development_process는 Phase 2에서 T2-1과 T2-2를 🔀 병렬로 표기했으나,
T2-2의 의존성 목록에 `T2-1 (LayoutData)`가 포함되어 있다.
`LayoutData` 클래스 정의가 T2-1에 있으므로 T2-2는 T2-1 완료 후에 시작해야 한다.

**권장:** T2-2에서 🔀 표기를 제거하거나, `LayoutData` 클래스 정의를 T1 단계로 이동

---

### Mi-3. LevelAnalyzer에 LoadLevelsInRange 메서드 design.md 미반영

design.md의 LevelAnalyzer API 정의에는 3개 메서드만 있으나,
development_process T2-2에 `LoadLevelsInRange(centerLevel, range, maxCount)` 메서드가 추가되었다.
이 메서드는 샘플 레벨 선택 전략(이전 리뷰 Mi-7 항목)을 해결하는 중요한 구현이다.

**권장:** design.md LevelAnalyzer 섹션에 해당 메서드 및 파라미터 설명 추가

---

### Mi-4. LevelReloader에 ServerEmulator.SaveServerUserData() 추가 - 상위 문서 미반영

development_process T5-2에 `ServerEmulator.SaveServerUserData()` 호출이 추가되었으나,
concept.md의 동작 흐름과 design.md의 LevelReloader 구현에는 없다.

| 문서 | LevelReloader 흐름 |
|------|-------------------|
| concept.md | `User.SetLevel()` → `GAME_RESULT_NEXT_MATCH 이벤트` |
| design.md | `User.SetLevel()` → 이벤트 발송 |
| development_process.md | `User.SetLevel()` → `ServerEmulator.SaveServerUserData()` → 이벤트 |

**권장:** concept.md 동작 흐름과 design.md LevelReloader 섹션에 SaveServerUserData 호출 추가

---

## Info: 진화된 내용 (설계 반영 권장)

### I-1. GPT 모델명 EditorPrefs 관리로 구체화

design.md는 `"gpt-4o"`를 값으로만 언급하지만,
development_process T4-2에서 `EditorPrefs.GetString("AILevelGen_Model", "gpt-4o")`로
설정 가능하게 구체화되었다. 이전 리뷰에서 권장한 사항이 반영된 것이므로
design.md 기술 스택 표에 EditorPrefs 관리 대상 키 목록을 추가하면 좋다.

---

### I-2. Vision API(이미지 포함 프롬프트) 전략 - concept.md 미반영

implementation_notes.md에서 GPT Vision API 지원을 상세히 설계하였고
(토큰 비용 비교표 포함), development_process T4-1에서도 구현 요건으로 반영되었다.
그러나 concept.md의 "핵심 기능" 및 "동작 흐름"에는 스크린샷 기반 시각 컨텍스트 제공이
언급되지 않았다.

**권장:** concept.md의 "AI 생성 (GPT)" 항목에 스크린샷 기반 Vision 프롬프트 전략 한 줄 추가

---

## 전체 일관성 평가

```
concept.md ──── 핵심 기능/흐름 정의
    │              ↑ 신규 컴포넌트 4개 미반영 (M-3)
    │              ↑ Vision API 미반영 (I-2)
    ▼
design.md ──── 아키텍처/API 설계
    │              ↑ 신규 컴포넌트 4개 미반영 (M-1)
    │              ↑ 디렉토리 구조 불일치 (M-2)
    │              ↑ 반환 타입 불일치 (C-1)
    │              ↑ 비동기 방식 불일치 (C-2)
    ▼
implementation_notes.md ── 설계 보완
    │              ↑ design.md 반영 완료 표기이나 실제 미반영 (M-1)
    │              ↑ Validate 시그니처 불일치 (Mi-1)
    ▼
development_process.md ── 구현 태스크
                   ↑ T2-2 병렬 표기 오류 (Mi-2)
                   ↑ LevelAnalyzer 메서드 미반영 (Mi-3)
                   ↑ LevelReloader 흐름 미반영 (Mi-4)
```

**핵심 문제:** implementation_notes.md에서 도입된 설계 변경이 design.md에 반영되지 않아
design.md가 최신 설계를 반영하지 못하는 상태다. design.md를 단일 설계 기준 문서(source of truth)로
유지하려면 C-1, C-2, M-1, M-2를 우선 해결해야 한다.
