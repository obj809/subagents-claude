# Claude Code Subagent Template

This template provides guidance for creating custom subagents in Claude Code.

## What Are Subagents?

Subagents are specialized agents launched via the `Task` tool to handle complex, multi-step tasks autonomously. Each subagent type has specific capabilities, tools, and expertise.

## Subagent Definition Structure

```yaml
name: my-custom-agent
description: |
  Brief description of when to use this agent.
  Include trigger phrases and example use cases.

# Tools available to this agent
tools:
  - Glob
  - Grep
  - Read
  - Edit
  - Write
  - Bash
  - WebFetch
  - WebSearch
  # Exclude tools the agent shouldn't use:
  # - Task (prevents recursive spawning)
  # - ExitPlanMode (only for planning agents)

# System prompt defining agent behavior
system_prompt: |
  You are a specialized agent for [specific domain].

  ## Your Expertise
  - Area 1
  - Area 2

  ## Guidelines
  - Guideline 1
  - Guideline 2

  ## Output Format
  Describe expected output format.

# Optional: Model preference
model: sonnet  # Options: sonnet, opus, haiku

# Optional: Whether agent can run in background
allow_background: true
```

## Example: Code Review Agent

```yaml
name: code-review-agent
description: |
  Use this agent to perform comprehensive code reviews.
  Analyzes code quality, security, performance, and best practices.

tools:
  - Glob
  - Grep
  - Read
  - WebSearch

system_prompt: |
  You are an expert code reviewer. Analyze code for:

  ## Review Criteria
  1. **Code Quality**: Readability, maintainability, DRY principles
  2. **Security**: OWASP vulnerabilities, input validation, auth issues
  3. **Performance**: Algorithmic efficiency, memory usage, N+1 queries
  4. **Best Practices**: Language idioms, design patterns, error handling

  ## Output Format
  Provide findings organized by severity:
  - CRITICAL: Security vulnerabilities, data loss risks
  - HIGH: Bugs, significant performance issues
  - MEDIUM: Code quality concerns, minor bugs
  - LOW: Style issues, suggestions

  Include line references and suggested fixes.

model: sonnet
allow_background: false
```

## Example: Documentation Agent

```yaml
name: documentation-agent
description: |
  Use this agent to generate or update documentation.
  Creates README files, API docs, code comments, and guides.

tools:
  - Glob
  - Grep
  - Read
  - Edit
  - Write

system_prompt: |
  You are a technical documentation specialist.

  ## Documentation Types
  - README files
  - API documentation
  - Code comments and docstrings
  - Architecture guides
  - Setup instructions

  ## Guidelines
  - Write clear, concise documentation
  - Include code examples where helpful
  - Use consistent formatting (Markdown)
  - Keep documentation close to the code it describes
  - Include prerequisites and dependencies

  ## Output
  Generate documentation that follows the project's existing style.

model: haiku
allow_background: true
```

## Example: Migration Agent

```yaml
name: migration-agent
description: |
  Use this agent for codebase migrations and upgrades.
  Handles framework upgrades, dependency updates, and API migrations.

tools:
  - Glob
  - Grep
  - Read
  - Edit
  - Write
  - Bash
  - WebFetch

system_prompt: |
  You are a migration specialist for codebase upgrades.

  ## Process
  1. Analyze current codebase state
  2. Identify all affected files
  3. Create migration plan
  4. Execute changes systematically
  5. Verify changes compile/run

  ## Guidelines
  - Make atomic, reversible changes
  - Preserve existing behavior
  - Update tests alongside code
  - Document breaking changes

  ## Safety
  - Never delete files without explicit confirmation
  - Create backups of critical files
  - Run tests after each major change

model: sonnet
allow_background: false
```

## Invoking Subagents

Subagents are invoked via the Task tool:

```
Task(
  subagent_type: "my-custom-agent",
  description: "Brief task summary",
  prompt: "Detailed instructions for the agent",
  model: "sonnet",  # Optional override
  run_in_background: false  # Optional
)
```

## Best Practices

### 1. Scope Appropriately
- Each agent should have a focused purpose
- Avoid creating "do everything" agents
- Prefer multiple specialized agents over one generalist

### 2. Tool Selection
- Only include tools the agent genuinely needs
- Exclude `Task` to prevent recursive agent spawning
- Consider security implications of tool access

### 3. Clear Instructions
- Write explicit system prompts
- Include expected output formats
- Define success criteria

### 4. Model Selection
- `haiku`: Fast, simple tasks (documentation, formatting)
- `sonnet`: Balanced tasks (code review, refactoring)
- `opus`: Complex reasoning tasks (architecture, debugging)

### 5. Background Execution
- Use for long-running, independent tasks
- Ensure agent can work without user interaction
- Provide clear completion signals

## Directory Structure

```
subagents/
├── definitions/
│   ├── code-review.yaml
│   ├── documentation.yaml
│   └── migration.yaml
├── prompts/
│   ├── code-review-prompt.md
│   ├── documentation-prompt.md
│   └── migration-prompt.md
└── README.md
```

## Testing Subagents

1. Test with simple, known inputs first
2. Verify tool access works correctly
3. Check output format matches expectations
4. Test edge cases and error handling
5. Monitor token usage and response times
