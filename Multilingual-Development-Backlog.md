# Inkuisite — multilingual code and integration backlog

**Development register separate from the target architecture.** Original source: partial kOA documentation export of 2026-11-30 UTC. These are documentary findings, not an exhaustive executable audit; code inspection and tests must confirm adaptations. Paths identify input documents, not alleged broken code.

| ID | Priority | Status | Work |
|---|---|---|---|
| ML-INKUISITE-01 | P1 | Verify / adapt | Check exam, response, feedback schemas and future Moodle adapters; grading must not depend on a localized string |
| ML-INKUISITE-02 | P1 | Verify | Map language consumption surfaces and language/ID/revision fields; reuse owner contracts and diK adapter for concepts without artificial dependency |
| ML-INKUISITE-03 | P1 | Qualify | Test invariant grading and identity across languages, no answer leakage, no unvalidated translation |

## Completion conditions

1. Inspect actual implementation, tests and owner schemas; identify paths, functions and existing conformance. For content/spec repositories, update upstream metadata and tools rather than inventing local code.
2. If a contract must evolve, prepare the owner revision and fixtures; never implicitly change pins, locks, authorization, publication or identity.
3. Implement confirmed gaps only; test supported profiles and at least one out-of-profile language where extensible. Do not claim 80 grammatically validated languages.
4. Record evidence, versions, results and scope. Close work only after verification; no automatic release status.

Sources: `AGENTS.md`, `README.md`, `docs/ai/AI_CONTEXT.md`, `docs/ai/INDEX.md`, `docs/01_ARCHITECTURE.md`, `docs/02_CONTRACTS.md`. December documentation alignment does not close any multilingual task or translate the application UI.

---
Source repository reference: `docs/CODE_A_METTRE_A_JOUR_MULTILINGUE.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
