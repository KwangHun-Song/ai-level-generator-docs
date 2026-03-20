# AI Level Generator - 실행 흐름

## 1. 전체 흐름 요약

```
Editor Window 열기
    → Settings 탭에서 API Key/모델/백엔드 설정
    → Generate 탭에서 Level Query 입력
    → [Generate] 클릭
    → 쿼리 파싱 → 파일 인덱스 갱신 → 샘플 로드/분석 → AI 호출 → 검증 → 파일 저장
    → (선택) [Reload In-Game] 클릭 → 인게임 리로드
```

## 2. Editor Window 열기

**진입점:** Unity 메뉴 `AI Level Generator > Open`

```csharp
[MenuItem("AI Level Generator/Open")]
public static void OpenWindow()
```

`OnEnable()`에서 수행하는 초기화:
1. EditorPrefs에서 설정값 복원 (API Key, 모델, Base URL, 샘플 전략, 쿼리, 동시 요청 수)
2. 모델 목록 캐시 복원 (쉼표 구분 문자열)
3. 모델 목록이 비어있고 API Key가 있으면 `FetchModelsAsync()` 자동 호출
4. Generation Backend 설정 복원 + `CLILevelGenerator.FindClaudeExecutable()`로 CLI 경로 탐색
5. CLI 미감지 시 백엔드를 OpenAI로 자동 복원
6. `LevelFileIndex` 초기화 (MapData 폴더 경로)

## 3. 설정 흐름 (Settings 탭)

### API Settings
- API Key: EditorPrefs에 `PasswordField`로 저장
- Base URL: 기본값 `https://api.openai.com`, LiteLLM 프록시 지원
- Model: API에서 가져온 목록 중 `openai/gpt-(4o|5+)` 패턴에 맞는 모델만 필터링하여 드롭다운 표시

### Generation Settings
- Max Parallel: 1-5 (SemaphoreSlim 동시 요청 제한, 3 이하 권장)
- Sample Strategy: Nearby(대상 +-10 범위) / Random(전체 중 무작위)
- Sample Count: 1-10 (로드할 샘플 레벨 수)

### Generation Backend
- OpenAI API: 항상 선택 가능
- Claude CLI: `FindClaudeExecutable()`이 PATH 또는 알려진 설치 경로에서 `claude`를 찾은 경우에만 활성화
- CLI 선택 시 모델명 입력 필드 표시 (기본값: `claude-sonnet-4-6`)

## 4. 생성 흐름 (Generate 탭)

### 4.1 입력 검증

```
사용자 입력: Level Query 텍스트 필드 (예: "1,3-5,10")
    │
    ▼
LevelQueryParser.TryParse(_levelQuery, out int[] parsedLevels, out string parseError)
    │
    ├─ 성공: "레벨 N개 생성 예정" 메시지 표시, Generate 버튼 활성화
    └─ 실패: 오류 메시지 표시, Generate 버튼 비활성화
```

쿼리 파싱 규칙:
- 쉼표(`,`)로 항목 구분
- 하이픈(`-`)으로 범위 지정 (예: `3-5` -> `[3,4,5]`)
- 중복 제거, 오름차순 정렬
- 범위 최대 10,000, 레벨 번호 1 이상

### 4.2 사전 검증

`StartGeneration()` 호출 시:
1. OpenAI 백엔드이면 API Key 필수 체크
2. 100개 초과 시 확인 다이얼로그 표시

### 4.3 배치 생성 실행 (StartGeneration)

```
Phase 0: 상태 초기화
    _completedCount = 0, _totalCount = levelNumbers.Length
    _cts = new CancellationTokenSource()
    EditorApplication.update += RepaintIfGenerating (UI 갱신 루프)

Phase 1a: 요청 준비 (스레드 풀 병렬)
    ├─ _fileIndex.Refresh()                           // 메인 스레드에서 1회
    ├─ BuildMapNameCache()                            // LevelSheet에서 Level->MapName 딕셔너리
    ├─ ComputeAllowedGimmickTypes(_fileIndex)         // 사용된 기믹 이름 집합 (캐시)
    │
    └─ BuildRequestDataAsync() x N (레벨 수만큼 병렬)
        ├─ await Task.Run(LevelAnalyzer.LoadLevelsInRange)  // 샘플 MapData 로드 (스레드 풀)
        │   또는 await Task.Run(LevelAnalyzer.LoadMapDataFromFile)  // Random 전략
        ├─ LevelConverter.ToAISpec()                  // 샘플 MapData -> AILevelSpec
        ├─ await Task.Run(LevelAnalyzer.ExtractPatternStat) // 패턴 통계 추출 (스레드 풀)
        ├─ ResolveScreenshotPaths()                   // 스크린샷 경로 해석 (메인 스레드)
        └─ SampleLevelPaths 구성                      // sampleSpec 이름 기반 .json 경로 목록 (CLILevelGenerator용)

Phase 1b: Unity API 작업 (메인 스레드)
    ├─ ResolveMapName()                               // LevelSheet에서 맵 이름 조회
    └─ IAILevelGenerator 인스턴스 생성                  // 백엔드에 따라 GPT 또는 CLI

Phase 2: 병렬 생성 (Task.WhenAll + SemaphoreSlim)
    └─ GenerateOneAsync() x N
        ├─ sem.WaitAsync(ct)                          // 동시 요청 수 제한
        ├─ generator.GenerateAsync(request)           // AI 호출 (아래 상세)
        ├─ spec.name = mapName
        └─ _writer.Write(mapName, spec)               // 파일 저장 (lock)

Phase 3: 완료 요약
    "완료: N개 성공, M개 실패"
```

### 4.4 단일 레벨 AI 생성 (GPTLevelGenerator)

```
attempt 1~3:
    │
    ├─ LevelPromptBuilder.BuildSystemMessage()        // 기믹 목록, 스키마, 규칙
    ├─ LevelPromptBuilder.BuildUserMessage()          // 샘플 레벨, 패턴 통계, 요청
    │   (스크린샷이 있으면 base64 image_url 포함 multipart)
    │
    ├─ CallOpenAIAsync()                              // Best HTTP POST
    │   ├─ response_format: json_object
    │   ├─ temperature: gpt-5 계열=1.0, 그 외=0.7
    │   └─ 90초 타임아웃 + CancellationToken 연결
    │
    ├─ ParseResponse()                                // choices[0].message.content -> AILevelSpec
    ├─ LevelSpecUtils.AutoFixLayout()                 // 빈 행 제거
    ├─ MissionBuilder.Build()                         // 미션 재계산 (GPT 미션 폐기)
    └─ LevelValidator.Validate()
        ├─ 성공: return spec
        └─ 실패: 오류를 다음 시도 프롬프트에 포함 (대화 히스토리에 assistant + user 추가)
```

### 4.5 단일 레벨 AI 생성 (CLILevelGenerator)

```
attempt 1~3:
    │
    ├─ BuildCLIPrompt()                               // system + user 텍스트 결합
    │   ├─ LevelPromptBuilder.BuildSystemMessage()
    │   └─ SampleLevelPaths가 있으면: BuildCLIUserTextContent()  // 파일 경로만 전달, Claude가 Read 도구로 직접 읽음
    │       없으면: BuildUserMessage() → ExtractTextFromParts()  // 샘플 내용 임베딩 폴백
    │
    ├─ FindClaudeExecutable()                         // PATH + 알려진 경로 탐색
    │
    ├─ RunCLIAsync()
    │   ├─ ProcessStartInfo: claude --print --output-format stream-json --verbose
    │   │                         --dangerously-skip-permissions --model {model}
    │   ├─ stdin: Task.Run으로 비동기 쓰기 (64KB 파이프 버퍼 초과 대응)
    │   ├─ stdout: ReadLineAsync + Task.WhenAny + Task.Delay(Infinite, ct)
    │   │   └─ ParseStreamLine() → (displayMsg, assistantText, resultFinal) 3-튜플
    │   │       ├─ type="assistant" + tool_use 블록 → "📖 읽기: path" 등 도구 호출 실시간 표시
    │   │       ├─ type="assistant" + text 블록    → latestAssistantText 저장 (폴백용)
    │   │       └─ type="result"                  → finalResult 저장 (우선 사용)
    │   └─ 300초 타임아웃 + CancellationToken 연결
    │
    ├─ ExtractJsonFromText()                          // ```json``` 코드블록 또는 { ~ } 추출
    ├─ JsonConvert.DeserializeObject<AILevelSpec>()
    ├─ LevelSpecUtils.AutoFixLayout()
    ├─ MissionBuilder.Build()
    └─ LevelValidator.Validate()
        ├─ 성공: return spec
        └─ 실패: 오류를 retryErrors로 전달 → BuildCLIPrompt에 포함
```

### 4.6 검증 규칙 (LevelValidator)

`Validate(AILevelSpec)` 에서 수행하는 10개 검사:

| 규칙 | 내용 |
|------|------|
| CheckLayoutSize | layout 행/열 수가 spec.row/column과 일치하는지 |
| CheckMoveCount | moveCount > 0 |
| CheckMissionCount | 미션 1~4개 |
| CheckGimmicksOnGroundOnly | 기믹이 G 또는 B 셀에만 배치되었는지 |
| CheckMissionGimmickExists | 미션 기믹이 배치 목록에 존재하는지 |
| CheckMissionCountMatchesPlaced | 미션 수량이 배치 수/에너지를 초과하지 않는지 |
| CheckDuplicateMissions | 동일 타입 또는 동일 ClearMissionType 미션 중복 검사 |
| CheckColumnRowBounds | column, row > 0 |
| CheckLargeGimmickFootprintOnGround | 2x2/3x3 기믹의 전체 풋프린트가 G/B 셀인지 |
| CheckLargeGimmickFootprintConflict | 대형 기믹 풋프린트와 다른 mid 레이어 기믹의 충돌 |

### 4.7 파일 저장 (LevelFileWriter)

```
Write(mapName, spec)
    ├─ LevelConverter.ToMapData(spec, mapName)
    │   ├─ BuildCells(): layout 심볼 -> CellInfoData (isGround, isCreateBlock 등)
    │   ├─ PlaceGimmicks(): 기믹 배치 (풋프린트, groupIndex, ChildGimmick 마커)
    │   ├─ BuildMissionList(): 미션 -> MissionInfo 변환
    │   ├─ BuildStartCellInfoList(): 4색 25% 균등 확률
    │   ├─ FixColumnTopCells(): 각 열 topmost G -> C 변환
    │   └─ FillNormalBlocks(): 빈 Ground/Middle 셀에 NormalBlock(Random) 배치
    │
    ├─ 기존 파일 백업: backup/{mapName}_{timestamp}.bak (최대 10개)
    └─ JSON 직렬화 -> StreamingAssets/JsonData/MapData/{mapName}.json
```

## 5. 취소 흐름

```
사용자: "생성 중단" 버튼 클릭
    │
    ├─ _cts.Cancel()                                  // CancellationToken 시그널
    ├─ _cts.Dispose()
    ├─ EditorApplication.update -= RepaintIfGenerating
    ├─ _isGenerating = false
    └─ _statusMessage = "생성 취소됨"

각 GenerateOneAsync:
    ├─ sem.WaitAsync(ct) → OperationCanceledException  // 대기 중 취소
    ├─ GPTLevelGenerator: linked CTS → request.GetAsStringAsync 취소
    └─ CLILevelGenerator:
        ├─ Task.WhenAny(readTask, cancelTask) → cancelTask 완료
        ├─ linked.Token.ThrowIfCancellationRequested()
        └─ process.Kill()                              // orphan 프로세스 방지
```

## 6. 에러 처리 흐름

### AI 호출 실패
- GPT: HTTP 오류(429 등) → `InvalidOperationException` 즉시 throw (재시도 없이 실패)
- CLI: 프로세스 종료 코드 != 0 → stderr 포함 `InvalidOperationException`

### 파싱/검증 실패 (재시도 대상)
- JSON 파싱 실패 또는 검증 실패 → `lastErrors`에 기록
- 다음 시도 시 이전 오류를 프롬프트에 포함하여 자기수정 유도
- GPT: assistant 응답을 대화 히스토리에 추가
- CLI: 단순 재실행 (멀티턴 미지원)
- 3회 모두 실패 → `InvalidOperationException` throw

### 배치 레벨별 오류
- 개별 레벨 실패 시 `_batchErrors`에 기록, 나머지 레벨은 계속 진행
- OperationCanceledException은 오류 목록에 추가하지 않음
- 완료 후 "N개 성공, M개 실패" 요약 표시

## 7. 인게임 리로드 흐름

**조건:** Application.isPlaying AND 비라이브 서버 AND lastGeneratedLevelNumber > 0

```
[Reload In-Game] 클릭
    │
    ├─ FindFirstObjectByType<TGTaskGameBoard_Play>()  // 게임보드 찾기
    ├─ contentsPart.User.SetLevel(levelIndex)         // 레벨 설정
    ├─ contentsPart.ServerEmulator.SaveServerUserData()
    ├─ dispatcher.Cast.SceneGame.DoSendEvent(EventBoardPage.GAME_RESULT_NEXT_MATCH)
    └─ await Task.Yield()
```
