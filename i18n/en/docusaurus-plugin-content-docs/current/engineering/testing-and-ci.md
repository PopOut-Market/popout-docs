---
sidebar_position: 5
title: Testing & CI
description: The test layers, what blocks a merge, coverage floors, and the pre-commit gate.
---

# Testing & CI

## Stack

| | |
| --- | --- |
| Runner | Jest with the `jest-expo` preset |
| Component testing | `@testing-library/react-native` |
| Assertions | Jest built-ins plus `@testing-library/jest-native` matchers |
| Performance | Reassure (`npm run test:perf`) |

No Vitest — it is not supported on React Native.

**There is no automated E2E layer.** A Maestro suite existed from May to July 2026
and was retired: one recorded run in its lifetime, flows that had gone stale
against the shipped app, and CI secrets that were never configured. Manual smoke
testing is the integration verification step for every release, binaries included.
The bar for bringing E2E back is specific: *a real bug ships that a flow would
have caught.*

## The two layers

### Unit tests

Pure functions, utilities, and hooks with isolated logic. No rendering.

### Component tests

UI primitives (`src/ui/`) and feature components
(`src/features/<name>/components/`). Render with React Native Testing Library,
interact through queries (`getByRole`, `getByText`), and assert on **what the user
sees**.

- Do not mount full screens with navigation in a component test — that is what
  smoke testing is for.
- Mock network calls at the `fetch` or Supabase-client boundary, **never** inside
  the component under test.

## File location

Tests are co-located with the code under test. There is no top-level `__tests__/`
folder.

```
src/ui/Button.tsx
src/ui/Button.test.tsx

src/features/listings/hooks/useListingFilter.ts
src/features/listings/hooks/useListingFilter.test.ts
```

## What to test — and what not to

**Do test:**

- Logic that can break silently — reducers, sort and filter helpers, formatting,
  validation.
- Component behaviour users depend on — a button calls its handler, a form shows
  an error when a required field is empty, a list renders the expected number of
  rows.

**Do not test:**

- Styling, layout, colours, or specific token values. Those are covered by visual
  review, not by assertions.
- Third-party library internals.
- Trivial getters or one-line passthroughs.

## Conventions

- One `describe` per unit under test; one `it` per behaviour.
- `it` names read as sentences: `it('disables submit when email is empty')`, not
  `it('test 1')`.
- No snapshot tests, unless there is a specific reason documented in the file.

## Test projects

Jest is configured as several named projects, run selectively:

| Project | Covers |
| --- | --- |
| `unit` | `src/**/*.test.ts` in a Node environment |
| `rn` | `src/**/*.test.tsx` and `app/**/*.test.tsx` under `jest-expo` |
| `edge` | Edge-function tests (`supabase/functions/**/*.test.ts`) in a Node environment |
| `integration` | Opt-in tests that talk to a real Supabase project |

```bash
npm test                    # everything
npm run test:coverage       # unit + rn + edge, with the coverage gate
npm run test:integration    # requires SUPABASE_INTEGRATION_TEST=1
npm run test:perf           # Reassure render-performance measurement
```

## Continuous integration

If a stage above fails, nothing below it runs. The exception is `full-ci.yml`:
it does not run per PR but once a day on a schedule, so it never blocks a pull
request (clarified 2026-12-01).

```mermaid
%%{init: {"layout": "elk"}}%%
flowchart LR
    subgraph local["Pre-commit — your laptop"]
        direction TB
        l1["Typecheck"]
        l2["Lint bans"]
        l3["Cycle check<br/>madge --circular"]
        l4["lint-staged<br/>ESLint + Prettier"]
    end

    subgraph ci["CI"]
        direction TB
        c1["quality<br/>types → lint → cycles → workflow tests"]
        c2["full-ci.yml — daily<br/>Jest + coverage · bundle-size · Snyk"]
    end

    sec["security.yml<br/>gitleaks"]
    smoke["Manual smoke<br/>every release"]
    ship["Ship"]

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

Because there is no automated E2E layer, **manual smoke is the last integration
check before shipping.**


Pull requests run the fast checks. Jest with coverage, the bundle-size check and
the Snyk scans run once a day in Full CI.

| Workflow | Trigger | What runs |
| --- | --- | --- |
| `ci.yml` | Every PR; pushes to `main` and `develop`; called by `full-ci.yml` | `quality` and, on PRs, `format`. `tests`, `coverage` and `bundle-size` run only when called with `full: true` |
| `full-ci.yml` | Daily (`17 16 * * *` UTC), manual | `ci.yml` with `full: true`, and `security.yml` |
| `security.yml` | PRs to `main`, pushes to `main`, called by Full CI | `secrets` (gitleaks) every time; Snyk `dependencies` and `sast` only on schedule or manual runs, i.e. in Full CI |
| `deps.yml` | Weekly, manual | Expo SDK drift report — never blocks |
| `performance.yml` | Manual | Reassure render performance |
| `search-operations.yml` | Every 5 minutes and daily, manual | Production search health |

### `ci.yml`

**`quality`** — typecheck → component consistency ratchet → lint bans →
ESLint/SonarJS → `madge --circular` → workflow tooling tests (`npm run
test:workflow`). It does **not** run Jest.

**`format`** (PRs only) — Prettier check on the changed files.

**`tests`** (Full CI only) — Jest with coverage, split into 4 shards.
**`coverage`** combines the shards and enforces the thresholds, which live in
`package.json`, so `npm run test:coverage` locally enforces the same floors.

**`bundle-size`** (Full CI only) — exports the production JS bundle for both
platforms and fails if either exceeds the budget in `.bundle-budget.json`. The
bundle is what every user downloads on first launch and re-downloads on every OTA
update, and it is parsed on the JS thread before the first screen paints. Raising
the budget is a deliberate act with its own command, not a silent drift.

### Coverage floors

| Metric | Floor |
| --- | --- |
| Statements | 80% |
| Branches | 80% |
| Lines | 80% |
| Functions | 75% |

The floors sit **below** the measured values on purpose. The gate is there to
block *regression*, not to block work that has nothing to do with the gap.
`functions` is the one metric under target; the floor is ratcheted up each time it
clears a new band.

:::warning[Worker limits on the coverage step are load-bearing]

`--maxWorkers=2 --workerIdleMemoryLimit=1G` on the coverage step is not tuning.
Unbounded, the `jest-expo` workers thrash memory badly enough that the suite once
ran **64+ minutes without finishing**; bounded, it completes in around 13. If the
coverage job ever hits its timeout, check this first.

:::

## The pre-commit gate

This is a single-developer project. Day-to-day work is committed on `develop`
(`main` holds what has shipped to the stores), and the pre-commit hooks are the
first safety net:

- Typecheck
- Lint bans
- Dependency-cycle check (`madge --circular`)
- `lint-staged` — ESLint `--fix` and Prettier on staged files

Skipping them with `--no-verify` removes the only check that runs before a commit.

## Scenario maps

:::note[Removed]

The scenario-map check (`npm run check:scenario-map`, `scripts/check-scenario-map.py`)
was removed on 2026-09-18, together with the staged workflow it belonged to (see
[Development Workflow](./workflow.md)). It no longer exists in the app repo.

:::
