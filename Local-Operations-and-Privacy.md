# Local operations and packaging

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The local observations screen checks provenance and resets stale results during repeated imports. The draft remains evidence for human rubric review, not a score or certificate. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Requirements and installation

Python 3.10+; the standard library suffices. Run `python -m inkui --help` at the root. Optional editable install: `python -m pip install -e .`; demo and UI resources are included.

The default launch loads the synthetic bank. To use a qualified bank:

```powershell
py -3 -m inkui serve --bank work\approved-bank.json --blueprint work\blueprint.json --port 8871 --db data\inkui.sqlite3
```

The server offers no public binding option. It serves three allowed static resources, never the repository tree. Local machine access is trusted. Origin and host protection prevents ordinary foreign web calls; it is not school authentication.

## Review open browser submissions

```powershell
py -3 -m inkui attempts
py -3 -m inkui inspect-attempt ATTEMPT_ID --out out\private-attempt.json
```

Treat attempt IDs as private references. Inspection contains the private exam, responses, result and journal. Create a review using `examples/demo-reviews.json`; use the actual `attempt_digest`, not an example digest. `criteria_scores` must cover each criterion within bounds; `evidence` describes observations, `reason` justifies decisions, `feedback` and `next_step` are for the candidate.

```powershell
py -3 -m inkui review-attempt ATTEMPT_ID work\review.json --out out\reviewed-result.json
py -3 -m inkui release-attempt ATTEMPT_ID --reviewer "Pedagogical reviewer"
```

The candidate uses the current UI's “Actualiser le résultat” control. New review hides the result until explicit release. Previous decisions remain in the journal; a review file contains the entire retained decision set, not an implicit merge.

## Persistence and backup

- SQLite: `data/inkui.sqlite3` under the current directory by default.
- Submitted attempts cannot be edited; identical resubmission is idempotent.
- Creation, submission, review and release are journaled.
- The browser stores the draft and attempt in tab session storage. Clearing it prevents automatic recovery; the local administrator can still inspect the database.

The journal is not a signature or tamper-proof remote ledger. Anyone with file access can edit the database. Reviewer identities are declarative. The workshop has no institutional classes, roles, consent, retention or distributed backup policy.

Stop the server before copying SQLite. Retain approved banks, blueprints, private snapshots and results in controlled storage. Do not commit `data/`, `imports/`, `out/` or attempts; `.gitignore` excludes them by default.

Standalone records remain usable independently. No automatic transmission to CertifiKation exists; export and connected acceptance require future authorized adapters. Local result release does not authorize sharing with a registry.

## Packaging

```powershell
py -3 tools\package.py
```

Creates root-overlay `dist/Inkuisite_0.1.0.zip`, excluding runtime data, caches, test output and Git metadata; generates SHA-256 manifest and verifies ZIP integrity. The documentation alignment snapshot may additionally retain original owner utilities from the source snapshot; these are not part of the standard release tool allowlist.

## Limits and future deployment

The current “Commencer” button creates unrestricted attempts. Suitable for local tests or supervised sessions, not public proctored exams. No exam lock, enforceable timer, proctoring or protection against the machine owner exists. Before multi-user deployment add and test identity, permissions, organizational separation, retention and host projections. Do not simply expose the workshop via a public proxy.

---
Source repository reference: `docs/05_OPERATIONS.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
