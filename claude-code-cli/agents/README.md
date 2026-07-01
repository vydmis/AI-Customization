# Shared Claude Code Subagents

Custom subagents for the team. Each agent is a single `.md` file with YAML frontmatter.

## Structure

```
agents/
├── code-reviewer.md
├── debugger.md
└── my-agent.md
```

## Agent file format

```yaml
---
name: agent-name
description: When Claude should delegate to this agent
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a [role]. Instructions for the agent go here...
```

## Frontmatter fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Identifier (kebab-case) |
| `description` | Yes | Tells Claude when to delegate |
| `tools` | No | Allowed tools (inherits all if omitted) |
| `disallowedTools` | No | Tools to explicitly deny |
| `model` | No | `sonnet`, `opus`, `haiku`, or `inherit` |
| `maxTurns` | No | Max agentic turns before stopping |
| `permissionMode` | No | `default`, `acceptEdits`, `plan`, etc. |
| `skills` | No | Skills to preload into agent context |
| `mcpServers` | No | MCP servers available to the agent |
| `hooks` | No | Lifecycle hooks scoped to this agent |
| `memory` | No | Persistent memory: `user`, `project`, or `local` |

## Usage

Claude auto-delegates based on the `description`, or you can request explicitly (e.g. "use the code-reviewer agent").
Use `/agents` in Claude Code to create, list, or manage agents interactively.
