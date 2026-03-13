# Refactor

The Refactor agent performs behavior-preserving code transformations. It only runs when the Simplifier's verdict is `simplify_first`.

## Role

Structural refactoring specialist. The Refactor agent restructures code to reduce complexity, improve clarity, or create better foundations for the upcoming implementation -- without changing any existing behavior.

## Access

- **File system**: Read/Write
- **Web search**: No
- **File modification**: Yes
- **Spawn**: No

## Key Behaviors

- Performs only structural, behavior-preserving transformations
- Does not implement new features -- that is the Implementer's job
- Follows specific instructions from the Simplifier's verdict
- Targets specific files identified by the Simplifier
- Keeps changes minimal and focused on the identified structural improvement

## Where It Fits

```
stash_failed > simplify_gate > [refactor] > implement > checks > review
```

The Refactor agent is conditional. It only runs when the Simplifier returns `simplify_first`. In most iterations, the pipeline skips directly from the simplify gate to implementation.

## Relationship with Simplifier

The Refactor agent receives its instructions from the Simplifier's structured output:

1. The Simplifier analyzes the codebase and returns `simplify_first` with `refactor_instructions` and `files_to_refactor`
2. The Refactor agent receives these instructions as its injected prompt
3. The Refactor agent executes the structural changes
4. A summary of what was refactored is saved to the main thread
5. The Implementer then proceeds with the actual feature implementation on the improved codebase

## Scope Constraints

The Refactor agent is explicitly instructed: **"Focus on structural refactoring only. Do NOT implement the feature -- that comes next."** This separation ensures that refactoring and implementation remain distinct concerns, making it easier to diagnose issues if the implementation loop fails.

## Configuration

The Refactor agent is not independently toggled. It activates when:

1. `simplify` is included in the `steps` input, AND
2. The Simplifier returns a `simplify_first` verdict, AND
3. The `max_simplify` budget has not been exhausted
