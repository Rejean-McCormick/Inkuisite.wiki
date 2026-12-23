# Contracts and grading rules

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The importer preserves supplied session_id, source_version and nonnegative revision; it does not fabricate missing provenance. A numbered batch requires complete provenance and valid counts; the payload is bounded to 80 observations and 400,000 bytes. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Inkui formats are versioned `1.0`; the software version is `0.1.0`. Neither is a Kristal Framework version. JSON Schemas support structural validation and editing; the Python validator enforces cross-field invariants, scoring sums, correct keys, digests and approvals. No schema is changed by the December architecture alignment.

## Bank and item

`inkui.bank/1.0` contains `id`, `title`, `items`. Each item has a unique `id`, `course_ref`, course-qualified `objective_ref`, `kind`, `status`, `prompt`, `points`, `sources`, `scoring` and `feedback`.

`sources[].content_hash` is a local SHA-256 digest; `locator` points into the referenced content. For Ekole imports the digest covers the exact bytes of `BANQUE_ITEMS.json`, not the truth of its assertions. `upstream_item` preserves every original field, including administration conditions and variants not executable by 0.1.0.

`approval` records a declared reviewer, reason, timezone-aware date, `demo`/`teaching` scope and `content_digest`. The digest covers the entire item except `approval`; it detects accidental edits, not actors able to rewrite files and recompute digests. Local objective references are not automatically ESCO identifiers. Future mappings require explicit versioned provenance.

## Response types

| `kind` | Private key | Rule |
|---|---|---|
| `single_choice` | `correct_ids` length 1 | Exact selected identifier |
| `multiple_choice` | `correct_ids` | Set equality; no points for missing or extra choices |
| `numeric` | `expected`, `tolerance` | Absolute difference ≤ absolute tolerance |
| `exact_text` | `accepted`, `case_sensitive`, `collapse_whitespace` | Unicode NFC and explicit options; no accent stripping or fuzzy match |
| `rubric` | `criteria` with `id`, `description`, `max_points` | Human scores for every criterion, within bounds |

Numbers use `Decimal`, bounded to absolute 10^12 and twelve decimal places of representation. Decimal commas and periods are accepted. No unit conversion, expression `1/2`, NaN or infinity; use `0.5` or `0,5`. Booleans are never numbers.

Choice questions have no penalty or partial credit in this version. Unknown/duplicate choices are rejected. An omitted automatic response scores zero with `unanswered`. An open response, even empty, remains pending human decision; a reviewer may document absence of evidence.

## Blueprint and examination

`inkui.blueprint/1.0` specifies ID, title, textual seed, scope, feedback policy and `{objective_ref, count}` sections. Each objective appears once. Insufficient coverage fails explicitly; items are not reused to fill quotas artificially.

`inkui.exam-private/1.0` freezes the blueprint, approved items, bank digest, choice order and local exam identity. `inkui.exam-student/1.0` exposes only administration fields; printing uses the same projection.

## Attempt, review and result

`inkui.attempt/1.0` references `exam_id` and `exam_digest`, with `answers` indexed by actual item IDs. Display positions never determine scores.

`inkui.reviews/1.0` references `attempt_digest`; `items` maps rubric items to `reviewer`, `reason`, `evidence`, `criteria_scores`, `feedback`, `next_step`. A review binds to the exact attempt. Each review submission is the complete retained set of human decisions; previous decisions stay in the SQLite journal and are not implicitly merged.

`inkui.result/1.0` distinguishes `graded_subtotal`, `pending_points`, `pending_count` and `max_points`. Total `score` and `percentage` are null until fully graded. `mastery_decision = not_inferred` is constant. `result_digest` binds the source result; it is not a digital signature or registry receipt.

## Visibility and registry boundary

`immediate` releases the initial result at submission, possibly provisional. `on_release` provides only a submission receipt until explicit release. A new human review hides the result until release even under the immediate initial policy. Candidate results omit private notes, reviewer identity and internal references.

Files created by `grade` are private results. Visibility policy applies to the candidate API and `student_result`, not someone with access to private files. A future CertifiKation export must be a distinct authorized projection, not the candidate view or a wholesale private export. `complete`, released, accepted in registry and certified are different states. See [proposed handoff](CertifiKation-Result-Handoff).

---
Source repository reference: `docs/02_CONTRACTS.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
