---
name: analytical
description: Use at the start of a task to turn it into an implementable brief or spec — when given a Jira ticket key/URL to work from, OR a vague idea / feature request / problem without clear acceptance criteria. Trigger phrases — "analytical", "work on TSD-123", a Jira URL, "I want to build…", "/analytical".
argument-hint: "[Jira key | URL | idea]"
---

# Analytical

Turn an incoming task into something implementable. Two paths — pick one:

1. **Read a Jira ticket** — a ticket key or URL was given. Fetch the ticket +
   linked context + comments and return a structured brief. Follow
   `references/jira-ticket.md`.
2. **Discovery interview** — a vague idea or feature with no clear acceptance
   criteria. Run a structured interview to produce a spec. Follow
   `references/discovery-interview.md` (uses `references/category-questions.md`
   and `references/spec-template.md`).

Present these two options and let the user pick (pre-select the obvious one from
context — a Jira key → option 1, a free-form idea → option 2 — but confirm).

**Output artifact:** a brief (path 1) or a spec file (path 2), handed to the
Developer skill.
