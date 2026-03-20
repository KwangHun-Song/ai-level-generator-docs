# AI Level Generator — 개선 이력

> **목적:** 이 문서는 ai-level-generator 기능을 다른 프로젝트에 이식할 때
> 동일한 품질 수준에 도달하기 위해 거쳐야 하는 개선 사항들을 순서대로 정리한다.
> 각 항목은 "무엇이 문제였는가 → 어떻게 수정했는가"를 중심으로 기술한다.

---

## Phase 1: 초기 구현 이후 코드 리뷰 수정

MVP 구현 후 전체 코드 리뷰를 통해 발견된 버그와 품질 이슈들을 수정했다.

### [Bug] C-1: RuleBasedLevelGenerator 미션 폴백 IsMissionTarget 미검증
**문제:** 유효한 미션 기믹이 없어 missions 리스트가 비어있을 때, `gimmicks[0]`을 무조건 미션으로 추가했다.
`SoapBubbles`, `OctopusJar` 같은 non-mission 기믹이 첫 번째에 있으면 유효하지 않은 미션 데이터가 저장까지 통과했다.

**수정:** 폴백 코드에 `IsMissionTarget(first.type)` 확인 추가. 미션 불가 기믹은 폴백 대상에서 제외.

---

### [Bug] C-2: LevelPromptBuilder GimmickTypeFrequency 정렬 누락
**문제:** "Top 5 gimmicks by frequency"를 프롬프트에 출력하는 코드가
`Dictionary<string, float>`를 반복 순서 보장 없이 그대로 5개 출력했다.
GPT에게 빈도 상위 기믹을 우선 사용하라는 유도 효과가 실질적으로 없었다.

**수정:** `OrderByDescending(kv => kv.Value).Take(5)`로 정렬 후 출력.

---

### [Bug] M-2: LevelValidator IsMissionTarget 미검증
**문제:** 미션 검증에서 해당 기믹이 실제로 미션 대상인지 확인하지 않았다.
GPT가 non-mission 기믹을 미션에 포함시켜도 통과했다.

**수정:** `GimmickRegistry`를 LevelValidator 생성자에 주입하고 `IsMissionTarget` 검증 추가.

---

### [Bug] M-3: LevelValidator Path 셀 위 기믹 배치 허용
**문제:** 검증 코드가 빈 셀(`" "`)만 체크하고, Path(`"P"`) 셀 위의 기믹 배치는 오류로 처리하지 않았다.
Path 셀은 블록이 통과하는 셀로 기믹 배치 불가능한데 허용됐다.

**수정:** `rowData[x] == " " || rowData[x] == "P"` 조건으로 확장.

---

### [Bug] M-4: GimmickRegistry.GetRepresentativeName 비결정적 반환
**문제:** `Dictionary` 반복 순서가 보장되지 않아, 같은 ClearMissionType에 매핑된
`Box_lv1` ~ `Box_lv4` 중 어느 것이 반환될지 실행마다 달라졌다.
샘플 레벨을 AILevelSpec으로 변환할 때 비일관적인 결과를 만들었다.

**수정:** level 번호 최솟값 기준 결정적 반환 (lv1 우선).

---

### [Bug] m-2: LevelFileWriter PruneBackups 정렬 기준 불안정
**문제:** 오래된 백업 파일을 정리할 때 `File.GetCreationTime()`으로 정렬했는데,
파일 복사 시 생성 시간이 원본 시간으로 설정되는 플랫폼에서 순서가 잘못될 수 있었다.

**수정:** 백업 파일명에 `yyyyMMdd_HHmmss` 타임스탬프가 이미 포함되어 있으므로 파일명 알파벳 순으로 정렬.

---

### [Bug] m-3: RuleBasedLevelGenerator 미등록 기믹 조용히 skip
**문제:** GimmickRegistry에 등록되지 않은 기믹을 try-catch로 조용히 건너뛰어,
빈 레벨이 생성되어도 원인 파악이 어려웠다.

**수정:** `Debug.LogWarning` 추가.

---

### [Bug] m-4: LevelReloader 구 API 사용
**문제:** `FindObjectOfType` 사용. Unity 2022.2+에서 deprecated.

**수정:** `FindFirstObjectByType`으로 교체.

---

### [Bug] m-7: LevelValidator 중복 미션 타입 미검증
**문제:** 동일 기믹 type이 missions 배열에 두 번 들어와도 검증을 통과했다.
GPT가 같은 기믹을 두 개의 미션 항목으로 분리하면 MapData에 중복 미션이 생성됐다.

**수정:** CheckDuplicateMissions 검증 추가.

---

### [Bug] m-8: LevelValidator column/row 음수 미검증
**문제:** `spec.column <= 0` 또는 `spec.row <= 0`인 경우 검증이 없었다.

**수정:** CheckColumnRowBounds 검증 추가.

---

## Phase 2: 레벨 데이터 정확성 수정

### [Bug] LevelConverter: 2×2 기믹 비-앵커 셀에 ChildGimmick 마커 누락
**문제:** SandBox, IceBox, BowlingPin 등 Square group(2x2/3x3) 기믹을 배치할 때
앵커 셀에만 데이터를 기록하고 나머지 셀에 ChildGimmick 마커를 기록하지 않았다.
게임이 해당 셀을 빈 Ground로 인식해 블록이 잘못 드랍되는 버그가 발생했다.

**수정:** 앵커 이외 셀에 `ChildGimmick(type=4)` 마커 배치.
`index = 앵커_x * 100 + 앵커_y` (MapToolManager 규약과 동일).

---

### [Bug] FillNormalBlocks: Carpet/Soap 셀에 NormalBlock 미배치
**문제:** `gimmickOccupied` 집합으로 모든 기믹 셀을 제외하면서,
Bottom 레이어 기믹(Carpet, Soap 등) 위에 NormalBlock이 배치되지 않았다.
실제 게임에서는 Carpet 위에 NormalBlock이 있어야 매치가 가능하다.

**수정:** `gimmickOccupied` 집합 제거, Middle 레이어 직접 체크로 전환.
- Middle 기믹(type=3): 건너뜀
- 2x2 비-앵커 셀(ChildGimmick type=4): 건너뜀
- Carpet/Soap 등 Bottom 레이어 기믹: Middle=None이면 NormalBlock 배치 허용

---

### [Bug] MissionBuilder: 미션 카운트 계산 버그 (Carpet, Box, SandBox)
**문제:**
- Carpet: `PaintFloor` 미션인데 카운트를 잘못 계산
- Box: `MissionCountingType.Crack`으로 설정되어 있어 배치 수가 아닌 파괴 횟수로 집계
- SandBox: 동일 문제

**수정:**
- Carpet: `ground 셀 수 - 배치된 Carpet 셀 수`로 계산
- Box, SandBox: `MissionCountingType.Crack → Gather`로 변경 (배치 수 기반)

---

### [Bug] 대형 기믹 풋프린트 검증 추가
**문제:** 2x2 기믹을 Ground가 아닌 셀이나 다른 기믹과 겹치는 위치에 배치해도 검증을 통과했다.

**수정:**
- `CheckLargeGimmickFootprintOnGround`: 풋프린트 셀 전체 Ground 여부 확인
- `CheckLargeGimmickFootprintConflict`: 풋프린트 내 Middle 레이어 기믹 충돌 확인
- LevelPromptBuilder: Multi-Cell 규칙에 mid 레이어 충돌 금지 항목 추가

---

### [Improvement] MissionBuilder: 자식 기믹 미션 자동 추가
**문제:** SandBox(Sand 생성), SnowMan(Snow 생성), OctopusJar(Octopus 생성) 배치 시
자식 기믹 미션(count=0)을 자동으로 추가하지 않았다.
GPT 프롬프트로만 이를 안내했으나 신뢰도가 낮았다.

**수정:**
- GimmickRegistry에 `_baseNameToChild` 딕셔너리 추가 (계열명 → 자식 기믹)
- MissionBuilder에서 자식-스폰 부모 배치 시 자식 미션(count=0) 자동 추가
- LevelPromptBuilder에 Child-Spawning Gimmick Rules 섹션 추가

---

## Phase 3: generation-ux (샘플 전략 + UX 개선)

### [Feature] Sample Strategy 추가
**배경:** 레벨 생성 품질이 참고 샘플에 크게 영향받는데, 적절한 샘플 선택 전략이 없었다.

**구현:**
- `SampleStrategy enum`: `Nearby` (인접 레벨 샘플) / `Random` (전체에서 랜덤)
- `LevelGenerateRequest`에 `SampleStrategy`, `SampleCount` 필드 추가
- Nearby: `centerLevel ± range` 범위 레벨 파일에서 랜덤 선택
- Settings UI에 드롭다운 + 슬라이더 추가
- `System.Random` 사용 (UnityEngine.Random 미사용 — 스레드 안전)

---

### [Removed] SSE 스트리밍 기능 제거
**배경:** GPT 응답을 실시간 스트리밍으로 표시하는 기능을 구현했으나 제거했다.

**제거 이유:** LiteLLM 프록시가 생성 완료 후 전체 응답을 한꺼번에 전송하는 버퍼링 방식이어서
클라이언트에서 SSE로 읽어도 실시간 출력이 불가능했다.

**교훈:** 프록시 서버 경유 시 스트리밍이 동작하지 않을 수 있다.
구현 전 스파이크(Spike) 실험으로 동작 여부를 먼저 확인해야 한다.

---

### [Improvement] LiteLLM 프록시 지원 추가
**문제:** API 엔드포인트가 하드코딩되어 OpenAI 직접 연결만 가능했다.

**수정:** `EditorPrefs AILevelGen_BaseUrl`로 Base URL 설정 가능하도록 변경.
Settings 탭에 Base URL 입력 필드 추가.

---

### [Improvement] 모델 목록 자동 조회 및 필터링
**문제:** 사용 가능한 모델이 하드코딩되어 있어 LiteLLM 프록시의 모델 목록을 반영하지 못했다.

**수정:**
- `/v1/models` API 자동 조회로 대체
- 모델 필터 정규식: `^openai/gpt-(4o|[5-9]|\d{2,})` — gpt-4o 계열 및 gpt-5 이상만 표시
- Settings 탭에 ↺ 버튼으로 목록 갱신 기능
- API 키 설정 시 목록 자동 갱신

---

## Phase 4: batch-generation (다중 레벨 배치 생성)

### [Feature] LevelQueryParser 구현
**배경:** 단일 레벨 번호 입력만 가능해서 여러 레벨을 한 번에 생성할 수 없었다.

**구현:**
- 쿼리 포맷: `"1,2,3"`, `"5-10"`, `"1,3-5,8"` 혼합 지원
- HashSet 중복 제거 + 오름차순 정렬
- 검증: 빈 입력, 비숫자, 역방향 범위, 0 이하 번호, 범위 폭 10000 초과

**단위 테스트 (11개):** 정상 케이스 6개 + 에러 케이스 5개

---

### [Feature] 배치 실행 로직 (Phase 1/2 패턴)
**설계 핵심:**
```
Phase 1 (메인 스레드, 순차):
  allowedGimmickTypes ← 전체 레벨 스캔 1회만
  foreach levelNumber:
    BuildRequest(n, allowedGimmickTypes)   ← AssetDatabase, EditorPrefs 호출
    ResolveMapName(n)                      ← Unity API → 메인 스레드만 가능
    new GPTLevelGenerator()

Phase 2 (병렬):
  SemaphoreSlim(maxConcurrency)
  Task.WhenAll(pairs.Select(GenerateOneAsync))
```

**스레드 안전성:**
| 데이터 | 보호 방법 |
|---|---|
| `_completedCount` | `Interlocked.Increment` + `volatile` |
| `_batchErrors` | `lock(_batchErrors)` |
| `_lastGeneratedLevel` | `Interlocked.Exchange` |
| `_writer.Write()` | `lock(_writeLock)` |

---

### [Feature] 배치 진행 상황 UI
- N/M 카운터 + 텍스트 프로그레스 바
- 실시간 오류 목록 (생성 중 발생 시 즉시 표시)
- 완료 후 "N개 성공, M개 실패" 요약
- 100개 초과 시 확인 다이얼로그

---

## Phase 5: batch-generation-perf (성능 최적화)

### [Performance] LevelFileIndex 디렉토리 스캔 캐싱
**문제:** N개 레벨 배치 생성 시 `LoadLevelsInRange`가 레벨마다 `Directory.GetFiles()`를 호출했다.
100개 배치 = 100번 디렉토리 스캔.

**수정:** `LevelFileIndex` 클래스 도입.
- `Refresh()`: 배치 시작 시 메인 스레드에서 1회 스캔 → `Dictionary<int, string>` 빌드
- `GetFilesInRange(center, range)`: 딕셔너리 조회만 수행
- `LevelAnalyzer.LoadLevelsInRange` 오버로드: `LevelFileIndex` 파라미터 추가

**주의사항:**
- `Refresh()` 이후 ARM 가시성 보장을 위해 `Thread.MemoryBarrier()` 삽입 필요
- 병렬 호출 시 동일 샘플 방지: `new System.Random(centerLevel ^ Environment.TickCount)`

---

### [Performance] LevelSheet 배치 캐시
**문제:** 레벨마다 `ResolveMapName()`이 `AssetDatabase.LoadAssetAtPath`로 LevelSheet를 로드했다.
100개 배치 = 100번 에셋 로드.

**수정:** 배치 시작 시 `BuildMapNameCache()` 1회 호출 → `Dictionary<int, string>` 빌드.
`ResolveMapName(int, Dictionary)` 오버로드 추가 (AssetDatabase 호출 없음).

---

### [Performance] AllowedGimmickTypes 정적 캐시
**문제:** `ComputeAllowedGimmickTypes()`가 전체 레벨 파일을 스캔하므로 비용이 높은데,
레벨마다 재계산하고 있었다.

**수정:** 파일 수(Count) 변동 시에만 재계산하는 정적 캐시 추가.
`_cachedAllowedGimmickFileCount`가 현재 `fileIndex.Count`와 다를 때만 재계산.

---

### [Performance] Phase 1a 병렬화 (Task.Run)
**문제:** Phase 1에서 레벨마다 순차적으로 샘플 로딩(`LoadLevelsInRange`)을 수행했다.
샘플 파일 I/O가 직렬화되어 배치 시작이 느렸다.

**수정:**
- `LevelRequestData` 구조체 도입 (Unity API 없는 순수 데이터)
- `BuildRequestData`: Unity API 미사용, 스레드 풀 안전
- Phase 1a: `Task.WhenAll(Task.Run(BuildRequestData))` 병렬 실행
- Phase 1b: 메인 스레드에서 순차 pairs 구성 (`ResolveMapName`, `new GPTLevelGenerator()`)

---

## Phase 6: 버그 수정 (실사용 중 발견)

### [Bug] 생성 완료 후 윈도우 멈춤 (isGenerating 고착)
**문제:** 일부 HTTP 요청이 응답 없이 무기한 대기하여 배치가 9/10 완료 상태에서 영원히 멈췄다.
`finally` 블록이 실행되지 않아 `_isGenerating = false`가 되지 않았다.

**수정 1 (근본 원인):** `GetAsStringAsync(CancellationToken)` + 90초 타임아웃 추가.
```csharp
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(90));
return await request.GetAsStringAsync(timeoutCts.Token);
```

**수정 2 (생성 중단 버튼):** 사용자가 직접 중단할 수 있는 버튼 추가.
- `CancellationTokenSource _cts`: StartGeneration 시 생성
- 중단 버튼: `_cts.Cancel()` + `_isGenerating = false` 즉시 강제 설정
- HTTP 요청이 취소 토큰을 무시하더라도 UI 즉시 복귀 보장

**교훈:** HTTP 취소 토큰은 요청 레이어가 지원해야 동작한다.
UI 상태 초기화는 취소 토큰과 별개로 명시적으로 처리해야 한다.

---

### [Bug] API 오류 메시지가 비어있음
**문제:** `AsyncHTTPException.Message`가 빈 문자열이어서 오류 목록에 "OpenAI API call failed:" 만 표시됐다.

**원인:** Best HTTP의 `AsyncHTTPException`은 `Message` 프로퍼티 대신
`StatusCode`(int)와 `Content`(string)에 실제 정보를 담는다.

**수정:**
```csharp
catch (AsyncHTTPException httpEx)
{
    throw new InvalidOperationException(
        $"HTTP {httpEx.StatusCode} — {httpEx.Content}", httpEx);
}
```

---

### [Bug] HTTP 요청 동시 연결 수 과다
**문제:** LiteLLM 프록시 사용 시 기본값 5개 동시 요청에서 HTTP 503(연결 끊김) 오류가 다수 발생.

**수정:**
- 기본값: 5 → **3**
- 슬라이더 범위: 1~10 → **1~5**
- 4 이상 설정 시 "LiteLLM 프록시 사용 시 3 이하를 권장합니다" 경고 표시

**교훈:** LiteLLM 프록시는 동시 연결에 제한이 있다. 직접 OpenAI API 사용 시에는 더 높게 설정 가능.

---

## 다른 프로젝트 이식 시 주의사항

### 필수 선행 작업 (이 프로젝트가 매치3에 특화된 부분)

| 항목 | 설명 |
|---|---|
| **GimmickRegistry** | 기믹 이름 ↔ 숫자 코드 매핑 테이블. 프로젝트의 `eBlockDBGimmick` enum 기반으로 재작성 필요 |
| **LevelConverter** | `AILevelSpec ↔ MapData` 변환. 대상 프로젝트의 레벨 데이터 구조에 맞게 재구현 필요 |
| **MissionBuilder** | 기믹 배치 → 미션 자동 계산 로직. 미션 타입/카운팅 방식이 프로젝트마다 다름 |
| **LevelPromptBuilder** | 기믹 목록, 레이어 구조, 셀 심볼 설명이 하드코딩. 대상 프로젝트 규칙으로 재작성 필요 |

### 재사용 가능한 부분 (프로젝트 무관)

| 항목 | 설명 |
|---|---|
| **GPTLevelGenerator** | OpenAI API 호출 + 재시도 로직 (3회, 대화 히스토리 방식) |
| **LevelQueryParser** | 레벨 번호 쿼리 파싱 (순수 로직, 의존성 없음) |
| **LevelFileIndex** | 디렉토리 스캔 캐싱 (순수 파일 시스템 로직) |
| **LevelFileWriter** | 타임스탬프 백업 + 최대 10개 프루닝 |
| **AILevelGeneratorWindow** | 배치 실행 흐름, 진행 상황 UI, 설정 탭 구조 |
| **Phase 1/2 패턴** | 메인 스레드 준비 → 병렬 생성 패턴 |

### 핵심 설계 원칙

1. **Unity API는 메인 스레드에서만** — `AssetDatabase`, `EditorPrefs`, `new MonoBehaviour` 등은 Phase 1(메인 스레드)에서 미리 준비
2. **GPT 재시도 시 대화 히스토리 포함** — 실패한 응답과 오류 내용을 다음 user 메시지에 포함하면 수정 성공률이 높아짐
3. **GPT 미션 계산을 신뢰하지 않음** — GPT가 생성한 미션을 버리고 `MissionBuilder`로 알고리즘 재계산
4. **검증 레이어 필수** — JSON 파싱 성공해도 논리적 오류(비-Ground 셀 기믹, 미션 기믹 미배치 등)는 별도 검증 필요
5. **취소와 UI 상태 분리** — `CancellationToken`은 협력적 취소, UI 상태 초기화는 명시적으로 강제 처리
