# Claude CLI Generator — 코드 리뷰

**대상 파일:**
- `Scripts/Editor/Generator/CLILevelGenerator.cs`
- `Scripts/Editor/AILevelGeneratorWindow.cs` (Backend 관련 변경 부분)

---

## 종합 평가

설계 리뷰에서 지적한 Critical 이슈(stdin 데드락, 프로세스 누수, 타임아웃 토큰)가 모두 올바르게 구현되었다.
코드 전반의 구조와 안전성은 양호하나, 테스트 코드 잔재(`Thread.Sleep`)와 기본값 불일치 등
즉시 수정이 필요한 항목이 있다.

---

## 🔴 Critical

### 1. `Thread.Sleep` 테스트 코드 잔재 — `AILevelGeneratorWindow.cs:690, 713`

```csharp
if (_backend != GenerationBackend.ClaudeCLI)
{
    onProgress?.Invoke("샘플 레벨 파일들을 읽는 중…");
    System.Threading.Thread.Sleep(3000);  // ← 테스트 코드
}
// ...
if (_backend != GenerationBackend.ClaudeCLI)
{
    onProgress?.Invoke("레벨 파일들을 분석하는 중…");
    System.Threading.Thread.Sleep(4000);  // ← 테스트 코드
}
```

OpenAI API 모드에서 레벨 1개당 7초가 강제 추가된다.
배치 10개 → 70초, 100개 → 700초 이상 낭비. 즉시 제거해야 한다.

---

## 🟡 Important

### 2. `_maxConcurrency` 기본값 불일치 — `AILevelGeneratorWindow.cs:64, 117`

```csharp
// 필드 초기값
private int _maxConcurrency = 3;

// OnEnable에서 EditorPrefs 기본값
_maxConcurrency = EditorPrefs.GetInt(PrefMaxConcurrency, 5);  // 기본값 5
```

에디터를 처음 열면 EditorPrefs에 값이 없으므로 5가 적용되고 5가 저장된다.
이후부터는 항상 5로 시작한다. LiteLLM 503 방지를 위해 기본값을 3으로 통일한다.

```csharp
// 수정
_maxConcurrency = EditorPrefs.GetInt(PrefMaxConcurrency, 3);
```

### 3. 미사용 `ResolveMapName` 단일 인자 오버로드 — `AILevelGeneratorWindow.cs:893`

```csharp
// 호출되지 않는 메서드 — AssetDatabase를 매번 호출하는 구버전
private static string ResolveMapName(int levelNumber)
{
    var sheet = AssetDatabase.LoadAssetAtPath<LevelSheet>(...);
    // ...
}
```

`StartGeneration()`에서는 캐시 기반 오버로드(`ResolveMapName(levelNumber, mapNameCache)`)만
사용하고 있다. 단일 인자 버전은 데드 코드다. 삭제한다.

### 4. `stdinTask` 예외 경로에서 미처리 — `CLILevelGenerator.cs:228`

```csharp
var stdinTask = Task.Run(async () =>
{
    await process.StandardInput.WriteAsync(promptText);
    process.StandardInput.Close();
});

// ... while 루프에서 예외 발생 시 catch → process.Kill() → throw
// stdinTask는 await되지 않은 채로 버려짐

await stdinTask;  // ← 정상 경로에서만 도달
```

프로세스 kill 후 `stdinTask`는 `IOException`(broken pipe)으로 완료되므로 실질적 문제는 없으나,
catch 블록에서도 `stdinTask`를 awaiting하거나 `try { await stdinTask; } catch { }` 처리를 추가하면
의도가 더 명확해진다.

---

## 🟢 Minor / 메모

### 5. `BuildRequestData`의 백엔드 분기 — `AILevelGeneratorWindow.cs:687, 710`

```csharp
if (_backend != GenerationBackend.ClaudeCLI) { ... Thread.Sleep(...) }
```

`Thread.Sleep`을 제거하면 백엔드 조건 분기도 불필요해진다.
남은 `samplePaths` 구성 로직(718-723)은 백엔드 분기 없이 항상 실행되므로 문제없다.

### 6. `BuildRequestData` 디버그 로그 — `AILevelGeneratorWindow.cs:724`

```csharp
UnityEngine.Debug.Log($"[BuildRequestData] sampleSpecs={sampleSpecs.Count}, samplePaths={samplePaths.Length}\n" +
    string.Join("\n", samplePaths));
```

배치 실행 시 레벨마다 로그가 출력된다. 개발 중에는 유용하나 기능이 안정화되면 제거하거나
`Debug.LogWarning`으로 낮추는 것을 고려한다.

### 7. `--dangerously-skip-permissions` 포함 — `CLILevelGenerator.cs:215`

```csharp
Arguments = "--print --output-format stream-json --verbose --dangerously-skip-permissions --model {_cliModel}"
```

설계 문서 미결 사항 #3에서 "실행 후 확인" 으로 남겼던 항목을 포함하여 구현했다.
도구 호출이 없는 `--print` 모드에서도 이 플래그가 없으면 권한 프롬프트로 프로세스가 중단될 수
있으므로 포함이 합리적이다. 설계 문서 미결 사항 #3을 "포함으로 결정" 으로 업데이트한다.

---

## 잘 구현된 항목

| 항목 | 위치 | 내용 |
|------|------|------|
| stdin 데드락 방지 | `CLILevelGenerator.cs:228` | `Task.Run`으로 stdin 쓰기를 stdout 읽기와 병렬 실행 |
| 프로세스 누수 방지 | `CLILevelGenerator.cs:279` | `catch { if (!process.HasExited) process.Kill(); throw; }` |
| 타임아웃 + 사용자 취소 연계 | `CLILevelGenerator.cs:239` | `CreateLinkedTokenSource(ct, timeoutCts.Token)` |
| `WaitForExitAsync` 미사용 | `CLILevelGenerator.cs:269` | 주석으로 이유 명시, `WaitForExit()`로 대체 |
| CLI null 체크 | `CLILevelGenerator.cs:91` | `?? throw new InvalidOperationException(...)` |
| 모델명 인젝션 방지 | `CLILevelGenerator.cs:96` | `Regex.IsMatch(@"^[a-zA-Z0-9._:/-]+$")` 검증 |
| `result` 이벤트 우선 | `CLILevelGenerator.cs:285` | `finalResult ?? latestAssistantText` 폴백 구조 |
| Tool use 실시간 표시 | `CLILevelGenerator.cs:312` | Read/Write/Bash 아이콘과 상세 경로/명령 표시 |
| CLI 미감지 시 자동 복원 | `AILevelGeneratorWindow.cs:134` | CLI 선택 저장 상태에서 재시작해도 OpenAI로 복귀 |
| 취소 토큰 request 주입 | `AILevelGeneratorWindow.cs:635` | `data.Request.CancellationToken = ct` |

---

## 수정 우선순위 요약

| 번호 | 항목 | 심각도 | 파일 | 라인 |
|------|------|--------|------|------|
| 1 | `Thread.Sleep(3000/4000)` 제거 | 🔴 Critical | AILevelGeneratorWindow | 690, 713 |
| 2 | `_maxConcurrency` EditorPrefs 기본값 3으로 수정 | 🟡 Important | AILevelGeneratorWindow | 117 |
| 3 | 미사용 `ResolveMapName(int)` 삭제 | 🟡 Important | AILevelGeneratorWindow | 893 |
| 4 | `stdinTask` 예외 경로 처리 보완 | 🟡 Important | CLILevelGenerator | 228 |
| 5 | `BuildRequestData` 디버그 로그 정리 | 🟢 Minor | AILevelGeneratorWindow | 724 |
