# Planner

The Planner agent produces strategic, actionable plans for implementation. It is the central agent in the planning sub-workflow and the most commonly used planning-phase agent.

## Role

Strategic planning and task decomposition. The Planner synthesizes research findings, user requirements, and codebase context into a concrete plan that the Implementer can execute.

## Access

- **File system**: Read-only
- **Web search**: No
- **File modification**: No
- **Spawn**: Yes (spawns Researcher agents)

## Key Behaviors

- Spawns Researcher agents to investigate the codebase before planning, delegating all investigation work to cheaper models
- Produces concise, actionable plans aligned with the user's task
- Structures plans to maximize parallelization -- groups independent tasks that can run concurrently
- Explicitly calls out dependencies between tasks
- Avoids implementation details; focuses on what needs to happen, not how

## Where It Fits

```
research > [plan] > criticize > revise
```

The Planner runs in the planning sub-workflow fork. It sees research findings (if the research step ran) and produces a plan that may be further refined by the criticize and revise steps.

The Planner is also used for the `criticize` and `revise` steps -- the same agent preset handles all three, but with different injected prompts directing it to critique or revise rather than create.

## Output

A structured plan covering:

- What needs to be implemented
- Task breakdown with parallelization opportunities
- Dependencies between tasks
- Key files and modules involved

When `yield` is enabled (the default), the pipeline pauses after planning for user review before proceeding to implementation.

## Configuration

The Planner is enabled by including `plan` in the `steps` input:

```yaml
steps: [plan, implement, code_review]
```

For the full planning sub-workflow, enable all planning steps:

```yaml
steps: [research, plan, criticize, revise, implement, code_review]
```
