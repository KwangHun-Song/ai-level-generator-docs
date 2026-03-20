# AI Level Generator 설계

## 시스템 아키텍처

```
┌─────────────────────────────────────────────────────┐
│                  AILevelGeneratorWindow               │
│  (EditorWindow - 기획자 GUI)                          │
│  - 생성 방식 선택 (GPT / 규칙 기반)                    │
│  - 대상 레벨 번호 입력                                  │
│  - API 키 / GPT 모델명 설정 (EditorPrefs)              │
│  - 생성하기 버튼                                        │
│  - 인게임 리로드 버튼 (Play Mode일 때만 활성화)          │
│  - 에러/상태 표시 (EditorUtility.DisplayDialog)        │
└────────────┬───────────────────┬────────────────────┘
             │                   │
     ┌───────▼──────┐   ┌────────▼──────────┐
     │GPTLevelGen   │   │RuleBasedLevelGen   │
     │- 프롬프트 구성│   │- 패턴 테이블 참조  │
     │- Vision 지원 │   │- 알고리즘 배치     │
     │- 최대 3회    │   └────────┬──────────┘
     │  재시도      │            │
     └───────┬──────┘            │
             └────────┬──────────┘
                      │  AILevelSpec (중간 포맷)
             ┌────────▼──────────────────────┐
             │         LevelValidator         │  ← 신규
             │  - 기믹이 ground 셀에만 배치   │
             │  - 미션 수 1~4개 확인          │
             │  - 미션 수량 일치 확인         │
             │  - moveCount > 0 확인          │
             └────────┬──────────────────────┘
                      │
             ┌────────▼──────────────────────┐
             │         LevelConverter         │
             │  ToAISpec(MapData)             │  ← 샘플 레벨 변환 (입력)
             │  ToMapData(AILevelSpec)        │  ← AI 응답 복원 (출력)
             └────────┬──────────────────────┘
                      │
             ┌────────▼──────────────────────┐
             │         GimmickRegistry        │
             │  GetName / GetRef              │  숫자 ↔ 이름
             │  GetCellLayerType              │  레이어 결정
             │  GetClearMissionType           │  미션 타입 매핑
             │  GetMissionCountingType        │  미션 카운팅 방식
             │  GetChildGimmick               │  생성형 기믹 자식
             │  [기믹 설명 문서 참조]          │  ← 별도 피쳐에서 제공
             └────────┬──────────────────────┘
                      │
     ┌────────────────▼────────────────────────────┐
     │               LevelAnalyzer                  │
     │  - 기존 레벨 JSON 로드 및 AILevelSpec 변환    │
     │  - 기믹 패턴 통계 추출 (LevelPatternStat)     │
     └────────────────┬────────────────────────────┘
                      │
     ┌────────────────▼──────────┐  ┌──────────────────────┐
     │     LevelFileWriter        │  │  LevelLayoutDatabase  │
     │  - AILevelSpec → MapData   │  │  (ScriptableObject)   │
     │  - JSON 직렬화             │  │  - 레이아웃 목록 저장  │
     │  - 백업 생성/관리          │  │  - 랜덤 선택 + 변형   │
     │  - 파일 저장               │  │  - 수동 빌드 (메뉴)   │
     └────────────────┬──────────┘  └──────────────────────┘
                      │
     ┌────────────────▼────────────┐
     │          LevelReloader       │
     │  - Play Mode에서만 활성화    │
     │  - User.SetLevel()           │
     │  - 이벤트 발송               │
     └─────────────────────────────┘
```

## 기술 스택

| 항목 | 선택 | 이유 |
|------|------|------|
| UI 프레임워크 | Unity EditorWindow (IMGUI) | 기존 MapTool과 동일 방식, 별도 의존성 없음 |
| HTTP 클라이언트 | Best HTTP (프로젝트 기존 라이브러리) | 이미 프로젝트에 포함됨 |
| JSON 직렬화 | Newtonsoft.Json (프로젝트 기존 라이브러리) | MapData 역직렬화에 이미 사용 중 |
| AI API | OpenAI GPT Chat Completions + Vision | JSON mode + 이미지 입력으로 구조/시각 패턴 동시 이해 |
| GPT 모델 | EditorPrefs로 관리, 기본값 `gpt-4o` | 모델 업그레이드 시 재빌드 없이 변경 가능. 키: `AILevelGen_Model` |
| API 키 저장 | UnityEditor.EditorPrefs | 로컬 전용, 버전 관리 미포함. 키: `AILevelGen_ApiKey` |
| 비동기 처리 | `async/await (Task)` | 에디터 환경에서 PlayerLoop 없이 안정적으로 동작. UniTask는 런타임 경계 호출에서만 제한적으로 사용 |
| 레이아웃 DB | ScriptableObject | 에디터에서 편집 가능, 에셋으로 관리 |
| 에러 표시 | `EditorUtility.DisplayDialog` | 에디터 GUI 통일, 기획자에게 명확한 피드백 |

## AI 중간 포맷 (AILevelSpec)

원본 MapData JSON은 AI가 이해하기 어렵다. 레벨 파일 1개가 약 30,000 토큰이며,
기믹이 숫자 코드(`index: 201`)로만 표현되고, 7개 레이어 대부분이 빈 값으로 채워져 있다.
`LevelConverter`를 통해 AI에 최적화된 중간 포맷으로 변환하여 사용한다.

### 변환 효과

| 항목 | 원본 MapData | AILevelSpec |
|------|-------------|-------------|
| 레벨당 토큰 수 | ~30,000 | ~1,500 (95% 감소) |
| 기믹 표현 | `{type:3, index:201}` | `"Sand_lv1"` |
| 빈 레이어 | 7개 중 대부분 빈 값 포함 | 배치된 기믹만 나열 |
| 레이아웃 | 셀별 플래그 객체 | 문자 기호 2D 배열 |

### AILevelSpec 구조

```csharp
public class AILevelSpec
{
    public string name;          // 레벨명 (예: ME153)
    public int moveCount;        // 무브 수
    public int column;
    public int row;

    // 레이아웃: 문자 기호 2D 배열
    // " " = 빈 셀(통과 불가), "G" = 그라운드, "C" = 블록 생성 셀
    // "P" = 패스 셀(통과 가능),  "B" = 블록 생성기 기믹 셀
    public List<List<string>> layout;

    // 기믹 배치 목록 (빈 셀 제외, 배치된 것만)
    public List<AIGimmickPlacement> gimmicks;

    // 미션 목록 (최대 4개)
    public List<AIMissionSpec> missions;
}

public class AIGimmickPlacement
{
    public int x;
    public int y;
    public string type;   // 기믹 이름 (예: "Box_lv1", "Clay_lv2")
    public string layer;  // 레이어 이름 (예: "bottom", "mid", "top")
}

public class AIMissionSpec
{
    public string type;   // 기믹 이름 (예: "Box_lv1")
    public int count;
}
```

### JSON 변환 예시

```json
{
  "name": "ME153",
  "moveCount": 26,
  "column": 9,
  "row": 12,
  "layout": [
    [" "," ","G","G","G","G","G"," "," "],
    ["C","C","G","G","G","G","G","C","C"],
    ["G","G","G","G","G","G","G","G","G"]
  ],
  "gimmicks": [
    {"x": 0, "y": 2, "type": "Sand_lv1", "layer": "bottom"},
    {"x": 0, "y": 2, "type": "Bear_lv2", "layer": "mid"}
  ],
  "missions": [
    {"type": "Sand_lv1", "count": 15},
    {"type": "Bear_lv2", "count": 10}
  ]
}
```

## API 설계

### LevelConverter

```csharp
public class LevelConverter
{
    private GimmickRegistry _registry;

    // MapData → AILevelSpec (샘플 레벨을 AI 프롬프트용으로 변환)
    public AILevelSpec ToAISpec(MapData mapData);

    // AILevelSpec → MapData (AI 응답을 원본 포맷으로 복원)
    // 처리 항목:
    //   - cells 배열: layout + gimmicks → CellInfoData[,] 재구성
    //   - startCellInfoList: "C" 셀에서 자동 생성 (기본 ProbabilityValue 적용)
    //   - missionList: GimmickRegistry.GetClearMissionType/GetMissionCountingType 사용
    //   - readyBlockList, gimmickCreateBoosterInfoList: MVP에서 빈 리스트
    // 변환 실패(알 수 없는 기믹명 등) 시 예외 throw
    public MapData ToMapData(AILevelSpec aiSpec, string mapName);
}
```

**startCellInfoList 처리 방식:**
- `layout`에서 `"C"` (isCreateBlock=true) 셀 목록 추출
- 각 셀에 대해 `StartCellInfo { IsOn=true, ProbabilityValue=기본값 }` 생성
- 기본 ProbabilityValue는 기존 레벨 분석 결과로 결정 (→ `implementation_notes.md` 선행 작업 2 참조)

### GimmickRegistry

기믹의 숫자 코드(type, index)와 레이어를 이름으로 매핑하는 레지스트리.
기믹 매핑 테이블은 MVP에서 하드코딩으로 시작하며, 기믹 설명 문서 피쳐 완성 후 문서 참조로 전환한다.

```csharp
public class GimmickRegistry
{
    // ─── 기존 매핑 ───────────────────────────────────────
    // 숫자 코드 → 이름 (예: eBlockDBType.Gimmick(3), index=201 → "Sand_lv1")
    public string GetName(int blockDBType, int index);

    // 이름 → 숫자 코드 (예: "Sand_lv1" → {type=3, index=201})
    public GimmickRef GetRef(string name);

    // 미션 대상 여부
    public bool IsMissionTarget(string name);

    // 생성형 기믹의 자식 기믹 이름 (예: "JuiceMachine_lv1" → "Juice_lv1")
    public string GetChildGimmick(string name);

    // ─── 추가 매핑 (ToMapData 변환에 필요) ───────────────
    // 이름 → CellLayerType (예: "Sand_lv1" → CellLayerType.Bottom(2))
    // 결정 규칙: BlockType 범위로 자동 결정
    //   0~999 → Bottom_L1, 1000~1999 → Bottom, 2000~9999 → Middle
    //   10000~19999 → Top, 20000+ → Top_L1
    public int GetCellLayerType(string name);

    // 이름 → ClearMissionType (예: "Sand_lv1" → ClearMissionType.Gimmick_Sand(1002))
    public ClearMissionType GetClearMissionType(string name);

    // 이름 → MissionCountingType (예: "Sand_lv1" → MissionCountingType.Crack)
    public MissionCountingType GetMissionCountingType(string name);
}

public class GimmickRef
{
    public int BlockDBType;     // eBlockDBType 값 (예: 3=Gimmick)
    public int Index;           // gimmickNumber*100 + level
    public int LayerType;       // CellLayerType 값
    public string Description;  // 기믹 설명 (기믹 설명 문서에서 로드)
}
```

### LevelValidator

GPT 재시도 및 규칙 기반 생성 후 AILevelSpec의 논리적 유효성을 검증한다.

```csharp
public class LevelValidator
{
    // 검증 결과: isValid + 실패 시 에러 메시지 목록
    public ValidationResult Validate(AILevelSpec spec, LayoutData layout)
    {
        CheckGimmicksOnGroundOnly()        // isGround=false 셀에 기믹 배치 여부
        CheckMissionCount()                // 미션 수 1~4개
        CheckMissionGimmickExists()        // 미션 기믹이 실제 gimmicks에 존재하는지
        CheckMissionCountMatchesPlaced()   // 미션 count <= 실제 배치 수량
        CheckMoveCount()                   // moveCount > 0
        CheckLayoutSize()                  // column, row가 layout과 일치
    }
}
```

**GPT 재시도 흐름에 통합:**
```
GPT 응답 수신
  → JSON 파싱 실패      → 재시도 (에러 내용 포함)
  → AILevelSpec 스키마 불일치 → 재시도
  → LevelValidator 실패 → 재시도 (실패 항목 목록 포함)
  → 3회 모두 실패 → DisplayDialog 에러 표시, 중단
  → 통과 → LevelConverter.ToMapData → LevelFileWriter
```

### IAILevelGenerator 인터페이스

```csharp
public interface IAILevelGenerator
{
    Task<AILevelSpec> GenerateAsync(LevelGenerateRequest request);
}

public class LevelGenerateRequest
{
    public int TargetLevelNumber;           // 생성할 레벨 번호
    public AILevelSpec[] SampleLevels;      // 변환된 샘플 레벨 (최대 3개)
    public string[] SampleScreenshotPaths;  // 샘플 레벨 스크린샷 경로 (없으면 null)
    public LayoutData SelectedLayout;       // 선택된 타일 레이아웃
    public LevelPatternStat PatternStat;    // 기믹 패턴 통계
}
```

### 샘플 레벨 선택 전략

- 대상 레벨 번호 ±10 범위의 레벨 중 랜덤으로 최대 3개 선택
- 해당 범위에 레벨이 부족하면 전체 레벨에서 랜덤 선택으로 보완
- 각 샘플은 `LevelConverter.ToAISpec()`으로 변환하여 AILevelSpec 형태로 전달
- 샘플 스크린샷(`{mapName}.png`)이 존재하면 함께 전달 (Vision API 활용)
- 토큰 기준: AILevelSpec 3개 ~4,500 + 이미지 3장 ~6,000 = ~10,500 토큰

### GPTLevelGenerator

```csharp
public class GPTLevelGenerator : IAILevelGenerator
{
    // OpenAI Chat Completions API
    // POST https://api.openai.com/v1/chat/completions
    // - model: EditorPrefs에서 로드 (기본값 "gpt-4o")
    // - response_format: { type: "json_object" }
    //
    // Vision 지원:
    // - SampleScreenshotPaths가 있으면 user 메시지를 multipart로 구성
    //   (이미지 + AILevelSpec JSON 쌍으로 각 샘플 전달)
    // - 스크린샷이 없으면 텍스트 전용으로 fallback
    //
    // 재시도 전략:
    // - JSON 파싱 실패 / 스키마 불일치 / LevelValidator 실패 시 최대 3회 재시도
    // - 재시도 시 실패 내용을 user 메시지에 추가하여 자기수정 유도
    // - 3회 모두 실패 시 예외 throw → Window에서 DisplayDialog 처리
    Task<AILevelSpec> GenerateAsync(LevelGenerateRequest request);
}
```

### LevelPatternStat

```csharp
public class LevelPatternStat
{
    // 기믹 이름별 전체 레벨에서의 출현 빈도 (0.0~1.0)
    public Dictionary<string, float> GimmickTypeFrequency;

    // 자주 함께 쓰이는 기믹 조합 목록 (가중치 포함)
    public List<GimmickCombination> CommonCombinations;

    // 기믹 이름별 한 레벨에서의 배치 수량 범위 [min, max]
    public Dictionary<string, int[]> GimmickCountRange;

    // 전체 레벨의 평균 무브 수 (무브 수 계산 기준값)
    public float AverageMoveCount;

    // 미션 기믹 이름별 출현 빈도
    public Dictionary<string, float> MissionTypeFrequency;
}

public class GimmickCombination
{
    public string[] GimmickTypes;  // 함께 쓰이는 기믹 이름 목록
    public float Weight;           // 선택 가중치
}
```

### RuleBasedLevelGenerator 알고리즘 개요

```
1. 레이아웃 선택
   └─ LevelLayoutDatabase에서 랜덤 선택 + 변형 적용

2. 기믹 조합 결정
   └─ PatternStat.CommonCombinations에서 가중치 기반 랜덤 선택
   └─ 선택된 조합의 각 기믹 수량을 GimmickCountRange 범위 내에서 결정

3. 기믹 배치
   └─ isGround == true인 셀에만 배치
   └─ GimmickRegistry.GetCellLayerType()으로 레이어 결정
   └─ 그룹 기믹(GroupGimmick)은 인접 셀 확인 후 배치

4. 미션 결정
   └─ 배치된 기믹 수량 집계
   └─ GimmickRegistry.GetChildGimmick()으로 생성형 기믹의 자식도 포함
   └─ MissionTypeFrequency 가중치로 최대 4개 미션 선택

5. 무브 수 결정
   └─ PatternStat.AverageMoveCount 기준 ±20% 범위 내 랜덤 정수값

6. LevelValidator 검증
   └─ 실패 시 3~5번 재시도

7. AILevelSpec 반환
   └─ LevelConverter.ToMapData()로 최종 MapData 변환
```

### LevelAnalyzer

```csharp
public class LevelAnalyzer
{
    // StreamingAssets/JsonData/MapData/ 전체 JSON 로드
    MapData[] LoadAllLevels();

    // 레벨 번호 범위 지정 로드 (샘플 선택용)
    MapData[] LoadLevelsInRange(int centerLevel, int range, int maxCount);

    // 기믹 패턴 통계 추출 (AILevelSpec 기반으로 분석)
    LevelPatternStat ExtractPatternStat(MapData[] levels);

    // 레이아웃만 추출 (isGround, isPath, isCreateBlock 등 구조 정보만)
    LayoutData ExtractLayout(MapData level);
}
```

### LevelLayoutDatabase (ScriptableObject)

```csharp
public class LevelLayoutDatabase : ScriptableObject
{
    public List<LayoutData> layouts;

    // 랜덤 선택 후 변형 옵션 적용
    public LayoutData GetRandom(bool allowFlipH, bool allowFlipV, bool allowRotate180);
}

public class LayoutData
{
    public string sourceLevelName;              // 원본 레벨명 (예: ME153)
    public int column;
    public int row;
    public List<List<CellLayoutInfo>> cells;    // 2D를 List<List<>>로 직렬화 안전하게 표현
}

public class CellLayoutInfo
{
    public int x;
    public int y;
    public bool isGround;
    public bool isPath;
    public bool isCreateBlock;
    public bool isGoal;
    public bool isBlockGenerator;
}
```

**직렬화 주의**: `CellLayoutInfo[,]` 다차원 배열은 Newtonsoft.Json 기본 직렬화가 불안정하므로
`List<List<CellLayoutInfo>>`를 사용한다.

### LevelLayoutDatabase 빌드 정책

- **빌드 트리거**: Unity 메뉴 `AI Level Generator > Rebuild Layout DB` 수동 실행
- **자동 갱신 없음**: 레벨 파일 변경 감지 자동 빌드는 구현하지 않음
- **빌드 동작**: `LevelAnalyzer.LoadAllLevels()` 전체 로드 → 각 레벨에서 레이아웃 추출 → `LevelLayoutDatabase.asset`에 저장
- **실행 주체**: `LevelLayoutDatabaseBuilder` (에디터 메뉴 아이템으로 등록)

### LevelFileWriter

```csharp
public class LevelFileWriter
{
    // 저장 경로: StreamingAssets/JsonData/MapData/{mapName}.json
    // 백업 경로: StreamingAssets/JsonData/MapData/backup/{mapName}_{yyyyMMdd_HHmmss}.bak
    //
    // 백업 정책:
    // - 저장 전 기존 파일을 backup/ 폴더에 타임스탬프 네이밍으로 복사
    // - 동일 mapName의 백업 파일이 10개 초과 시 가장 오래된 것부터 삭제
    public void Write(string mapName, MapData mapData);
}
```

### LevelReloader

```csharp
public class LevelReloader
{
    // 활성화 조건: Application.isPlaying && 비라이브 서버 && 생성된 레벨 번호 존재
    // → EditorWindow에서 버튼 활성화 여부를 이 조건으로 제어
    //
    // IngameScreenShotHandler.GoLevelAsync 패턴 활용
    // User.SetLevel(levelIndex) → ServerEmulator.SaveServerUserData()
    //   → dispatcher.Cast.SceneGame.DoSendEvent(EventBoardPage.GAME_RESULT_NEXT_MATCH)
    public async Task ReloadLevelAsync(int levelIndex);
}
```

## 프롬프트 설계 전략

GPT에 전달하는 메시지는 AILevelSpec 포맷 기준으로 구성한다.
샘플 레벨 스크린샷이 존재하면 Vision API로 이미지를 함께 전달하여 공간 패턴 이해도를 높인다.

```
[system]
- AILevelSpec 스키마 및 각 필드 설명
- 레이아웃 기호 범례 (" "=빈셀, "G"=그라운드, "C"=블록생성, "P"=패스, "B"=생성기)
- 기믹 이름 목록 및 설명
  (기믹 설명 문서 피쳐 완성 전: 하드코딩 테이블, 완성 후: 문서 내용 참조)
- 미션 설정 규칙 (배치 기믹 수량 기반, 생성형 기믹 처리, 최대 4개)
- 무브 수 가이드라인: 배치된 기믹 총 수량의 1.5~2.0배를 권장 범위로 제시

[user - Vision 지원 시: multipart]
- 샘플 레벨 1: [이미지 ME###.png] + [AILevelSpec JSON]
- 샘플 레벨 2: [이미지 ME###.png] + [AILevelSpec JSON]
- 샘플 레벨 3: [이미지 ME###.png] + [AILevelSpec JSON]
- 선택된 타일 레이아웃 (layout 2D 배열)
- 기믹 조합 패턴 통계 요약
- 요청: 레벨 번호 N 생성, AILevelSpec JSON으로 응답

[user - 텍스트 전용 fallback: 스크린샷 없을 때]
- 동일 구성, 이미지 제외

[재시도 시 추가]
- 이전 응답의 파싱 에러 / 스키마 불일치 / LevelValidator 실패 내용
- 수정 요청 메시지
```

## 레이아웃 변형 처리

기존 레이아웃 재활용 시 다음 변형을 적용할 수 있다:

| 변형 | 설명 |
|------|------|
| 원본 | 그대로 사용 |
| 수평 반전 | x축 기준으로 좌우 반전 |
| 수직 반전 | y축 기준으로 상하 반전 |
| 180도 회전 | 수평 + 수직 반전 동일 효과 |

90도/270도 회전은 column/row 크기가 바뀌므로 제외한다.

## MVP 범위 제한

초기 구현에서는 특수 처리 딕셔너리가 필요한 기믹을 제외한다.

| 구분 | 내용 |
|------|------|
| MVP 포함 | 기본 기믹 (Box, Sand, Clay, Bubble 등 단일 셀 기믹) |
| MVP 제외 | 케이크(cakeBlockInfoDic), 돗자리(picnicBlanketDic), 폭죽(fireCrackerDic) 등 별도 딕셔너리 필요 기믹 |
| 추후 확장 | 기믹 설명 문서 피쳐 완성 후 MVP 제외 기믹을 단계적으로 추가 |

## 디렉토리 구조

```
Assets/ai-level-generator/
├── Scripts/
│   └── Editor/
│       ├── AILevelGeneratorWindow.cs         # 메인 EditorWindow
│       ├── LevelAnalyzer.cs                  # 기존 레벨 분석
│       ├── LevelFileWriter.cs                # JSON 저장 및 백업
│       ├── LevelReloader.cs                  # 인게임 리로드 (Play Mode 전용)
│       ├── LevelValidator.cs                 # AILevelSpec 논리 검증
│       ├── Converter/
│       │   ├── LevelConverter.cs             # MapData ↔ AILevelSpec 변환
│       │   ├── AILevelSpec.cs                # AI 중간 포맷 클래스 정의
│       │   └── GimmickRegistry.cs            # 기믹 매핑 (숫자↔이름, 레이어, 미션타입)
│       ├── Generator/
│       │   ├── IAILevelGenerator.cs          # 생성기 인터페이스
│       │   ├── GPTLevelGenerator.cs          # GPT 기반 생성 (Vision + 재시도)
│       │   └── RuleBasedLevelGenerator.cs    # 규칙 기반 생성
│       ├── Prompt/
│       │   └── LevelPromptBuilder.cs         # GPT 프롬프트 구성
│       └── Layout/
│           ├── LevelLayoutDatabase.cs        # SO 정의
│           └── LevelLayoutDatabaseBuilder.cs # 메뉴 아이템 빌드 유틸
├── SOData/
│   └── LevelLayoutDatabase.asset            # 레이아웃 DB 에셋
└── docs/
    ├── convention/                           # 컨벤션 문서
    └── features/
        └── ai-level-generator/
            ├── concept.md
            ├── design.md
            ├── implementation_notes.md       # 선행 작업 및 구현 고려사항
            └── development_process.md       # (다음 단계)
```
