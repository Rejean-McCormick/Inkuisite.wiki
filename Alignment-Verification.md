# Documentation alignment verification — 2026-12-08

Scope: supplied `znapshot_Inkuisite_12080824.zip`, local Python 3.13.5 on Linux. This is a new regression run, separate from the 2026-10-09 evidence in `validation-results.json`.

| Check | Result |
|---|---|
| `python -m unittest discover -s tests -v` | 46 passed, 0 failures |
| `python tools/demo.py` | 4 automatic points, 2 human review points, total 6/6 |
| `python tools/catalogue.py --verify` | 202 banks, 2,183 items, drafts retained |
| `node --check inkui/web/app.js` | Passed |
| Project documentation local Markdown links | Checked, no missing targets |
| Original engine, schemas, tests, imported content and source examples | Byte-identical to the supplied snapshot |
| Updated archive | ZIP integrity and SHA-256 manifest verified |

Updated project-owned Markdown documentation is in English; existing French paths, UI strings, original source examples and imported content are intentionally retained. Package description is English. No software version bump or runtime behavior changes. The archive is a root-overlay snapshot; original owner utilities are preserved, generated runtime data and caches excluded. The source snapshot index and manifest are regenerated for the updated contents.

Not tested: live CertifiKation/UCKK/EkoH/Orgo/Ekole synchronization, Moodle, production SemantiK, Windows launch, browser visual behavior, production deployment or actual competency qualification. No receiving contract or cross-repository integration is implemented. No remote repository created or changed.

---
Source repository reference: `docs/10_ALIGNMENT_VERIFICATION.md` (aligned snapshot, 2026-12-08).

[Home](Home) · [Roadmap](Roadmap)
