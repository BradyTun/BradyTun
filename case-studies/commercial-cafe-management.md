# 07 / Cafe management — Real-time ordering and offline-capable operations

**Scope:** Commercial product engineering · **Disclosure:** High-level description; client code, data and infrastructure details omitted.

## Context

A cafe needs more than a digital menu. Customer orders must reach staff, staff permissions must match operational responsibilities, and the product must remain usable in environments where connectivity is not always reliable.

The platform integrates QR-based customer ordering, POS workflows and administrative management, with a cloud-based interface and a Capacitor-based offline-capable application. It supports multilingual workflows and dynamic staff permissions.

## Conceptual architecture

```mermaid
flowchart LR
    C[QR customer ordering] --> A[Application services]
    P[POS staff interface] --> A
    M[Administration] --> A
    A --> D[(Operational data)]
    A --> W[Real-time order notifications]
    W --> P
    P -.-> L[Offline-capable application]
```

This diagram shows functional relationships, not the exact network topology or the offline synchronization protocol.

## Engineering decisions

| Concern | Approach and trade-off |
| --- | --- |
| Order visibility | WebSocket-based updates help staff see changes promptly; reconnects and missed messages must be handled explicitly. |
| Staff access | Dynamic role-based permissions align functionality with duties; server-side enforcement is essential. |
| Offline usability | Capacitor provides an application shell; offline support additionally requires deliberate local data and synchronization design. |
| Multilingual operations | Separate interface language from business data to support users with different language needs. |

## Further validation

Offline ordering introduces questions about duplicate submissions, stale prices, conflicting edits and reconciliation after reconnect. A production readiness review should exercise those scenarios, test authorization across roles and establish which operations remain available without a connection.

I do not claim a particular conflict-resolution algorithm, synchronization guarantee or commercial performance figure without supporting evidence.

[Back to profile](../README.md)
