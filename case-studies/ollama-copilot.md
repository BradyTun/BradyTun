# 03 / Ollama Copilot — A local-first LLM workspace

**Scope:** Public full-stack application · [Source repository](https://github.com/BradyTun/Ollama-Copilot)

## Problem

A local model runtime is useful on its own, but a productive conversational workspace also needs streaming feedback, conversation continuity, configurable personas and readable model output. The project brings these capabilities together without requiring a separate cloud database.

## Architecture

```mermaid
flowchart LR
    B[Browser workspace] --> E[Express API]
    E --> O[Ollama runtime]
    O -->|NDJSON stream| E
    E -->|Incremental response| B
    E --> S[Sequelize persistence]
    S --> D[(SQLite)]
```

The frontend uses browser-native JavaScript, Tailwind CSS, Marked, DOMPurify and Highlight.js. Express provides model discovery, streaming and persistence endpoints; Sequelize manages settings, conversations and messages in SQLite.

## Engineering decisions

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Local model runtime | Local experimentation and control over model selection | Hardware resources constrain throughput |
| Streaming responses | Users see output before generation completes | Partial Markdown and interrupted streams require care |
| Backend proxy | Centralizes communication with the model runtime | Upstream endpoint access should be restricted for shared deployments |
| SQLite snapshots | Simple persistence without another database service | Rewriting snapshots is less suitable for concurrent, large histories |
| Sanitized Markdown | Rich readable output with a smaller HTML injection surface | Sanitization and rendering need regression coverage |

## Implementation and evidence

The [repository README](https://github.com/BradyTun/Ollama-Copilot/blob/master/README.md) documents the architecture, model discovery, streaming sequence, persistence transactions, data model and local setup. The application supports conversation management, persona customization and syntax-highlighted responses.

## Further engineering work

For a shared deployment, I would prioritize authentication, outbound endpoint allowlisting, incremental message writes, cancellation and retry handling, and load tests for concurrent streams. Local-first does not automatically mean secure or suitable for multi-user operation.

This is a public engineering project, not a claim of a deployed enterprise service or independently measured performance.

[Back to profile](../README.md)
