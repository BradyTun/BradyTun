# 06 / Two e-commerce platforms — Rapid development with AI coding agents

**Scope:** Two public full-stack builds · **Reported development time:** Under one hour (author-reported; exact timing boundaries and whether measured separately or together have not been independently established).

This case study focuses on agentic software delivery: how to turn a complex product scope into a working implementation with explicit architecture, verifiable tasks and acceptance criteria. Speed is not a substitute for correctness, security or operational readiness.

## The two builds

| | YellowByte Commerce | E-commerce Platform |
| --- | --- | --- |
| Repository | [Source](https://github.com/BradyTun/e-commerce-Yellow-Byte) | [Source](https://github.com/BradyTun/E-commerce-Demo) |
| Scope | Single-vendor tech commerce MVP | Customer storefront, admin, order tracking and reporting |
| Data layer | PostgreSQL and Prisma | PostgreSQL and TypeORM |
| Checkout | Server-authoritative quote, transactional and idempotent ordering | Transactional checkout with server-side price and stock validation |
| Identity | Opaque sessions and account recovery | JWT authorization and one-time email reset links |
| Payments | Cash on delivery and manual wallet workflow | Online payment and refunds deferred |
| Verification | Project log reports 19 backend tests and live smoke checks | Project log reports 10 backend and 8 frontend tests plus live smoke checks |
| Deployment | Docker, CI and operational assets documented | Docker stack, migrations, health checks and deployment docs |

The test counts and acceptance results above come from repository logs, not a fresh execution by an independent reviewer.

## Delivery structure

Both repositories contain evidence of task-oriented development. The E-commerce Platform includes a dependency-aware implementation queue, decision records and agent instructions; YellowByte tracks feature-level acceptance criteria and implementation evidence.

```mermaid
flowchart LR
    R[Product requirements] --> D[Architecture and contracts]
    D --> Q[Dependency-aware tasks]
    Q --> A[AI-assisted implementation]
    A --> V[Tests and smoke checks]
    V --> H[Review and handoff]
    V -.->|Defects| Q
```

This diagram represents a practical interpretation of the documented workflow, not a recorded timeline of every agent action.

## Engineering beyond code generation

- Make product requirements and scope boundaries explicit.
- Define architecture and data contracts early enough to avoid incompatible work.
- Give agents stable tasks and clear completion criteria.
- Validate critical invariants such as authoritative pricing, transactional order creation and account permissions.
- Use migrations, seeded data and reproducible local infrastructure.
- Track unfinished production requirements rather than allowing a successful build to imply everything is ready.

## Evidence

- [YellowByte implementation progress](https://github.com/BradyTun/e-commerce-Yellow-Byte/blob/master/docs/PROGRESS.md): reports 19 tests, customer/admin smoke flows, builds and documented deployment assets.
- [E-commerce project status](https://github.com/BradyTun/E-commerce-Demo/blob/master/docs/PROJECT_STATUS.md): records 18 tests, migration and seed checks, smoke testing, and 30 OpenAPI paths responding through the proxy.
- [E-commerce decision records](https://github.com/BradyTun/E-commerce-Demo/blob/master/docs/DECISIONS.md): documents authorization, transactional checkout, reset-token handling, historical order snapshots and reporting decisions.

## Boundaries and lessons

These are substantial functional builds, not evidence that two payment-ready production stores were independently validated in an hour. Exact timing, prompt preparation, human review time, external deployment and production hardening should be measured separately in future experiments. Payment integration and security hardening remain deferred in the general E-commerce Platform.

The engineering advantage of coding agents is not simply typing code faster. It is the ability to compress implementation cycles while retaining human responsibility for architecture, requirements, correctness and release decisions.

[Back to profile](../README.md)
