# Claude CLI Generator — 설계 검증 (구현 계획 리뷰)

검증 대상: `concept.md`, `design.md`, `development_process.md`
검증 기준: 기존 코드(`IAILevelGenerator.cs`, `GPTLevelGenerator.cs`, `LevelPromptBuilder.cs`, `AILevelGeneratorWindow.cs`)와의 정합성

---

## 🔴 Critical

### 1. Stdin 데드락 — `RunCLIAsync` (Task 1-6)

`development_process.md`에서 stdin 쓰기가 완료된 후 stdout 읽기를 시작하는 순차 패턴 사용.
29k 토큰 ≈ 100~200KB 프롬프트가 Windows 파이프 버퍼(64KB)를 초과해 데드락 발생.
`design.md`에서 수정된 `Task.Run` 동시 실행 패턴이 구현 계획에 반영되지 않았음.

수정: `stdinTask = Task.Run(...)` 패턴 적용 + stdout 읽기와 동시 실행.

---

### 2. `WaitForExitAsync` Unity 미지원 재현 — Task 1-6

`await process.WaitForExitAsync(linked.Token)` 사용.
`design.md`에서 `process.WaitForExit()`으로 수정했으나 `development_process.md`에서 async 버전으로 되돌아감.
Unity 2022.3은 .NET Standard 2.1이므로 `WaitForExitAsync` 미지원.

수정: `process.WaitForExit()` (동기, stdout 읽기 완료 후이므로 안전).

---

### 3. `RunCLIAsync` 프로세스 누수 방지 없음 — Task 1-6

`try-catch { process.Kill(); throw; }` 없음.
`using var process`는 Process 객체를 Dispose할 뿐 OS 프로세스를 종료하지 않음.
타임아웃/예외/취소 발생 시 `claude` 프로세스가 시스템에 남음.
`design.md`의 catch 패턴이 반영되지 않은 것.

수정: stdout 읽기 while 루프를 try-catch로 감싸고 catch 블록에서 `process.Kill()` 호출.

---

## 🟡 Important

### 4. 사용자 취소 시 CLI 프로세스 미종료 — Task 1-7

`GenerateAsync`에서 `RunCLIAsync(... CancellationToken.None)` 전달.
`IAILevelGenerator` 인터페이스에 `CancellationToken` 파라미터가 없고,
`Window.GenerateOneAsync`도 `generator.GenerateAsync(request, onProgress)`로 토큰 미전달.
사용자가 "취소" 클릭 시 `sem.WaitAsync(ct)` 이후 단계는 취소 불가.
`claude` 프로세스가 최대 300초간 고아 프로세스로 실행됨.

수정: `LevelGenerateRequest.CancellationToken` 필드(기존 선언됨)를 활용.
`Window`에서 `data.Request.CancellationToken = ct` 설정 후 `RunCLIAsync`로 전달.

---

### 5. `AutoFixLayout` 코드 중복 — Task 1-7

`GPTLevelGenerator.AutoFixLayout`은 `private static` → `CLILevelGenerator`에서 직접 호출 불가.
"동일 복사"로 명시되어 동일 로직이 두 파일에 존재.

수정: `LevelSpecUtils.cs`(신규 파일)로 추출, 두 생성기에서 공유.

---

## 🟢 Minor

### 6. API Key 체크가 CLI 모드도 차단 — Task 3

`StartGeneration()`의 API Key 미설정 조기 종료가 CLI 백엔드 선택 시에도 실행됨.

수정:
```csharp
if (_backend == GenerationBackend.OpenAI &&
    string.IsNullOrEmpty(EditorPrefs.GetString(PrefApiKey, "")))
```

---

### 7. `DisabledScope` 로직 오류 — Task 2-3

```csharp
// ❌ 조건 오류
new EditorGUI.DisabledScope(!cliAvailable && _backend == GenerationBackend.OpenAI)
```

"CLI 미감지 + OpenAI 선택 중"일 때 비활성 → OpenAI 선택은 항상 허용해야 함.
Claude CLI 라디오 버튼만 `!cliAvailable`로 비활성화하면 됨.

수정: OpenAI / Claude CLI 버튼을 개별 `Toggle`로 구현, CLI 버튼에만 `DisabledScope(!cliAvailable)` 적용.

---

## 결론

| # | 항목 | 심각도 | 조치 |
|---|------|--------|------|
| 1 | Stdin 데드락 (순차 실행) | 🔴 Critical | 수정 완료 |
| 2 | `WaitForExitAsync` Unity 미지원 | 🔴 Critical | 수정 완료 |
| 3 | 프로세스 누수 방지 없음 | 🔴 Critical | 수정 완료 |
| 4 | 사용자 취소 시 CLI 프로세스 미종료 | 🟡 Important | 수정 완료 |
| 5 | `AutoFixLayout` 코드 중복 | 🟡 Important | 수정 완료 |
| 6 | API Key 체크 CLI 모드 차단 | 🟢 Minor | 수정 완료 |
| 7 | `DisabledScope` 로직 오류 | 🟢 Minor | 수정 완료 |

`development_process.md` 수정 후 구현으로 진행 가능.
