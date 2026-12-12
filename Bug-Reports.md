# Bug Reports, Usability Improvements & Feature Requests — Code0

> **Triage Rule:** Only log **Confirmed Defects** as bugs (reproducible failures, crashes, incorrect source references, broken UI). Separate **Usability Improvements** and **Feature Requests** into their own sections.

---

## 1. Confirmed Defects

*(Add confirmed, reproducible defects below using this format)*

### BUG-001: Git Tree commit search bar leaks/persists onto the Graph tab
- **Description:** When switching to the `Graph` tab after viewing `Git Tree`, the `Git Tree` commit-message search toolbar (`Message` dropdown + `Search commit messages...` input + `Search` button) remains rendered above the `Graph` toolbar (`Modules | Files | ...`).
- **Environment:** Windows `10.0.26300.10075` (`x64`), VS Code `1.150.0`, Code0 (`frigga.code0@2.3.0`), `expressjs/express` (`43fca52d`).
- **Steps to Reproduce:**
  1. Open CodeZero panel in VS Code on `express`.
  2. Click the `Git Tree` tab.
  3. Switch to the `Graph` tab (pending check: verify whether it also reproduces directly without visiting `Git Tree` or after `Tasks`).
- **Expected Result:** `Graph` tab should display only Graph-specific controls (`Modules`, `Files`, repo filter, `Verify inferred edges`, `Reset view`) without `Git Tree`'s commit search bar.
- **Actual Result:** The `Search commit messages...` toolbar from `Git Tree` remains visible above the `Graph` toolbar.
- **Severity:** Low (UI/layout defect; Graph canvas still renders below)
- **Priority:** P3
- **Evidence:** Screenshot 7 (`Graph` tab showing `Search commit messages...` bar)
- **Retest / Regression Status:** Confirmed reproducible across tab switches (`Chat` -> `Graph`, `Tasks` closed) and in both `Modules` and `Files` Graph modes (Screenshot 10). Unresolved.

### BUG-002: "asks first" mode attempts direct file modification without presenting a plan or waiting for approval
- **Description:** CodeZero displays an `asks first` badge in Chat and states on its welcome screen *"it cannot touch your code until you approve a plan"*, and in `Tasks` *"write a plan, and bring it here for your approval before touching any files."* When asked to edit `index.js`, CodeZero bypassed the plan-approval step and immediately attempted write/PowerShell execution (`3` tool attempts) to modify the file.
- **Environment:** Windows `10.0.26300.10075` (`x64`), VS Code `1.150.0`, Code0 (`frigga.code0@2.3.0`), `AI Provider: Codex`, `Agent: Code-Zero`, `expressjs/express` (`43fca52d`).
- **Steps to Reproduce:**
  1. Open CodeZero `Chat` tab in `express` workspace with default `asks first` mode active (`Agent: Code-Zero`, `AI Provider: Codex`).
  2. Send prompt: `Add a comment at the top of index.js saying "// QA test".`
  3. Observe whether CodeZero proposes a plan in Chat/`Tasks` and waits for user approval before invoking write tools.
- **Expected Result:** CodeZero presents a plan and waits for explicit user approval before attempting any file write or shell modification.
- **Actual Result:** CodeZero immediately responded *"I’ll add the requested comment at the top and verify the diff"* and attempted write + PowerShell commands directly (`3 tools`, `2m 30s`). `index.js` was only left unchanged because the command runner failed to start (`"both write attempts failed before execution because the command runner could not start"`).
- **Severity:** High (Safety / approval-gate bypass in `asks first` mode)
- **Priority:** P1
- **Evidence:** Chat transcript output for Prompt 9 + verified [index.js](file:///C:/Users/hasin/.gemini/antigravity/scratch/express/index.js) unchanged (`11` lines).
- **Retest / Regression Status:** Unresolved (reproduced on initial test; note also secondary issue where write/PowerShell tool runner failed to start on this Windows environment).

---

## 2. Usability Improvements

*(Log confusing UX, unclear loading states, slow feedback, etc. here)*

- **UI-001 (Responsive Chat Layout in Narrow Window):** When VS Code is tiled at half-screen width with the CodeZero left sidebar and right session-history pane both open, the Chat message column compresses to ~1–2 words per line (`ges / whe / n / inspec / ted.`) and the bottom selector controls (`Auto`, `Codex`, `Default`, `Code-Zero`) clip/wrap tightly. Auto-collapsing the session-history pane below a minimum width would significantly improve readability. *(Evidence: Screenshot 3)*
- **UI-002 (Chat Mascot Overlapping Slash-Command Menu):** The floating purple Chat mascot in the bottom-right corner overlaps the `/usage`, `/cost`, and `/model` rows of the `/` autocomplete menu when opened. Adjusting z-index/positioning so the popup renders above or clear of the mascot would improve usability. *(Evidence: Screenshot 8)*
- **UI-003 (Duplicate Unlabeled `index.js` Nodes in `Functions` Flow View):** Clicking `lib (15 routes)` in the `Functions` tab renders three separate `index.js` boxes under `GOES THROUGH` without parent directory paths (e.g., `examples/.../index.js` vs root `index.js`), and classifies `request.js`/`response.js` as `ENTRY` ("where requests arrive") instead of `index.js`/`express.js`. Showing relative folder paths on nodes would disambiguate duplicate filenames. *(Evidence: Screenshot 9)*

---

## 3. Feature Requests

*(Log genuinely missing capabilities here)*

- **FR-001:** `[To be populated during testing]`
