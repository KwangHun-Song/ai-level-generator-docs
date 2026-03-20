# AI Level Generator - 구조 및 아키텍처 개요

## 1. 디렉토리 구조

```
Assets/ai-level-generator/
├── Scripts/
│   ├── Editor/                          # 에디터 전용 코드 (전체)
│   │   ├── AILevelGeneratorWindow.cs    # 메인 EditorWindow (UI + 오케스트레이션)
│   │   ├── LevelAnalyzer.cs            # 기존 레벨 파일 로드 및 패턴 분석
│   │   ├── LevelFileWriter.cs          # 레벨 파일 저장 및 백업 관리
│   │   ├── LevelReloader.cs            # 인게임 레벨 리로드
│   │   ├── LevelValidator.cs           # AILevelSpec 유효성 검증
│   │   ├── MissionBuilder.cs           # 기믹 기반 미션 자동 계산
│   │   │
│   │   ├── Converter/                   # 데이터 변환 레이어
│   │   │   ├── AILevelSpec.cs          # AI 중간 포맷 정의
│   │   │   ├── GimmickRegistry.cs      # 기믹 이름/코드 매핑 레지스트리
│   │   │   └── LevelConverter.cs       # MapData <-> AILevelSpec 양방향 변환
│   │   │
│   │   ├── Generator/                   # AI 생성기 레이어
│   │   │   ├── IAILevelGenerator.cs    # 생성기 인터페이스 + 요청/통계 모델
│   │   │   ├── GPTLevelGenerator.cs    # OpenAI API 기반 생성기
│   │   │   ├── CLILevelGenerator.cs    # Claude CLI 기반 생성기
│   │   │   └── LevelSpecUtils.cs       # AILevelSpec 후처리 유틸리티
│   │   │
│   │   ├── Layout/                      # 레이아웃 데이터
│   │   │   └── LayoutData.cs           # LayoutData, CellLayoutInfo 정의
│   │   │
│   │   ├── Parser/                      # 입력 파싱 레이어
│   │   │   ├── LevelQueryParser.cs     # 쿼리 문자열 파서
│   │   │   └── LevelFileIndex.cs       # 파일 인덱스 캐시
│   │   │
│   │   └── Prompt/                      # 프롬프트 구성 레이어
│   │       └── LevelPromptBuilder.cs   # system/user 메시지 빌더
│   │
│   └── Tests/
│       └── Editor/                      # 에디터 단위 테스트
│           ├── LevelQueryParserTests.cs # LevelQueryParser 테스트 (11 케이스)
│           └── LevelFileIndexTests.cs   # LevelFileIndex 테스트 (6 케이스)
│
└── docs/                                # 프로젝트 문서
    ├── convention/                      # 코딩/워크플로우 컨벤션
    ├── features/                        # 피처별 concept/design/trd 문서
    └── plans/                           # 계획 문서
```

### 폴더별 역할

| 폴더 | 역할 |
|------|------|
| `Scripts/Editor/` | 모든 프로덕션 코드. Unity Editor 전용으로 빌드에 포함되지 않음 |
| `Scripts/Editor/Converter/` | 게임 데이터(MapData)와 AI 중간 포맷(AILevelSpec) 사이의 변환. 기믹 레지스트리 포함 |
| `Scripts/Editor/Generator/` | AI 생성기 인터페이스와 구현체(GPT, CLI). 요청/응답 모델 정의 |
| `Scripts/Editor/Layout/` | 타일 레이아웃 데이터 모델 |
| `Scripts/Editor/Parser/` | 사용자 입력 파싱 및 파일 시스템 인덱싱 |
| `Scripts/Editor/Prompt/` | AI에 전달할 프롬프트 텍스트 구성 |
| `Scripts/Tests/Editor/` | NUnit 기반 에디터 테스트 |
| `docs/` | 프로젝트 문서 (컨벤션, 피처 문서, 계획) |

## 2. 아키텍처 레이어

```
┌─────────────────────────────────────────────────────┐
│                  Presentation Layer                  │
│              AILevelGeneratorWindow                  │
│         (EditorWindow GUI + 오케스트레이션)            │
└───────────────┬─────────────────────────────────────┘
                │ 호출
┌───────────────▼─────────────────────────────────────┐
│                  Service Layer                       │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │LevelAnalyzer│  │LevelValidator│  │MissionBuilder│ │
│  └─────────────┘  └──────────────┘  └────────────┘ │
│  ┌───────────────────┐  ┌────────────────────────┐  │
│  │ LevelPromptBuilder│  │    LevelFileWriter     │  │
│  └───────────────────┘  └────────────────────────┘  │
│  ┌─────────────────┐                                │
│  │  LevelReloader  │                                │
│  └─────────────────┘                                │
└───────────────┬─────────────────────────────────────┘
                │ 호출
┌───────────────▼─────────────────────────────────────┐
│               Generator Layer                       │
│         IAILevelGenerator (인터페이스)                │
│  ┌───────────────────┐  ┌────────────────────────┐  │
│  │ GPTLevelGenerator │  │  CLILevelGenerator     │  │
│  │  (OpenAI API)     │  │  (Claude CLI Process)  │  │
│  └───────────────────┘  └────────────────────────┘  │
└───────────────┬─────────────────────────────────────┘
                │ 의존
┌───────────────▼─────────────────────────────────────┐
│               Data Layer                            │
│  ┌──────────────┐  ┌───────────────┐                │
│  │LevelConverter│  │GimmickRegistry│                │
│  └──────────────┘  └───────────────┘                │
│  ┌───────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │AILevelSpec│  │  LayoutData  │  │LevelFileIndex│ │
│  └───────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────────┐  ┌───────────────────┐        │
│  │LevelQueryParser  │  │ LevelSpecUtils    │        │
│  └──────────────────┘  └───────────────────┘        │
└───────────────┬─────────────────────────────────────┘
                │ 의존
┌───────────────▼─────────────────────────────────────┐
│            Game Framework Layer                      │
│   MapData, CellInfoData, BlockDataItemRef,          │
│   LevelSheet, eBlockDBType, CellLayerType,          │
│   ClearMissionType, MissionCountingType,            │
│   TGTaskGameBoard_Play, TGSDKManager, AesCipher     │
└─────────────────────────────────────────────────────┘
```

## 3. 주요 클래스/인터페이스 목록

### 인터페이스

| 인터페이스 | 메서드 | 역할 |
|-----------|--------|------|
| `IAILevelGenerator` | `Task<AILevelSpec> GenerateAsync(LevelGenerateRequest, Action<string>)` | AI 레벨 생성기 계약. GPT와 CLI 구현체가 이 인터페이스를 구현 |

### 열거형

| 열거형 | 정의 위치 | 값 |
|--------|----------|-----|
| `SampleStrategy` | IAILevelGenerator.cs | `Nearby`, `Random` |
| `Tab` (private) | AILevelGeneratorWindow.cs | `Generate`, `Settings` |
| `GenerationBackend` (private) | AILevelGeneratorWindow.cs | `OpenAI`, `ClaudeCLI` |

### 데이터 클래스

| 클래스 | 역할 |
|--------|------|
| `AILevelSpec` | AI 중간 포맷. name, moveCount, column, row, layout(2D 문자열), gimmicks, missions |
| `AIGimmickPlacement` | 기믹 배치 정보: x, y, type, layer |
| `AIMissionSpec` | 미션 항목: type, count |
| `LevelGenerateRequest` | 생성 요청 데이터: 타겟 레벨, 샘플, 패턴 통계, 허용 기믹, 취소 토큰 |
| `LevelPatternStat` | 기믹 패턴 통계: 출현 빈도, 조합, 수량 범위, 평균 무브 수 |
| `GimmickCombination` | 기믹 조합 항목: 기믹 타입 배열 + 가중치 |
| `GimmickRef` | 기믹 참조: BlockDBType, Index, LayerType |
| `LayoutData` | 타일 레이아웃: Column, Row, Cells(플랫 row-major) |
| `CellLayoutInfo` | 셀 레이아웃 정보: X, Y, IsGround, IsPath, IsCreateBlock, IsGoal, IsBlockGenerator |
| `ValidationResult` | 검증 결과: IsValid, Errors 리스트 |
