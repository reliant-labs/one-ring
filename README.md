# One Ring

**One workflow to rule the development lifecycle.**

One Ring is a unified agentic development pipeline that orchestrates the full software development lifecycle -- from planning through implementation to code review -- as a single, configurable workflow. It runs on [Reliant](https://reliantlabs.io), although we provide the raw markdown files to be used with any standard AI coding tool.

```
reliant run one-ring
```

---

## What It Does

One Ring replaces ad-hoc development workflows with a structured, repeating pipeline. You describe what you want built. One Ring researches, plans, writes tests, simplifies the codebase, implements, validates, and reviews -- looping until the code passes all checks or hits a retry limit.

The default pipeline: **plan, simplify, implement, code review**.

The full pipeline with every step enabled:

```
planning > write_tests > start_app > [simplify > refactor? > implement > lint|test|build > code_review] (loop) > complete
```

## The Pipeline

```mermaid
flowchart TD
    A[User Message] --> B[Planning]
    B --> C{TDD enabled?}
    C -->|yes| D[Write Tests]
    C -->|no| E{Start App enabled?}
    D --> E
    E -->|yes| F[Start App]
    E -->|no| G[Implementation Loop]
    F --> G

    subgraph G[Implementation Loop]
        direction TB
        H[Stash Failed Changes] --> I{Simplify enabled?}
        I -->|yes| J[Simplify Gate]
        I -->|no| L[Implement]
        J -->|proceed| L
        J -->|simplify_first| K[Refactor]
        K --> L
        L --> M[Lint / Test / Build]
        M --> N[Code Review]
    end

    N -->|fail, retries remaining| H
    N -->|pass| O[Success]
    N -->|fail, max retries| P[Pipeline Stopped]
```

### Phase 1: Planning

Planning runs in a forked sub-workflow. The main thread only sees the final plan summary -- all intermediate research and critique conversations are discarded to keep context clean.

| Step      | Description                                    | Default |
| --------- | ---------------------------------------------- | ------- |
| Research  | Codebase exploration and information gathering | off     |
| Plan      | Strategic planning with spawned researchers    | **on**  |
| Criticize | Identify risks, gaps, and overcomplications    | off     |
| Revise    | Revise the plan based on critique              | off     |

### Phase 2: TDD (optional)

When enabled, the tester agent writes failing tests before implementation begins. Tests define the success criteria that the implementation must satisfy.

### Phase 3: Start App (optional)

When enabled, the application is started before the implementation loop. This allows the UX reviewer to audit the running application via Chrome DevTools during code review.

### Phase 4: Implementation Loop

The core of One Ring. This loop repeats until all checks pass and code review approves, or until `max_retries` is reached.

## The Implementation Loop

Each iteration follows this sequence:

1. **Stash failed changes** -- `git stash` any changes from the prior failed iteration so the next attempt starts clean.
2. **Simplify gate** -- A structural assessment: should the codebase be refactored before implementing? Defaults to "proceed" unless there is a clear structural improvement needed. Has a budget (`max_simplify`) to prevent infinite refactoring.
3. **Refactor** -- Conditional on the simplify gate returning `simplify_first`. Behavior-preserving structural changes only -- no feature implementation.
4. **Implement** -- The core implementation step. Full-access agent with spawn capabilities for parallel work across files and modules.
5. **Lint / Test / Build** -- Run in parallel. Each is independently toggleable.
6. **Code review** -- A structured review that spawns 5 sub-reviewers in parallel (security, architecture, performance, hygiene, UX). Returns a pass/fail grade.

If any check fails or code review returns `fail`, the loop restarts from step 1. Each iteration accumulates on the main thread, so the implement agent sees previous feedback and can course-correct.

This retry-with-accumulated-learning approach builds on the same insight as the [Get It Right](https://github.com/reliant-labs/get-it-right) workflow: LLMs working in complex codebases need to try, fail, and learn before they can implement correctly. One Ring wraps that loop with planning, TDD, structural simplification, and multi-reviewer code review.

## Agents

One Ring uses 8 specialized agents, each with a defined role and access level:

| Agent                 | Role                                            | File Access | Key Behavior                                      |
| --------------------- | ----------------------------------------------- | ----------- | ------------------------------------------------- |
| Researcher            | Codebase exploration, web search, investigation | Read-only   | Gathers context before planning                   |
| Planner               | Strategic planning, task decomposition          | Read-only   | Spawns researchers, produces actionable plans     |
| Simplifier            | Structural complexity assessment                | Read-only   | Returns structured proceed/simplify_first verdict |
| Refactor              | Behavior-preserving code transformations        | Read/Write  | Restructures code without changing functionality  |
| Implementer (General) | Full implementation                             | Read/Write  | Spawns sub-agents for parallel work               |
| Tester                | Test creation and TDD                           | Read/Write  | Writes test suites before implementation          |
| Code Reviewer         | Multi-dimensional code review                   | Read-only   | Orchestrates 5 parallel sub-reviewers             |
| UX Reviewer           | Visual and interaction auditing                 | Read-only   | Uses Chrome DevTools MCP to audit running apps    |

See the [agents/](agents/) directory for detailed documentation on each agent.

## Thread Architecture

One Ring uses a deliberate thread model to control what context each agent sees:

```mermaid
flowchart LR
    subgraph Main[Main Thread]
        U[User Message]
        FP[Final Plan]
        TS[Test Summary]
        SA[Simplify Assessment]
        RS[Refactor Summary]
        IS[Impl Summary]
        CR[Check Results]
        RV[Review]
    end

    subgraph PF[Planning Fork]
        UM2[User Message copy] --> RES[Research]
        RES --> PL[Plan]
        PL --> CRIT[Criticize]
        CRIT --> REV[Revise]
    end

    subgraph AF[Agent Forks]
        CTX[Parent Context Snapshot] --> CONV[Agent Conversation]
    end

    PF -.->|summary only| FP
    AF -.->|summary only| Main
```

- **Main thread**: Accumulates summaries from each phase. This is what persists across loop iterations, giving later agents the full history of what has been tried.
- **Planning fork**: Runs research/plan/criticize/revise in isolation. Only the final plan summary is saved back to the main thread. All intermediate conversation is discarded.
- **Agent forks**: Each agent (implement, refactor, review, etc.) runs in its own fork with a snapshot of the parent context. Only its summary is saved back.

This keeps the main thread lean while giving each agent the context it needs.

See [docs/thread-architecture.md](docs/thread-architecture.md) for a deeper explanation.

## Configuration

### Steps

All pipeline steps are toggleable via the `steps` input:

```yaml
steps:
  default: [plan, simplify, implement, code_review]
  options:
    - research # Codebase exploration before planning
    - plan # Strategic planning (default: on)
    - criticize # Plan critique
    - revise # Plan revision based on critique
    - simplify # Simplify-first gate (default: on)
    - tdd # Write failing tests before implementation
    - implement # Core implementation (default: on)
    - lint # Run linter
    - test # Run tests
    - build # Run build
    - start_app # Start app for UX review
    - code_review # Multi-reviewer code review (default: on)
```

### Key Inputs

| Input               | Type         | Default                                | Description                                        |
| ------------------- | ------------ | -------------------------------------- | -------------------------------------------------- |
| `mode`              | enum         | `auto`                                 | Execution mode: `manual`, `auto`, or `plan`        |
| `model`             | model        | flagship                               | Model used for all agents                          |
| `agent_workflow`    | enum         | `agent`                                | `agent` or `auditing-agent` for per-turn oversight |
| `steps`             | enum (multi) | plan, simplify, implement, code_review | Pipeline steps to enable                           |
| `yield`             | boolean      | `true`                                 | Pause for user review after plan and implement     |
| `max_retries`       | integer      | `3`                                    | Maximum implementation loop iterations (1-10)      |
| `max_simplify`      | integer      | `1`                                    | Budget for simplify_first verdicts (0-5)           |
| `lint_command`      | string       | `npm run lint`                         | Lint command                                       |
| `test_command`      | string       | `npm test`                             | Test command                                       |
| `build_command`     | string       | `npm run build`                        | Build command                                      |
| `start_app_command` | string       | `npm run dev`                          | Command to start the application                   |
| `app_port`          | integer      | `5173`                                 | Port the application runs on                       |

See [docs/customization.md](docs/customization.md) for detailed configuration guidance.

## Quick Start

```bash
# Install Reliant
# See https://docs.reliantlabs.io/docs/ for installation instructions

# Run the One Ring workflow with defaults
reliant run one-ring

# Run with all checks enabled
reliant run one-ring --steps plan,simplify,tdd,implement,lint,test,build,code_review

# Run with custom commands
reliant run one-ring --lint-command "cargo clippy" --test-command "cargo test" --build-command "cargo build"
```

## Documentation

- [Pipeline Explained](docs/pipeline-explained.md) -- Deep dive into every phase
- [Thread Architecture](docs/thread-architecture.md) -- How context flows between agents
- [Simplify-First Gate](docs/simplify-first.md) -- The structural assessment system
- [Customization](docs/customization.md) -- Configuration options and examples

## Related Workflows

| Workflow                                                     | Focus                                                | When to use                                                                                                        |
| ------------------------------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [Get It Right](https://github.com/reliant-labs/get-it-right) | Try-fail-learn loop for complex brownfield codebases | When codebase understanding is the bottleneck and you need the agent to earn its knowledge through failed attempts |
| **One Ring** (this repo)                                     | Full development lifecycle pipeline                  | When you want planning, simplification, implementation, validation, and code review in a single orchestrated loop  |

One Ring's implementation loop builds on Get It Right's core insight -- that LLMs need to fail before they can succeed in complex codebases -- but wraps it with the full development lifecycle: planning, TDD, structural simplification, parallel checks, and multi-reviewer code review.

## Powered by Reliant

One Ring is a workflow that runs on [Reliant](https://reliantlabs.io), an agentic workflow orchestration platform. Reliant handles agent coordination, thread management, tool access, and workflow execution.

- **Reliant Platform**: [reliantlabs.io](https://reliantlabs.io)
- **Documentation**: [docs.reliantlabs.io](https://docs.reliantlabs.io/docs/)

## License

[MIT](LICENSE)
