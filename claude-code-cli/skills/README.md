# Shared Claude Code Skills

Custom skills for the team. Each skill is a subfolder with a `SKILL.md` file.

**Looking for how to use these in practice?** See [`USING.md`](USING.md) for workflow examples, skill chains, and common pitfalls. This file is the technical reference (format + inventory).

## Structure

```
skills/
├── my-skill/
│   ├── SKILL.md          # Required — frontmatter + instructions
│   ├── reference.md      # Optional — detailed docs
│   ├── examples.md       # Optional — usage examples
│   └── scripts/          # Optional — helper scripts
└── another-skill/
    └── SKILL.md
```

## SKILL.md format

```yaml
---
name: skill-name
description: What this skill does and when to use it
---

Instructions for Claude go here in markdown...
```

## Key frontmatter fields

| Field | Description |
|---|---|
| `name` | Display name (defaults to folder name) |
| `description` | When Claude should use this skill |
| `user-invocable` | Set `false` to hide from /menu (Claude-only) |
| `disable-model-invocation` | Set `true` to prevent auto-triggering |
| `allowed-tools` | Restrict which tools Claude can use |
| `argument-hint` | Hint for slash command autocomplete |

## Usage

Invoke with `/skill-name` or let Claude auto-trigger based on the description.

## Skill inventory

Four lifecycle skills. The first three are menu-driven routers that fold in the
old flat skills; each `SKILL.md` presents its paths and routes internally.

| Skill | Purpose | Stage |
|-------|---------|-------|
| `analytical` | Jira ticket → brief, or vague idea → spec (menu). | Entry |
| `developer` | Create branch / TDD bugfix / parallel refactor (menu). | Build |
| `code-review-triad` | Lean 3-engine review (Codex + quality + security), profiles, P0 verify. | Review |
| `finish-work-day` | EOD commit + push backstop. | Wrap-up |

## Companion: superpowers plugin

These skills are designed to work alongside the `superpowers` plugin (`claude-plugins-official/superpowers`). In particular:

- **`analytical` (discovery interview path) Phase 7** hands off to `superpowers:writing-plans` for plan generation.
- **General feature implementation** uses `superpowers:subagent-driven-development` or `superpowers:executing-plans` — none of the skills in this repo implement features directly (the `developer` skill covers only its TDD bugfix path for bugs and its parallel refactor path for refactors).
- **Discipline enforcement** (TDD, verification-before-completion) is provided by superpowers.

If superpowers is not installed, the flow still works but the discipline gates won't fire automatically. Install via `/plugin marketplace add claude-plugins-official` then `/plugin install superpowers`.
