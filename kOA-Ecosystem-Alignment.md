# Ecosystem alignment: competency examination and recognition

**Status:** owner-directed positioning, 2026-12-08; proposed integration boundaries, not deployed or cross-repository approved contracts.

## Core decision

Inkuisite was designed for Ekole, will eventually be available in UCKK, and is intended to remain independently usable. It is a competency examination tool, not a learning management system or an official competency registry. CertifiKation is where accepted results belong in the connected ecosystem. It must be capable of absorbing other assessment sources without making Inkui the sole producer.

```mermaid
flowchart TD
  EK[Ekole learning context] --> IN[Inkuisite examination engine]
  UC[Future UCKK host] --> IN
  ST[Standalone operator] --> IN
  IN --> LR[Local examination records]
  IN -. authorized connected handoff .-> CE[CertifiKation results registry]
  EX[External assessments / authorized evaluators] -. results .-> CE
  OR[Orgo task and experience evidence] -. selected evidence .-> CE
  CE -. validated assertions .-> KR[Kristal EkoH]
  KR -. authorized representation .-> EH[EkoH competency and expertise profiles]
  IN -. authorized learning feedback .-> EK
```

These arrows are logical, not implemented calls. Standalone use ends at the local record unless an operator chooses an authorized export. Ekole may retain educational projections without becoming a duplicate official results registry. Orgo supplies evidence, not implied scores; direct experience and self-declared expertise may have separate EkoH paths.

## Common vocabulary

| Object | Meaning and boundary |
|---|---|
| Occupation | Reference to a professional classification; not a person's qualification |
| Skill / knowledge | A reference to a competency concept; not an assessment result |
| Domain | Classification of education, training or expertise, not proof of competency |
| Task / experience | Work performed or context asserted, with provenance; not automatically mastery |
| Examination | A defined instrument, objectives, scoring criteria and administration conditions |
| Assessment result | Observed performance under a method and criteria; may be incomplete |
| Evidence | Authorized source artifact or observation supporting a claim |
| Validation | An authorized judgment against explicit requirements |
| Certification | Formal recognition issued by an authorized body under a policy |

EkoH is the intended catalogue resolution partner for ESCO occupation, skill and knowledge references, and ISCED-F/other adopted domain mappings. The current Inkui `course_ref` and `objective_ref` remain local contracts; no automatic equivalence to ESCO, domain, occupation or qualification is asserted. Future mappings must preserve scheme, release, exact identifier, mapping provenance, status and scope. Use stable identifiers rather than translated labels. One objective can map to multiple concepts or none; one item score must not silently certify all mapped concepts.

## Reconciliation with neighboring specifications

The supplied Konnaxion snapshot describes CertifiKation's five services: `certification_path_management`, `automated_evaluation`, `peer_validation`, `skills_portfolio`, `certification_interoperability`. Its `Evaluation` currently ties a numerical score to a certification path. Generalizing ingestion to independent, potentially qualitative external results is a future Konnaxion change, not an Inkui schema edit. Preserve existing service names until their owner approves evolution. The automated evaluation service may orchestrate assessment, use Inkui, or accept other providers; it need not duplicate Inkui's engine. Certification thresholds and retry requirements belong to the applicable host/qualification policy, not universal Inkui defaults.

The supplied Orgo `docs/Technical-Reference/ESCO_WORK_REFERENCES.md` describes `orgo.esco-work-references/1`, optional role/task semantic references and unverified mappings. It also assigns future assessment methods/results to CertifiKation. Clarify that wording in the owner repository: assessment producers own instruments and source results; CertifiKation owns accepted registry records and recognition policies. Preserve Orgo task/role ownership, authorization, revision semantics and the prohibition on inferred mastery. No Orgo or Konnaxion file is changed by this delivery.

## Source basis and limits

- Owner clarification in this conversation (2026-12-08): Ekole-first, future UCKK, standalone and CertifiKation as a multisource result destination.
- `znapshot_Konnaxion_12080827.zip`: `backend/konnaxion/konnected/models.py`, `docs/Technical-Reference/sub-modules_description/CertifiKation (Skills & Certification) - sub-module under KonnectED.md`, and EkoH implementation plan under `docs/Technical-Reference/EkoH Smart Vote/`.
- `znapshot_Orgo_12080828.zip`: `docs/Technical-Reference/ESCO_WORK_REFERENCES.md`.
- `znapshot_kOA_Digital_Ecosystem_12080825.zip`: ecosystem documentation context; no new ecosystem-wide contract is claimed.

These are supplied snapshots, not verified remote HEADs. The exact host APIs, competency mapping model and acceptance policy require owner agreement. No new remote repository, deployment, credential or cross-repository change is implied.

---
Source repository reference: `docs/08_ECOSYSTEM_ALIGNMENT.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
