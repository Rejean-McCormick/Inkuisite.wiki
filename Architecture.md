# Architecture and responsibilities

## Purpose

Inkuisite (Inkui) is an independent competency examination tool. Its original design context is Ekole; the same engine is intended for future UCKK integration and standalone operation. Inkui designs exams, administers attempts, grades responses, records human review and produces traceable results and feedback. It is not a competency registry or certification authority.

## Authority boundaries

| Component | Authority |
|---|---|
| Inkuisite | Exam plans, item selection, bounded templates, private scoring rules, attempts, review, result generation and feedback |
| Ekole | Learning pathways, educational context, longitudinal learning records and pedagogical interpretation |
| UCKK | Future hosting/integration context; exact interface to be agreed |
| CertifiKation | Target authority for received and accepted assessment results in connected kOA deployments, validation and certification lifecycle; accepts multiple producers |
| EkoH | Catalogue resolution, competency and expertise profiles and admissibility |
| Orgo | Organizational roles, tasks and work evidence; not exam grading or automatic mastery |
| Kristal / Kristall | Knowledge, semantic identities, assertions and provenance; Kristal EkoH represents competency-related assertions and valuations |
| Authorized human | Qualification of items, rubric-based review, professional/pedagogical decisions within delegated authority |
| SemantiK Architect | Linguistic realization of explicitly supplied meaning |
| Moodle | External LMS execution, accounts, activities and gradebook through a future adapter |
| Media library | Media references and rights; no arbitrary copying by Inkui |

Inkui does not reorganize the 202 Kristals or equate a learning pathway with a Moodle course. An exam may span objectives from multiple courses or non-school competency frameworks.

## Deployment profiles

| Profile | Local responsibility | Integration target |
|---|---|---|
| Ekole | Exam execution, grading and evidence | Learning context in; authorized feedback/results out; accepted official results registered with CertifiKation when connected |
| UCKK | Same examination engine and invariants | Future host identity, authorization and workflow adapter; no assumed API |
| Standalone | Local exams, attempts, results and feedback, export under operator control | None required; optional future handoff |

The current 0.1.0 implementation is a local engine and workshop, with an Ekole import adapter. Host authentication and all result synchronization are future work. See [ecosystem alignment](kOA-Ecosystem-Alignment) and [handoff](CertifiKation-Result-Handoff).

## Examination workflow

1. Read a structured bank or create variants with a bounded template.
2. Preserve source references and original content; register imported items as drafts.
3. Define scoring, rubric, feedback and administration constraints.
4. Record a review and digest of the approved content.
5. Assemble objective quotas from approved items in the requested scope.
6. Freeze the private snapshot; create a candidate projection by allowlist.
7. Accept an attempt tied to that exact exam.
8. Grade deterministic types; leave remaining items pending human review.
9. Record review observations and release results under the chosen policy.
10. In a future connected deployment, submit the authorized result to CertifiKation; keep source and registry status distinct.

## Modules and reproducibility

`validation.py` is the authoritative executable validator. `exams.py` assembles and projects; `grading.py` grades; `generation.py` creates controlled variants and records review; `storage.py` retains attempts; adapters do not own external sources. Preserve seed, plan, bank and engine version. Selection uses SHA-256 ranking of stable JSON arrays; choices are scored by identifier, never display position.

## Invariants

- Drafts never become distributable automatically; `demo` approval is not `teaching` approval.
- Content edits invalidate approval; return to draft before revising.
- Source references carry explicitly scoped byte or canonical JSON digests.
- Incomplete results have `score = null` and `percentage = null`.
- `mastery_decision = not_inferred` remains constant. A score is not a qualification, diploma, school level, professional license or expertise weight.
- Candidate projections never copy the private object wholesale.
- Candidate SemantiK requests never authorize replacement by free-form generated prose.
- Standalone operation requires no remote registry. In connected operation, local production records and accepted registry records are not competing authorities.

## Linguistic realization

0.1.0 uses authored prompts and feedback from banks. SemantiK supports bounded communications, potentially multiple statements, lists or notices. It must not invent facts, distractors or scoring rules. Future communications distinguish instructions, choices, explanations and next steps, with every obligation explicitly grounded. The existing candidate adapter projects only grading status, not the complete meaning of feedback. See [multilingual architecture](Multilingual-Architecture).

---
Source repository reference: `docs/01_ARCHITECTURE.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
