# Authoring and qualifying examinations

## Start with real content

`content/ekole-review/` contains 202 converted banks. `import-report.json` associates each bank with its source and digest. `tools/catalogue.py` prints identifiers, paths and item counts.

```powershell
py -3 tools\catalogue.py
```

All 2,183 items are `draft`, respecting the upstream `a_revoir` status. The importer retains all source fields. It neither converts oral prompts into exact-text answers nor infers answers from prose. For FR-004, read `examples/ekole/GRILLE_MAITRISE.md` and `PLAN_EVALUATION.md`; the item bank alone does not express all mastery conditions. These two original documents are included to demonstrate the dependency; other rubrics remain in Ekole.

## Qualify an imported item

1. Copy the bank into a working directory, preserving `upstream_item` and `sources`.
2. Read the course criteria, rubrics, accessibility constraints, variants and evidence conditions.
3. Select an appropriate response type; if no reliable formal answer exists, retain `rubric`.
4. Replace the temporary `review-required` criterion with a real rubric, coherent maxima and total.
5. Adapt prompts and feedback faithfully to the source.
6. Validate and have the responsible person record their review.

```powershell
py -3 -m inkui validate work\bank.json
py -3 -m inkui approve work\bank.json --item qc-pri-fr-004-q-001 --reviewer "Pedagogical reviewer" --reason "Rubric and conditions reviewed" --scope teaching --out work\approved-bank.json
```

The command records a decision, not an authenticated identity or substitute for review. The `review-required` placeholder blocks approval. Editing an approved item requires returning it to draft and reviewing again.

## Create a blueprint

Example after qualification of an FR-004 item:

```json
{
  "format": "inkui.blueprint/1.0",
  "id": "lecture-fr004-01",
  "title": "Observed reading",
  "seed": "session-001",
  "scope": "teaching",
  "feedback_policy": "on_release",
  "sections": [{"objective_ref": "qc-pri-fr-004/obj-1", "count": 1}]
}
```

Year, stage and cycle belong to Ekole's learning context. Inkui selects the specified objectives, not school periods inferred from authoring waves. Combine qualified items and objective quotas to cover several courses. Non-school competency examinations use the same explicit criteria and provenance; a future mapping to an external competency reference must be reviewed separately and does not confer certification.

## Generated variants

```powershell
py -3 -m inkui generate examples\multiplication-template.json --seed variant-a --count 12 --out work\multiplications.json
```

The template supplies bounds; integer arithmetic determines products. No fanciful distractors or psychometric difficulty are generated. All variants remain drafts; 0.1.0 has no generic cross-subject generator.

## Feedback

Write `correct`, `incorrect` and `next_step` as distinct elements. Explain what the answer demonstrates, point to the exact reference and give an actionable next step. Do not infer general misunderstanding or mastery from one item. Rubric feedback comes from reviewer observations.

---
Source repository reference: `docs/03_AUTHORING.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
