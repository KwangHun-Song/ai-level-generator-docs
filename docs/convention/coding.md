# AI Level Generator - 코딩 컨벤션

이 문서는 `Assets/ai-level-generator/Scripts/` 하위 실제 코드를 분석하여 추출한 코딩 패턴이다.

## 1. 네이밍 규칙

### 클래스명
- PascalCase 사용
- 접두사 없음 (프로젝트 본체의 TG 접두사를 사용하지 않음)
- 역할을 명확히 드러내는 이름: `LevelConverter`, `GimmickRegistry`, `LevelValidator`
- 인터페이스: `I` 접두사 (`IAILevelGenerator`)

### 메서드명
- PascalCase 사용
- 동사 시작: `GenerateAsync`, `Validate`, `Build`, `Write`, `LoadAllLevels`, `ExtractPatternStat`
- async 메서드: `Async` 접미사 (`GenerateAsync`, `RunCLIAsync`, `CallOpenAIAsync`, `ReloadLevelAsync`)
- bool 반환: `TryParse`, `CanReload`, `IsMissionTarget`, `RequiresLinkedGroup`
- private 메서드도 PascalCase: `ParseResponse`, `BuildCells`, `PlaceGimmicks`

### 변수명
- private 필드: `_` 접두사 + camelCase (`_registry`, `_promptBuilder`, `_validator`, `_cliModel`)
- const: PascalCase (`MaxRetries`, `TimeoutSeconds`, `DefaultBaseUrl`, `MaxBackupCount`)
- private const string (EditorPrefs 키): PascalCase (`PrefApiKey`, `PrefModel`, `PrefBaseUrl`)
- 로컬 변수: camelCase (`levelNumbers`, `mapName`, `sampleMapData`)
- 매개변수: camelCase (`gimmickName`, `centerLevel`, `fileIndex`)

### 파일명
- 클래스명과 동일한 PascalCase: `LevelConverter.cs`, `GimmickRegistry.cs`
- 한 파일에 관련 클래스 여러 개 포함 가능:
  - `AILevelSpec.cs` -> `AILevelSpec`, `AIGimmickPlacement`, `AIMissionSpec`
  - `IAILevelGenerator.cs` -> `IAILevelGenerator`, `LevelGenerateRequest`, `LevelPatternStat`, `GimmickCombination`, `SampleStrategy`
  - `LevelValidator.cs` -> `LevelValidator`, `ValidationResult`
  - `LayoutData.cs` -> `LayoutData`, `CellLayoutInfo`

### 열거형
- PascalCase 값: `SampleStrategy.Nearby`, `GenerationBackend.ClaudeCLI`
- 게임 프레임워크 열거형은 기존 규칙 따름: `eBlockDBType.Gimmick`, `CellLayerType.Middle`

## 2. 파일 구조 패턴

### namespace
- namespace를 사용하지 않음. 모든 클래스가 글로벌 네임스페이스에 정의됨.

### using 정렬
- System 계열 먼저, 그 다음 외부 라이브러리, 마지막 Unity
- 실제 관찰된 순서:
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using UnityEditor;
using UnityEngine;
```

### 클래스 내부 구조
- 섹션 구분자 사용:
```csharp
// ──────────────────────────────────────────────────────────────────────────
// 섹션 제목
// ──────────────────────────────────────────────────────────────────────────
```
- 전형적 순서: 상수 -> private 필드 -> 생성자 -> public 메서드 -> private 메서드 -> 유틸리티

### XML 문서 주석
- 모든 public 클래스와 public 메서드에 `<summary>` 주석 작성
- 한국어와 영어 혼용 (클래스 설명은 한국어, 기술적 세부사항은 영어)

실제 예시:
```csharp
/// <summary>
/// Claude CLI (claude --print --output-format stream-json) 를 사용해 AILevelSpec을 생성한다.
/// 실패 시 최대 3회 재시도. Editor 전용.
/// </summary>
public class CLILevelGenerator : IAILevelGenerator

/// <summary>MapData를 GPT 입력용 AILevelSpec으로 변환한다.</summary>
public AILevelSpec ToAISpec(MapData mapData)

/// <summary>파일명 접미사 숫자 파싱 (예: "ME153" -> 153).</summary>
private static bool TryParseLevelNumber(string mapName, out int levelNum)
```

### 인라인 주석
- 중요한 구현 결정에 대한 설명:
```csharp
// Layer 0 = CellLayerType.Cell (셀 정보 레이어) -> 건너뜀
// LinkedGroup 기믹은 단독 배치 시 runtime crash -- 건너뜀
// WaitForExitAsync는 .NET 5+ 전용 -- Unity 2022.3 미지원
// volatile 필드 -- Interlocked.Increment로 쓰기, UI 스레드에서 읽기
```

## 3. 에러 처리 패턴

### try/catch 구조
- 외부 호출(API, 파일 I/O, 레지스트리 조회) 감싸기:
```csharp
try { name = _registry.GetName((int)itemRef.type, itemRef.index); }
catch { continue; } // 레지스트리 미등록 기믹 -> 건너뜀
```

- 무시해도 되는 예외는 빈 catch + 주석:
```csharp
catch { /* 토큰 파싱 실패는 무시 */ }
catch { /* 미등록 기믹 -- 다른 검증에서 이미 잡힘 */ }
```

### 예외 throw 패턴
- `InvalidOperationException`: 전제 조건 미충족 또는 외부 호출 실패
```csharp
throw new InvalidOperationException(
    "OpenAI API key is not set. Go to AI Level Generator > Settings and enter your API key.");
throw new InvalidOperationException(
    $"claude 종료 코드 {process.ExitCode}" + ...);
```

- `ArgumentNullException`: null 인자 검증
```csharp
if (mapData == null) throw new ArgumentNullException(nameof(mapData));
```

- `ArgumentException`: 유효하지 않은 인자
```csharp
throw new ArgumentException($"Unknown gimmick: {gimmick.type}", e);
```

### OperationCanceledException 처리
- 취소는 오류 목록에 추가하지 않고 그대로 전파:
```csharp
catch (OperationCanceledException) { throw; }   // 취소는 그대로 전파
// ...
catch (OperationCanceledException)
{
    // 취소 요청됨 -- 오류 목록에 추가하지 않음
}
```

## 4. async/await 패턴

### 반환 타입
- `Task<T>`: 대부분의 async 메서드 (`GenerateAsync`, `CallOpenAIAsync`, `RunCLIAsync`)
- `async void`: Unity EditorWindow 이벤트 핸들러에서만 사용 (`StartGeneration`, `FetchModelsAsync`, `DoReloadInGame`)

### CancellationToken 전파
- `LevelGenerateRequest.CancellationToken` 필드로 전달
- 타임아웃과 사용자 취소를 `CancellationTokenSource.CreateLinkedTokenSource`로 결합:
```csharp
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(90));
using var linked     = CancellationTokenSource.CreateLinkedTokenSource(ct, timeoutCts.Token);
return await request.GetAsStringAsync(linked.Token);
```

### SemaphoreSlim 동시성 제어
- 배치 생성 시 최대 동시 API 요청 수 제한:
```csharp
using var sem = new SemaphoreSlim(_maxConcurrency, _maxConcurrency);
await Task.WhenAll(pairs.Select(p => GenerateOneAsync(..., sem, ct)));
```

### ReadLineAsync 취소 패턴
- `ReadLineAsync`는 CancellationToken을 받지 않으므로 `Task.WhenAny` 패턴 사용:
```csharp
var readTask   = process.StandardOutput.ReadLineAsync();
var cancelTask = Task.Delay(Timeout.Infinite, linked.Token);
var completed  = await Task.WhenAny(readTask, cancelTask);
if (completed == cancelTask)
    linked.Token.ThrowIfCancellationRequested();
```

### Thread-safe UI 업데이트
- `volatile` 필드 + `Interlocked.Increment`로 스레드 안전성 확보:
```csharp
private volatile int _completedCount;
Interlocked.Increment(ref _completedCount);
```
- `lock` 으로 공유 리스트 보호:
```csharp
lock (_batchErrors) _batchErrors.Add(...);
lock (_generationLog) _generationLog.Add(...);
```
- `EditorApplication.update` 콜백으로 주기적 `Repaint()` 호출

## 5. 생성자 패턴

### 기본 생성자 + 의존성 주입 생성자
- 대부분의 서비스 클래스가 두 가지 생성자를 제공:
```csharp
public LevelConverter() : this(new GimmickRegistry()) { }
public LevelConverter(GimmickRegistry registry)
{
    _registry = registry ?? throw new ArgumentNullException(nameof(registry));
}
```

### GimmickRegistry 중심 의존성
- `GimmickRegistry`가 거의 모든 서비스 클래스의 핵심 의존성:
  - `LevelConverter`, `LevelValidator`, `LevelPromptBuilder`, `MissionBuilder`, `LevelAnalyzer`
  - `GPTLevelGenerator`, `CLILevelGenerator`
- 각 클래스가 자체 `GimmickRegistry` 인스턴스를 생성 (싱글톤 아님)

## 6. 테스트 패턴

### 프레임워크
- NUnit (`using NUnit.Framework`)

### 구조
- `[Test]` 어트리뷰트, 한 줄 메서드 시그니처:
```csharp
[Test] public void SingleNumber_ReturnsSingleElement()
```

### 네이밍
- `Method_Condition_ExpectedResult` 패턴:
  - `Refresh_CountMatchesNumericSuffixFiles`
  - `GetFilesInRange_ReturnsSubset`
  - `NonExistentDir_DoesNotThrow`

### Setup/Teardown
- `[SetUp]`/`[TearDown]`으로 임시 디렉토리 생성/삭제 (LevelFileIndexTests)
- Unity 의존 없는 순수 로직 테스트만 존재 (LevelQueryParser, LevelFileIndex)

## 7. 로깅 패턴

- `Debug.Log` + 클래스명 태그:
```csharp
Debug.Log($"[AILevelGeneratorWindow] {_statusMessage}");
Debug.Log($"[LevelFileWriter] Saved -> {filePath}");
Debug.LogWarning($"[LevelAnalyzer] Failed to load {filePath}: {e.Message}");
Debug.LogError($"[GPTLevelGenerator] Attempt {attempt} parse failed: {e.Message}");
```

- 심각도 구분: `Log`(정상 진행), `LogWarning`(복구 가능한 문제), `LogError`(재시도/실패)
