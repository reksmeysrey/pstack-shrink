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
