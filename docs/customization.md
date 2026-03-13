# Customization

One Ring is designed to be configurable. Every phase of the pipeline can be toggled, and key parameters can be adjusted to match your project's needs.

## Toggling Steps

The `steps` input controls which phases of the pipeline are active. It accepts a list of step names:

```yaml
steps: [plan, simplify, implement, code_review]  # default
```

### Minimal Configuration

Run only implementation with no planning, simplification, or review:

```
reliant run one-ring --steps implement
```

### Full Pipeline

Enable every step for maximum rigor:

```
reliant run one-ring --steps research,plan,criticize,revise,simplify,tdd,implement,lint,test,build,start_app,code_review
```

### Common Configurations

**Default (balanced):**
```
steps: [plan, simplify, implement, code_review]
```
Plans, checks for structural issues, implements, and reviews.

**With testing:**
```
steps: [plan, simplify, tdd, implement, test, code_review]
```
Adds TDD (write tests first) and test validation in the check phase.

**Full CI-style validation:**
```
steps: [plan, simplify, implement, lint, test, build, code_review]
```
Runs lint, test, and build in parallel after implementation.

**Research-heavy planning:**
```
steps: [research, plan, criticize, revise, implement, code_review]
```
Full planning sub-workflow with research, critique, and revision.

**With UX review:**
```
steps: [plan, implement, start_app, code_review]
start_app_command: npm run dev
app_port: 3000
```
Starts the application and includes UX review via Chrome DevTools.

## Custom Commands

The lint, test, and build commands are all configurable:

```
reliant run one-ring \
  --lint-command "cargo clippy -- -D warnings" \
  --test-command "cargo test" \
  --build-command "cargo build --release"
```

### Default Commands

| Input | Default |
|-------|---------|
| `lint_command` | `npm run lint` |
| `test_command` | `npm test` |
| `build_command` | `npm run build` |
| `start_app_command` | `npm run dev` |

### Log Files

Check output is written to log files that the Code Reviewer can inspect:

| Input | Default |
|-------|---------|
| `lint_log` | `./data/one-ring/lint.log` |
| `test_log` | `./data/one-ring/test.log` |
| `build_log` | `./data/one-ring/build.log` |

## Auditing Agent Mode

The `agent_workflow` input switches the agent workflow used for all steps:

```
reliant run one-ring --agent-workflow builtin://auditing-agent
```

- **`builtin://agent`** (default) -- Standard agent execution
- **`builtin://auditing-agent`** -- Adds per-turn audit oversight to every agent step

Auditing agent mode wraps each agent turn with an audit check. This is useful for high-stakes changes where you want additional oversight on what each agent is doing.

## Retry Limits

The `max_retries` input (default: 3, range: 1-10) controls how many times the implementation loop can iterate:

```
reliant run one-ring --max-retries 5
```

Each iteration stashes failed changes and starts fresh, with accumulated context from prior attempts. Higher retry limits give the pipeline more chances to succeed but consume more time and tokens.

If your primary challenge is codebase understanding rather than check validation, consider the [Get It Right](https://github.com/reliant-labs/get-it-right) workflow, which focuses entirely on the try-fail-learn loop with structured diagnosis. One Ring encompasses that pattern but adds planning, simplification, and code review around it.

### Simplify Budget

The `max_simplify` input (default: 1, range: 0-5) limits how many times the Simplifier can recommend refactoring per workflow run:

```
reliant run one-ring --max-simplify 2
```

Set to 0 to disable refactoring entirely (the simplify gate still runs but always returns `proceed`).

See [simplify-first.md](simplify-first.md) for details.

## Execution Mode

The `mode` input controls agent execution behavior:

| Mode | Behavior |
|------|----------|
| `auto` | Agents execute autonomously (default) |
| `manual` | Agents pause for approval before each action |
| `plan` | Agents plan but do not execute |

```
reliant run one-ring --mode manual
```

## Yield (Pause for Review)

The `yield` input (default: `true`) controls whether the pipeline pauses for user review after key steps:

- After planning (review the plan before implementation)
- After implementation (review changes before checks and review)

```
reliant run one-ring --yield false
```

Set to `false` for fully autonomous execution with no pauses.

## Model Selection

The `model` input specifies which model all agents use:

```
reliant run one-ring --model claude-sonnet-4-20250514
```

By default, One Ring uses the flagship model available in your Reliant configuration.

## Start App for UX Review

To enable UX review of a running application:

```
reliant run one-ring \
  --steps plan,implement,start_app,code_review \
  --start-app-command "npm run dev" \
  --app-port 3000
```

The application is started before the implementation loop and remains running throughout. The Code Reviewer spawns the UX Reviewer, which connects via Chrome DevTools MCP to audit the running app.
