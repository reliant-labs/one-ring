# Pipeline Explained

This document is a deep dive into every phase of the One Ring pipeline.

## Overview

The full pipeline, with every step enabled:

```
planning > write_tests > start_app > [simplify > refactor? > implement > lint|test|build > code_review] (loop) > complete
```

Each step is independently toggleable. The default configuration runs: `plan, simplify, implement, code_review`.

---

## Phase 1: Planning Sub-Workflow

Planning runs in a forked thread, isolated from the main pipeline. This keeps the main thread clean -- only the final plan summary is saved back.

### Flow

```mermaid
flowchart LR
    R[Research] --> P[Plan]
    P --> C[Criticize]
    C --> V[Revise]
```

### Research (optional)

The Researcher agent explores the codebase and gathers context. It reads files, searches documentation, and identifies patterns relevant to the task. Its findings are saved as a message visible to subsequent planning steps.

When research is disabled, the Planner can still spawn Researcher agents independently to investigate specific questions.

### Plan

The Planner agent produces a structured, actionable plan. It spawns Researcher agents to investigate the codebase (using cheaper models) while it focuses on synthesis and strategy. Plans are structured to maximize parallelization -- independent tasks are grouped for concurrent execution.

When `yield` is enabled, the pipeline pauses here for user review.

### Criticize (optional)

The same Planner agent preset is used with a different prompt: identify risks, gaps, overcomplications, and potential issues in the plan. The critique is specific and concrete, not vague.

### Revise (optional)

Again using the Planner preset, but prompted to revise the plan based on the critique. The revised plan replaces the original as the final plan summary.

### Output

The planning sub-workflow emits the final plan summary (from `revise` if it ran, otherwise from `plan`). This summary is the only thing saved to the main thread. The entire planning fork -- all research, critique, and revision conversations -- is discarded.

---

## Phase 2: Write Tests (TDD)

When the `tdd` step is enabled, the Tester agent writes failing tests before implementation begins. This follows the test-driven development pattern:

1. Tests define expected behavior
2. Tests fail initially (no implementation yet)
3. Implementation makes tests pass
4. The `test` check in the implementation loop validates success

The test summary is saved to the main thread so the Implementer knows what tests exist and what they expect.

---

## Phase 3: Start App

When the `start_app` step is enabled, the configured command (default: `npm run dev`) is run to start the application. The app remains running throughout the implementation loop, allowing the UX Reviewer to audit it via Chrome DevTools during code review.

The app runs in the background using `&` -- it does not block the pipeline.

---

## Phase 4: Implementation Loop

The core of One Ring. This is a `loop` node that repeats until either:

- All checks pass AND code review returns `pass`, OR
- `max_retries` iterations are exhausted

The loop follows the same try-fail-learn philosophy as the [Get It Right](https://github.com/reliant-labs/get-it-right) workflow: each failed iteration teaches the agent something about the codebase, and those learnings accumulate on the main thread where subsequent attempts can read them. One Ring extends this with structural simplification (the simplify gate), parallel verification checks, and multi-reviewer code review as additional feedback signals.

### Loop Condition

The loop continues while any of these are true (and iteration count is below `max_retries`):

- Lint exit code is non-zero
- Test exit code is non-zero
- Build exit code is non-zero
- Code review grade is `fail`

### Step 1: Stash Failed Changes

```bash
git stash push --include-untracked -m 'one-ring-iter-N' 2>/dev/null || true
```

On the first iteration, there is nothing to stash (the command is a no-op). On subsequent iterations, this stashes all changes from the prior failed attempt so the next implementation starts from a clean state.

Stashed changes are preserved with labeled messages (`one-ring-iter-0`, `one-ring-iter-1`, etc.) and can be recovered with `git stash list` and `git stash pop` after the workflow completes.

### Step 2: Simplify Gate

The Simplifier agent (using the `structured-agent` workflow) assesses whether the codebase needs structural refactoring before this implementation attempt. It returns a structured verdict:

- `proceed` -- implement directly (the default)
- `simplify_first` -- refactor before implementing

On retry iterations, the Simplifier has retrospective context: it can see what failed in prior attempts and may recommend structural changes that would prevent the same failure.

The `max_simplify` budget (default: 1) limits how many `simplify_first` verdicts can be issued per workflow run. When the budget is exhausted, the Simplifier must return `proceed`.

### Step 3: Refactor (conditional)

Only runs when the Simplifier returns `simplify_first`. The Refactor agent performs behavior-preserving structural transformations based on the Simplifier's instructions. It does not implement the feature -- that is the next step.

### Step 4: Implement

The Implementer (General agent) performs the actual code changes. It has full file access and spawns sub-agents for parallel work when the plan identifies independent tasks.

On retry iterations, the Implementer sees all accumulated context on the main thread: prior implementation summaries, check results, and review feedback. This growing context helps it course-correct.

When `yield` is enabled, the pipeline pauses here for user review.

### Step 5: Lint / Test / Build (parallel)

Three independent check steps run in parallel:

| Check | Command | Log File |
|-------|---------|----------|
| Lint | `lint_command` (default: `npm run lint`) | `lint_log` |
| Test | `test_command` (default: `npm test`) | `test_log` |
| Build | `build_command` (default: `npm run build`) | `build_log` |

Each check is independently toggleable. Output is written to log files for the Code Reviewer to inspect.

All three checks run after `implement` completes. They execute concurrently and are joined before code review begins.

### Step 6: Join Checks

A `join` node that waits for all parallel checks to complete before proceeding to code review.

### Step 7: Code Review

The Code Reviewer spawns 5 sub-reviewers in parallel:

1. **Security** -- Vulnerabilities, injection risks, data exposure
2. **Architect** -- Design patterns, modularity, maintainability
3. **Performance** -- Efficiency, resource usage, algorithmic concerns
4. **Hygiene** -- Style, naming, dead code, consistency
5. **UX** -- User-facing behavior, accessibility (spawns UX Reviewer if app is running)

The Code Reviewer synthesizes findings into a structured response with a `pass` or `fail` grade and a list of suggestions. This response is saved to the main thread.

If the grade is `fail` and retries remain, the loop restarts from step 1.

---

## Exit Conditions

The pipeline exits the implementation loop in one of two ways:

### Success

All enabled checks pass (exit code 0) and code review returns `pass`. The pipeline saves a success message and completes.

### Max Retries Reached

The loop has run `max_retries` iterations and still has failures. The pipeline saves a failure message with the final status of all checks and the review grade.

The stashed changes from each iteration are still available via `git stash list`.

---

## Outputs

The workflow produces three outputs:

| Output | Description |
|--------|-------------|
| `plan_summary` | The final plan from the planning sub-workflow |
| `review_grade` | The last code review grade (`pass` or `fail`) |
| `iterations` | Number of implementation loop iterations that ran |
