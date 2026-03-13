# UX Reviewer

The UX Reviewer agent audits the running application using Chrome DevTools. It is spawned by the Code Reviewer when the `start_app` step is enabled.

## Role

Visual and interaction auditing. The UX Reviewer connects to the running application via Chrome DevTools MCP and evaluates the user experience -- layout, responsiveness, accessibility, visual consistency, and interaction behavior.

## Access

- **File system**: Read-only
- **Web search**: No
- **File modification**: No
- **Spawn**: No
- **Chrome DevTools MCP**: Yes

## Key Behaviors

- Connects to the running application at the configured port
- Takes screenshots and evaluates visual layout
- Checks responsive behavior across viewport sizes
- Audits accessibility (contrast, labels, keyboard navigation)
- Verifies interaction flows work as expected
- Reports visual regressions or UX issues

## Where It Fits

```
implement > checks > code_review > [ux_reviewer]
```

The UX Reviewer is not a top-level pipeline step. It is spawned by the Code Reviewer as one of its 5 parallel sub-reviewers. It only activates when:

1. `start_app` is included in the `steps` input, AND
2. `code_review` is included in the `steps` input

The application must be running for the UX Reviewer to function. The `start_app` step launches the application before the implementation loop begins, and it remains running throughout.

## Prerequisites

- The application must be startable with the configured `start_app_command`
- The application must be accessible at `localhost` on the configured `app_port`
- Chrome DevTools MCP must be available in the Reliant environment

## Configuration

The UX Reviewer activates when both `start_app` and `code_review` are in the `steps` input:

```yaml
steps: [plan, implement, start_app, code_review]
start_app_command: npm run dev
app_port: 5173
```
