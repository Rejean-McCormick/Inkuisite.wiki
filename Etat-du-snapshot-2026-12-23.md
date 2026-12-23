# Source review — 23 December 2026

**Inkuisite — 0.1.0 (executable local workshop)**

An explicit import of teacher-reviewed Orgo observations now supports draft rubric review, without automatic grading.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The adapter accepts orgo.education-reviewed-evidence/1 only with automatic_grade=false and teacher_accepted items. The browser also recognizes inkui.education-observations/1 with grade=null and rubric_review_required rows.
- The importer preserves supplied session_id, source_version and nonnegative revision; it does not fabricate missing provenance. A numbered batch requires complete provenance and valid counts; the payload is bounded to 80 observations and 400,000 bytes.
- The local observations screen checks provenance and resets stale results during repeated imports. The draft remains evidence for human rubric review, not a score or certificate.
- Exam authoring, grading and feedback remain Inkuisite’s responsibility. Orgo is the evidence producer; no automatic mastery or CertifiKation award follows.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `pyproject.toml` | `b4a74b0216420a45474d3740559f323d60b3fc75e348cd7e71883222d5a277a4` |
| `inkui/adapters/education_observations.py` | `8342c61688e974fd0c7c4563402e9acb2a05338d05b09a01744c45e76f32b2e0` |
| `inkui/web/education-observations.js` | `35cf81ded4d202c1326ff47c13906ac17ceb7121cc6bb13ee7ad4b6d7fb4ce73` |
| `inkui/server.py` | `25e50860614e5bcf9d66e10b3a3bc819a55b97931a030d5aeea291899c471c55` |

## Wiki navigation

- [Home](Home)
- [Ekole and Orgo Evidence](Ekole-and-Orgo-Evidence)
- [Data Contracts and Grading](Data-Contracts-and-Grading)
- [Local Operations and Privacy](Local-Operations-and-Privacy)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
