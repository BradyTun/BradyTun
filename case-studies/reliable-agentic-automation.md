# Engineering case study 02 — Reliable, lightweight agentic automation

**Role:** Senior Software Engineer · **Domain:** AI-powered business workflow automation · **Scope:** Sanitized engineering case study

> Designing agentic systems for useful outputs, predictable operating costs and practical human intervention, rather than maximizing autonomy at any cost.

This case study describes my engineering experience at a conceptual level. It contains no employer source code, client information, internal prompts, proprietary business logic or confidential performance metrics. The diagrams illustrate general engineering patterns, not an exact implementation.

## 01 / The problem

Business research and lead discovery involve variable inputs, changing web interfaces and inconsistent source data. A conventional fixed workflow may fail when the environment changes, while an unrestricted AI agent can introduce unnecessary token consumption, unpredictable output and operational complexity.

I was entrusted with end-to-end ownership of an agentic automation project, including the automation workflows, centralized management dashboard, optimization and integration with downstream services maintained by other developers.

My goal was to make automation useful and resource-efficient while preserving human oversight when autonomous execution was inappropriate.

## 02 / System architecture

I kept the agents and dashboard lightweight and stateless, with interactive streaming limited to brief periods when authorized human assistance was necessary.

The following reference diagram abstracts the major responsibilities. It does not specify the original infrastructure, vendors, interfaces or implementation.

```mermaid
flowchart TD
    I[Authorized research task] --> A[Agent execution]
    A --> M[Model and context selection]
    M --> A
    A --> V[Structured result validation]
    V --> D[Downstream integration]
    V --> E[Failure or exception]
    E --> H[Human review when appropriate]
    H --> A
    O[Management dashboard] -.-> A
    O -.-> E
```

### Architectural decisions

| Decision | Reasoning | Trade-off |
| --- | --- | --- |
| Stateless application services | Avoid unnecessary process-local state and simplify execution lifecycle | Durable state must be managed explicitly where required |
| Centralized management interface | Give operators a consistent view of workflows and exceptions | Dashboard capabilities must remain aligned with agent contracts |
| On-demand interactive streaming | Avoid maintaining expensive interactive sessions throughout routine execution | Session lifecycle and operator handoff need careful handling |
| Structured outputs | Make results easier for downstream software to consume | Schema constraints do not establish factual correctness |
| Integration boundaries | Let other developers consume results without coupling their services to internal agent logic | Contracts and failure behavior must be coordinated |

## 03 / Agent optimization

I treated agent optimization as an engineering problem with three competing objectives: accuracy, output quality and operating cost.

| Technique | Objective |
| --- | --- |
| Prompt optimization | Clarify task boundaries and reduce ambiguous behavior |
| Model routing | Match model capability to task requirements rather than defaulting to the most expensive option |
| Context optimization | Retain relevant information while removing unnecessary context |
| Structured outputs | Improve consistency and compatibility with downstream workflows |
| Retry strategies | Handle recoverable failures without treating indefinite retries as reliability |
| Iterative feedback | Refine instructions based on observed agent behavior and failure patterns |

These techniques are complementary. A cheaper model is not necessarily cheaper overall if it creates more retries or manual correction. Similarly, minimizing tokens is counterproductive if it removes context necessary for a correct result.

My work involved iterative instruction refinement and feedback, not a claim of model-weight fine-tuning or reinforcement learning.

## 04 / Human-in-the-loop operation

A fully autonomous system is not always the correct design. Some situations require human judgment, authorization or interaction.

I implemented a manual fallback that allowed operators to interact with the relevant browser session during exceptional situations, rather than continuously streaming every automated session. This separated routine automation from exceptional human intervention.

In a general reference design, access restrictions should be respected, automated execution should stop when authorization is unclear, and human review should occur only when permitted. Human assistance is an operational boundary, not a mechanism for ignoring access controls.

## 05 / Engineering quality and evaluation

The relevant question is not simply whether an agent produces an answer. It is whether the result is correct, usable and economically justified.

A practical evaluation framework for this type of system is:

| Metric | What it establishes |
| --- | --- |
| Task completion rate | Whether workflows reach their intended outcome |
| Validated result accuracy | Whether outputs agree with trusted evidence |
| Structured output validity | Whether results conform to the expected contract |
| Cost per accepted result | Whether model usage and retries are economically efficient |
| Manual intervention rate | How frequently human assistance is needed |
| End-to-end latency | How long it takes to obtain a usable result |

These are proposed evaluation dimensions, not published measurements from my former employer. I do not disclose proprietary baselines or invent improvement percentages.

## 06 / Outcomes and lessons

The project strengthened my experience in owning agentic systems end to end, refining agent behavior, maintaining lightweight services and integrating AI-generated data into broader software workflows.

The central lessons were:

- Agent reliability depends on the entire workflow, not only the model.
- Output validity and factual accuracy are separate concerns.
- Human intervention can be a deliberate engineering choice.
- Efficiency should be evaluated per useful outcome, not merely per token.
- Clear integration boundaries help AI components become useful parts of conventional software systems.

### Further engineering opportunities

For a similar system, I would prioritize a reproducible evaluation dataset, regression tests for agent behavior, explicit retry budgets, cost tracking and structured failure classification.

---

[Back to profile](../README.md)
