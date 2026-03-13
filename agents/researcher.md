# Researcher

The Researcher agent gathers context, constraints, and relevant information before planning begins. It is the first agent in the pipeline when the `research` step is enabled.

## Role

Comprehensive, read-only investigation of the codebase and external resources. The Researcher explores file structures, reads source code, searches documentation, and identifies patterns that inform the planning phase.

## Access

- **File system**: Read-only
- **Web search**: Yes
- **File modification**: No
- **Spawn**: No

## Key Behaviors

- Explores the codebase structure to understand architecture and conventions
- Reads relevant source files to understand existing patterns
- Searches the web for documentation, API references, and prior art
- Identifies constraints, dependencies, and integration points
- Produces a structured findings report

## Where It Fits

```
[research] > plan > criticize > revise
```

The Researcher runs in a forked thread within the planning sub-workflow. Its findings are saved as a message visible to the Planner, but the Researcher's full conversation is discarded after the fork completes -- only its summary persists.

When the `research` step is disabled (the default), the Planner can still spawn Researcher agents on its own to investigate specific questions. The step toggle controls whether a dedicated, top-level research phase runs before planning begins.

## Output

A structured report covering:

- Codebase structure and relevant files
- Existing patterns and conventions
- External documentation or references
- Constraints and considerations for planning

## Configuration

The Researcher is enabled by including `research` in the `steps` input:

```yaml
steps: [research, plan, implement, code_review]
```
