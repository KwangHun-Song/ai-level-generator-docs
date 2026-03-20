# Batch Generation 성능 개선 컨셉

## 개요

배치 생성(batch-generation)의 전체 소요 시간이 단일 생성 대비 기대보다 현저히 느린 문제를 개선한다.
병목 원인은 API 병렬 처리 외부에 있으며, 준비 단계(Phase 1)의 반복 I/O와
Unity 메인 스레드 직렬 처리가 주된 원인이다.

---

## 문제

### 현황

10개 레벨 배치 생성 시 예상(단일 생성 시간 ≈ 10개 생성 시간)보다 현저히 느리다.

### 병목 지점 (측정 전 정적 분석 결과)

| # | 원인 | 위치 | 영향도 |
|---|---|---|---|
| 1 | Phase 1 루프에서 `Directory.GetFiles()` N회 반복 | `LevelAnalyzer.LoadLevelsInRange` | **높음** |
| 2 | `ComputeAllowedGimmickTypes()`가 전체 레벨 파일 직렬 로딩 (read + AES 복호화 + JSON) | `AILevelGeneratorWindow` | **높음** |
| 3 | `ResolveMapName()`이 레벨마다 `AssetDatabase.LoadAssetAtPath<LevelSheet>()` 호출 | `AILevelGeneratorWindow` | 중간 |
| 4 | Phase 1 전체가 순차(직렬) 실행 — N개 레벨의 샘플 로딩/분석이 하나씩 처리됨 | `StartGeneration` Phase 1 루프 | **높음** |
| 5 | Unity SynchronizationContext로 인해 API 응답 후처리가 메인 스레드에서 직렬화 | `GenerateOneAsync` continuation | 중간 |

### 병목 2번에 대한 보충

`ComputeAllowedGimmickTypes()`는 이미 배치 시작 시 1회만 호출하도록 되어 있다.
그러나 레벨이 많을수록(200개+) 이 1회 호출 자체가 매우 비싸다.
이전 배치 결과를 재사용하지 않으므로, 배치를 여러 번 실행할 때마다 반복된다.

---

## 목표

| 항목 | 개선 전 | 개선 후 |
|---|---|---|
| Phase 1 소요 시간 (10개 기준) | O(N × 디렉토리 스캔 + 파일 I/O) | O(1) 캐시 + 병렬 I/O |
| LevelSheet 로드 횟수 | N회 (레벨당 1회) | 1회 (배치당) |
| 디렉토리 스캔 횟수 | N회 (레벨당 1회) | 1회 (배치당 또는 세션당) |
| AllowedGimmickTypes 계산 | 배치 실행마다 전체 재계산 | 세션 캐시 (파일 수 변동 시 무효화) |
| Phase 1 병렬성 | 완전 직렬 | 샘플 로딩·분석을 레벨 간 병렬 실행 |

---

## 핵심 동작

### 캐싱 계층

세 가지 반복 I/O를 배치 실행 단위 또는 세션 단위로 캐시한다.

**1. 파일 인덱스 캐시 (`LevelFileIndex`)**

MapData 폴더의 `.json` 파일 목록을 한 번만 스캔하여 `Dictionary<int, string>`
(레벨 번호 → 파일 경로)으로 빌드한다. 배치 실행 시작 시 1회 갱신.
`LoadLevelsInRange`는 인덱스에서 O(1) 범위 조회만 수행한다.

**2. LevelSheet 캐시**

`ResolveMapName` 내부에서 매번 `AssetDatabase.LoadAssetAtPath`를 호출하는 대신,
배치 시작 시 sheet를 1회 로드하여 `Dictionary<int, string>`으로 빌드한다.
이후 모든 `ResolveMapName` 호출은 딕셔너리 조회만 수행한다.

**3. AllowedGimmickTypes 정적 캐시**

계산 결과를 정적 필드에 보관한다.
MapData 파일 수가 변동되면 무효화하여 재계산한다.
같은 Unity 세션 내에서 연속 배치 실행 시 재계산 생략.

### Phase 1 병렬화

현재 Phase 1은 레벨마다 순차적으로 샘플 로딩과 패턴 분석을 수행한다.
이 작업은 레벨 간 독립적이므로 `Task.Run`으로 스레드 풀에서 병렬 실행 가능하다.

Unity API(`AssetDatabase`)가 필요한 작업(ResolveMapName, BuildRuleBasedGenerator)은
메인 스레드에서만 실행해야 하므로 Phase 1을 두 단계로 분리한다.

```
Phase 1a (병렬, 스레드 풀):
  각 레벨 → LoadLevelsInRange (캐시) + ExtractPatternStat → LevelGenerateRequest

Phase 1b (순차, 메인 스레드):
  각 레벨 → ResolveMapName (캐시) + BuildRuleBasedGenerator → mapName, generator
```

---

## 비기능 요구사항

- Phase 1 변경이 생성 결과(AILevelSpec 내용)에 영향을 주지 않아야 한다.
- 캐시 무효화 실패 시 오래된 결과를 사용해도 생성에는 영향 없다 (AllowedGimmickTypes는 필터 역할).
- 스레드 풀에서 실행하는 코드는 Unity/Editor API를 호출하지 않아야 한다.

---

## 범위 및 제한사항

- **범위 내**: Phase 1 캐싱, Phase 1 병렬화
- **범위 외**: Phase 2(API 호출) 자체 속도 개선, Best HTTP 연결 수 설정 변경, Unity SynchronizationContext 구조 변경
- **Unity SynchronizationContext 직렬화 (원인 5)**: API 응답 후처리(JSON 파싱, 검증, MissionBuilder)는 메인 스레드에서 직렬 처리된다. 이 작업은 CPU 바운드이며 수 ms 수준으로 짧아 전체 지연에 기여도가 낮다. 이번 피처에서는 개선하지 않는다.
