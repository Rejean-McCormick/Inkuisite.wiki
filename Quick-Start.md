# Quick start

## Requirements

Python 3.10 or newer. The core engine, CLI and local web interface use the standard library. Extract the source archive or obtain the repository and run commands from its root, not from the wiki directory.

## Run the demo and local workshop

Windows PowerShell:

```powershell
py -3 -m unittest discover -s tests -v
py -3 tools\demo.py
py -3 -m inkui serve
```

Linux/macOS:

```bash
python3 -m unittest discover -s tests -v
python3 tools/demo.py
python3 -m inkui serve
```

Open [http://127.0.0.1:8871/](http://127.0.0.1:8871/). On Windows, `START-INKUI.bat` is also available. The current interface may contain French strings.

The demonstration uses five synthetic questions: four automatically graded answers and one human-reviewed open response. The demo produces four automatic points, then two review points for a total of 6/6. This is a software check, not an actual competency certification. A pending review leaves the total score and percentage null.

## Build and grade an examination

```powershell
py -3 -m inkui validate examples\demo-bank.json
py -3 -m inkui build examples\demo-bank.json examples\demo-blueprint.json --out out\exam-001
py -3 -m inkui grade out\exam-001\private\exam.json examples\demo-attempt.json --out out\provisional-result.json
py -3 -m inkui grade out\exam-001\private\exam.json examples\demo-attempt.json --reviews examples\demo-reviews.json --out out\complete-result.json
```

For Linux/macOS replace `py -3` with `python3` and backslashes in paths with slashes. Use a new output directory for each build. Distribute only `out/exam-001/student/`; the private directory contains answer keys and evidence. CLI grading files are private, not candidate result views.

## Work with imported Ekole banks

```powershell
py -3 tools\catalogue.py --verify
py -3 -m inkui import-ekole "C:\mycode\Ekole\Ekole_Pack_v10_GitHub_Moodle_202" --out imports\ekole-updated
```

The importer also accepts a ZIP or `BANQUE_ITEMS.json`. All imported items are drafts, not ready for teaching until reviewed and approved. See [Exam authoring](Exam-Authoring).

## Where next?

Read [Local operations and privacy](Local-Operations-and-Privacy) before reviewing or releasing results. See [Data contracts and grading](Data-Contracts-and-Grading) for scoring rules and [CertifiKation result handoff](CertifiKation-Result-Handoff) for the future connected deployment model. No account or remote registry is required for the demo.

Source repository reference: `README.md`, `docs/03_AUTHORING.md`, `docs/05_OPERATIONS.md` (aligned snapshot, 2026-12-08).
