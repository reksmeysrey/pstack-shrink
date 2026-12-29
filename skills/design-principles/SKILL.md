---
name: design-principles
description: Use when bootstrapping or updating a repository's durable engineering principles, when a human overrides an agent's choice, or before proposing an architecture, refactor, dependency, or implementation approach.
---

# Design Principles

Capture the durable engineering principles that decide between competing approaches in a repository, so agents make consistent decisions without asking the same questions repeatedly.

## Storage

Keep project-specific principles in `docs/design-principles.md` at the repository root. If the repository already has a principles document, use that instead and treat it as the same file throughout these instructions. Keeping project data separate from this skill lets the skill be updated without losing the project's rules.

## Bootstrap

Read the existing principles file first. If it exists, refine it rather than starting over.

1. Read the repository's README, agent instructions (`AGENTS.md`, `CLAUDE.md`, or similar), architecture docs, manifests, linter and test configuration, and representative code from each major subsystem.
2. Review the last 20–30 merged pull requests, including review comments and requested changes. For GitHub:

   ```bash
   gh pr list --state merged --limit 30 --json number,title,url,mergedAt
   gh pr view <number> --comments
   ```

   Inline review comments are also available from `gh api repos/<owner>/<repo>/pulls/<number>/comments`. If the project has fewer or no pull requests, use recent commits, reverts, and tests.
3. Extract about 6–10 principles that the maintainers actually follow when choosing between alternatives. Prefer recurring decisions over one-off preferences. Do not record secrets or sensitive information.
4. For a new repository with little history, ask the user about their preferences and mark inferred principles as drafts.
5. Collect 3–5 past tasks with known good outcomes as reference cases.
6. Run the sanity check below, then save the file and ask the user to confirm the initial list.

## Format

Write each principle as a rule, a reason, and a real example:

```markdown
# Design Principles

## DP-1: Validate input at system boundaries
- **Rule:** Parse and validate external input at the boundary, then pass typed data inward.
- **Why:** Repeated partial validation lets different entry points accept inconsistent data.
- **Example:** `src/http/orders.ts` validates request bodies before calling `src/orders/create.ts`.

## Reference cases
- **RC-1:** Task: add a CSV import. Expected decision: validate rows in the import handler before calling the domain service. Evidence: PR #42.
```

The entries above are illustrations only. Replace them with principles and examples from the actual repository.

## Use before making decisions

1. Read the project's principles before proposing an architecture, refactor, dependency, or pattern.
2. Check each candidate approach against every relevant principle, and name the principles that determined your choice.
3. Prefer the approach that satisfies the principles. Before reviewing or finishing a change, check the diff against them again.
4. If two principles conflict, or a request violates one, briefly explain the conflict and ask the user whether to make an exception or update the principle.
5. If no principles file exists, bootstrap one with the user before making significant design decisions. For a small change, state which existing conventions you are following.

## Learn from human overrides

Whenever a human corrects or overrides an agent's choice, follow the human's decision and identify the underlying reason.

- If no existing principle explains it, add a new one.
- If an existing principle was too vague or led to the wrong choice, refine it.
- If the correction was a one-time exception, record it as an exception or leave the principle unchanged. When unsure, ask whether it should apply in the future.
- Merge duplicates and remove principles only with the user's agreement. Aim to keep the list short enough to read before every decision.
- Run the sanity check after each edit and show the user the change.

## Sanity check

Whenever the principles change, replay 3–5 past tasks with known good outcomes using only the updated principles and the original task description.

| Case | Expected decision | Decision from current principles | Result |
| --- | --- | --- | --- |
| RC-1 | Add CSV validation in the import handler | Validate in the import handler | Pass |

For any case that leads to a different decision, revise the principles and rerun all cases. Include recent overrides among the reference cases so future edits do not reintroduce the same mistake.
