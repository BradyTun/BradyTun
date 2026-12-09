# 04 / Let's Tech Project Planning App — Modeling a multi-role workflow

**Scope:** Public application · [Source repository](https://github.com/BradyTun/Let-s-Tech-Project-Planning-App)

## Problem

A hackathon is more than a task board. Organizers need to coordinate sprints, participants, industry partners, requirements, team formation and shared documents. The challenge is to make these workflows coherent while keeping responsibilities and data ownership explicit.

## Domain architecture

```mermaid
flowchart TD
    P[Program] --> E[Epics]
    E --> S[Sprints]
    S --> T[Tasks]
    P --> H[Shared stakeholders]
    P --> D[Shared documents]
    P --> C[Participants and teams]
    T -.-> H
    H --> R[Partner requirements]
    C -.-> R
```

The Flask application exposes organizer, stakeholder and participant workflows, with database migrations, Docker configuration, a health endpoint and a versioned API documented through OpenAPI.

## Key engineering decisions

| Decision | Rationale |
| --- | --- |
| Program-wide stakeholder records | Multiple workstreams can reference the same partner without duplicating records |
| Epic-scoped tasks and sprints | Preserve clear work ownership and deletion boundaries |
| Explicit participant states | Represent selection as a lifecycle rather than a single Boolean |
| Separate role-specific surfaces | Keep user journeys aligned with responsibilities |
| Transactional email notifications | Support assignment, escalation and selection workflows |

A notable domain-model change moved stakeholders from epic ownership to program-wide ownership. Removing an epic should remove its own work tree while retaining shared partner records. This illustrates why lifecycle and ownership rules matter more than simply adding CRUD endpoints.

## Quality and limitations

The [user guide and API workflows](https://github.com/BradyTun/Let-s-Tech-Project-Planning-App) document the application's roles, setup and behavior. The current documentation describes email OTP for organizers and participants, but email-only access for stakeholders; stronger stakeholder identity verification and authorization testing should precede sensitive production use.

Further work would include deletion-invariant regression tests, role-boundary integration tests and a workflow audit for notification delivery and failure recovery. No usage or uptime metrics are claimed.

[Back to profile](../README.md)
