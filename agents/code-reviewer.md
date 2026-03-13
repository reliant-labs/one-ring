# Code Reviewer

The Code Reviewer agent performs a multi-dimensional review of all changes made during implementation. It orchestrates 5 specialized sub-reviewers running in parallel.

## Role

Review orchestrator. The Code Reviewer spawns parallel sub-reviewers to evaluate the implementation from multiple angles, then synthesizes their findings into a single pass/fail grade.

## Access

- **File system**: Read-only
- **Web search**: No
- **File modification**: No
- **Spawn**: Yes (5 parallel sub-reviewers)

## Sub-Reviewers

The Code Reviewer spawns these 5 sub-reviewers in parallel:

| Sub-Reviewer | Focus |
|-------------|-------|
| Security | Vulnerabilities, injection risks, authentication issues, data exposure |
| Architect | Design patterns, separation of concerns, modularity, maintainability |
| Performance | Algorithmic efficiency, resource usage, unnecessary allocations, N+1 queries |
| Hygiene | Code style, naming conventions, dead code, consistency with existing patterns |
| UX | User-facing behavior, error messages, accessibility (spawns UX Reviewer if app is running) |

## Where It Fits

```
stash_failed > simplify_gate > refactor? > implement > checks > [code_review]
```

The Code Reviewer runs after all checks (lint/test/build) have completed. It sees the check results and factors them into its review. Its pass/fail grade determines whether the implementation loop continues or exits.

## Structured Output

The Code Reviewer uses the `structured-agent` workflow to return a typed response:

```json
{
  "grade": "pass | fail",
  "summary": "Brief summary of review findings",
  "suggestions": ["List", "of", "improvement", "suggestions"]
}
```

## Review Criteria

The Code Reviewer considers:

- Check status (lint, test, build results)
- Security vulnerabilities
- Architectural quality
- Performance characteristics
- Code hygiene and style
- UX quality (if the app is running)

A `fail` grade sends the pipeline back to the start of the implementation loop. The review summary and suggestions are saved to the main thread, giving the Implementer specific feedback on what to fix.

## Configuration

The Code Reviewer is enabled by including `code_review` in the `steps` input:

```yaml
steps: [plan, implement, code_review]
```

When `start_app` is also enabled, the Code Reviewer spawns the UX Reviewer as one of its sub-reviewers to audit the running application.
