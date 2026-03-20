# AI Level Generator - 개발 프로세스

## 개요

설계 문서(`design.md`)와 선행 작업 노트(`implementation_notes.md`)를 기반으로
구현 태스크를 단계별로 정리한다.

병렬 진행 가능한 태스크는 🔀로 표시한다.
선행 작업(코드 외 준비)은 Phase 0에 별도로 정리한다.

---

## Phase 0: 선행 작업 (코드 구현 전 완료 필요)

이 단계는 코드 작업이 아닌 데이터 조사 및 준비 작업이다.
Phase 1의 `GimmickRegistry` 초기화 데이터로 직접 사용된다.

### P0-1. 기믹 매핑 테이블 작성 [최우선]

**작업 내용:**

`BlockDataDBSOEnum.cs`의 `eBlockDBGimmick` enum (71개)을 기반으로 아래 항목을 매핑한다:

| 항목 | 출처 |
|------|------|
| gimmickNumber (1~71) | eBlockDBGimmick / 100 |
| 기믹 이름 (영문, 예: Box, Sand) | eBlockDBGimmick 주석 |
| BlockType | Enums.cs BlockType enum |
| CellLayerType | BlockType 범위 규칙 자동 결정 |
| ClearMissionType | Enums.cs ClearMissionType enum (없으면 null) |
| MissionCountingType | Gather / Crack / UpperGimmickDestroy / PaintFloor |
| 생성형 기믹 자식 이름 | 기믹 클래스 코드 확인 |
| MVP 포함 여부 | 별도 딕셔너리 필요 기믹 제외 |

**완료 기준:** `Assets/ai-level-generator/docs/features/ai-level-generator/gimmick_mapping_table.md` 파일로 저장. 71개 기믹 모두 항목 완성.

---

### P0-2. startCellInfoList 기본값 분석

**작업 내용:**

기존 레벨 JSON 3~5개를 열어 `startCellInfoList`와 `isCreateBlock=true` 셀의 대응 관계를 분석한다.

확인 항목:
- `ProbabilityValue`의 공통 기본값 존재 여부
- `BlockColorType`이 셀별로 다른지 여부
- `BoardCreateBlockInfo` 필드의 일반적인 값

**완료 기준:** `implementation_notes.md`의 "startCellInfoList 구조 파악" 항목에 분석 결과 및 `LevelConverter`에서 사용할 기본값 결론 기록.

---

### P0-3. 레벨 스크린샷 일괄 생성

**작업 내용:**

기존 배치 스크린샷 툴로 전체 레벨 스크린샷 생성.
저장 위치: GPTLevelGenerator에서 참조 가능한 경로에 `{mapName}.png` 형식으로 저장.

**완료 기준:** 주요 레벨 파일에 대응하는 `.png` 파일이 지정 경로에 존재함.

---

## Phase 1: 기반 데이터 구조

Phase 0 완료 후 진행. 이 단계의 태스크들은 🔀 병렬로 진행 가능하다.

### T1-1. AILevelSpec 데이터 클래스 정의 🔀

**파일:** `Scripts/Editor/Converter/AILevelSpec.cs`

**구현 내용:**
- `AILevelSpec`, `AIGimmickPlacement`, `AIMissionSpec` 클래스 정의
- Newtonsoft.Json 직렬화용 어트리뷰트 추가 (필요 시)

**완료 기준:**
- 클래스 정의 컴파일 오류 없음
- 단위 테스트: `AILevelSpec` 인스턴스를 `JsonConvert.SerializeObject`로 직렬화 후 역직렬화, 값 일치 확인

---

### T1-2. GimmickRegistry 구현 🔀

**파일:** `Scripts/Editor/Converter/GimmickRegistry.cs`

**의존성:** P0-1 기믹 매핑 테이블

**구현 내용:**
- 매핑 테이블 기반 `GetName`, `GetRef`, `GetCellLayerType`, `GetClearMissionType`, `GetMissionCountingType`, `IsMissionTarget`, `GetChildGimmick` 구현
- MVP 단계: 하드코딩 딕셔너리로 초기화 (MVP 포함 기믹만)
- BlockType 범위 규칙으로 `CellLayerType` 자동 결정 로직 포함

**완료 기준:**
- `GetName(3, 201)` → `"Sand_lv1"` 반환
- `GetRef("Sand_lv1")` → `{BlockDBType=3, Index=201, LayerType=2(Bottom)}` 반환
- `GetClearMissionType("Sand_lv1")` → `ClearMissionType.Gimmick_Sand` 반환
- 알 수 없는 이름 입력 시 예외 throw 또는 null 반환 (설계 방향 결정 후 일관 적용)

---

### T1-3. LevelValidator 구현 🔀

**파일:** `Scripts/Editor/LevelValidator.cs`

**의존성:** T1-1 (AILevelSpec)

**구현 내용:**
- `ValidationResult` 클래스 (isValid, List\<string\> errors)
- `Validate(AILevelSpec spec, LayoutData layout)` 메서드
  - `CheckGimmicksOnGroundOnly`: isGround=false 셀에 기믹 배치 여부
  - `CheckMissionCount`: 미션 수 1~4개
  - `CheckMissionGimmickExists`: 미션 기믹이 gimmicks 목록에 실제 존재하는지
  - `CheckMissionCountMatchesPlaced`: 미션 count <= 실제 배치 수량
  - `CheckMoveCount`: moveCount > 0
  - `CheckLayoutSize`: column, row가 layout 배열 크기와 일치

**완료 기준:**
- 유효한 AILevelSpec 입력 시 `isValid=true` 반환
- 각 규칙 위반 케이스별로 해당 오류 메시지 포함된 `ValidationResult` 반환
- 여러 규칙 동시 위반 시 모든 오류 메시지 포함됨

---

### T1-4. IAILevelGenerator 인터페이스 및 LevelGenerateRequest 정의 🔀

**파일:** `Scripts/Editor/Generator/IAILevelGenerator.cs`

**구현 내용:**
- `IAILevelGenerator` 인터페이스 (`Task<AILevelSpec> GenerateAsync(LevelGenerateRequest)`)
- `LevelGenerateRequest` 클래스 정의
- `LevelPatternStat`, `GimmickCombination` 클래스 정의

**완료 기준:**
- 인터페이스 및 클래스 정의 컴파일 오류 없음

---

## Phase 2: 레이아웃 DB 및 레벨 분석

Phase 1 완료 후 진행. T2-2는 T2-1의 LayoutData 클래스 정의에 의존하므로 순차 진행한다.

### T2-1. LevelLayoutDatabase ScriptableObject 정의

**파일:**
- `Scripts/Editor/Layout/LevelLayoutDatabase.cs`
- `Scripts/Editor/Layout/LevelLayoutDatabaseBuilder.cs`
- `SOData/LevelLayoutDatabase.asset` (에셋 생성)

**구현 내용:**
- `LayoutData`, `CellLayoutInfo` 클래스 정의 (List\<List\<CellLayoutInfo\>\> 직렬화 방식)
- `LevelLayoutDatabase : ScriptableObject` - `GetRandom(allowFlipH, allowFlipV, allowRotate180)` 구현
  - 수평/수직 반전 변형 로직 포함 (90/270도 회전 제외)
- `LevelLayoutDatabaseBuilder` - Unity 메뉴 `AI Level Generator > Rebuild Layout DB` 등록

**완료 기준:**
- `LevelLayoutDatabase.asset` ScriptableObject 에셋 생성 성공
- `GetRandom(true, false, false)` 호출 시 수평 반전 적용된 레이아웃 반환
- 메뉴 `AI Level Generator > Rebuild Layout DB` 클릭 시 빌드 실행 (Phase 2 완료 후 완전 동작)

---

### T2-2. LevelAnalyzer 구현

**파일:** `Scripts/Editor/LevelAnalyzer.cs`

**의존성:** T1-2 (GimmickRegistry), T1-1 (AILevelSpec), T2-1 (LayoutData)

**구현 내용:**
- `LoadAllLevels()`: `StreamingAssets/JsonData/MapData/*.json` 전체 로드 및 `MapData[]` 반환
- `LoadLevelsInRange(centerLevel, range, maxCount)`: 번호 범위 내 레벨 랜덤 선택
- `ExtractPatternStat(MapData[])`: `LevelPatternStat` 산출
  - 기믹 출현 빈도, 조합 패턴, 수량 범위, 평균 무브 수 집계
- `ExtractLayout(MapData)`: `LayoutData` 추출 (isGround, isPath, isCreateBlock 등)

**완료 기준:**
- `LoadLevelsInRange(153, 10, 3)` 호출 시 ME143~ME163 범위에서 3개 이하 반환
- `ExtractPatternStat` 결과에 `AverageMoveCount`가 0보다 큰 값으로 채워짐
- `ExtractLayout` 결과의 `cells` 크기가 원본 `MapData.totalColumn × totalRow`와 일치

---

## Phase 3: 변환기

Phase 1 완료 후 진행.

### T3-1. LevelConverter 구현

**파일:** `Scripts/Editor/Converter/LevelConverter.cs`

**의존성:** T1-1 (AILevelSpec), T1-2 (GimmickRegistry), P0-2 (startCellInfoList 기본값)

**구현 내용:**

**ToAISpec(MapData) → AILevelSpec:**
- cells 배열 순회하여 layout 2D char 배열 구성 (G/C/P/B/" " 매핑)
- blockDataItemRefs에서 기믹 추출 → `GimmickRegistry.GetName()`으로 이름 변환
- missionList → AIMissionSpec 목록 변환

**ToMapData(AILevelSpec, mapName) → MapData:**
- layout → CellInfoData[,] 재구성 (isGround, isPath, isCreateBlock 플래그)
- gimmicks → 레이어별 blockDataItemRefs 배치 (`GimmickRegistry.GetCellLayerType()` 사용)
- `startCellInfoList`: "C" 셀에서 자동 생성 (P0-2에서 결정된 기본값 사용)
- `missionList`: `GimmickRegistry.GetClearMissionType/GetMissionCountingType()` 사용
- `readyBlockList`, `gimmickCreateBoosterInfoList`: 빈 리스트
- 알 수 없는 기믹명 → 예외 throw

**완료 기준:**
- `ToAISpec(LoadedMapData_ME153)` 결과:
  - `layout` 크기가 원본 9×12와 일치
  - index=201 셀 → `"Sand_lv1"` gimmick 항목 존재
- `ToMapData(aiSpec)` 결과:
  - `startCellInfoList` 길이 = layout에서 "C" 셀 수와 일치
  - missionList의 첫 번째 항목에 `ClearMissionType` 값이 설정됨
- 왕복 변환(MapData → AILevelSpec → MapData) 시 `cells` 기믹 배치 일치

---

## Phase 4: 생성기 구현

Phase 3 완료 후 진행. T4-1과 T4-2는 🔀 병렬로 진행 가능하다.

### T4-1. LevelPromptBuilder 구현 🔀

**파일:** `Scripts/Editor/Prompt/LevelPromptBuilder.cs`

**의존성:** T1-1 (AILevelSpec), T1-2 (GimmickRegistry), T1-4 (LevelGenerateRequest)

**구현 내용:**
- `BuildSystemMessage()`: AILevelSpec 스키마 설명, 레이아웃 기호 범례, 기믹 목록, 미션 규칙, 무브 수 가이드라인 포함
- `BuildUserMessage(LevelGenerateRequest)`: 샘플 레벨 + 요청 내용
  - 스크린샷 있을 때: multipart (image_url + text) 메시지 배열 구성
  - 스크린샷 없을 때: 텍스트 전용
- `BuildRetryUserMessage(string previousErrors)`: 재시도 시 이전 에러 포함 메시지

**완료 기준:**
- `BuildSystemMessage()` 결과에 `"layout"`, `"gimmicks"`, `"missions"` 키워드 포함
- 스크린샷 경로 있을 때 메시지 배열에 `image_url` 타입 항목 포함
- 스크린샷 경로 없을 때 텍스트 전용으로 fallback됨

---

### T4-2. GPTLevelGenerator 구현 🔀

**파일:** `Scripts/Editor/Generator/GPTLevelGenerator.cs`

**의존성:** T1-1, T1-3 (LevelValidator), T1-4, T4-1 (LevelPromptBuilder)

**구현 내용:**
- Best HTTP를 사용하여 OpenAI Chat Completions API 호출 (`async/await Task` 기반)
  - POST `https://api.openai.com/v1/chat/completions`
  - `response_format: { type: "json_object" }`
  - 모델: `EditorPrefs.GetString("AILevelGen_Model", "gpt-4o")`
  - API 키: `EditorPrefs.GetString("AILevelGen_ApiKey")`
- JSON 파싱 → AILevelSpec 역직렬화 → LevelValidator 검증
- 실패 시 최대 3회 재시도 (`LevelPromptBuilder.BuildRetryUserMessage()` 사용)
- 3회 모두 실패 시 예외 throw

**완료 기준:**
- API 키가 없을 때 즉시 예외 throw (API 호출 없이)
- 유효한 JSON 응답 시 AILevelSpec 반환
- 잘못된 JSON 응답을 모킹했을 때 최대 3회 재시도 후 예외 throw
  (실제 API 호출 없이 응답 파싱 경로만 테스트 가능 시)

---

### T4-3. RuleBasedLevelGenerator 구현

**파일:** `Scripts/Editor/Generator/RuleBasedLevelGenerator.cs`

**의존성:** T1-1, T1-2 (GimmickRegistry), T1-3 (LevelValidator), T1-4, T2-1 (LevelLayoutDatabase)

**구현 내용:**

설계 문서의 알고리즘 개요 5단계 구현:
1. `LevelLayoutDatabase.GetRandom()` 레이아웃 선택
2. `PatternStat.CommonCombinations` 가중치 기반 랜덤 기믹 조합 선택
3. isGround=true 셀에만 기믹 배치 (`GetCellLayerType()`으로 레이어 결정)
4. 미션 자동 결정 (최대 4개, `GetChildGimmick()` 포함)
5. 무브 수 결정 (`AverageMoveCount ±20%`)
6. LevelValidator 검증, 실패 시 최대 5회 재시도

**완료 기준:**
- `GenerateAsync(request)` 실행 시 LevelValidator를 통과하는 AILevelSpec 반환
- 반환된 spec의 미션 수가 1~4개
- moveCount가 0보다 큰 값

---

## Phase 5: 파일 처리

Phase 3 완료 후 진행. T5-1과 T5-2는 🔀 병렬로 진행 가능하다.

### T5-1. LevelFileWriter 구현 🔀

**파일:** `Scripts/Editor/LevelFileWriter.cs`

**의존성:** T3-1 (LevelConverter)

**구현 내용:**
- `Write(string mapName, MapData mapData)`:
  - 기존 파일 백업: `StreamingAssets/JsonData/MapData/backup/{mapName}_{yyyyMMdd_HHmmss}.bak`
  - 동일 mapName 백업 10개 초과 시 가장 오래된 것부터 삭제
  - `JsonConvert.SerializeObject(mapData, Formatting.Indented)`로 직렬화
  - `StreamingAssets/JsonData/MapData/{mapName}.json`에 저장

**완료 기준:**
- `Write("ME153_test", mapData)` 후 `ME153_test.json` 파일 생성됨
- 11번 반복 Write 후 백업 파일이 10개로 유지됨 (오래된 것 자동 삭제)
- 원본 파일 없을 때 백업 없이 신규 저장

---

### T5-2. LevelReloader 구현 🔀

**파일:** `Scripts/Editor/LevelReloader.cs`

**구현 내용:**
- `CanReload(int lastGeneratedLevelNumber)`: 활성화 조건 체크
  - `Application.isPlaying && 비라이브 서버 && lastGeneratedLevelNumber > 0`
- `ReloadLevelAsync(int levelIndex)`:
  - `User.SetLevel(levelIndex)`
  - `ServerEmulator.SaveServerUserData()`
  - `dispatcher.Cast.SceneGame.DoSendEvent(EventBoardPage.GAME_RESULT_NEXT_MATCH)`

**완료 기준:**
- `CanReload(0)` → false
- Play Mode 진입 전 `CanReload(153)` → false
- Play Mode에서 라이브 서버 아닐 때 `CanReload(153)` → true
- `ReloadLevelAsync` 호출 시 Play Mode 아니면 즉시 예외 throw

---

## Phase 6: EditorWindow GUI

Phase 4, 5 완료 후 진행.

### T6-1. AILevelGeneratorWindow 구현

**파일:** `Scripts/Editor/AILevelGeneratorWindow.cs`

**의존성:** Phase 1~5 전체

**구현 내용:**

**설정 탭 (EditorPrefs 저장):**
- API Key 입력 필드 (PasswordField)
- GPT 모델명 입력 필드 (기본값 `gpt-4o`)

**생성 탭:**
- 대상 레벨 번호 입력
- 생성 방식 선택: GPT / 규칙 기반 (RadioButton 또는 Toggle)
- [생성하기] 버튼 (비동기 진행 중 비활성화)
- 진행 상태 표시 (에디터 프로그레스 바 또는 상태 레이블)
- 생성 완료 후 결과 미리보기 (AILevelSpec JSON 요약)
- [인게임 리로드] 버튼 (`LevelReloader.CanReload()` 조건부 활성화)

**에러 처리:**
- API 키 미설정, GPT 3회 실패 등 → `EditorUtility.DisplayDialog`
- 파일 저장 실패 → 콘솔 에러 + DisplayDialog

**완료 기준:**
- 메뉴 `AI Level Generator > Open` 클릭 시 창 열림
- API 키 미설정 상태에서 [생성하기] 클릭 시 오류 다이얼로그 표시
- Play Mode 아닐 때 [인게임 리로드] 버튼 비활성화
- GPT 생성 성공 시 콘솔에 저장 경로 로그 출력

---

## Phase 7: 통합 테스트

Phase 6 완료 후 진행.

### T7-1. E2E 흐름 테스트

**테스트 항목:**

| # | 시나리오 | 기대 결과 |
|---|----------|-----------|
| 1 | GPT 생성: 레벨 번호 입력 → [생성하기] → 파일 저장 확인 | `ME{번호}.json` 생성, 백업 파일 존재 |
| 2 | 규칙 기반 생성: 동일 흐름 | 동일 |
| 3 | 잘못된 API 키로 GPT 생성 시도 | 에러 다이얼로그 표시, 파일 미생성 |
| 4 | Play Mode에서 생성 후 [인게임 리로드] 클릭 | 인게임 해당 레벨 로드됨 |
| 5 | 기존 레벨 번호로 생성 (덮어쓰기) | 백업 파일 생성 + 원본 업데이트됨 |
| 6 | LevelLayoutDB Rebuild 메뉴 실행 | `LevelLayoutDatabase.asset` 갱신됨 |

---

## 태스크 의존성 요약

```
Phase 0: P0-1, P0-2, P0-3  (독립)
    │
Phase 1: T1-1, T1-2(P0-1 필요), T1-3, T1-4  (병렬 가능)
    │
Phase 2: T2-1 → T2-2  (순차)
Phase 3: T3-1  (T1-2, P0-2 필요)
    │
Phase 4: T4-1, T4-2  (병렬 가능), T4-3  (T4-1 이후)
Phase 5: T5-1, T5-2  (병렬 가능)
    │
Phase 6: T6-1  (Phase 4, 5 완료 필요)
    │
Phase 7: T7-1
```

---

## 태스크 완료 현황

| 태스크 | 설명 | 상태 |
|--------|------|------|
| P0-1 | 기믹 매핑 테이블 작성 | 완료 |
| P0-2 | startCellInfoList 기본값 분석 | 완료 |
| P0-3 | 레벨 스크린샷 일괄 생성 | 미완료 (수동 실행 필요) |
| T1-1 | AILevelSpec 데이터 클래스 | 완료 |
| T1-2 | GimmickRegistry | 완료 |
| T1-3 | LevelValidator | 완료 |
| T1-4 | IAILevelGenerator / LevelGenerateRequest | 완료 |
| T2-1 | LevelLayoutDatabase SO | 완료 |
| T2-2 | LevelAnalyzer | 완료 |
| T3-1 | LevelConverter | 완료 |
| T4-1 | LevelPromptBuilder | 완료 |
| T4-2 | GPTLevelGenerator | 완료 |
| T4-3 | RuleBasedLevelGenerator | 완료 |
| T5-1 | LevelFileWriter | 완료 |
| T5-2 | LevelReloader | 완료 |
| T6-1 | AILevelGeneratorWindow | 완료 |
| T7-1 | 통합 테스트 | 미완료 |
