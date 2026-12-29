---
name: empirical-research
description: Use when evaluating a new feature request, dependency, refactor, or architectural idea, to run a small isolated experiment and report evidence before changing production code.
---

# Empirical Research

Test new ideas and requests with the smallest useful experiment before changing production code.

## 1. Check alignment

Read the project's principles from `docs/design-principles.md` and goals from `docs/project-goals.md`, or the repository's equivalent documents. Use the `design-principles` and `project-goals` skills if those documents need to be created.

Identify which principles and goals the idea supports, which it conflicts with, and any simpler alternative, including doing nothing. If another skill or document is unavailable, say so and use the repository's existing conventions.

If the idea clearly violates a principle or serves no goal, report that before spending time on an experiment. If the success metric is unclear, agree on one with the user.

## 2. State a falsifiable hypothesis

Write one sentence that names the change, the expected observable result, and the conditions under which it will be measured.

Example: "Replacing serializer A with serializer B reduces median encoding time for 10,000 messages by at least 30% on local test data and preserves compatibility with existing payloads."

Before running anything, define:

- The pass threshold.
- The result that would disprove the hypothesis.
- Any guardrails that must not regress.
- A time limit for the experiment, usually minutes rather than days.

Do not change the success criteria after seeing the results. If the criteria were wrong, explain why and run a new test.

## 3. Run the smallest isolated test

- Use a temporary directory, a separate worktree, or a scratch branch. Leave the main working tree and production code unchanged.
- Choose the cheapest test that can distinguish success from failure: an existing test, a reproduction script, a small benchmark, a compatibility check, or a throwaway spike.
- Measure the current behavior as a baseline when comparing alternatives.
- For performance tests, use the same environment and inputs, warm up when appropriate, and repeat runs. Report variation.
- Use local or synthetic data. Do not touch production systems, real user data, or paid services without explicit approval, and do not include secrets in the experiment or report.
- Verify library and API claims against official documentation, installed source, or actual execution.

## 4. Report the result

```markdown
## Empirical research: <idea>

**Hypothesis:** <statement and pass/fail criteria>

**Alignment**
- Design principles: <relevant IDs and whether the idea agrees or conflicts>
- Project goals: <relevant IDs and expected effect>

**Experiment**
- Setup: <environment, data, and isolation method>
- Commands: <exact commands>
- Results: <baseline and experiment values>

**Evidence:** <supports / disproves / inconclusive>

**Limitations:** <what the test did not cover>

**Recommendation:** <Proceed / Revise / Reject>

**Reason and tradeoffs:** <why this recommendation follows from the evidence>
```

- **Proceed:** The evidence supports the hypothesis, and the idea fits the principles and goals.
- **Revise:** Part of the idea works, but the scope, approach, or tradeoffs need to change.
- **Reject:** The evidence disproves the hypothesis, or the idea conflicts with the project's principles or goals without sufficient benefit.

If the test could not run or the result is inconclusive, mark it `UNMEASURED` or inconclusive and recommend revising or running a better test. Never present assumptions as measurements.

## 5. Stop before implementation

Stop after reporting. Implement only when the user approves. Remove throwaway experiment files and temporary environments that you created, unless the user wants to keep them. Save the final report with the related issue or pull request if the user wants a record.

## Maintain this skill

When a human corrects the research process or its conclusion, record the general lesson in the project's design principles. After changing this workflow, replay 3–5 past tasks with known good outcomes to check that it still reaches sound recommendations.
