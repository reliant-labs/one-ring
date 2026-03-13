# Simplify-First Gate

The simplify-first gate is a structural assessment that runs at the start of each implementation loop iteration. It decides whether the codebase should be refactored before the next implementation attempt.

## What It Does

The Simplifier agent reviews the codebase and the planned changes, then returns a structured verdict:

- **`proceed`** -- Implement directly. No refactoring needed.
- **`simplify_first`** -- Refactor before implementing. Includes specific instructions and target files.

The default is always `proceed`. The Simplifier only recommends `simplify_first` when there is a clear, specific structural improvement that would make the upcoming implementation significantly simpler or less risky.

## Why It Exists

Complex implementations sometimes fail not because the implementation logic is wrong, but because the existing code structure makes the change unnecessarily difficult. Common situations:

- A function is doing too many things, and the change needs to modify behavior deep inside it
- Related code is scattered across multiple files in a way that makes coordinated changes error-prone
- An abstraction is wrong for the new requirement, and working around it creates more problems than fixing it

The simplify-first gate catches these situations and addresses them before implementation, rather than after a failed attempt.

## The Structured Verdict

The Simplifier uses the `structured-agent` workflow with this response schema:

```json
{
  "verdict": "proceed | simplify_first",
  "reason": "Explanation of the decision",
  "refactor_instructions": "Specific, actionable refactoring instructions",
  "files_to_refactor": ["src/module.ts", "src/utils.ts"]
}
```

When the verdict is `simplify_first`:

- `refactor_instructions` provides concrete, actionable guidance for the Refactor agent
- `files_to_refactor` identifies which files to modify
- The Refactor agent receives these as its instructions

When the verdict is `proceed`:

- `reason` explains why no refactoring is needed
- The pipeline skips directly to implementation

## Budget System

The `max_simplify` input (default: 1, range: 0-5) limits how many `simplify_first` verdicts can be issued per workflow run.

**When max_simplify is 0**: The Simplifier must return `proceed` regardless of its assessment. This effectively disables the gate while still running the assessment step (useful for diagnostics).

**When the budget is exhausted**: Even if the Simplifier detects structural issues, it must return `proceed`. The budget is a safety mechanism to prevent the workflow from getting stuck in an infinite refactor-before-implement cycle.

The budget is per workflow run, not per iteration. If `max_simplify` is 1 and the Simplifier returns `simplify_first` on iteration 0, all subsequent iterations will skip to `proceed`.

## What Qualifies as simplify_first

The Simplifier should return `simplify_first` when:

- Existing code structure actively hinders the planned implementation
- A targeted refactoring would meaningfully reduce implementation complexity
- The structural issue is likely to cause implementation failures
- The refactoring is behavior-preserving and well-scoped

## What Does Not Qualify

The Simplifier should return `proceed` when:

- The code could be "nicer" but the current structure supports the implementation
- The improvement is a matter of preference or style
- The refactoring would be large or risky relative to its benefit
- The code is messy but not structurally blocking the implementation
- The issue can be addressed as part of the implementation itself

The bias toward `proceed` is intentional. Unnecessary refactoring wastes iterations and introduces risk. The gate should only fire for clear, high-value structural improvements.

## Retrospective Context

On retry iterations (after a prior implementation attempt failed), the Simplifier has additional context:

- What was implemented in the prior attempt
- Check results (lint/test/build failures)
- Code review feedback

This retrospective context allows the Simplifier to make better decisions on retries. A structural issue that was not apparent before the first implementation attempt may become obvious after seeing why it failed.

For example: if the first implementation created a tangled dependency that caused test failures, the Simplifier on iteration 1 can recommend extracting an interface or splitting a module before the second implementation attempt.

## Configuration

The simplify-first gate is controlled by two inputs:

```yaml
# Enable the simplify step
steps: [plan, simplify, implement, code_review]

# Set the budget (default: 1)
max_simplify: 2
```

Setting `max_simplify: 0` forces the gate to always return `proceed`, effectively disabling refactoring while still running the assessment.
