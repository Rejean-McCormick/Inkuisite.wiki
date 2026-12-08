# Validation of 0.1.0

## Historical evidence — 2026-10-09

The following checks were reported in the original delivery (local Linux/Python). They verify software behavior, not educational validity. The original machine-readable record remains in `validation-results.json`.

| Check | Historical result |
|---|---|
| `python -m unittest discover -s tests -v` | 44 passed |
| `tools/demo.py` | 4 automatic points, provisional without total, then 6/6 after synthetic review |
| Ekole import | 202 banks, 2,183 draft items |
| `tools/catalogue.py --verify` | All imported banks passed executable validator; totals matched |
| `node --check inkui/web/app.js` | Passed |
| Local HTTP | Static resources, start, submit, reread and altered submission rejection |
| Candidate/reviewer separation | Private answer keys absent; bank and database paths not served |
| Deferred release | Hidden until release; new review requires release again |
| Candidate SemantiK request | Accepted by supplied `CommunicationRequest.from_dict` parser |
| JSON contracts | JSON syntax checked; business rules tested through Python validator |
| Release ZIP | ZIP and manifest integrity checked |

Tests cover changed approved content or frozen exam, review reused for another attempt, demo vs teaching scope, absent/unknown/duplicate/extra choices, non-finite/out-of-bounds numeric values and booleans, tolerance boundaries, rubric sums and missing/excess scores, accents/case/whitespace, HTML injection in printed prompts, foreign HTTP origins and unexpected hosts, identical replay and changed submission rejection.

## Historical limitations

Chromium visual test was blocked: Playwright was present but Chromium/headless-shell missing; no visual capture qualified. Configured GitHub Actions Windows/Python 3.10/3.12 matrix was not run on GitHub; Windows launch not tested. No third-party JSON Schema validator available in that environment. SemantiK model parsing does not prove GF availability or linguistic fidelity. No production RuntimeSet rendering, Moodle import, GitHub publication, multi-user authentication or examination with real learners was tested.

## December 2026 alignment

This is a documentation and package-metadata update, not an implementation of UCKK or CertifiKation. See [alignment verification](Alignment-Verification) for checks on the updated snapshot. Keep historical evidence separate from the new run. No release version bump, pedagogical qualification or production claim follows from passing tests.

## Reproduce

```powershell
py -3 -m unittest discover -s tests -v
py -3 tools\demo.py
py -3 tools\catalogue.py --verify
py -3 tools\package.py
```

Optional browser test: with Node and browser downloads available, `npm install --no-save playwright`, `npx playwright install chromium`, start `py -3 -m inkui serve`, then `node tests/browser_smoke.cjs`. Captures go to `out/browser/`. This is separate from the dependency-free Python suite.

---
Source repository reference: `docs/06_VALIDATION.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
