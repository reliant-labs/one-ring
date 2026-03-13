# Thread Architecture

One Ring uses a deliberate threading model to control what context each agent sees. This document explains how threads fork, what accumulates on the main thread, and why.

## The Problem

In a multi-agent pipeline, context management is critical. If every agent sees every other agent's full conversation, the context window fills quickly and agents get confused by irrelevant information. If agents see too little context, they lack the information needed to make good decisions.

One Ring solves this with **thread forking**: each agent runs in its own forked thread with a snapshot of the parent context, and only its summary is saved back to the main thread.

## Thread Model

```mermaid
flowchart TD
    subgraph MT[Main Thread]
        UM[User Message]
        FP[Final Plan Summary]
        TS[Test Summary]
        SA1[Simplify Assessment iter 0]
        IS1[Impl Summary iter 0]
        CR1[Check Results iter 0]
        RV1[Review iter 0]
        SA2[Simplify Assessment iter 1]
        RS2[Refactor Summary iter 1]
        IS2[Impl Summary iter 1]
        CR2[Check Results iter 1]
        RV2[Review iter 1]
    end

    subgraph PF[Planning Fork]
        PUM[User Message copy]
        RF[Research Findings]
        PC[Plan Conversation]
        CC[Critique]
        RC[Revision]
    end

    subgraph IF1[Implement Fork iter 0]
        IC1[Parent Context Snapshot]
        IW1[Implementation Work]
    end

    subgraph IF2[Implement Fork iter 1]
        IC2[Parent Context Snapshot]
        IW2[Implementation Work]
    end

    PF -.->|summary only| FP
    IF1 -.->|summary only| IS1
    IF2 -.->|summary only| IS2
```

## Main Thread Accumulation

The main thread accumulates summaries from each phase, in order:

1. **User message** -- The original task description
2. **Final plan** -- Summary from the planning sub-workflow
3. **Test summary** -- What tests were written (if TDD enabled)
4. For each implementation loop iteration:
   - **Simplify assessment** -- proceed or simplify_first verdict
   - **Refactor summary** -- What was refactored (if simplify_first)
   - **Implementation summary** -- What was implemented
   - **Check results** -- Lint/test/build pass/fail
   - **Review** -- Code review grade and suggestions

This accumulation is deliberate. On retry iterations, the Implementer sees the full history: what was tried, what failed, and what the reviewer suggested. Each iteration adds more signal for the next attempt.

## Planning Fork

The planning sub-workflow runs in a fork with `memo: false`:

```yaml
thread:
  mode: fork
  memo: false
```

This means:

1. The fork starts with a copy of the main thread (just the user message at this point)
2. Research, plan, criticize, and revise conversations happen inside the fork
3. Only the final plan summary (`plan_summary` output) is saved back to the main thread
4. The entire fork is discarded

Why discard the planning fork? Because the planning conversation is verbose -- research findings, plan iterations, critique details -- and none of it is useful to the Implementer. The Implementer needs the final plan, not the process that produced it.

## Agent Forks

Every agent step (implement, refactor, simplify, review, test) runs in its own fork:

```yaml
thread:
  mode: fork
  memo: false
  inject:
    role: user
    content: |
      ## Pipeline Step: [step name]
      [step-specific instructions]
```

Each fork:

1. Starts with a **snapshot of the parent context** (the main thread at that point)
2. Has an **injected prompt** telling the agent its role and what to do
3. Runs the agent conversation in isolation
4. Saves only a **summary message** back to the main thread

The `memo: false` setting means the fork's internal conversation is not memoized -- it exists only for the duration of the agent's execution.

## Context Growth Over Iterations

As the implementation loop iterates, the main thread grows:

```
Iteration 0: [user] [plan] [tests] [simplify] [impl] [checks] [review]
Iteration 1: ... + [simplify] [refactor] [impl] [checks] [review]
Iteration 2: ... + [simplify] [impl] [checks] [review]
```

Each new agent fork sees all accumulated summaries. The Implementer on iteration 2 sees:

- The original plan
- What was implemented on iteration 0
- Why iteration 0 failed (check results + review)
- What was refactored and implemented on iteration 1
- Why iteration 1 failed

This accumulation is the mechanism by which One Ring learns from its mistakes within a single workflow run.

## Why This Architecture

| Concern | Solution |
|---------|----------|
| Context window limits | Only summaries on main thread; full conversations in disposable forks |
| Agent confusion | Each agent sees only relevant context via injected prompts |
| Learning from failures | Main thread accumulates iteration history |
| Planning verbosity | Planning fork is entirely discarded after summary extraction |
| Parallel execution | Forks are independent and can run concurrently |
