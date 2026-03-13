# Implementer (General)

The Implementer is the core agent in the pipeline. It performs the actual code changes to fulfill the user's request, guided by the plan and any prior iteration feedback.

## Role

Full-access implementation agent. The Implementer reads and writes code, runs commands, and uses spawn to parallelize work across files and modules.

## Access

- **File system**: Read/Write
- **Web search**: Yes
- **File modification**: Yes
- **Spawn**: Yes (sub-agents for parallel work)

## Key Behaviors

- Implements the changes described in the plan
- Spawns sub-agents to work on independent files or modules in parallel
- Uses tools to edit code and verify results
- On retry iterations, sees previous feedback from failed checks and code review
- Adapts approach based on accumulated context from prior loop iterations

## Where It Fits

```
stash_failed > simplify_gate > refactor? > [implement] > checks > review
```

The Implementer runs after any optional simplification/refactoring and before validation checks. It is the only agent in the main loop that performs feature implementation.

## Parallelization

The Implementer is instructed to parallelize its work. When the plan identifies independent tasks -- changes to separate files, unrelated modules, or distinct components -- the Implementer spawns sub-agents to work on them concurrently rather than sequentially.

Each sub-agent runs in its own fork, sees the relevant context, and reports back a summary. This is one of the key advantages of the orchestrated pipeline: work that a human developer would do sequentially can be done in parallel.

## Retry Behavior

When the implementation loop retries (because checks failed or code review returned `fail`):

1. The prior iteration's changes are stashed via `git stash`
2. The main thread now contains the implementation summary, check results, and review feedback from all prior iterations
3. The Implementer sees this accumulated history and can course-correct

This accumulation is deliberate. Each retry gives the Implementer more information about what went wrong and what to try differently.

## Configuration

The Implementer is enabled by including `implement` in the `steps` input:

```yaml
steps: [plan, implement, code_review]
```

When `yield` is enabled (the default), the pipeline pauses after implementation for user review before proceeding to checks and code review.
