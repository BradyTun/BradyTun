# 05 / Sage & Glow: Explainable deterministic recommendations

**Scope:** Educational demo presented to my students at Let's Tech Club · [Source repository](https://github.com/BradyTun/Skincare-Recommendation-System)

## Problem

I created this project as a teaching demonstration for my students at Let's Tech Club, not as a commercial skincare product. It illustrates how a full-stack application can separate deterministic business logic from its interface and data layers.

Recommendation systems need predictable behavior when user constraints are important. Rather than delegating the core selection process to a generative model, this project implements a deterministic rule engine with explicit exclusions, explainable scoring and a constrained result.

The skincare domain is a demonstration context for software design, not a claim of clinical validity. The supplied product catalog is fictional.

## Architecture

```mermaid
flowchart TD
    Q[Seven-step survey] --> V[Shared Zod validation]
    V --> M[Select restrictive mode]
    M --> F[Hard exclusions]
    F --> S[Score eligible items]
    S --> R[Assemble constrained routine]
    R --> X[Reasons and cautions]
    X --> G[Guest result]
    X --> A[Verified account save]
    A --> P[(Immutable result snapshot)]
```

React and Express applications share TypeScript contracts. PostgreSQL and Drizzle support persisted accounts and results. The recommendation engine is isolated from HTTP and database concerns, and guest evaluations are stateless at the API layer.

## Engineering decisions

| Decision | Why it matters |
| --- | --- |
| Hard exclusions before scoring | A high score cannot override an exclusion |
| Pure deterministic logic | Identical inputs and catalog versions should yield repeatable decisions |
| Shared contracts | Reduce divergence between frontend validation and backend interpretation |
| Server-side recomputation before save | Avoid treating a client-provided result as authoritative |
| Immutable snapshots | Preserve the result that was generated at the time of saving |
| Opaque sessions, Argon2id and CSRF controls | Make identity and session protection explicit application concerns |

## Testing strategy

The [project documentation](https://github.com/BradyTun/Skincare-Recommendation-System) describes tests covering emergency stops, restrictive modes, ingredient exclusions, determinism and the single-treatment invariant. It provides typecheck, test and build commands. These are documented capabilities; the case study does not claim an independent execution of the suite.

## Lessons and next steps

Not every intelligent feature needs an LLM. Determinism, explicit constraints and traceable reasons are often better fits for bounded decision problems.

Before any real-world launch, replace demo data with verified product information, obtain appropriate domain review, validate security configuration and expand edge-case tests. The software is educational, not medical advice.

[Back to profile](../README.md)
