# Simplifier

The Simplifier agent assesses whether the codebase needs structural refactoring before implementation. It acts as a gate at the start of each implementation loop iteration.

## Role

Structural complexity assessment. The Simplifier reviews the current codebase and the planned changes, then makes a binary decision: proceed with implementation directly, or refactor first.

## Access

- **File system**: Read-only
- **Web search**: No
- **File modification**: No
- **Spawn**: No

## Key Behaviors

- Defaults to `proceed` -- refactoring is the exception, not the rule
- Returns a structured verdict: `proceed` or `simplify_first`
- When recommending `simplify_first`, provides specific, actionable refactoring instructions and target files
- Respects the `max_simplify` budget to prevent infinite refactoring cycles
- On retry iterations, has retrospective context about what failed in prior attempts

## Where It Fits

```
stash_failed > [simplify_gate] > refactor? > implement > checks > review
```

The Simplifier runs at the start of each implementation loop iteration, after any failed changes from the prior iteration have been stashed. Its verdict determines whether the Refactor agent runs before the Implementer.

## Structured Output

The Simplifier uses the `structured-agent` workflow to return a typed response:

```json
{
  "verdict": "proceed | simplify_first",
  "reason": "Explanation of the decision",
  "refactor_instructions": "Specific refactoring instructions (when simplify_first)",
  "files_to_refactor": ["list", "of", "files"]
}
```

## Budget System

The `max_simplify` input (default: 1) limits how many times the Simplifier can return `simplify_first` per workflow run. When the budget is 0, the Simplifier must return `proceed` regardless of its assessment. This prevents the workflow from getting stuck in a refactor loop.

See [docs/simplify-first.md](../docs/simplify-first.md) for a detailed explanation.

## Configuration

The Simplifier is enabled by including `simplify` in the `steps` input:

```yaml
steps: [plan, simplify, implement, code_review]
```
