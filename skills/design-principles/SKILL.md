---
name: design-principles
description: Records and applies a repository's engineering decisions when choosing between architecture, refactoring, dependency, or implementation approaches. Use when bootstrapping project conventions, reviewing a change against those conventions, or learning from a human override. Don't use for numeric success targets (use project-goals) or for testing an unproven idea (use empirical-research).
license: MIT
---

# Design principles

A design principle tells you which of two valid approaches to choose in this repository. Write principles that change a decision, and cite the code or review that supports each one.

Store project principles in `docs/design-principles.md` at the repository root. If the repository already has a principles document, use that file instead. Do not save project data in this installed skill, because an update can overwrite it.

| Task | Go to |
| --- | --- |
| Create the principles file or refresh a stale one | Create or update the principles |
| Choose an approach or review a diff | Apply the principles |
| A human rejected or reversed your choice | Learn from human overrides |

## When to use

- A repository has no principles file, and you are about to propose an architecture, add a dependency, or change several modules.
- Two or more implementations satisfy the request, and the repository's conventions should decide between them.
- You are reviewing a diff or finishing a change that introduces a pattern, crosses a module boundary, or adds a dependency.
- A human reviewer reverses your choice, or the project migrates to a different architecture.

## When not to use

- For a typo, a comment, or a single-file fix that follows the surrounding code, follow the surrounding code and skip this skill.
- To set or measure numeric targets, use `project-goals`.
- To find out whether an unproven approach works, use `empirical-research`.
- For an error already reported by a linter, compiler, or test, fix the error and follow the tool output. When you write principles, you may still cite that tool as the enforcement method.

## Create or update the principles

1. Read the existing principles file. Keep its IDs and edit it in place.
2. Read the README, agent instructions (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), architecture decision records, package manifests, and linter and test configuration. Read representative code from each major subsystem.
3. Review the last 20 to 30 merged pull requests, giving priority to changes that reviewers requested and to reversions. On GitHub, run:

   ```bash
   gh pr list --state merged --limit 30 --json number,title,url,mergedAt
   gh pr view <number> --comments
   gh api --paginate repos/<owner>/<repo>/pulls/<number>/comments
   ```

   The third command returns inline review comments. If there are few or no pull requests, or GitHub is unavailable, read recent commits, reverts, and tests with `git log --oneline -30`. Do not copy secrets or personal data into the principles file.
4. Write 6 to 10 principles. Keep a rule if it appears in at least two independent places, such as a review comment and the code, or if a maintainer stated it explicitly. Treat a single outlier as an exception unless the user says otherwise.
5. Discard any candidate that would not reject a realistic alternative. Replace "write clean code" with a rule such as "put HTTP parsing in handlers and pass typed values to services".
6. For each principle, record scope, a rejected alternative, evidence, and exceptions. Rank principles only when two of them commonly conflict, and record the user's priority order.
7. Collect 3 to 5 past tasks with known good outcomes as reference cases. Include at least one rejected approach or human correction if the history has one.
8. If the repository is new, ask the user which tradeoffs matter. Mark inferred rules as `draft`. Mark a rule `confirmed` only when the user confirmed it or a maintainer explicitly documented it.
9. Run the verification steps below. Save the file and ask the user to confirm the initial list.

## Template

Replace every placeholder and remove unused examples. To add one principle, copy a single `DP-<n>` section.

```markdown
# Design principles

Priority when principles conflict: <DP-1 overrides DP-3 because ... / ask the user>

## DP-1: <imperative rule>
- **Status:** <draft | confirmed>
- **Scope:** <whole repository, or paths such as src/http/>
- **Rule:** <when <condition>, do <action>>
- **Reject:** <the alternative to avoid in the same situation>
- **Why:** <the failure or cost this rule prevents>
- **Evidence:** <file path, PR link, or commit, plus a named example>
- **Enforcement:** <lint rule, test, or manual review>
- **Exceptions:** <none, or exact scope, reason, date, and approver>

## Reference cases

| ID | Task | Expected decision | Evidence |
| --- | --- | --- | --- |
| RC-1 | <original task without the solution> | <decision and the DP IDs that require it> | <PR, commit, or user decision> |

## Changes

| Date | Change | Reason |
| --- | --- | --- |
| <YYYY-MM-DD> | <added, revised, or retired DP-n> | <review, PR, or user decision> |
```

Example card:

```markdown
## DP-2: Do database writes through the owning service
- **Status:** confirmed
- **Scope:** `src/orders/` and `src/billing/`
- **Rule:** When one module changes another module's records, call the owning module's service.
- **Reject:** Importing another module's database repository directly.
- **Why:** The owning service emits the audit event and checks invariants before saving.
- **Evidence:** `src/billing/refunds.ts` calls `orders.cancel()`; PR #42 rejected a direct repository import.
- **Enforcement:** dependency-boundary lint rule
- **Exceptions:** none
```

This example is illustrative. Use evidence from the repository you are working on.

## Apply the principles

1. Before proposing an approach, read the principles file. Select the confirmed principles whose scope includes the files you will change. Mention relevant draft principles as drafts.
2. If no principles file exists, propose creating one before a significant design decision. If the user has not asked you to create one, list the existing conventions you will follow and cite them.
3. Compare each candidate approach with the selected principles. Write one or two sentences naming the chosen approach and the IDs that decided it.
4. If principles conflict, apply the recorded priority. If there is no priority, or the request violates a principle, explain the conflict to the user. Ask whether to record a scoped exception or change the principle. Continue only with work that does not depend on the answer.
5. Before finishing, check the diff against the same principles. Look for new imports, duplicated logic, and new dependencies that the first check missed.

## Learn from human overrides

Follow the human's decision for the current task, and find the reason behind it.

| Override | Action |
| --- | --- |
| No principle covers a decision that will recur | Add a principle and a reference case |
| An existing principle was vague or produced the wrong choice | Revise that principle and add the correction as a reference case |
| The user granted a one-time exception | Add a scoped exception with the reason and approver |
| You cannot tell whether the correction applies to future work | Ask the user, and leave the general rule unchanged until they answer |

Merge duplicates or retire a principle only with the user's agreement. Do not reuse a retired ID. Show the user the diff after each edit.

## Anti-patterns

| Failure | Avoid it by |
| --- | --- |
| Writing values such as "favor maintainability" that every approach satisfies | Adding a `Reject` field that names a plausible alternative |
| Turning one legacy file or one reviewer's nit into a repository-wide rule | Requiring repeated evidence or an explicit maintainer statement |
| Ignoring drift between documentation and code | Recording both, and marking the principle `draft` until the user resolves it |
| Citing the preferred principle after choosing an approach | Checking every relevant principle before choosing |
| Making a silent exception for the current task | Recording the exception or stopping to ask |
| Renumbering principles and breaking references in reviews and research | Keeping IDs stable |

## Verification loop

Before declaring the principles file done, check all of the following:

- [ ] Each principle has a unique ID, status, scope, rule, rejected alternative, reason, evidence, enforcement, and exceptions.
- [ ] Every cited file exists, and every cited PR, commit, or test supports the stated rule.
- [ ] No two principles overlap or conflict without a recorded priority.
- [ ] Drafts and exceptions are labeled, and the file contains no secrets.

Replay all 3 to 5 reference cases. For each case, read only the original task and the updated principles, then write down a decision before comparing it with the expected decision.

| Case | Expected decision | Decision from current principles | Result |
| --- | --- | --- | --- |
| RC-1 | <expected decision and DP IDs> | <actual decision and DP IDs> | <pass or fail> |

If any case fails, revise the principles and replay every case. If you cannot fix the conflict in two attempts, show the failing cases to the user.

When applying existing principles to a code change, finish only after the diff agrees with each relevant confirmed principle or each deviation has a recorded, approved exception.
