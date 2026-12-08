# Product roadmap

## Delivered in 0.1.0

Local engine; versioned bank, blueprint, attempt and result; real Ekole import; bounded generation; five item types; deterministic grading, human review, feedback, local UI, journal, contracts and tests.

## First priority: ecosystem consolidation

Confirm examination/result/recognition ownership with kOA, Konnaxion CertifiKation, EkoH, Orgo and Ekole. Reconcile conflicting wording and agree on a generic multisource result intake contract, identity and authorization model, explicit competency reference mapping, accepted result lifecycle and disclosure rules. Preserve all current schemas until an owner-approved version evolves. Repository publication is a separate decision. See [alignment](kOA-Ecosystem-Alignment) and [proposed handoff](CertifiKation-Result-Handoff).

## Ekole: qualify a real examination

Choose a course and its full assessment documents. Qualify items, scoring and administration conditions. Verify expected feedback on successful and incorrect responses, including cases requiring human review. Exit evidence: distributable exam, anonymized test attempts, reviewed grading decisions and source alignment. Software tests are not pedagogical qualification.

## Connected assessment results

After contract agreement, implement a thin producer adapter and a CertifiKation receiver independently. Test synthetic end-to-end transfer, replay, corrections, authorization, offline recovery, provisional/complete/release states and a non-Inkui producer. No mandatory network dependency in the engine. Align authorized Ekole learning feedback with the longitudinal record.

## UCKK and standalone product

Agree on UCKK host boundaries, identity, permissions, lifecycle and UI embedding without duplicating the engine. Expand standalone packaging and local persistence/export under operator control. If multi-user deployment is required, implement and qualify the security and retention layers first. Current workshop is not a production service.

## SemantiK and multilingual

Define semantic graphs for prompts, choices, diagnosis and remediation. Qualify `inkui-feedback-1` and constructions in SemantiK/GF; verify every obligation and invariant grading across languages. Realization cannot change scoring truth. See [multilingual architecture](Multilingual-Architecture) and [backlog](Multilingual-Development-Backlog).

## Kristal and competency references

Resolve exact states in the real adopted Framework; keep semantic identity separate from hosting links. Connect stage/year/cycle only as selection context, not automatic school-level assignment. Resolve external competency references with EkoH and preserve mapping provenance; never infer mastery from occupation, task or single score.

## Moodle and grading extensions

Choose Moodle version and test supported API/export, attempt correlation, idempotency and release sync; add accounts, roles, classes and visibility before multi-user use. Never expose private keys in candidate copies. Extend matching, ordering, units and mathematical expressions only with explicit answer semantics and scoring. Free-form analysis assistance must expose evidence, scope and abstention; model probability is not pedagogical truth.

---
Source repository reference: `docs/07_ROADMAP.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
