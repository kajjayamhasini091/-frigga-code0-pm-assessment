# Frigga Cloud — Software Test Engineer Intern QA Assessment (Code0 / CodeZero)

## Overview
Structured QA assessment of the **Code0 (CodeZero)** VS Code extension (`frigga.code0@2.3.0`) using [`expressjs/express`](https://github.com/expressjs/express) (`v5.3.0`, commit `43fca52d`) as the test repository.

## Submission Files
- [QA-Environment-Report.md](./QA-Environment-Report.md) — Verified OS, VS Code, Code0, Codex, Node, Git, and repo details
- [QA-Test-Cases.csv](./QA-Test-Cases.csv) — 25 structured test cases (`TC001`–`TC025`) with actual results, status, and evidence references (importable into Excel / Google Sheets)
- [Scenario-Coverage-Matrix.md](./Scenario-Coverage-Matrix.md) — Coverage summary across all required QA categories
- [Bug-Reports.md](./Bug-Reports.md) — Confirmed defects (`BUG-001`, `BUG-002`) separated from usability improvements (`UI-001`–`UI-003`)
- [Code0-Usage-Reflection.md](./Code0-Usage-Reflection.md) — 5 documented Code0 usage examples verified against source code
- [QA-Full-Report.html](./QA-Full-Report.html) — All-in-one printable report (open in browser → `Ctrl+P` → Save as PDF)

## Summary Results
- **Total Test Cases Executed:** `25 / 25`
- **Passed:** `23` (`92%`)
- **Failed:** `2` (`TC007` → `BUG-001`, `TC022` → `BUG-002`)
- **Blocked:** `0`

## Retesting & Regression Notes
- **`BUG-001` (Git Tree search bar persisting on Graph tab):** Retested across multiple tab switches (`Chat` → `Graph`, `Tasks` closed, and switching Graph between `Modules` and `Files` views). **Status:** Reproduced consistently; **Unresolved** (no extension update issued during testing).
- **`BUG-002` (`asks first` mode attempting direct writes without plan approval):** Verified `index.js` remained unmodified after the failed runner attempts, and core read-only regression checks (`TC013`, `TC014`, `TC017`, `TC018`, `TC023`, `TC025`) continued to pass. **Status:** **Unresolved** (no fix issued during testing).
- **Packaging Tip:** Copy your VS Code screenshots into a `screenshots/` folder inside this directory and import `QA-Test-Cases.csv` into Excel/Google Sheets + export docs to PDF before submitting.
