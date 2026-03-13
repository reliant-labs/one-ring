# Tester

The Tester agent writes test suites before implementation begins. It supports a test-driven development (TDD) workflow where failing tests define the success criteria.

## Role

Testing specialist. The Tester creates test harnesses and test suites that define expected behavior for the planned functionality. Tests are written to fail initially and pass after implementation.

## Access

- **File system**: Read/Write
- **Web search**: No
- **File modification**: Yes
- **Spawn**: No

## Key Behaviors

- Writes tests that define expected behavior based on the plan
- Creates unit tests for core logic
- Covers edge cases and error conditions
- Includes integration tests where applicable
- Tests are designed to fail before implementation and pass after

## Where It Fits

```
planning > [write_tests] > start_app > impl_loop
```

The Tester runs after planning and before the implementation loop. Tests are written once and then validated during each iteration of the implementation loop (when the `test` step is enabled in checks).

## TDD Workflow

The typical TDD flow in One Ring:

1. Planning produces a plan
2. Tester writes failing tests based on the plan
3. Implementation loop begins
4. Implementer writes code to make tests pass
5. `test` check validates that tests pass
6. If tests fail, the loop retries with feedback

This is the standard red-green-refactor cycle, automated within the pipeline.

## Configuration

The Tester is enabled by including `tdd` in the `steps` input:

```yaml
steps: [plan, tdd, implement, test, code_review]
```

Note: enabling `tdd` (write tests) and `test` (run tests in the check phase) are separate toggles. You can write tests without running them in the loop, or run pre-existing tests without writing new ones.
