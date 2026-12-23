# Inkuisite · Inkui

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** An explicit import of teacher-reviewed Orgo observations now supports draft rubric review, without automatic grading.
>
> **Version/scope: ** 0.1.0 (executable local workshop). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**Design competency examinations. Assess demonstrated performance. Produce traceable results.**

Inkuisite is an independent competency examination tool within the kOA Digital Ecosystem. Originally designed for Ekole, it is intended for future UCKK integration and standalone use. `inkui` is its short name and command.

**Current software:** 0.1.0 — executable local workshop. This wiki describes the architecture alignment dated December 8, 2026, not a new software release.

## Purpose and scope

Inkuisite provides exam authoring, objective-based assembly, deterministic grading, rubric-based human review, feedback and traceable source results. It does not determine professional qualification, award certificates or infer mastery. The engine can work independently of other kOA services.

| Deployment context | Current position |
| --- | --- |
| Ekole | Original educational context; offline question-bank import implemented. Longitudinal learning-record handoff is planned. |
| UCKK | Future integration environment; host interface not yet agreed. |
| Standalone | Local engine, command-line interface, browser workshop and SQLite persistence implemented. Production standalone packaging remains future work. |
| CertifiKation | Intended authoritative registry for accepted connected assessment results, including non-Inkui sources. Result exchange is proposed, not implemented. |

```mermaid
flowchart TD
    EK[Ekole: original learning context] --> IN[Inkuisite: competency examination]
    UK[UCKK: future host] -.-> IN
    ST[Standalone operator] --> IN
    IN --> LR[Local results and examination evidence]
    IN -. authorized future handoff .-> CE[CertifiKation: accepted results]
    EX[Other assessment producers] -. results .-> CE
    CE -. validated assertions .-> KR[Kristal EkoH]
    KR -. authorized representation .-> EH[EkoH: competency and expertise profiles]
```

The diagram describes responsibilities and target relationships, not deployed connections. Standalone use does not require the registry. The source result is distinct from the accepted registry record, and neither a score nor registry acceptance is a mastery decision.

## Start exploring

| Page | What you will find |
| --- | --- |
| [Quick start](Quick-Start) | Launch the workshop and reproduce the synthetic examination. |
| [Architecture](Architecture) | Engine modules, examination workflow and invariants. |
| [kOA ecosystem alignment](kOA-Ecosystem-Alignment) | Authority boundaries, competency references and reconciliation with EkoH, Orgo and CertifiKation. |
| [Exam authoring](Exam-Authoring) | Draft banks, qualification, blueprints and feedback. |
| [Data contracts and grading](Data-Contracts-and-Grading) | Versioned formats, scoring and release semantics. |
| [Local operations and privacy](Local-Operations-and-Privacy) | Review, storage, backup and safe local use. |
| [Integrations](Integrations) | Implemented Ekole and SemantiK adapters and planned integrations. |
| [CertifiKation result handoff](CertifiKation-Result-Handoff) | Proposed multisource result acceptance, authorization and correction lifecycle. |
| [Multilingual architecture](Multilingual-Architecture) | Language-independent identity and grading; target realization architecture. |
| [Testing and validation](Testing-and-Validation) | Historical evidence, regression checks and limitations. |
| [Roadmap](Roadmap) | Ecosystem consolidation, examination qualification and future integrations. |

## Status and limitations

The engine requires Python 3.10+ and no external runtime dependencies for the core, CLI or local interface. The aligned snapshot contains 202 imported Ekole banks and 2,183 draft items. Its documented December regression run passed 46 tests. These checks do not establish pedagogical validity, production security or live interoperability. The server is a trusted loopback-only workshop, not a public or authenticated multi-user examination platform. No public license is implied; review distribution rights before public release.

This wiki is based on the aligned English source snapshot of December 8, 2026. Source repository documents and executable contracts remain the technical references; the wiki is a navigable documentation companion.
