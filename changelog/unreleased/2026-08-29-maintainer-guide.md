# Add a code-first maintainer guide

- **Date:** 2026-08-29
- **Type:** process
- **Scope:** `docs`

[中文版](2026-08-29-maintainer-guide.zh.md)

Added a bilingual maintainer guide for the Core, Server, and Web product path, and aligned the public architecture pages with the implemented data-ownership and LLM-outcome contracts.

## Details

- Documented package boundaries, runtime composition, durable and ephemeral data, Task and recovery flows, capability ownership, change-impact checks, and a prioritized maintenance risk register.
- Clarified that SQLite is authoritative for identity, authorization, and server control state while Trace remains the source used to reconstruct conversation context.
- Updated the LLM outcome documentation to the four-value `completed | aborted | retryable | fatal` protocol.
