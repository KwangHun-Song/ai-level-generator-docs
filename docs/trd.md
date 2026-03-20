# AI Level Generator - Technical Reference Document

## 1. 프로젝트 목적과 범위

ai-level-generator는 Unity Editor 전용 서브프로젝트로, 매치3 퍼즐 게임의 레벨 JSON 파일을 AI(GPT/Claude) 또는 알고리즘을 사용하여 자동 생성하는 도구이다.

**주요 목적:**
- 기존 레벨 파일(MapData JSON)을 분석하여 패턴과 통계를 추출한다.
- 추출된 패턴을 기반으로 프롬프트를 구성하고, OpenAI API 또는 Claude CLI를 통해 새로운 레벨을 생성한다.
- 생성된 레벨을 검증하고, MapData JSON 형식으로 변환하여 파일로 저장한다.
- 에디터 Play Mode에서 생성된 레벨을 즉시 인게임 리로드하여 결과를 확인한다.

**범위:**
- Unity Editor 환경에서만 동작하며 런타임 빌드에 포함되지 않는다.
- 단일 레벨 및 배치(최대 10,000개) 병렬 생성을 지원한다.
- 라이브 서버 환경에서 인게임 리로드는 비활성화된다.
- 튜토리얼 레벨 생성은 범위 밖이다.

## 2. 주요 기술 스택 및 외부 의존성

### 언어 및 플랫폼
- C# / Unity 2022.3.57f1
- .NET Standard 2.1 (Unity 내장)

### 외부 라이브러리 (실제 using 기반)
| 라이브러리 | 용도 | 사용 위치 |
|-----------|------|----------|
| `Newtonsoft.Json` (Json.NET) | JSON 직렬화/역직렬화, JObject/JArray 파싱 | LevelFileWriter, LevelAnalyzer, GPTLevelGenerator, CLILevelGenerator, LevelConverter |
| `Best.HTTP` | OpenAI API HTTP 호출 (HTTPRequest, AsyncHTTPException) | GPTLevelGenerator |
| `NUnit.Framework` | 에디터 단위 테스트 | LevelQueryParserTests, LevelFileIndexTests |

### Unity API 의존
| API | 용도 |
|-----|------|
| `UnityEditor.EditorWindow` | AILevelGeneratorWindow GUI |
| `UnityEditor.EditorPrefs` | API 키, 모델명, 설정값 로컬 저장 |
| `UnityEditor.AssetDatabase` | LevelSheet.asset 로드 |
| `UnityEngine.Application` | streamingAssetsPath, isPlaying 확인 |
| `System.Diagnostics.Process` | Claude CLI 프로세스 실행 |

### 게임 프레임워크 의존
| 클래스/타입 | 용도 |
|------------|------|
| `MapData`, `CellInfoData`, `BlockDataItemRef` | 게임 레벨 데이터 모델 |
| `LevelSheet` | 레벨 번호 - MapName 매핑 ScriptableObject |
| `eBlockDBType`, `CellLayerType`, `BlockColorType` | 게임 열거형 |
| `ClearMissionType`, `MissionCountingType` | 미션 시스템 열거형 |
| `TGTaskGameBoard_Play` | 인게임 리로드 시 게임보드 접근 |
| `TGSDKManager` | 라이브 서버 여부 판별 |
| `AesCipher` | 암호화된 레벨 파일 복호화 |
| `PrototypePackages.Base` | 서버 타겟 타입 |
| `TGEvent.Scene.Game` | 인게임 이벤트 디스패치 |

## 3. 핵심 컴포넌트와 역할

### Editor Window
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `AILevelGeneratorWindow` | Scripts/Editor/AILevelGeneratorWindow.cs | 메인 EditorWindow. Generate/Settings 탭 UI, 배치 생성 오케스트레이션, 진행 상황 표시 |

### Generator (AI 호출)
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `IAILevelGenerator` | Scripts/Editor/Generator/IAILevelGenerator.cs | 생성기 인터페이스. `GenerateAsync(LevelGenerateRequest)` 계약 정의 |
| `GPTLevelGenerator` | Scripts/Editor/Generator/GPTLevelGenerator.cs | OpenAI Chat Completions API 호출, 최대 3회 재시도, Best HTTP 사용 |
| `CLILevelGenerator` | Scripts/Editor/Generator/CLILevelGenerator.cs | Claude CLI 프로세스 실행(`--print --output-format stream-json --verbose --dangerously-skip-permissions`), stdin/stdout 병렬 처리, tool_use 이벤트로 실시간 진행 표시 |
| `LevelSpecUtils` | Scripts/Editor/Generator/LevelSpecUtils.cs | AILevelSpec 후처리 유틸리티 (빈 행 제거 등) |

### Converter (데이터 변환)
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LevelConverter` | Scripts/Editor/Converter/LevelConverter.cs | MapData <-> AILevelSpec 양방향 변환. 셀 플래그 매핑, 기믹 배치, NormalBlock 채우기 |
| `AILevelSpec` | Scripts/Editor/Converter/AILevelSpec.cs | AI 최적화 중간 포맷 정의 (name, moveCount, layout, gimmicks, missions) |
| `GimmickRegistry` | Scripts/Editor/Converter/GimmickRegistry.cs | 기믹 이름 <-> 숫자 코드 매핑, 레이어/미션타입/풋프린트 정보 제공. 30종 이상 기믹 등록 |

### Parser (입력 파싱)
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LevelQueryParser` | Scripts/Editor/Parser/LevelQueryParser.cs | 레벨 쿼리 문자열("1,3-5,10") -> 정수 배열 변환 |
| `LevelFileIndex` | Scripts/Editor/Parser/LevelFileIndex.cs | MapData 폴더 .json 파일 인덱싱, 범위 조회 캐시 |

### Analysis & Validation
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LevelAnalyzer` | Scripts/Editor/LevelAnalyzer.cs | 기존 레벨 파일 로드, 기믹 패턴 통계(LevelPatternStat) 추출 |
| `LevelValidator` | Scripts/Editor/LevelValidator.cs | AILevelSpec 유효성 검증 (레이아웃 크기, 기믹 배치, 미션 정합성, 풋프린트 충돌 등 10개 규칙) |
| `MissionBuilder` | Scripts/Editor/MissionBuilder.cs | 배치된 기믹과 레이아웃 기반 미션 목록 자동 계산 (최대 4개, 카운팅 타입별 로직) |

### Prompt & Output
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LevelPromptBuilder` | Scripts/Editor/Prompt/LevelPromptBuilder.cs | GPT/Claude system/user 메시지 구성. 스키마, 기믹 목록, 샘플 레벨, 패턴 통계 포함. CLILevelGenerator용 `BuildCLIUserTextContent()`는 샘플 내용 대신 파일 경로 목록만 전달(Claude가 Read 도구로 직접 읽음) |
| `LevelFileWriter` | Scripts/Editor/LevelFileWriter.cs | AILevelSpec -> MapData 변환 후 JSON 파일 저장. 기존 파일 백업(최대 10개) |
| `LevelReloader` | Scripts/Editor/LevelReloader.cs | Play Mode에서 인게임 레벨 즉시 리로드 |

### Data Model
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LayoutData`, `CellLayoutInfo` | Scripts/Editor/Layout/LayoutData.cs | 타일 레이아웃 데이터. 플랫 row-major 배열로 셀 정보 저장 |
| `LevelGenerateRequest` | Scripts/Editor/Generator/IAILevelGenerator.cs | 생성 요청 데이터. 타겟 레벨, 샘플(SampleLevels/SampleLevelPaths), 패턴 통계, 허용 기믹, 취소 토큰 등 |
| `LevelPatternStat`, `GimmickCombination` | Scripts/Editor/Generator/IAILevelGenerator.cs | 기믹 패턴 통계 모델 |
| `ValidationResult` | Scripts/Editor/LevelValidator.cs | 검증 결과. IsValid + 오류 목록 |

### Tests
| 클래스 | 파일 | 역할 |
|--------|------|------|
| `LevelQueryParserTests` | Scripts/Tests/Editor/LevelQueryParserTests.cs | LevelQueryParser 단위 테스트 (11개 케이스) |
| `LevelFileIndexTests` | Scripts/Tests/Editor/LevelFileIndexTests.cs | LevelFileIndex 단위 테스트 (6개 케이스) |

## 4. 데이터 흐름 개요

```
입력                         처리                                    출력
─────────────────────────────────────────────────────────────────────────────
Level Query ("1,3-5")        LevelQueryParser.TryParse()            int[] levelNumbers
        │
        ▼
LevelFileIndex.Refresh()     MapData 폴더 스캔                      파일 인덱스 캐시
        │
        ▼
LevelAnalyzer                기존 레벨 JSON 로드 + 분석              MapData[], LevelPatternStat
        │
        ▼
LevelConverter.ToAISpec()    MapData -> AILevelSpec 변환             AILevelSpec[] (샘플)
        │
        ▼
LevelPromptBuilder           system/user 메시지 구성                 프롬프트 텍스트
        │
        ├─ GPTLevelGenerator  OpenAI API 호출                       JSON 응답 -> AILevelSpec
        └─ CLILevelGenerator  Claude CLI 프로세스 실행               stream-json -> AILevelSpec
                │
                ▼
LevelSpecUtils.AutoFixLayout  빈 행 제거 등 후처리                  AILevelSpec (보정됨)
        │
        ▼
MissionBuilder.Build()        기믹 기반 미션 자동 계산               List<AIMissionSpec>
        │
        ▼
LevelValidator.Validate()     10개 규칙 검증                        ValidationResult
        │                                                          (실패 시 재시도, 최대 3회)
        ▼
LevelFileWriter.Write()       AILevelSpec -> MapData 변환 + 저장    {mapName}.json (백업 포함)
        │
        ▼
LevelReloader (선택)          인게임 리로드                          게임 씬에서 레벨 즉시 반영
```
