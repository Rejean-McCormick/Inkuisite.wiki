# Integrations: implemented and planned

| Partner | Status in 0.1.0 |
|---|---|
| Ekole | Implemented offline bank import; longitudinal record handoff planned |
| UCKK | Future host/integration context; no implemented adapter |
| CertifiKation | Proposed multisource registry handoff; no implemented connector |
| EkoH / Kristal EkoH / Orgo | Semantic/evidence alignment proposed, no live calls |
| SemantiK | SDK adapter exists; candidate profile not released/qualified |
| Moodle | Future external LMS adapter |
| Standalone | Local engine, CLI, web workshop and SQLite implemented |

## Ekole

`inkui/adapters/ekole.py` reads the real `qc.learning-item-bank/1.0` from the supplied pack. It accepts a file, Kristal directory, repository root containing `kristals/`, or ZIP, without extracting archives or modifying sources. Workspace paths and digests are not semantic state identities; the importer does not validate the full Kristal Framework. Ekole is the original design context, not a runtime dependency. See [learning evidence](Ekole-and-Orgo-Evidence).

## UCKK and standalone

Use the same engine under future UCKK hosting and independent operation. Host interfaces, identity, authorization and release policies require agreement; do not assume UCKK endpoints or embed host-specific rules in the grading core. Local operation retains its results with no required remote services.

## CertifiKation, EkoH and Orgo

CertifiKation is the intended destination and authoritative registry for accepted connected assessment results, including other producers. Inkui creates the source result and retains examination evidence; it does not own certification decisions. EkoH resolves competency catalogue references and expertise admission. Orgo owns tasks and work evidence; completion is not an assessment result. Kristal EkoH represents assertions and provenance. See [alignment](kOA-Ecosystem-Alignment) and [handoff proposal](CertifiKation-Result-Handoff). No live integration is claimed.

## Kristal v10 and SemantiK contracts

The supplied Ekole context uses Kristal v10/GitHub. The SemantiK snapshot describes portable boundary `semantik.kristal-v6.communication-projection/1.0` and Kristal/Kristall context `7.0.0-draft.3.2`. These refer to distinct layers and contracts; do not rename versions to simulate compatibility.

Target flow: exact hosted Kristal reference → explicitly qualified pedagogical projection → Inkui items → communication obligations → SemantiK. Network identity resolution, crystallized states, publication proof and the real Framework adapter remain to be connected.

## SemantiK Architect

The adapter calls the facade observed in the supplied snapshot:

```python
from semantik_architect.adapters.inbound.python_sdk.sdk import SemantikArchitect
client = SemantikArchitect.from_runtime_root(runtime_root, sa_version="1.0.0")
result = client.render(communication_request)
```

Install SemantiK separately. A qualified RuntimeSet, PGF/GF artifacts, lexicons, capability profiles and conformance evidence are required; no speculative PyPI dependency is added.

```powershell
py -3 -m inkui semantik-candidate out\complete-result.json --item demo-q5 --out out\sa-candidate.json
```

The envelope contains `status = profile_not_released` and `communication_request`. Candidate profile `inkui-feedback-1` and predicate `inkui:predicate/has-assessment-outcome` require implementation and qualification in SemantiK. They are not released in the supplied snapshot. Only grading status is projected, not complete explanations or remediation.

After qualification only, extract `communication_request` into a file and run:

```powershell
py -3 -m inkui semantik-render out\communication-request.json --runtime-root "C:\mycode\SemantiK\runtime" --out out\communication-result.json
```

Errors are propagated, not masked with text falsely attributed to SemantiK. Current workshop text comes from the bank and is identified accordingly.

## Moodle

Future contract must preserve `exam_id`, bank state, item IDs, criteria and release policy. Do not equate every Kristal to a Moodle course. No Moodle writes, certified Moodle XML export, gradebook sync, LTI or learner accounts exist in this delivery. Test an adapter against the exact chosen Moodle version. Student/private JSON is not a native Moodle import format.

## Media and oral responses

Future references may point into the media library. 0.1.0 preserves upstream context but captures no audio, video or document upload. A reviewer can record observations without recordings; missing transcription or speech recognition must never produce invented scores.

---
Source repository reference: `docs/04_INTEGRATIONS.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
