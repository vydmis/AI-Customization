# Category Question Bank

Reference for the [discovery interview](discovery-interview.md) Phase 2. Pick categories based on project type. Ask 2-4 questions per relevant category.

## A. Problem & Goals (always relevant)

- What's the current pain point? How is it solved today?
- What does success look like? How will you measure it?
- Who are the stakeholders beyond end users?
- What happens if this doesn't get built?

**Gap signals:** User describes a solution instead of a problem; can't articulate what success looks like.

## B. User Experience & Journey

- Walk me through: user opens this for the first time. What do they see? What do they do?
- What's the ONE thing users MUST be able to do?
- What errors can happen? What should users see when things go wrong?
- How technical are your users? (Power users vs. novices)

**Gap signals:** Hasn't thought through the actual flow; describes features instead of journeys.

## C. Data & State

- What information needs to be stored? Temporarily or permanently?
- Where does data come from? Where does it go?
- Who owns the data? Privacy/compliance concerns?
- What happens to existing data if requirements change?

**Gap signals:** "Just a database" with no schema thinking; no clarity on read vs. write patterns.

## D. Technical Landscape

- What existing systems does this need to work with?
- Technology constraints? (Language, framework, platform)
- Deployment environment? (Cloud, on-prem, edge)
- Team's technical expertise?

**Gap signals:** Picks tech without understanding tradeoffs (e.g., "real-time with REST", "offline-first with web sockets only").

**Research triggers:** "I've heard X is good", "We use Y but not sure if...", obvious tech/requirement mismatch.

## E. Scale & Performance

- How many users/requests now vs. in 1-2 years?
- Acceptable response times?
- What happens during traffic spikes?
- Read-heavy, write-heavy, or balanced?

**Gap signals:** "Millions of users" with no thought on infrastructure implications.

## F. Integrations & Dependencies

- What external services does this talk to?
- APIs consumed? Created?
- Third-party dependencies? Fallback if they fail?
- Auth/authorization for integrations?

**Gap signals:** Assumes integrations are simple; no thought on rate limits, auth, failure modes.

## G. Security & Access Control

- Who can do what?
- Sensitive data? PII? Financial? Health?
- Compliance? (GDPR, HIPAA, SOC2)
- How do users authenticate?

**Gap signals:** "Just basic login" with no scoping of permissions or data sensitivity.

## H. Deployment & Operations

- How is this deployed? By whom?
- Monitoring/alerting?
- Update strategy? Rollbacks?
- Disaster recovery?

**Gap signals:** Hasn't thought about ops; assumes "it just runs".

## Project Type Priority

| Project type | High-priority categories |
|--------------|--------------------------|
| Backend service/API | A, C, D, E, F, G, H |
| Frontend/Web app | A, B, C, D, G |
| CLI tool | A, B, D, F |
| Mobile app | A, B, C, D, F, G |
| Full-stack | All |
| Script/Automation | A, C, D, F, H |
| Library/SDK | A, D, F |
| Internal tool / low-stakes CRUD | A, B, C, D, G (light), H (light) |
