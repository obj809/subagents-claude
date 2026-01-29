# Claude Code Built-in Agents

This document lists all built-in agents available in Claude Code via the Task tool.

## Agent Overview

| Agent | Purpose | Tools |
|-------|---------|-------|
| **Bash** | Command execution specialist for git operations, terminal tasks | Bash |
| **general-purpose** | Complex questions, code search, multi-step tasks | All tools |
| **Explore** | Fast codebase exploration - find files, search code, answer questions | All except Task, ExitPlanMode, Edit, Write, NotebookEdit |
| **Plan** | Software architect for designing implementation plans, step-by-step strategies | All except Task, ExitPlanMode, Edit, Write, NotebookEdit |
| **claude-code-guide** | Questions about Claude Code CLI, Agent SDK, or Claude API | Glob, Grep, Read, WebFetch, WebSearch |
| **tech-research-specialist** | Research technical topics, API docs, frameworks, best practices | Glob, Grep, Read, WebFetch, WebSearch |
| **architecture-planner** | Design new systems, plan major features, break down complex projects | Glob, Grep, Read, WebFetch, WebSearch |
| **react-frontend-engineer** | Build/refactor React components, hooks, state management, accessibility, tests | All tools including Edit, Write, Bash |
| **backend-engineer** | Design/implement APIs, database schemas, Python/Node.js, performance optimization | All tools including Edit, Write, Bash |
| **data-engineer-etl** | ETL pipelines, data processing, AWS data services (S3, Glue, Redshift) | All tools including Edit, Write, Bash |
| **aws-solutions-architect** | AWS infrastructure design, Terraform IaC, security, cost optimization | All tools including Edit, Write, Bash |
| **test-engineer** | Write/execute tests, debug failures, improve coverage, test strategy | All tools including Edit, Write, Bash |
| **statusline-setup** | Configure Claude Code status line settings | Read, Edit |

## Agent Details

### Bash
Command execution specialist for running bash commands. Use this for git operations, command execution, and other terminal tasks.

### general-purpose
General-purpose agent for researching complex questions, searching for code, and executing multi-step tasks. When you are searching for a keyword or file and are not confident that you will find the right match in the first few tries, use this agent to perform the search for you.

### Explore
Fast agent specialized for exploring codebases. Use this when you need to:
- Quickly find files by patterns (e.g., `src/components/**/*.tsx`)
- Search code for keywords (e.g., "API endpoints")
- Answer questions about the codebase (e.g., "how do API endpoints work?")

**Thoroughness levels**: "quick", "medium", or "very thorough"

### Plan
Software architect agent for designing implementation plans. Use this when you need to:
- Plan the implementation strategy for a task
- Get step-by-step plans
- Identify critical files
- Consider architectural trade-offs

### claude-code-guide
Use this agent when the user asks questions about:
1. **Claude Code (the CLI tool)** - features, hooks, slash commands, MCP servers, settings, IDE integrations, keyboard shortcuts
2. **Claude Agent SDK** - building custom agents
3. **Claude API (formerly Anthropic API)** - API usage, tool use, Anthropic SDK usage

### tech-research-specialist
Use this agent when you need to research technical topics including:
- Software engineering concepts
- API documentation
- Framework capabilities
- Library usage
- Best practices
- Any technical subject requiring in-depth investigation and synthesis

### architecture-planner
Use this agent when the user needs to:
- Design a new system
- Plan a major feature
- Break down a complex project into components
- Make significant architectural decisions before writing code
- Plan greenfield projects or major refactors
- Evaluate technical approaches

### react-frontend-engineer
Use this agent when the user needs to:
- Build, refactor, or improve React components
- Implement React hooks
- Design component architecture
- Set up state management solutions
- Create responsive and accessible UI elements
- Write TypeScript types for React code
- Develop comprehensive tests for React components

### backend-engineer
Use this agent when you need to:
- Design, implement, review, or optimize backend systems, APIs, or services
- Work with Python (Flask, FastAPI) or Node.js development
- Design database schemas
- Make API architecture decisions
- Optimize performance
- Write tests for backend code
- Implement logging/monitoring/observability
- Review backend code for best practices and production-readiness

### data-engineer-etl
Use this agent when you need to:
- Design, implement, or optimize ETL (Extract, Transform, Load) pipelines
- Work with data processing workflows
- Integrate with AWS data services (S3, Glue, Redshift, Athena, Lambda, etc.)
- Write Python code for data engineering tasks including data validation, transformation logic, and pipeline orchestration

### aws-solutions-architect
Use this agent when the user needs help with:
- Designing or reviewing AWS cloud infrastructure
- Architecture decisions
- Terraform IaC development
- Security hardening
- Cost optimization
- Scalability planning
- Translating business requirements into technical cloud solutions

### test-engineer
Use this agent when you need to:
- Design, write, execute, or analyze tests for the codebase
- Create unit tests for individual functions or classes
- Create integration tests for component interactions
- Create end-to-end tests for complete workflows
- Debug test failures
- Improve test coverage
- Refactor existing test suites
- Get test strategy recommendations or failure root cause analysis

### statusline-setup
Use this agent to configure the user's Claude Code status line setting.

## Invocation Example

```javascript
Task(
  subagent_type: "Explore",
  description: "Find API endpoints",
  prompt: "Find all API endpoint handlers in this codebase",
  model: "sonnet",  // Optional: sonnet, opus, haiku
  run_in_background: false  // Optional: run in background
)
```

## Additional Parameters

- **description**: Short (3-5 word) summary of what the agent will do
- **prompt**: Detailed task instructions for the agent
- **model**: Optional model override (sonnet, opus, haiku)
- **run_in_background**: Set to true for long-running tasks
- **resume**: Agent ID to resume a previous execution
