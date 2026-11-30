---
sidebar_position: 5
title: 테스트와 CI
description: 테스트 계층, 머지를 막는 것, 커버리지 하한선, 그리고 커밋 전 게이트.
---

# 테스트와 CI

## 도구

| | |
| --- | --- |
| 러너 | `jest-expo` 프리셋을 쓰는 Jest |
| 컴포넌트 테스트 | `@testing-library/react-native` |
| 단언 | Jest 기본 + `@testing-library/jest-native` 매처 |
| 성능 | Reassure (`npm run test:perf`) |

Vitest는 쓰지 않습니다. React Native에서 지원되지 않습니다.

**자동화된 E2E 계층은 없습니다.** Maestro 스위트가 2026년 5월부터 7월까지 있었지만
폐기했습니다. 존속 기간 동안 기록된 실행이 한 번뿐이었고, 플로우가 실제 앱과 어긋나
있었으며, CI 시크릿은 끝내 설정되지 않았습니다. 지금은 릴리스마다(바이너리 포함) 수동
스모크 테스트가 통합 검증 단계 역할을 합니다. E2E를 되살릴 기준은 명확합니다.
*플로우가 잡아냈을 실제 버그가 배포되는 일이 벌어질 때*입니다.

## 두 개의 계층

### 단위 테스트

순수 함수, 유틸리티, 독립적인 로직을 가진 훅. 렌더링은 하지 않습니다.

### 컴포넌트 테스트

UI 프리미티브(`src/ui/`)와 기능 컴포넌트(`src/features/<name>/components/`)를
대상으로 합니다. React Native Testing Library로 렌더링하고, 쿼리(`getByRole`,
`getByText`)로 조작하며, **사용자가 보는 것**에 대해 단언합니다.

- 컴포넌트 테스트에서 내비게이션을 포함한 전체 화면을 마운트하지 마세요. 그것은 스모크
  테스트의 역할입니다.
- 네트워크 호출은 `fetch`나 Supabase 클라이언트 경계에서 목킹하고, 테스트 대상
  컴포넌트 **안에서는 절대** 하지 마세요.

## 파일 위치

테스트는 대상 코드 옆에 둡니다. 최상위 `__tests__/` 폴더는 없습니다.

```
src/ui/Button.tsx
src/ui/Button.test.tsx

src/features/listings/hooks/useListingFilter.ts
src/features/listings/hooks/useListingFilter.test.ts
```

## 무엇을 테스트하고 무엇을 하지 않는가

**테스트할 것:**

- 조용히 깨질 수 있는 로직 — 리듀서, 정렬·필터 헬퍼, 포매팅, 검증.
- 사용자가 의존하는 컴포넌트 동작 — 버튼이 핸들러를 호출하는지, 필수 항목이 비었을 때
  폼이 오류를 보여 주는지, 목록이 예상한 개수의 행을 렌더링하는지.

**테스트하지 않을 것:**

- 스타일, 레이아웃, 색상, 특정 토큰 값. 이것들은 단언이 아니라 시각적 리뷰로 봅니다.
- 서드파티 라이브러리의 내부 동작.
- 사소한 게터나 한 줄짜리 위임 함수.

## 컨벤션

- 테스트 대상 하나당 `describe` 하나, 동작 하나당 `it` 하나.
- `it` 이름은 문장처럼 읽히게 씁니다. `it('test 1')`이 아니라
  `it('disables submit when email is empty')`.
- 스냅샷 테스트는 파일에 구체적인 이유를 적어 둔 경우가 아니면 쓰지 않습니다.

## 테스트 프로젝트

Jest는 이름이 붙은 여러 프로젝트로 구성되어 있고 선택적으로 실행합니다.

| 프로젝트 | 대상 |
| --- | --- |
| `unit` | Node 환경의 `src/**/*.test.ts` |
| `rn` | `jest-expo` 위의 `src/**/*.test.tsx`, `app/**/*.test.tsx` |
| `edge` | Node 환경의 엣지 함수 테스트 (`supabase/functions/**/*.test.ts`) |
| `integration` | 실제 Supabase 프로젝트에 접속하는 선택적 테스트 |

```bash
npm test                    # 전부
npm run test:coverage       # unit + rn + edge, 커버리지 게이트 포함
npm run test:integration    # SUPABASE_INTEGRATION_TEST=1 필요
npm run test:perf           # Reassure 렌더 성능 측정
```

## 지속적 통합

상위 단계가 막으면 아래로 내려가지 않습니다. 단 `full-ci.yml`은 PR마다 돌지 않고 하루 한
번 예약 실행되므로, PR을 막는 단계는 아닙니다(2026-12-01 보충).

```mermaid
%%{init: {"layout": "elk"}}%%
flowchart LR
    subgraph local["커밋 전 — 내 노트북"]
        direction TB
        l1["타입 검사"]
        l2["금지 패턴 검사"]
        l3["순환 검사<br/>madge --circular"]
        l4["lint-staged<br/>ESLint + Prettier"]
    end

    subgraph ci["CI"]
        direction TB
        c1["quality<br/>타입 → lint → 순환 → 워크플로 테스트"]
        c2["full-ci.yml — 매일<br/>Jest + 커버리지 · bundle-size · Snyk"]
    end

    sec["security.yml<br/>gitleaks"]
    smoke["수동 스모크<br/>릴리스마다"]
    ship["배포"]

    local --> ci
    local --> sec
    ci --> smoke
    sec --> smoke
    smoke --> ship

    classDef gate fill:#00a6f422,stroke:#2f8fd0,stroke-width:2px
    classDef block fill:#ff8c0022,stroke:#e07b00,stroke-width:2px
    classDef done fill:#22c55e22,stroke:#35a06a,stroke-width:2px

    class l1,l2,l3,l4 gate
    class c1,c2,sec block
    class smoke,ship done
```

자동화된 E2E 계층이 없기 때문에, **수동 스모크가 배포 전 마지막 통합 검증 단계**입니다.


풀 리퀘스트에서는 빠른 검사만 돕니다. 커버리지를 포함한 Jest, 번들 크기 검사, Snyk
검사는 하루 한 번 Full CI에서 돕니다.

| 워크플로 | 트리거 | 하는 일 |
| --- | --- | --- |
| `ci.yml` | 모든 PR, `main`·`develop` 푸시, `full-ci.yml`에서 호출 | `quality`, 그리고 PR에서는 `format`. `tests`, `coverage`, `bundle-size`는 `full: true`로 호출될 때만 |
| `full-ci.yml` | 매일(`17 16 * * *` UTC), 수동 | `full: true`로 `ci.yml`, 그리고 `security.yml` |
| `security.yml` | `main` 대상 PR, `main` 푸시, Full CI에서 호출 | `secrets`(gitleaks)는 매번. Snyk `dependencies`·`sast`는 예약·수동 실행, 즉 Full CI에서만 |
| `deps.yml` | 주간, 수동 | Expo SDK 버전 차이 보고 — 막지 않음 |
| `performance.yml` | 수동 | Reassure 렌더 성능 |
| `search-operations.yml` | 5분마다·매일, 수동 | 프로덕션 검색 상태 확인 |

### `ci.yml`

**`quality`** — 타입 검사 → 컴포넌트 일관성 래칫 → 금지 패턴 검사 → ESLint/SonarJS →
`madge --circular` → 워크플로 도구 테스트(`npm run test:workflow`). Jest는 돌리지
**않습니다**.

**`format`**(PR에서만) — 바뀐 파일에 Prettier 검사.

**`tests`**(Full CI에서만) — 커버리지를 포함한 Jest를 4개 샤드로 나눠 돌립니다.
**`coverage`**가 샤드를 합쳐 임계값을 강제합니다. 임계값이 `package.json`에 있어서
`npm run test:coverage`가 로컬에서도 같은 하한을 강제합니다.

**`bundle-size`**(Full CI에서만) — 두 플랫폼의 프로덕션 JS 번들을 뽑아, 어느 쪽이든
`.bundle-budget.json`의 예산을 넘으면 실패시킵니다. 번들은 모든 사용자가 첫 실행에
내려받고 OTA 업데이트마다 다시 내려받는 것이며, 첫 화면이 그려지기 전에 JS 스레드에서
파싱됩니다. 예산을 올리는 것은 조용한 방치가 아니라 전용 명령으로 하는 의도적 행위입니다.

### 커버리지 하한선

| 지표 | 하한 |
| --- | --- |
| 구문 | 80% |
| 분기 | 80% |
| 라인 | 80% |
| 함수 | 75% |

하한선은 실제 측정값보다 **아래**에 일부러 둡니다. 이 게이트의 목적은 *퇴행*을 막는
것이지, 그 격차와 무관한 작업을 막는 것이 아닙니다. `functions`가 유일하게 목표에
못 미치는 지표이며, 한 구간을 넘길 때마다 하한을 올립니다.

:::warning[커버리지 단계의 워커 제한은 반드시 지켜야 합니다]

커버리지 단계의 `--maxWorkers=2 --workerIdleMemoryLimit=1G`는 미세 조정이 아닙니다.
제한을 풀면 `jest-expo` 워커가 메모리를 심하게 밟아 대서, 예전에 스위트가 **64분이 넘도록
끝나지 않은** 적이 있습니다. 제한을 걸면 약 13분에 끝납니다. 커버리지 작업이 타임아웃에
걸리면 이것부터 확인하세요.

:::

## 커밋 전 게이트

이 프로젝트는 1인 개발입니다. 평소 작업은 `develop`에 커밋하고(`main`에는 스토어에
출시된 코드만 둡니다), 커밋 전 훅이 첫 번째 안전망입니다.

- 타입 검사
- 금지 패턴 검사
- 의존성 순환 검사 (`madge --circular`)
- `lint-staged` — 스테이징된 파일에 ESLint `--fix`와 Prettier

`--no-verify`로 건너뛰면 커밋 전에 도는 유일한 검사를 없애는 셈입니다.

## 시나리오 맵

:::note[삭제됨]

시나리오 맵 검사(`npm run check:scenario-map`, `scripts/check-scenario-map.py`)는
2026-09-18에 그것이 속한 단계형 워크플로와 함께 삭제되었습니다
([개발 워크플로](./workflow.md) 참고). 지금 앱 저장소에는 없습니다.

:::
