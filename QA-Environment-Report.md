# QA Environment & Setup Report — Code0 (CodeZero)

> **Note:** Fill in exact version strings directly from your terminal output (`ver`, `code --version`, `code --list-extensions --show-versions`, `git --version`). Do not estimate.

| Field | Value |
| --- | --- |
| **Operating System** | Microsoft Windows `[Version 10.0.26300.10075]` (`x64`) |
| **VS Code Version** | `1.150.0` (`c1c08d4bc39acf595a956a93846b9cd257d466af`, `x64`) |
| **Code0 (CodeZero) Extension** | `frigga.code0@2.3.0` |
| **Coding Agent / AI Provider** | `Codex` (`openai.chatgpt@26.51204.51411`, `openai.codex-audio@26.1209.21055`) |
| **Node.js / npm** | Node `v24.16.0` / npm `11.6.0` |
| **Git Version** | `git version 2.53.0.windows.2` |
| **Test Repository** | `https://github.com/expressjs/express.git` (commit `43fca52d`) |
| **Assessment Date** | 2026-12-11 |

## Onboarding & Initial Observations
- **CodeZero UI Loaded:** Yes (`CodeZero` activity bar icon & editor tab opened in VS Code).
- **Visible Tabs:** `Git Tree`, `Chat`, `Functions`, `Tasks`, `Graph`.
- **Visible Sidebar Sections:** `Files`, `Settings`, `Session Usage`.
- **Chat Controls Observed:** Mode `asks first` / `Auto`, `AI Provider: Codex`, `Model: Default`, `Agent: Code-Zero`.
- **Initial Workspace Indexing (`Files`):** Loaded cleanly; displays `express` (`open here`) file tree (`lib`, `test`, `examples`, `.github`, `index.js`, `package.json`, `Readme.md`) alongside previously linked `spring-petclinic`.
