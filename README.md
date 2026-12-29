# pstack-shrink

Three elemental agent skills inspired by [@poteto's post](https://x.com/poteto/status/2137630422595231887) on shrinking agent skills down to `/design-principles`, `/project-goals`, and `/empirical-research`.

Together they tell a coding agent how your project makes decisions, how it measures success, and how to test new ideas before building them. Each skill follows the [Agent Skills](https://agentskills.io/specification) format.

| Skill | Purpose |
| --- | --- |
| [`design-principles`](skills/design-principles/SKILL.md) | Capture durable engineering decisions from the repository and recent merged PRs, and update them when a human overrides the agent. |
| [`project-goals`](skills/project-goals/SKILL.md) | Define measurable metrics, baselines, and targets for the project and each subsystem, and verify them before finishing work. |
| [`empirical-research`](skills/empirical-research/SKILL.md) | Check a new idea against the principles and goals with a small isolated experiment, then recommend proceeding, revising, or rejecting it. |

## Install

Run the installation commands from the root of your project.

### Universal (npx skills)

```bash
npx skills add reksmeysrey/pstack-shrink
```

Follow the prompts and select all three skills, or install all three explicitly:

```bash
npx skills add reksmeysrey/pstack-shrink --skill '*'
```

Install individual skills:

```bash
npx skills add reksmeysrey/pstack-shrink --skill design-principles
npx skills add reksmeysrey/pstack-shrink --skill project-goals
npx skills add reksmeysrey/pstack-shrink --skill empirical-research
```

Target specific agents, or add `-g` for a global installation:

```bash
npx skills add reksmeysrey/pstack-shrink --skill '*' -a cursor -a claude-code -a codex -y
npx skills add reksmeysrey/pstack-shrink --skill '*' -g
```

### Cursor

```bash
git clone https://github.com/reksmeysrey/pstack-shrink.git /tmp/pstack-shrink

# Current project
mkdir -p .cursor/skills
cp -R /tmp/pstack-shrink/skills/. .cursor/skills/

# Global (all projects)
mkdir -p ~/.cursor/skills
cp -R /tmp/pstack-shrink/skills/. ~/.cursor/skills/
```

### Claude Code

```bash
git clone https://github.com/reksmeysrey/pstack-shrink.git /tmp/pstack-shrink

# Current project
mkdir -p .claude/skills
cp -R /tmp/pstack-shrink/skills/. .claude/skills/

# Global (all projects)
mkdir -p ~/.claude/skills
cp -R /tmp/pstack-shrink/skills/. ~/.claude/skills/
```

### Codex and other Agent Skills-compatible agents

```bash
git clone https://github.com/reksmeysrey/pstack-shrink.git /tmp/pstack-shrink

# Current project
mkdir -p .agents/skills
cp -R /tmp/pstack-shrink/skills/. .agents/skills/

# Global
mkdir -p ~/.agents/skills
cp -R /tmp/pstack-shrink/skills/. ~/.agents/skills/
```

## Recommended workflow

1. **Bootstrap your project.** Ask your agent to run `design-principles` and then `project-goals`. It saves the results to `docs/design-principles.md` and `docs/project-goals.md`. Review and confirm both, then commit them with your project.
2. **Stay in the loop early.** Review the agent's first few changes closely. When you correct a decision, have the agent update the relevant principle or goal.
3. **Research before new features.** Ask the agent to run `empirical-research` on new features, dependencies, and larger refactors. Review its recommendation before implementation.
4. **Verify results.** Before accepting completed work, check the measured values against the project goals.

To help agents find these skills, add this to your project's `AGENTS.md`, `CLAUDE.md`, or other agent instructions:

```markdown
Follow the design-principles and project-goals skills before proposing or completing changes.
Run empirical-research before implementing new features, dependencies, or larger refactors.
```

If your agent supports slash commands, you can also invoke `/design-principles`, `/project-goals`, or `/empirical-research` directly. Agents without skill support can read a `SKILL.md` file as plain instructions.

When installed manually, each destination must contain `<skill-name>/SKILL.md`, for example `.cursor/skills/design-principles/SKILL.md`.

## License

[MIT](LICENSE)
