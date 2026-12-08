# CertifiKation result handoff — proposed integration

**Status:** design draft, 2026-12-08. No implemented sender, receiver, endpoint, schema, authentication or synchronization is claimed. This document does not modify `inkui.result/1.0` or establish a CertifiKation-owned contract.

## Source vs registry authority

Inkui produces an examination result and preserves the exact attempt, scoring context and review history locally. In connected deployments, CertifiKation receives authorized results from Inkui and other sources, verifies them, and owns their accepted official registry records. A registry acceptance is not in itself a mastery decision or certificate. In standalone deployments, the local result is usable without the registry; optional export must be explicit.

The existing private `inkui.result/1.0` has exam/attempt digests, `result_digest`, item/objective references, grading status, score, pending counts and feedback. It does not provide a verified subject, tenant, issuer, external competency mapping, transmission consent or signature. Completion means grading finished, not release, acceptance or certification. The browser candidate projection is not a complete evidence export. No existing result file should be uploaded blindly.

## Proposed exchange information (not a normative wire format)

| Information | Origin and requirement |
|---|---|
| Producer namespace and source result ID/revision | Future adapter/host must supply stable identity; do not substitute a mutable label |
| Native source format and digest | Preserve `inkui.result/1.0`, `result_digest`, exam and attempt references; other sources keep their own formats |
| Subject and organizational scope | Resolve through authorized host identity; never infer from attempt digest or name |
| Issuer and assessment method | Authenticated producer/issuer, instrument/version, administration context |
| Objective/competency references | Preserve local objectives and explicit versioned mappings if available; unknown mappings stay unknown |
| Outcomes and criteria | Preserve units, scale, rubric and null/pending state; other sources may be qualitative |
| Review and release | Distinguish grading completion, authorized release and human reviewer authority |
| Evidence and provenance | Minimal permitted references, source version and digests; no automatic answer-key or raw-response disclosure |
| Correction lineage | Explicit supersession or withdrawal; retain original producer attribution and previous registry decisions |
| Authorization and retention | Host/receiver policy, purpose, subject access, consent or other applicable lawful basis, retention rules |

The receiver owns its future contract and acceptance rules. Agree with CertifiKation on the canonical envelope, schema version, supported methods, error semantics and trust model before writing an adapter. No endpoint name or credential is assumed.

## Target lifecycle

1. Inkui grades and, where applicable, completes human review. Provisional results have null total and are not final grades.
2. The authorized host identifies the subject, scope, producer and permission to disclose. Release and export permission are distinct checks.
3. An adapter constructs the minimum allowed envelope and validates the agreed receiving contract. Candidate or demo records must never enter official records as real assessments.
4. CertifiKation validates source, identity, authorization, provenance and content; it may accept, reject or quarantine. Return a stable registry receipt and status under the agreed protocol.
5. On retry, reuse the same scoped idempotency identity for the same content; reject conflicting payloads. A corrected source result is a new linked revision, not a silent overwrite.
6. Registry policy may combine multiple results and other evidence before authorized validation or certification. EkoH/Kristal projections follow their own admission and disclosure rules.

Local grading must not fail merely because a future registry is unavailable. An unsent or rejected result remains locally available but must not be labeled registered. A future durable outbox/receipt mechanism must be tested; no outbox exists in this version.

## Qualification gates

- Standalone works without any network call or registry account; existing source digests and score semantics remain unchanged.
- A synthetic released result crosses an agreed contract into a disposable receiver; replay does not duplicate a record and conflicting replay is rejected.
- Unauthorized subject/tenant, missing mapping, provisional result, demo scope, correction and revocation are handled explicitly; no implicit certification.
- External numeric and qualitative sources can be accepted without an Inkui-specific dependency or required certification path.
- Candidate view, private grading evidence and registry export remain distinct; no real learner identity in fixtures.
- Verify both repositories and their integration against pinned revisions before claiming production readiness.

---
Source repository reference: `docs/09_CERTIFIKATION_HANDOFF.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
