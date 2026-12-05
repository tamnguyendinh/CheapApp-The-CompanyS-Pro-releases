# The CompanyS Pro - **Version 0.1.2**

[Tiếng Việt](README_VN.md) | [English](README_EN.md) | [Changelog](change.md)

**The CompanyS Pro** is a native cross-platform desktop application (**Windows, macOS, Linux**) built with **Go** + **Fyne**, unifying **2 major features** so developers and engineering teams can run AI-assisted workflows systematically, continuously, and without interruption:

1. **Company (`CEO-Kit`)** — Standardized multi-agent AI orchestration engine (`ceo-kit` CLI + MCP Server) with built-in interactive operating guides right inside the application.
2. **Accounts Manager** — Multi-account manager, real-time quota monitor, and seamless autonomous account failover for supported AI IDEs.

![The CompanyS Pro Main Interface — ModuleHome with 3D Raised Keycap Navigation for Company and Accounts Manager](assets/readme/app_home.png)

---

## Feature Details

### 1. Company (`CEO-Kit` — AI Software Engineering Room)

Turn your AI IDE into a disciplined software engineering organization with strict separation of concerns across strategy, implementation, verification, and independent sign-off:

![CEO-Kit Execution Battle Formation — 9-Lane Coordination Matrix & Zero-Trust](assets/readme/company_ceo_workflow.png)

- **9 Specialist Roles (Lanes):**
  - **CEO (`ceo-kit ceo`):** Master orchestration, verbatim work contracts, subagent lifecycle routing, and cross-lane handoff — never directly editing product code or self-auditing specialist work.
  - **Strategic Branch:** **System Architect** (Mode 0 interactive architecture discussion, Mode 1A SPEC authoring, Mode 1B Specification Reports, Mode 2 execution planning) and **Strategic Planner** (atomic execution breakdown with 4 live status ledgers).
  - **6 Specialist Execution Tiers:** **Engineer** (pre-flight codebase inspection & Touch-Map locking) → **Coder** (precision implementation locked to specification) → **QA** (real runtime verification & evidence collection) → **Supervisor** (independent **Zero-Trust** audit — sole authority to issue `PASS`/`REJECT`) → **Mechanical Planner** (ledger status check-off) → **Release** (packaging, SHA-256 verification, and publishing across 3 branches: `app-desktop`, `web-vps`, `web-pc-docker`).
  - Built-in **FAST BLOCK / FAST REJECT** in-flight rescue protocol for external precondition defects.
- **Bundled `ceo-kit` (CLI & MCP Server):**
  - Operates simultaneously as a standalone **CLI** (`ceo-kit init`, `ceo-kit help`, `ceo-kit <lane>`) and an **MCP Server (`"ceo-kit"`)** exposing 4 standard tools (`ceo_kit`, `get_lane_skill`, `get_lane_reference`, `ceo_command`).
  - All lane rules, protocols, and templates are embedded directly inside the `ceo-kit` binary as a Single Source of Truth (**SSOT**).
- **Automatic Provisioning & Startup `Self-Heal` Across 5 AI Tools:**
  - Automatically configures the `"ceo-kit"` MCP server entry and exports operating instructions for **Antigravity, Codex, Cursor, Claude Desktop, and Claude Code** upon install and application startup.
  - Automatically creates or upgrades repository operational context in `AGENTS.md` and `CLAUDE.md` (inside the managed `<!-- ceo-kit:start --> ... <!-- ceo-kit:end -->` block, automatically protected in `.gitignore` while preserving user content outside the block).
  - **Session-Safe Upgrades:** Installing or auto-updating preserves live IDE MCP sessions without interrupting active workflows.
- **Interactive `Company → Software Room` Workspace Inside the App:**
  - Built-in 4-tab bilingual (**EN / VN**) guide workspace: (1) Overview & 2 zoomable architecture diagrams, (2) Quick Start & 1-click copy prompts, (3) 5-Step System Architect workflow, (4) Complete catalog of 9 Lanes, 4 MCP Tools & CLI commands.
  - Extensible `DepartmentRoom` architecture ready for future department rooms.

![CEO-Kit Detailed Orchestration Architecture & FAST BLOCK / FAST REJECT Protocol](assets/readme/company_ceo_architecture.png)

---

### 2. Accounts Manager (Multi-Account Management & Autonomous Failover)

If you juggle personal, work, and side-project accounts and lose momentum signing in/out or hitting rate limits mid-task — **Accounts Manager** handles it end to end.

> **When accounts switch automatically, all active work continues smoothly without interruption or manual intervention.**
>
> **Safe and compliant with account switching mechanisms permitted by supported IDEs (Antigravity, Codex, and expanding to additional AI IDEs). No modification to IDE source code, no API wrapping.**

![Accounts Manager Interface — Real-Time 5h/Weekly Quota Dashboard, Auto Switch, and Mask Accounts](assets/readme/accounts_manager.png)

- **Instant Quota Synchronization at Startup (`t = 0`):**
  - Eliminates the 60-second cold-start delay by pulling live quota metrics in the first second of launch whether AutoSwitch is ON or OFF.
  - Immediately triggers autonomous failover at startup if the currently active account is already depleted.
- **Intelligent 3-Stage Anti-Thrashing AutoSwitch Algorithm:**
  - **Stage 1 (Detection):** Continuous real-time detection of 429 quota exhaustion and proactive background telemetry evaluations.
  - **Stage 2 (Candidate Screening & Anti-Thrashing Guard):** Enforces a strict **> 2%** safety floor (rejecting all accounts `<= 2%`) with a mandatory **AND** health check (**5h > 2% AND Weekly > 2%**), eliminating oscillating switch loops (Thrashing / Flapping).
  - **Stage 3 (Burn-down Sorter & Safe Preflight):** Rotates to the optimal healthy backup prioritizing the lowest healthy weekly quota (`w1 < w2`), combined with live preflight quota validation before committing the switch.
- **Intuitive Account Grid:** Clear status badges at a glance:
  - `[✔ Active]`: Currently active account inside the corresponding IDE (**Antigravity**, **Codex**).
  - `[Switch]`: Switch to this account immediately with a single click.
  - `[Need OAuth]`: Prompts you to sign in to grant OAuth authorization.
- **Comprehensive Quota Dashboard:** Track remaining quota across both **5-hour** and **Weekly** windows with dynamic color-coded progress bars (green: plentiful, yellow: moderate, red: near exhaustion) plus instant full-list or per-account refresh.
- **Reset Usage (Codex):** Check available reset balances and redeem quota resets directly from **Codex** account cards when eligible.
- **Full Control & Safety Guards:**
  - **AutoSwitch Toggle:** Enable or disable autonomous failover in one click.
  - **Mask Accounts:** Instantly hide account emails/identifiers when screen-sharing or recording.
  - **Safe Delete Button:** Clean up inactive accounts with a danger confirmation dialog that protects against deleting the active account.
  - **Real-Time Status Bar:** Live operational state updates (`IDLE`, `EVALUATING`, `SWITCHING`, `SWITCHED`...).

---

### 3. Shared Desktop Experience (Shell & UX)

- **Multi-Module Shell (`ModuleHome`) & 3D Raised Keycaps:** Clean landing hub with tactile **3D Raised Keycap** navigation switching seamlessly between **Company** and **Accounts Manager**.
- **Native Frameless Window & Graceful Exit:** Instant first-click response, Windows Snap, edge resizing, Windows 11 rounded corners/dark frame, and clean shutdown that stops background workers and flushes preferences safely.
- **3 Modern Themes & Bilingual Localization:** Instant switching across **Dark**, **Light**, and **Warm** themes and **EN / VN** locales synchronized across the entire app.
- **Always-on-Top & System Tray:** Pin the window above your workspace or minimize cleanly to the Taskbar / System Tray (automatically pausing the quote strip while hidden and restoring maximized state accurately).
- **Clean Distribution & Automatic Background Updates:** Zero-Console desktop packaging via official platform installers with automatic updates through GitHub Releases.

---

## Installation & Getting Started

### 1. Official Windows Distribution (MSI Installer)

**The CompanyS Pro** is distributed via official [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) as a versioned Windows Installer (`The_CompanyS_Pro_<version>-windows-amd64.msi`):
- Download `The_CompanyS_Pro_<version>-windows-amd64.msi` from the official [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) page and verify SHA-256 against `checksums.txt`.
- Run the installer to install cleanly (preserving user settings on upgrades) and launch the GUI.
- Subsequent updates check and install automatically via GitHub Releases.

### 2. macOS & Linux One-Line Install (No `sudo` Required)

Install the latest verified release for **macOS** (Apple Silicon & Intel) or **Linux** (`x64` & `ARM64`) in user space (or download the `.tar.gz` archives and `checksums.txt` directly from [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases)):

```sh
curl -fsSL https://raw.githubusercontent.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/main/install.sh | sh
```

### 3. Quick Start Guide

#### A. Getting Started with Company (`CEO-Kit`)
1. **Load MCP Configuration:** After a fresh install or upgrade, restart any open AI IDEs (**Antigravity, Codex, Cursor, Claude Desktop, Claude Code**) so they load the auto-provisioned `"ceo-kit"` MCP server.
2. **Appoint CEO for Your Repository:** Open a repository in your AI IDE and send the initial prompt:
   - First-time repository setup: `I appoint you as CEO, load the ceo-kit MCP to get operational instructions.` *(or run `ceo-kit init` from your terminal inside the repository root)*.
   - Subsequent sessions on the same repository: `I appoint you as CEO, please get ready.`
3. **Use Built-In Guides:** Open **Company → Software Room** inside **The CompanyS Pro** to browse architecture diagrams, follow the 5-step System Architect workflow, and copy ready-to-use prompts.

#### B. Getting Started with Accounts Manager

Launch **The CompanyS Pro** (using the Desktop shortcut) and open the **Accounts Manager** tab:

- **Antigravity Environment:**
  1. Sign in to the accounts you use with Antigravity inside **Chrome**.
  2. Click **Add**, select **Scan Chrome**, and click **Add** on each account you want to manage.
  3. Any account not yet authorized will display **`[Need OAuth]`** — sign in with that account inside **Antigravity**; the app automatically detects signed-in accounts.
  4. To add more accounts, **Sign out** of Antigravity and sign in with the next account; repeat until all desired accounts are captured.
  5. Turn on the **Auto Switch** toggle and you are all set *(or click **Switch** on any card anytime for manual switching)*.
- **Codex Environment:**
  - Follows a similar workflow: open the **Codex** sidebar tab, click **Add Codex account** to sign in via browser OAuth (or open Codex to auto-sync your active session), repeat for backup accounts, then enable **Auto Switch** *(or click **Switch** manually)*.

---

## Safety, Security & License

- **Local-First Privacy:**
  - *Accounts Manager:* All account session data and OAuth tokens are stored securely on your local machine and never sent to third-party servers. Network traffic is used strictly for official IDE quota checks and application updates via GitHub Releases.
  - *Company (`CEO-Kit`):* All skills and protocols run locally from the bundled `ceo-kit` binary, patching only local IDE MCP configuration files and protecting `AGENTS.md`/`CLAUDE.md` via `.gitignore` — your project source code is never transmitted externally.
- **Standard-Compliant:** Account switching complies strictly with mechanisms permitted by supported IDEs (**Antigravity, Codex**); it does not alter IDE source code or binaries and does not use API proxy wrappers.
- **Release History:** All version release notes and historical changes are maintained exclusively in [`change.md`](change.md).
- **Commercial License:** Copyright (c) 2026 Tam Nguyen / CheapApp. All Rights Reserved. Proprietary commercial software (not open-source or freeware). See [`LICENSE`](LICENSE).
