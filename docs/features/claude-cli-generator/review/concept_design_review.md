# Claude CLI Generator — 컨셉/설계 리뷰

## 컨셉 문서

전체적으로 문제 정의, 아이디어, 핵심 가치, 시나리오, 범위 외 항목이 명확하게 작성되어 있다.
ai-auto-makepr 레퍼런스 코드와 차이점을 명시한 점도 좋다.

### 주의 사항

**stdin 방식 선택 근거 보완 필요**

Windows cmd 길이 한계 우회를 위해 stdin을 쓴다고 설명했으나, 설계 문서의 구현 코드가
stdin 쓰기 완료 후 stdout 읽기를 순차적으로 수행하면 파이프 버퍼 데드락이 발생할 수 있다.
(설계 리뷰 Critical #2 참조)

---

## 설계 문서

### 🔴 Critical

#### 1. C# 문법 오류 — `ParseStreamLine`

`ParseStreamLine` 메서드 catch 블록의 반환문에 C# 문법 오류가 있다.

```csharp
// ❌ 오류: C#에서 string || string 불가
return line.Trim() || null;
```

수정:

```csharp
// ✅
string trimmed = line.Trim();
return string.IsNullOrEmpty(trimmed) ? null : trimmed;
```

---

#### 2. Stdin 데드락 위험 — `RunCLIAsync`

설계 문서의 구현 흐름:

```csharp
await process.StandardInput.WriteAsync(promptText);  // 29k 토큰 ≈ 100~200KB
process.StandardInput.Close();
// ← stdin 쓰기 완료 후 stdout 읽기 시작
while ((line = await process.StandardOutput.ReadLineAsync()) != null) ...
```

Windows 파이프 버퍼 기본 크기는 64KB다. 29k 토큰 프롬프트는 이를 초과할 수 있다.
Claude 프로세스는 stdout에 출력을 시작하며 입력이 마저 들어오길 기다리는데,
쓰기 측도 프로세스가 stdin을 소비해주길 기다리는 상호 대기(deadlock)가 발생한다.

수정: stdin 쓰기와 stdout 읽기를 동시에 실행한다.

```csharp
// ✅ stdin 쓰기를 별도 Task로 분리
var stdinTask = Task.Run(async () =>
{
    await process.StandardInput.WriteAsync(promptText);
    process.StandardInput.Close();
});

var accumulated = new StringBuilder();
string line;
while ((line = await process.StandardOutput.ReadLineAsync()) != null)
{
    ct.ThrowIfCancellationRequested();
    string text = ParseStreamLine(line);
    if (text != null)
    {
        accumulated.Append(text);
        onProgress?.Invoke($"수신 중… ({accumulated.Length}자)");
    }
}

await stdinTask;
```

---

#### 3. 취소/예외 시 프로세스 누수

`ct.ThrowIfCancellationRequested()` 또는 예외 발생 시 `process.Kill()`을 호출하는 코드가 없다.
Unity Editor 종료 전까지 orphan `claude` 프로세스가 시스템에 남는다.

수정: try-finally로 반드시 프로세스를 종료한다.

```csharp
// ✅
using var process = new Process { StartInfo = psi };
try
{
    process.Start();
    // ... stdin/stdout 처리 ...
}
catch
{
    if (!process.HasExited) process.Kill();
    throw;
}
```

---

### 🟡 Important

#### 4. `WaitForExitAsync()` Unity 미지원

```csharp
// ❌ .NET 5+ 전용 API
await process.WaitForExitAsync(ct);
```

Unity 2022.3은 .NET Standard 2.1 / Mono를 사용하므로 `WaitForExitAsync(CancellationToken)`이
없을 수 있다. stdout 읽기가 완료된 이후 호출하는 경우라면 동기 버전으로 대체한다.

```csharp
// ✅ stdout 읽기 완료 후
process.WaitForExit();
```

---

#### 5. `FindClaudeExecutable()` null 반환 시 예외 메시지 불명확

```csharp
FileName = FindClaudeExecutable(),  // null이면 Win32Exception: 파일을 찾을 수 없습니다
```

`ProcessStartInfo.FileName = null` 상태로 `process.Start()`를 호출하면
내부 예외가 발생해 사용자에게 원인을 파악하기 어렵다.
`GenerateAsync` 진입 시 명시적으로 체크한다.

```csharp
// ✅
string claudePath = FindClaudeExecutable()
    ?? throw new InvalidOperationException(
        "claude CLI를 찾을 수 없습니다. PATH에 claude가 설치되어 있는지 확인하세요.");
```

---

#### 6. 타임아웃 CancellationToken 생성 위치 미명시

오류 처리 표에 "타임아웃 300초: `CancellationTokenSource(TimeSpan.FromSeconds(300))`"가
언급되어 있지만, `GenerateAsync` 흐름 코드에 생성 위치가 없다.
기존 사용자 취소용 `ct`와 링크드 토큰으로 결합하는 패턴을 명시한다.

```csharp
// ✅ GenerateAsync 내부
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(300));
using var linked = CancellationTokenSource.CreateLinkedTokenSource(ct, timeoutCts.Token);
string fullText = await RunCLIAsync(prompt, onProgress, linked.Token);
```

---

### 🟢 Minor

#### 7. 프롬프트 단일 텍스트 병합 방안 (미결 사항 #2 보완)

현재 `LevelPromptBuilder`는 `system` + `user` 분리 형식으로 작성되어 있다.
`--print` 모드에서는 stdin으로 단일 텍스트 하나만 전달된다.
`CLILevelGenerator` 내부에 system + user를 병합하는 어댑터 메서드를 두면
재시도 피드백 메시지 포함 로직도 자연스럽게 처리할 수 있다.

```csharp
// 제안: CLILevelGenerator 내부
private string BuildPrompt(LevelGenerateRequest request, string lastErrors = null)
{
    string system = _promptBuilder.BuildSystemMessage(request.AllowedGimmickTypes);
    var userParts = _promptBuilder.BuildUserMessage(request);
    // system + user 병합 후 lastErrors 있으면 재시도 오류 추가
}
```

#### 8. `--no-tools` 또는 도구 호출 억제 방안 확인 (미결 사항 #3 보완)

`--print` 모드에서 도구 호출 없이 JSON 출력만 요청하는 경우라면
`--dangerously-skip-permissions`는 불필요하다.
그러나 Claude가 내부적으로 도구 호출을 시도하면 프로세스가 응답 없이 대기할 수 있으므로,
실제 실행 후 `--no-tools` 또는 유사한 플래그 존재 여부를 확인한다.

---

## 결론

| 항목 | 심각도 | 조치 |
|------|--------|------|
| `return line.Trim() \|\| null` 문법 오류 | 🔴 Critical | 설계 문서 수정 필요 |
| Stdin 데드락 위험 | 🔴 Critical | 설계 문서 수정 필요 |
| 취소/예외 시 프로세스 누수 | 🔴 Critical | 설계 문서 수정 필요 |
| `WaitForExitAsync` Unity 미지원 가능성 | 🟡 Important | 확인 및 수정 필요 |
| `FindClaudeExecutable` null 체크 누락 | 🟡 Important | 설계 문서 수정 필요 |
| 타임아웃 토큰 생성 위치 미명시 | 🟡 Important | 설계 문서 보완 필요 |
| 프롬프트 단일 텍스트 병합 방안 | 🟢 Minor | 미결 사항 #2에 방향 추가 권장 |
| `--no-tools` 플래그 확인 | 🟢 Minor | 미결 사항 #3에 항목 추가 권장 |

컨셉 문서는 완성도가 높다. 설계 문서는 Critical 3개를 수정한 후 구현으로 진행할 수 있다.
