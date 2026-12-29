# pstack-shrink

Three agent skills inspired by [@poteto's post](https://x.com/poteto/status/2137630422595231887) on shrinking agent skills down to `/design-principles`, `/project-goals`, and `/empirical-research`.

Together they tell a coding agent how your project makes decisions, how it measures success, and how to test new ideas before building them. The same files work with Cursor, Claude Code, Codex, Google Antigravity, Grok Bot, and other agents that support the [Agent Skills specification](https://agentskills.io/specification).

| Skill | Purpose | Output |
| --- | --- | --- |
| [`design-principles`](skills/design-principles/SKILL.md) | Extracts engineering decisions from the repository and recent merged PRs, applies them to new changes, and records human overrides. | `docs/design-principles.md` with principle cards, exceptions, and reference cases |
| [`project-goals`](skills/project-goals/SKILL.md) | Defines metrics, baselines, targets, guardrails, and kill criteria for the project and each subsystem, then checks measurements before work is marked done. | `docs/project-goals.md` with metric tables and before-and-after results |
| [`empirical-research`](skills/empirical-research/SKILL.md) | Checks a new idea against the principles and goals, ranks sources, and runs a small isolated experiment against a falsifiable hypothesis. | A spike log and a decision brief recommending Proceed, Revise, or Reject |

Each skill states when to use it, gives copyable templates and anti-patterns, and ends with verification checks. Project-specific documents stay in your project, so updating these skills does not overwrite them.

## Install

Run the installation commands from the root of your project.

| Agent | Current project | All projects | `npx skills` identifier |
| --- | --- | --- | --- |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` | `cursor` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `claude-code` |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `codex` |
| Google Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | `antigravity` |

Antigravity also reads global skills from `~/.agents/skills/`. If the same skill name exists in both global locations, `~/.gemini/config/skills/` takes precedence. See the [Antigravity skills documentation](https://antigravity.google/docs/skills/).

### Universal (npx skills)

```bash
npx skills add reksmeysrey/pstack-shrink
```

Follow the prompts and select all three skills, or install all three explicitly:

```bash
npx skills add reksmeysrey/pstack-shrink --skill '*'
```

List the available skills without installing:

```bash
npx skills add reksmeysrey/pstack-shrink --list
```

Install individual skills:

```bash
npx skills add reksmeysrey/pstack-shrink --skill design-principles
npx skills add reksmeysrey/pstack-shrink --skill project-goals
npx skills add reksmeysrey/pstack-shrink --skill empirical-research
```

Target specific agents in the current project:

```bash
npx skills add reksmeysrey/pstack-shrink --skill '*' -a cursor -a claude-code -a codex -a antigravity -y
```

Install globally:

```bash
npx skills add reksmeysrey/pstack-shrink --skill '*' -g
npx skills add reksmeysrey/pstack-shrink --skill '*' -a cursor -a claude-code -a codex -a antigravity -g -y
```

Install only for Google Antigravity:

```bash
# Current project
npx skills add reksmeysrey/pstack-shrink --skill '*' -a antigravity -y

# Global (all projects)
npx skills add reksmeysrey/pstack-shrink --skill '*' -a antigravity -g -y
```

The `antigravity-cli` identifier installs global skills to `~/.agents/skills/` instead. See the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

To install from a local checkout, replace `reksmeysrey/pstack-shrink` with the path to that checkout.

### Manual installation

Clone the repository once. If `/tmp/pstack-shrink` already exists, choose another directory and adjust the copy paths.

```bash
git clone https://github.com/reksmeysrey/pstack-shrink.git /tmp/pstack-shrink
```

Then run the commands for your agent. Copying overwrites installed files for skills with the same names.

#### Cursor

```bash
# Current project
mkdir -p .cursor/skills
cp -R /tmp/pstack-shrink/skills/. .cursor/skills/

# Global (all projects)
mkdir -p ~/.cursor/skills
cp -R /tmp/pstack-shrink/skills/. ~/.cursor/skills/
```

#### Claude Code

```bash
# Current project
mkdir -p .claude/skills
cp -R /tmp/pstack-shrink/skills/. .claude/skills/

# Global (all projects)
mkdir -p ~/.claude/skills
cp -R /tmp/pstack-shrink/skills/. ~/.claude/skills/
```

#### Codex and other Agent Skills-compatible agents

```bash
# Current project
mkdir -p .agents/skills
cp -R /tmp/pstack-shrink/skills/. .agents/skills/

# Global
mkdir -p ~/.agents/skills
cp -R /tmp/pstack-shrink/skills/. ~/.agents/skills/
```

#### Google Antigravity

```bash
# Current project
mkdir -p .agents/skills
cp -R /tmp/pstack-shrink/skills/. .agents/skills/

# Global (Antigravity App, CLI, and IDE)
mkdir -p ~/.gemini/config/skills
cp -R /tmp/pstack-shrink/skills/. ~/.gemini/config/skills/
```

Each installed skill must be at a path such as `.agents/skills/design-principles/SKILL.md`. Antigravity loads a skill automatically when a task matches, or when you enter `/design-principles`, `/project-goals`, or `/empirical-research`. In the Antigravity CLI, run `/skills reload` if the CLI was already running when you installed the skills. For remote conversations, commit the skills to `.agents/skills/` in the attached repository.

Antigravity uses skills for on-demand procedures. Keep persistent project constraints in `AGENTS.md` or another [rule](https://antigravity.google/docs/rules/). These skills do not need conversion to Antigravity workflows, which are [deprecated in favor of skills](https://antigravity.google/docs/migration/workflows-to-skills/).

## Recommended workflow

1. **Bootstrap your project.** Ask your agent to run `design-principles` and then `project-goals`. It saves the results to `docs/design-principles.md` and `docs/project-goals.md`. Review and confirm both, then commit them with your project.
2. **Stay in the loop early.** Review the agent's first few changes closely. When you correct a decision, have the agent update the relevant principle or goal.
3. **Research before new features.** Ask the agent to run `empirical-research` on new features, dependencies, and larger refactors. Review its recommendation before implementation.
4. **Verify results.** Before accepting completed work, check the measured values against the project goals.

To help agents find these skills, add this to your project's `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or other agent instructions:

```markdown
Follow the design-principles and project-goals skills before proposing or completing changes.
Run empirical-research before implementing new features, dependencies, or larger refactors.
```

## Advanced usage

Case-by-case workflows for each skill. Each scenario lists when to run it, the artifact the skill defines, and how to invoke it on common agents.

**Invocation (verified against each product’s skills documentation):**

| Agent | Explicit | Also works | Documentation |
| --- | --- | --- | --- |
| Cursor | Type `/` in Agent chat, pick `design-principles`, `project-goals`, or `empirical-research` | Natural-language request when the task matches the skill `description` in `SKILL.md` | [Agent skills](https://cursor.com/docs/context/skills) |
| Claude Code | `/design-principles`, `/project-goals`, `/empirical-research` | Same names; Claude may load the skill from context | [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills) |
| Codex | `$design-principles`, `$project-goals`, `$empirical-research` in the prompt (CLI or IDE extension) | Implicit when the task matches the skill `name`; `description` only if `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml` (then restart Codex) | [Build skills](https://developers.openai.com/codex/skills/) |
| Google Antigravity | `/design-principles`, `/project-goals`, `/empirical-research` in the message box | Automatic activation when the prompt matches the skill `description` | [Agent skills](https://antigravity.google/docs/skills/) |

### `design-principles`

| Scenario | When to use it | Output artifact |
| --- | --- | --- |
| Bootstrap principles in an existing repo | No principles file, and you are about to propose an architecture, add a dependency, or change several modules | `docs/design-principles.md`: 6–10 `DP-<n>` cards (status, scope, rule, reject, evidence, enforcement, exceptions), priority when principles conflict, 3–5 reference cases, `Changes` log |
| Review a change against principles | Two or more valid implementations, or a diff that introduces a pattern, crosses a module boundary, or adds a dependency | Short rationale citing `DP-<n>` IDs; diff checked against confirmed principles or scoped exceptions before finish |
| Record a human override | A reviewer reverses your choice, grants a one-time exception, or corrects a vague rule | Updated `docs/design-principles.md`: new or revised `DP-<n>`, scoped exception (reason, date, approver), or reference-case row; user sees the diff |
| Refresh stale principles | Documentation drifts from code, architecture migrated, or principles file is outdated | In-place edit of `docs/design-principles.md` (stable IDs): re-read repo, last 20–30 merged PRs (or `git log` if unavailable), replay reference cases until pass |

**Example invocations**

| Scenario | Cursor / Claude Code / Antigravity | Codex |
| --- | --- | --- |
| Bootstrap | `/design-principles` — Create or update `docs/design-principles.md` from this repo’s code, config, and last 30 merged PRs. Mark inferred rules `draft`. | `$design-principles` Create `docs/design-principles.md` from repository evidence and merged PR history. |
| Review PR | `/design-principles` — Review my current diff against `docs/design-principles.md` and name the chosen approach with DP IDs. | Before you propose a fix, $design-principles: compare options and cite DP IDs. |
| Override | `/design-principles` — I rejected the direct repo import in PR #42; record the override and update principles. | $design-principles Learn from this review comment and update exceptions in docs/design-principles.md. |
| Refresh | `/design-principles` — Refresh stale principles; keep DP IDs and replay reference cases. | $design-principles Refresh docs/design-principles.md from code and recent merges. |

### `project-goals`

| Scenario | When to use it | Output artifact |
| --- | --- | --- |
| Define project and subsystem metrics | New project/subsystem or priorities changed | `docs/project-goals.md`: overall + per-subsystem tables (`G-<n>`, `API-<n>`, …) with type (improve/guardrail), metric, unit, baseline or `UNMEASURED`, target, measurement command, kill criteria, status; measurement conditions; priority and agreement |
| Verify before done | About to mark work complete on a feature, optimization, or migration | Before/after table in the task report; updated **Latest measurements** and status in `docs/project-goals.md` |
| Guardrail regression | A change risks worsening a guardrail while improving another metric | Report with actual numbers; fix regression or get explicit user approval; do not weaken tests or targets to pass |

**Example invocations**

| Scenario | Cursor / Claude Code / Antigravity | Codex |
| --- | --- | --- |
| Define goals | `/project-goals` — Create `docs/project-goals.md` with baselines, targets, guardrails, and kill criteria for API and workers. | `$project-goals` Define measurable goals for this repo; run baselines or mark UNMEASURED. |
| Verify done | `/project-goals` — Verify this branch against goals before we call it done. | $project-goals Measure affected goals and guardrails on the final code and report before/after. |
| Regression | `/project-goals` — API-1 improved but API-2 guardrail regressed; report and fix or get approval. | $project-goals Check guardrails; we regressed API-2—show before/after and next step. |

### `empirical-research`

| Scenario | When to use it | Output artifact |
| --- | --- | --- |
| Evaluate a new dependency | Unknown compatibility, license, API, or version behavior | **Spike log** (hypothesis, pass/disprove criteria, guardrails, time limit, isolation, run table); **decision brief** with recommendation **Proceed**, **Revise**, or **Reject**; optional `docs/research/<topic>.md` |
| Risky refactor or performance idea | Uncertain behavior, performance, or cost; user wants a spike | Same spike log + decision brief; experiment in a temp directory or worktree; no changes to committed manifests until approved |
| Proceed / Revise / Reject | After ranked sources (tier 1–3) and smallest isolated test | Decision brief aligned with principles/goals; stop after brief and wait for approval before implementing |

**Example invocations**

| Scenario | Cursor / Claude Code / Antigravity | Codex |
| --- | --- | --- |
| Dependency | `/empirical-research` — Should we add library X? Hypothesis, 30-minute spike, tier 1–2 sources for our pinned version. | `$empirical-research` Evaluate dependency X; spike in isolation and recommend Proceed, Revise, or Reject. |
| Performance spike | `/empirical-research` — Spike replacing serializer A with B; falsifiable hypothesis and guardrails from project-goals. | $empirical-research 30-minute benchmark spike for serializer swap; log every run. |
| Decision only | `/empirical-research` — Docs already answer this; write the decision brief without a spike if tier 1–2 suffices. | $empirical-research Decision brief for caching approach; experiment only if still uncertain. |

### Combined workflows

| Workflow | Order | Artifacts |
| --- | --- | --- |
| New feature end to end | `design-principles` → `project-goals` → `empirical-research` (if uncertain) → implement → `project-goals` verify → `design-principles` apply on final diff | `docs/design-principles.md`, `docs/project-goals.md`, spike log + decision brief, before/after metrics |
| Onboard a new agent or teammate | Commit skills under `.cursor/skills/`, `.claude/skills/`, or `.agents/skills/`; ensure `docs/design-principles.md` and `docs/project-goals.md` exist; point `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` at the Recommended workflow snippet | Same docs + agent instruction files |
| Post-incident learning | Measure impact (`project-goals`); if process failed, add principle (`empirical-research` lesson → `design-principles`); reset baselines or guardrails only with user agreement | Updated goals measurements; new `DP-<n>` or exception; optional `docs/research/<incident>.md` |

**Example invocations (combined)**

```
# Cursor / Claude Code / Antigravity — paste as one message or run skills in sequence
/design-principles — Align the auth middleware approach with docs/design-principles.md.
/project-goals — List goals and guardrails this feature must hit.
/empirical-research — Spike session-store option; then stop at the decision brief.

# Codex
$design-principles $project-goals Plan OAuth middleware per our docs, then $empirical-research only if Redis vs DB is still uncertain. After implementation, $project-goals verify and $design-principles check the diff.
```

## License

This project is licensed under the [MIT License](LICENSE).
