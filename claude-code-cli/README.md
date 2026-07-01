# Claude Code CLI Configuration

Clone this repo into `~/.claude` and Claude Code picks up the skills automatically.

## What this gives you

9 skills covering the programming lifecycle:

| Phase | Skills |
|-------|--------|
| Entry | `read-jira-ticket`, `discovery-interview` |
| Mid-flow | `create-branch`, `tdd-bugfix`, `parallel-refactor` |
| End-flow | `multi-review`, `review-codex`, `commit-and-raise-pr-test`, `end-of-day` |

- One-line catalog: [`skills/README.md`](skills/README.md)
- Practical workflow guide with examples: [`skills/USING.md`](skills/USING.md)

## Setup

### 1. Install Claude Code

Skip if already installed.

- **Mac:** `brew install --cask claude-code`
- **Windows:** download from [claude.com/claude-code](https://claude.com/claude-code)
- **Linux:** see [claude.com/claude-code/install](https://claude.com/claude-code/install)

### 2. Clone this repo into ~/.claude

First-time setup — clones the whole repo as your `~/.claude` directory:



If `~/.claude` already exists with your personal settings, clone elsewhere and copy/symlink `skills/` instead.

### 3. Install the superpowers companion plugin

Most of these skills hand off to `superpowers` for plan generation and discipline enforcement (TDD, verification gates). Inside Claude Code:

```
/plugin marketplace add claude-plugins-official
/plugin install superpowers
```

Without superpowers the flow still works, but the discipline gates won't fire automatically. See [`skills/USING.md`](skills/USING.md#companion-plugins) for which skills depend on what.

### 4. Configure MCP servers (per use case)

| MCP | Needed for | Setup |
|-----|-----------|-------|
| Atlassian | `read-jira-ticket` | Enable Atlassian connector in Claude (auto-configured) |
| Codex | `review-codex`, `multi-review` | `claude mcp add codex -s user -- codex -c model_reasoning_effort="high" mcp-server` |
| GitHub CLI (`gh`) | `commit-and-raise-pr-test` | `winget install GitHub.cli` (Windows), `brew install gh` (Mac), then `gh auth login` |

### 5. Try it out

In any project folder, ask Claude something like:

- *"Let's work on TSD-456"* → triggers `read-jira-ticket`
- *"I want to build a small tool that..."* → triggers `discovery-interview`
- *"Review this PR thoroughly"* → triggers `multi-review`

Or invoke explicitly: `/discovery-interview`, `/multi-review`, etc. See [`skills/USING.md`](skills/USING.md) for full workflows.

## What's NOT Tracked

Machine-specific files are gitignored: backups, settings, sessions, caches, history, and telemetry. Only the `skills/`, `plugins/`, and `agents/` directories are shared.

## Adding a New Skill

1. Create `skills/your-skill/SKILL.md` with YAML frontmatter (`name` + `description`)
2. Test locally — invoke via `/your-skill`
3. Open a PR; teammates pull to get your new skill

See [`skills/README.md`](skills/README.md) for the SKILL.md format reference.
