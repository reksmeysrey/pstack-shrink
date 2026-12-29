---
name: project-goals
description: Use when defining measurable success criteria for a project and its subsystems, planning work against those criteria, or checking real measurements before calling work done.
---

# Project Goals

Define success for the whole project and each subsystem with measurable numbers, so completion is based on evidence rather than opinion.

## Storage

Keep project-specific goals in `docs/project-goals.md` at the repository root. If the repository already has a goals document, use that instead.

## Bootstrap

1. Read the README, docs, existing goals, tests, CI workflows, benchmarks, and monitoring setup. List the major subsystems, such as API, frontend, workers, database, build, and deployment.
2. Define one to three goals for the overall project and at least one goal for each subsystem. Prefer a few meaningful metrics over many.
3. Record each goal with:
   - **ID:** A stable identifier such as `G-1`.
   - **Goal:** The outcome the project should achieve.
   - **Metric:** The exact signal and unit, for example p95 request latency in milliseconds.
   - **Baseline:** The current measured value and the date measured.
   - **Target:** A concrete threshold or direction that defines success.
   - **Measurement:** The exact command, test, query, or dashboard source, including the working directory and relevant conditions.
   - **Status:** Result of the latest check.

```markdown
# Project Goals

## Overall project

| ID | Goal | Metric | Baseline | Target | Measurement | Status |
| --- | --- | --- | --- | --- | --- | --- |
| G-1 | Keep the test suite passing | Failed tests | 2 (2026-01-10) | 0 | `npm test` from repo root | Not met |

## API

| ID | Goal | Metric | Baseline | Target | Measurement | Status |
| --- | --- | --- | --- | --- | --- | --- |
| API-1 | Serve order requests quickly | p95 latency for GET /orders | UNMEASURED | <= 200 ms | Load test planned in `tests/load/orders.js` | UNMEASURED: add a reproducible load test |
```

These rows are examples. Replace them with the project's own goals and measurements.

4. Run every available measurement to establish the baseline. Never invent or estimate a baseline and present it as measured.
5. Mark any value that cannot yet be measured as `UNMEASURED`, and note the smallest test or instrumentation needed to measure it.
6. If the user has not specified a target, mark your proposed value as `proposed` until the user confirms it. Do not present a guess as an agreed target.
7. Ask the user to confirm the goals, especially which metrics matter most when they trade off against each other.

## Before starting work

Read the goals and identify which ones the task should improve and which ones it must not regress. Measure the affected metrics before changing anything if the recorded values may be out of date. If the task supports no recorded goal, point that out to the user.

## Verify before calling work done

1. Run the same measurement commands under comparable conditions. For variable measurements, repeat the run and compare the same statistic, such as the median or p95.
2. Report actual numbers:

   | ID | Before | After | Target | Result |
   | --- | --- | --- | --- | --- |
   | G-1 | 2 failed tests | 0 failed tests | 0 | Met |

3. If a metric regresses, fix the regression or get explicit user approval before changing the target or accepting the regression.
4. If a relevant metric is `UNMEASURED` or the measurement failed, say so plainly. Do not claim that goal is met.
5. Update the goals file with the latest verified values. Keep the original baseline unless the user agrees to reset it; optionally add a separate latest-value column.

Review the goals when the project adds or removes a subsystem, or when priorities change. Change existing targets only with the user's agreement. Whenever this process changes, check it against 3–5 past tasks with known good outcomes to confirm that it still reaches the same conclusions.
