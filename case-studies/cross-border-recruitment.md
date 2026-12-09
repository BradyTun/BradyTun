# 09 / Sabai Job — Building a cross-border recruitment product

**Role:** Startup CTO, engineering and product · **Period:** November 2024 to January 2026 · [Public portfolio](https://kyawkokotun.com)

## Context

Sabai Job is a Bangkok-based recruitment marketplace connecting Myanmar workers with verified employment opportunities in Thailand. The product challenge is to make a high-trust cross-border employment journey understandable and practical for its intended audience.

I worked across product decisions, technical direction and full-stack delivery, balancing business requirements, usability and startup resource constraints.

## Product and system scope

The public portfolio identifies React, Django, PostgreSQL and Docker as the stack. At a high level, the product connects a job-seeker interface to recruitment application services and relational data.

```mermaid
flowchart LR
    U[Job seekers] --> F[Product interface]
    F --> B[Recruitment application]
    B --> D[(Marketplace data)]
    E[Employment opportunities] --> B
```

The diagram is conceptual; it does not disclose the actual data model or employer verification process.

## Engineering lessons

- Design around the user's employment journey rather than around internal database entities.
- Translate marketplace requirements into manageable, maintainable software workflows.
- Balance feature scope and technical complexity with the realities of a startup.
- Treat accuracy and trust as product requirements; the presence of a listing alone does not establish its validity.

## Outcome and scope limits

My public portfolio describes the delivery of a live marketplace product. I do not claim placement numbers, adoption figures, verification accuracy or current service availability without independent evidence.

[Back to profile](../README.md)
