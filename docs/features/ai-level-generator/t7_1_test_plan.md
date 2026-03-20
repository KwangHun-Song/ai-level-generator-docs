# T7-1 E2E 흐름 테스트 실행 계획

- 작성일: 2026-03-06
- 대상: `Assets/ai-level-generator/Scripts/Editor/` 전체 통합 흐름
- 환경: Unity Editor 2022.3.57f1 + Unity MCP

---

## 개요

### MCP 자동화 수준 분류

| 수준 | 설명 |
|------|------|
| **Full** | MCP만으로 실행·검증 가능 |
| **Semi** | MCP로 실행, 검증 일부 수동 |
| **Manual** | GUI 조작 필요 (Play Mode, EditorWindow 버튼) |

### 공통 접근 전략

직접 GUI 버튼 클릭 대신 임시 C# 테스트 러너 스크립트를 생성하여
`[MenuItem]`으로 각 시나리오를 MCP의 `execute_menu_item`으로 트리거한다.
테스트 완료 후 스크립트는 삭제한다.

임시 스크립트 경로: `Assets/ai-level-generator/Scripts/Editor/T7_TestRunner.cs`

---

## 시나리오별 실행 계획

---

### S1. GPT 생성 E2E (Full → Semi)

**기대 결과:** `ME999_gpttest.json` 생성, backup 없음 (신규)

**전제 조건:**
- `EditorPrefs["AILevelGen_ApiKey"]`에 유효한 OpenAI API 키 설정됨
- `StreamingAssets/JsonData/MapData/` 디렉터리 존재
- `LevelLayoutDatabase.asset`에 레이아웃 1개 이상 존재

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | `manage_script` | `T7_TestRunner.cs` 생성 — `[MenuItem("AI Level Generator/Test/S1 GPT E2E")]` 등록 |
| 2 | `read_console` (clear) | 기존 로그 제거 |
| 3 | `execute_menu_item` | `"AI Level Generator/Test/S1 GPT E2E"` 실행 |
| 4 | `read_console` | `[LevelFileWriter] Saved →` 로그 확인 |
| 5 | Bash `ls` | `StreamingAssets/JsonData/MapData/ME999_gpttest.json` 존재 확인 |
| 6 | `manage_asset` | 생성된 JSON 내 `stageName`, `missionList` 필드 확인 |
| 7 | `delete_script` | `T7_TestRunner.cs` 삭제 |

**TestRunner 코드 스켈레톤:**
```csharp
[MenuItem("AI Level Generator/Test/S1 GPT E2E")]
public static async void S1_GPT_E2E()
{
    var apiKey = EditorPrefs.GetString("AILevelGen_ApiKey");
    var model  = EditorPrefs.GetString("AILevelGen_Model", "gpt-4o");

    var analyzer  = new LevelAnalyzer();
    var converter = new LevelConverter();
    var validator = new LevelValidator(new GimmickRegistry());
    var builder   = new LevelPromptBuilder();
    var generator = new GPTLevelGenerator(apiKey, model, builder, validator);
    var writer    = new LevelFileWriter(converter);

    var samples = analyzer.LoadLevelsInRange(153, 10, 3);
    var stat    = analyzer.ExtractPatternStat(samples);
    var sampleSpecs = System.Array.ConvertAll(samples, converter.ToAISpec);

    var request = new LevelGenerateRequest
    {
        TargetLevelNumber = 999,
        SampleLevels      = sampleSpecs,
        PatternStat       = stat,
    };

    try
    {
        var spec = await generator.GenerateAsync(request);
        writer.Write("ME999_gpttest", spec);
        Debug.Log($"[T7-S1] PASS: missions={spec.missions.Count}, moveCount={spec.moveCount}");
    }
    catch (System.Exception e)
    {
        Debug.LogError($"[T7-S1] FAIL: {e.Message}");
    }
}
```

**검증 기준:**
- `[T7-S1] PASS` 로그 존재
- `ME999_gpttest.json` 파일 생성됨
- JSON 내 `missionList` 항목 1~4개

---

### S2. 규칙 기반 생성 E2E (Full)

**기대 결과:** `ME999_ruletest.json` 생성

**전제 조건:** `LevelLayoutDatabase.asset`에 레이아웃 1개 이상 존재

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | `manage_script` | `T7_TestRunner.cs`에 `[MenuItem("AI Level Generator/Test/S2 Rule E2E")]` 추가 |
| 2 | `read_console` (clear) | 기존 로그 제거 |
| 3 | `execute_menu_item` | `"AI Level Generator/Test/S2 Rule E2E"` 실행 |
| 4 | `read_console` | `[T7-S2] PASS` 로그 확인 |
| 5 | Bash `ls` | `ME999_ruletest.json` 존재 확인 |

**TestRunner 코드 스켈레톤:**
```csharp
[MenuItem("AI Level Generator/Test/S2 Rule E2E")]
public static async void S2_Rule_E2E()
{
    var layoutDb  = AssetDatabase.LoadAssetAtPath<LevelLayoutDatabase>(
        "Assets/ai-level-generator/SOData/LevelLayoutDatabase.asset");
    var analyzer  = new LevelAnalyzer();
    var converter = new LevelConverter();
    var writer    = new LevelFileWriter(converter);
    var generator = new RuleBasedLevelGenerator(layoutDb);

    var samples = analyzer.LoadLevelsInRange(153, 10, 3);
    var stat    = analyzer.ExtractPatternStat(samples);

    var request = new LevelGenerateRequest
    {
        TargetLevelNumber = 999,
        PatternStat       = stat,
    };

    try
    {
        var spec = await generator.GenerateAsync(request);
        writer.Write("ME999_ruletest", spec);
        Debug.Log($"[T7-S2] PASS: missions={spec.missions.Count}, moveCount={spec.moveCount}");
    }
    catch (System.Exception e)
    {
        Debug.LogError($"[T7-S2] FAIL: {e.Message}");
    }
}
```

**검증 기준:**
- `[T7-S2] PASS` 로그 존재
- `ME999_ruletest.json` 파일 생성됨
- 미션 수 1~4개, moveCount > 0

---

### S3. 잘못된 API 키로 GPT 생성 시도 (Full)

**기대 결과:** 에러 로그 발생, 파일 미생성

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | `manage_script` | `[MenuItem("AI Level Generator/Test/S3 Bad ApiKey")]` 추가 |
| 2 | `read_console` (clear) | 기존 로그 제거 |
| 3 | `execute_menu_item` | `"AI Level Generator/Test/S3 Bad ApiKey"` 실행 |
| 4 | `read_console` | `[T7-S3] PASS` 로그 + Error 존재 확인 |
| 5 | Bash `ls` | `ME999_badkey.json` 미존재 확인 |

**TestRunner 코드 스켈레톤:**
```csharp
[MenuItem("AI Level Generator/Test/S3 Bad ApiKey")]
public static async void S3_BadApiKey()
{
    const string badKey = "sk-INVALID_KEY_FOR_TEST";
    var builder   = new LevelPromptBuilder();
    var validator = new LevelValidator(new GimmickRegistry());
    var generator = new GPTLevelGenerator(badKey, "gpt-4o", builder, validator);

    var request = new LevelGenerateRequest { TargetLevelNumber = 999 };

    try
    {
        var spec = await generator.GenerateAsync(request);
        Debug.LogError("[T7-S3] FAIL: should have thrown but got spec");
    }
    catch (System.Exception e)
    {
        // 파일이 생성되지 않았는지 확인
        string path = System.IO.Path.Combine(
            Application.streamingAssetsPath, "JsonData", "MapData", "ME999_badkey.json");
        bool fileExists = System.IO.File.Exists(path);
        if (!fileExists)
            Debug.Log($"[T7-S3] PASS: exception thrown ({e.Message}), file not created");
        else
            Debug.LogError("[T7-S3] FAIL: file was created despite error");
    }
}
```

**검증 기준:**
- `[T7-S3] PASS` 로그 존재
- `ME999_badkey.json` 파일 없음
- `read_console(types=["error"])` 에 관련 에러 메시지 존재

---

### S4. Play Mode에서 인게임 리로드 (Semi)

**기대 결과:** 인게임에서 생성된 레벨 로드됨

**전제 조건:**
- 게임 보드 씬(`TGTaskGameBoard_Play` 포함)이 실행 가능한 상태
- 비라이브 서버 환경 설정

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | S2 선행 실행 | `ME153_reload.json` 파일 생성 (규칙 기반) |
| 2 | `manage_editor` | Play Mode 진입 (`action="play"`) |
| 3 | `read_console` | 게임 보드 씬 로드 완료 로그 확인 대기 |
| 4 | `manage_script` | `[MenuItem("AI Level Generator/Test/S4 Reload")]` 추가 |
| 5 | `execute_menu_item` | `"AI Level Generator/Test/S4 Reload"` 실행 |
| 6 | `read_console` | `[T7-S4] PASS` 로그 확인 |
| 7 | `manage_editor` | Play Mode 종료 |

**TestRunner 코드 스켈레톤:**
```csharp
[MenuItem("AI Level Generator/Test/S4 Reload")]
public static async void S4_InGameReload()
{
    const int testLevelNumber = 153;
    var reloader = new LevelReloader();

    if (!reloader.CanReload(testLevelNumber))
    {
        Debug.LogError("[T7-S4] FAIL: CanReload returned false");
        return;
    }

    try
    {
        await reloader.ReloadLevelAsync(testLevelNumber);
        Debug.Log($"[T7-S4] PASS: ReloadLevelAsync({testLevelNumber}) completed");
    }
    catch (System.Exception e)
    {
        Debug.LogError($"[T7-S4] FAIL: {e.Message}");
    }
}
```

**검증 기준 (수동 확인):**
- `[T7-S4] PASS` 로그 존재
- 인게임 화면에서 해당 레벨 번호의 게임 보드가 로드됨

---

### S5. 기존 레벨 덮어쓰기 + 백업 생성 (Full)

**기대 결과:** 기존 파일 업데이트 + `backup/` 에 `.bak` 파일 생성

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | Bash `ls` | `ME153.json` 존재 확인 |
| 2 | `manage_script` | `[MenuItem("AI Level Generator/Test/S5 Overwrite")]` 추가 |
| 3 | `read_console` (clear) | 기존 로그 제거 |
| 4 | `execute_menu_item` | `"AI Level Generator/Test/S5 Overwrite"` 실행 |
| 5 | `read_console` | `[LevelFileWriter] Saved` 로그 확인 |
| 6 | Bash `ls backup/` | `ME153_*.bak` 파일 존재 확인 |
| 7 | Bash `diff` | 원본과 백업 내용 다름(또는 동일) 확인 |

**TestRunner 코드 스켈레톤:**
```csharp
[MenuItem("AI Level Generator/Test/S5 Overwrite")]
public static async void S5_Overwrite()
{
    var layoutDb  = AssetDatabase.LoadAssetAtPath<LevelLayoutDatabase>(
        "Assets/ai-level-generator/SOData/LevelLayoutDatabase.asset");
    var analyzer  = new LevelAnalyzer();
    var converter = new LevelConverter();
    var writer    = new LevelFileWriter(converter);
    var generator = new RuleBasedLevelGenerator(layoutDb);

    // 기존 레벨 번호(153)로 생성 → 덮어쓰기 발생
    var samples = analyzer.LoadLevelsInRange(153, 10, 3);
    var stat    = analyzer.ExtractPatternStat(samples);
    var request = new LevelGenerateRequest { TargetLevelNumber = 153, PatternStat = stat };

    try
    {
        var spec = await generator.GenerateAsync(request);
        writer.Write("ME153", spec);  // 기존 파일 덮어쓰기

        // 백업 파일 존재 확인
        string backupDir = System.IO.Path.Combine(
            Application.streamingAssetsPath, "JsonData", "MapData", "backup");
        var baks = System.IO.Directory.GetFiles(backupDir, "ME153_*.bak");
        if (baks.Length > 0)
            Debug.Log($"[T7-S5] PASS: {baks.Length} backup(s) found");
        else
            Debug.LogError("[T7-S5] FAIL: no backup file created");
    }
    catch (System.Exception e)
    {
        Debug.LogError($"[T7-S5] FAIL: {e.Message}");
    }
}
```

**주의:** 이 테스트는 실제 `ME153.json`을 덮어쓴다.
테스트 전 git으로 원본을 복구할 수 있는지 확인할 것.

**검증 기준:**
- `[T7-S5] PASS` 로그 존재
- `backup/ME153_*.bak` 파일 생성됨

---

### S6. LevelLayoutDB Rebuild 메뉴 실행 (Full)

**기대 결과:** `LevelLayoutDatabase.asset` 레이아웃 항목 수 변경(또는 유지)

**실행 순서:**

| # | 도구 | 내용 |
|---|------|------|
| 1 | `manage_scriptable_object` | `LevelLayoutDatabase.asset`의 `layouts.Count` 현재 값 확인 |
| 2 | `read_console` (clear) | 기존 로그 제거 |
| 3 | `execute_menu_item` | `"AI Level Generator/Rebuild Layout DB"` 실행 |
| 4 | `read_console` | 빌드 완료 로그 확인 (`[LevelLayoutDatabaseBuilder]` 등) |
| 5 | `manage_scriptable_object` | `layouts.Count` 재확인 (> 0이면 성공) |

**검증 기준:**
- 에러 로그 없음
- `layouts.Count > 0`
- (선택) 레벨 파일 수와 레이아웃 수 대략 일치

---

## 실행 전 전제 조건 체크리스트

```
[ ] EditorPrefs["AILevelGen_ApiKey"] 에 유효한 OpenAI API 키 설정됨
[ ] StreamingAssets/JsonData/MapData/ 디렉터리 존재
[ ] LevelLayoutDatabase.asset 에 레이아웃 1개 이상 존재
    → 없으면 S6(Rebuild)을 먼저 실행
[ ] ME153.json 존재 (S5 테스트용) — git으로 복구 가능 확인
[ ] 비라이브 서버 환경 설정 (S4 테스트용)
```

---

## 실행 후 정리

```
[ ] T7_TestRunner.cs 삭제
[ ] ME999_gpttest.json, ME999_ruletest.json 삭제
[ ] git checkout -- Assets/StreamingAssets/JsonData/MapData/ME153.json  (S5 복구)
[ ] git checkout -- Assets/StreamingAssets/JsonData/MapData/backup/     (필요 시)
```

---

## 주요 검증 포인트 요약

| 시나리오 | MCP 자동화 | 핵심 검증 |
|----------|------------|-----------|
| S1 GPT 생성 | Semi | JSON 파일 생성, 미션 1~4개 |
| S2 규칙 기반 생성 | Full | JSON 파일 생성, Validator 통과 |
| S3 잘못된 API 키 | Full | 예외 throw, 파일 미생성 |
| S4 Play Mode 리로드 | Semi | ReloadLevelAsync 완료, 인게임 레벨 변경 |
| S5 덮어쓰기 | Full | .bak 파일 생성, 원본 업데이트 |
| S6 Layout DB Rebuild | Full | layouts.Count > 0 |
