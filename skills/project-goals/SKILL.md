---
name: project-goals
description: Defines and verifies measurable success criteria for a project and its subsystems, including baselines, targets, guardrails, and stop conditions. Use when planning work against project metrics, starting a task that affects those metrics, or checking measurements before calling work done. Don't use for recording architectural conventions (use design-principles) or running a one-off experiment (use empirical-research).
license: MIT
---

# Project goals

Define completion with measurements that another agent can reproduce. Store goals in `docs/project-goals.md` at the repository root, or reuse the repository's existing goals document. Keep project data out of this installed skill.

| Task | Go to |
| --- | --- |
| Create goals or add a new subsystem | Create or update the goals |
| Plan or start a task | Plan against the goals |
| Finish a task or review its results | Verify before calling work done |

## When to use

- A project or new subsystem has no measurable definition of success.
- You are planning a feature, optimization, or migration that should change latency, error rate, cost, test results, or another user or system outcome.
- You are about to mark work complete and need to show that the affected goals are met and other goals did not regress.
- Priorities changed, a goal's deadline passed, or a subsystem was added or removed.

## When not to use

- The change cannot affect any goal, for example a spelling fix in a comment. Run the repository's normal checks instead.
- You need to choose between designs that meet the same goals. Use `design-principles`.
- You need a temporary threshold for one experiment. Use `empirical-research`, and add a project goal only if the user adopts the result.
- The request is a list of features to deliver. Record features in the issue tracker. Record here the outcomes those features must achieve or preserve.

## Create or update the goals

1. Read the README, existing goals, tests, CI workflows, benchmarks, service-level objectives, and monitoring dashboards. List the major subsystems, such as API, frontend, workers, database, build, and deployment.
2. For each subsystem, identify who uses it and what failure or cost matters. Define one to three goals for the whole project and at least one for each subsystem. Prefer outcome metrics over counts of activity, such as lines of code or number of pull requests.
3. For each goal, specify the metric, unit, dataset, and aggregation. "p95 latency of GET /orders under 50 concurrent users" is measurable. "Make the API fast" is not.
4. Run every available measurement before proposing changes. Record the date, commit, and conditions with the baseline. If you cannot measure a value, write `UNMEASURED` and name the smallest test or instrumentation needed.
5. Set a target and a deadline. Mark targets that the user has not confirmed as `proposed`. Separate optimization goals, which should improve, from guardrails, which must not get worse.
6. If the goal depends on a new initiative, define kill criteria: an observation and a check date or time limit that cause the work to stop or return to the user. State the action to take, such as stopping the experiment or reverting a feature flag. Do not delete data or change production without the user's approval.
7. Rank the goals and ask the user which goal wins when two conflict. Then run the verification checks for the goals file.

## Template

Replace placeholders with the project's own values. Use stable IDs.

```markdown
# Project goals

Priority: <G-1, then G-2, ...>
Agreement: <draft | confirmed by <user> on YYYY-MM-DD>

## Overall project

| ID | Type | Goal | Metric and unit | Baseline | Target and deadline | Measurement | Kill criteria | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G-1 | <improve or guardrail> | <user or system outcome> | <exact signal, unit, aggregation> | <value, date, commit, or UNMEASURED> | <threshold by YYYY-MM-DD; proposed if unconfirmed> | <command, test, query, or dashboard> | <threshold, check time, and action, or none> | <not met, met, or UNMEASURED> |

## <Subsystem>

| ID | Type | Goal | Metric and unit | Baseline | Target and deadline | Measurement | Kill criteria | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| API-1 | improve | <outcome> | <metric> | <baseline> | <target> | <measurement> | <kill criteria> | <status> |

## Measurement conditions

- **<ID>:** <working directory, exact command, data or fixture, load, number of runs, statistic, allowed variation>
- **<unmeasured ID>:** <smallest test or instrumentation needed>

## Latest measurements

| ID | Value | Date | Commit | Result |
| --- | --- | --- | --- | --- |
| <ID> | <value> | <YYYY-MM-DD> | <commit> | <met, not met, regressed, or UNMEASURED> |
```

Illustrative entry for measurement conditions:

```markdown
- **API-1:** From the repository root, run `npm run load:orders -- --vus 50 --duration 60s` against a local server with the seeded test database. Run three times after one warmup. Report the median of the three p95 values in milliseconds.
- **API-2:** UNMEASURED. Add a counter for failed webhook deliveries, then rerun the existing webhook integration tests.
```

## Plan against the goals

1. Read the goals. List the goals the task should improve and the guardrails it must preserve.
2. If the task supports no recorded goal, tell the user. Ask whether the task still needs doing or the goals need changing. Do not add a goal just to justify the task.
3. Rerun measurements if the recorded commit, environment, or data differs from the current one, or if the value may otherwise be stale.
4. If the kill criteria are reached during the work, stop expanding the approach and report the measurements to the user.

## Verify before calling work done

1. Run the same measurements against the final code. Keep the working directory, data, load, and environment comparable to the before measurement.
2. For variable measurements, repeat the run and compare the same statistic. Define allowed variation before measuring. Do not discard slow runs unless you recorded the exclusion rule in advance.
3. Report actual numbers, including guardrails:

   ```markdown
   | ID | Before | After | Target | Result |
   | --- | --- | --- | --- | --- |
   | G-1 | 2 failed tests | 0 failed tests | 0 | Met |
   | API-1 | 240 ms | 180 ms | <= 200 ms | Met |
   ```

   These rows are examples.
4. If a metric regresses by more than its allowed variation, fix the regression or get explicit user approval to accept it. Do not rewrite tests, change thresholds, or narrow the dataset to make a result pass.
5. If a measurement is missing or failed, report `UNMEASURED` with the error. A nonzero command exit, skipped test, or empty dataset is not a passing measurement.
6. Update the latest measurements and status. Keep the original baseline unless the user agrees to reset it.

Change existing targets only with the user's agreement. Keep retired IDs unused.

## Anti-patterns

| Failure | Avoid it by |
| --- | --- |
| Estimating a baseline from a similar project or copying the target into the baseline field | Running the measurement, or writing `UNMEASURED` |
| Optimizing for test count, coverage percentage, or code output without a user or system benefit | Naming the outcome and the metric that observes it |
| Improving average latency while p95 latency or errors worsen | Recording guardrails and measuring them with the main metric |
| Comparing a warm local run with a cold run on different data | Writing down measurement conditions and reusing them |
| Weakening a test or lowering a target after a failure | Requiring user approval for every target change |
| Reporting "done" when a goal is unmeasured | Naming each unmet or unmeasured goal in the final report |
| Measuring every subsystem on every small change | Measuring only affected goals and the guardrails they can influence |

## Verification loop

Before declaring a goals file done, check that:

- [ ] The overall project and every subsystem have goals, and every ID is unique.
- [ ] Each metric has a unit, a baseline or `UNMEASURED`, a target, and a reproducible measurement or a plan to create one.
- [ ] You reran each available measurement, or recorded why you could not, and the saved values match the output.
- [ ] Proposed targets, priority conflicts, and kill criteria are visible to the user.
- [ ] No goal contains secrets or personal data.

Before declaring a task done, check that every affected goal is listed in the before-and-after report, that the measurements came from the final code, and that every regression has either a fix or explicit user approval.

If a check fails, correct the goal definition or the implementation and rerun the affected measurements. When you change this process, replay 3 to 5 past tasks with known outcomes and compare the new conclusions with the original ones.
