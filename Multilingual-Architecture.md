# Inkuisite — multilingual architecture

**Development guide — completed target system, not a current implementation claim.** The separate [development register](Multilingual-Development-Backlog) tracks work and verification. Historical evidence and contracts remain valid within their scope. Cross-repository reference: kOA Digital Ecosystem, `docs/2-Technical-Reference/40-integration/multilingual/ARCHITECTURE_MULTILINGUE_REFERENCE.md`. Existing filenames are retained to preserve inbound links.

## Role and boundaries

Competency examinations: anchor questions and grading on invariant identities and objectives, select validated realizations in the candidate's language. Acceptable synonyms are grading rules, not display pivots. Ekole is the original design context; UCKK integration and independent operation use the same rules. CertifiKation receives authorized results, not translated scores or inferred mastery. Partners: Ekole, Kristals, diK, SemantiK, Spek; logical links do not require network calls. Pinned owner contracts and explicit adapters govern exchange.

## Common multilingual contract

**Language is a representation, not identity.** Objects, assertions, roles, rules, references and authorizations retain identifiers and revisions across languages. Distinguish (1) UI locale/messages, (2) knowledge/term language (diK), (3) source text language, (4) grammatical/editorial realization (SemantiK/GF/Spek). These may differ. Product UI labels belong to product i18n resources, not a competing semantic dictionary.

Profiles: **6 languages** (`fr en es it fi de`), **14 languages** (those six plus `nl sv da no nn et af pt`), **80 languages** (configurable selection), and **All languages**. Application profiles are explicit surface commitments, not technical ceilings. More languages may be consumed when contracts, resources and gates permit. diK compilation profiles do not carry application names. `mul` is outside quotas, `nb` is an auxiliary code for `no`, and `nn` remains distinct. Preserve variants and scripts; exact source code and authorized normalized locale remain traceable. Use UTF-8, BCP 47 application locales, writing direction, localized number/date/unit formatting, sorting and search; normalization is not identity proof.

For semantic references, the diK adapter resolves preferred exact label under provenance policy → authorized variant (`no`→`nb`, `mul` only if generically applicable) → italicized English in non-English display → explicit absence. Return full identity, revision, requested/effective language, mode, value type, provenance, status and rights. Alias or description does not imply preferred label. English fallback is never stored as a local translation. Uncompiled resources, access denial, I/O failure and true gaps differ. Structured values (dates, measurements, coordinates, references, identifiers, `novalue`/`somevalue`) have their own rendering; do not invent words. Lexical fallback does not apply to whole sentences or documents; unavailable realization blocks publication or is explicitly unavailable.

Keep attested, curated, reconstructed, candidate and generated texts distinct; exact same-meaning links may be reused without repeated review, homographs not merged. Cache keys and manifests pin identity, revisions, language, policy, scope and dictionary version. Public/offline mode uses authorized minimal immutable projections; no direct private database access or implicit publication. Error IDs, security decisions and calculations are independent of human wording.

## Acceptance criteria

Test identical grading criteria and identity across languages, no disclosure of answers, and no unvalidated translations. Language-specific resources and qualification tests are independent; contract tests alone do not certify a language or release. English project documentation does not imply English UI or language-profile qualification.

## Owner documents

- `AGENTS.md`, `README.md`
- `docs/ai/AI_CONTEXT.md`, `docs/ai/INDEX.md`
- `docs/01_ARCHITECTURE.md`, `docs/02_CONTRACTS.md`

---
Source repository reference: `docs/MULTILINGUE_ARCHITECTURE.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
