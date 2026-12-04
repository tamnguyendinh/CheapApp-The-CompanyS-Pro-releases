# The CompanyS Pro - **Version 0.1.0**

[Tiếng Việt](README_VN.md) | [English](README_EN.md)

If you have a personal account, a work account, and a freelance/side-project account, and you waste valuable time signing in and out whenever switching accounts—this tool is built for you.

### **When accounts switch automatically, all active work continues smoothly without interruption or manual intervention.**

### **Safe and compliant with account switching mechanisms permitted by the IDEs. No modification to IDE source code (Antigravity, ChatGPT app, Claude Code, ...), no API wrapping.**

A native cross-platform desktop application (**Windows, macOS, Linux**) written in **Go** that lets you manage multiple accounts, monitor quotas in real time, and switch active sessions across supported IDEs (**Antigravity, ChatGPT app, Claude Code, ...**) smoothly and securely. Built with a modern, intuitive **Fyne** desktop GUI, it provides a seamless Zero-Console experience installed cleanly via official platform packages with automatic background updates.

The application features a built-in **Autonomous Multi-Account Switcher & Failover Daemon** powered by an advanced 3-stage pipeline (v1.0.3.2) with strict anti-thrashing safety guards. You can easily choose between manual switching (via the **Switch** button on the GUI) and fully autonomous switching (AutoSwitch). When AutoSwitch is enabled, the daemon monitors quota availability, detects exhaustion, performs in-memory backoff retries, filters out marginal candidates, and seamlessly fails over to the most optimal backup account using the **Burn-down Sorter** algorithm—keeping your coding flow uninterrupted.

## Key Highlights & User Experience

- **Multi-Module Shell & `Company → Software Room`:**
  - Features the `ModuleHome` landing hub and tactile **3D Raised Keycap** module navigation switching cleanly between **Accounts Manager** and the interactive 4-tab bilingual **Software Room** guide workspace.
- **Integrated `ceo-kit` (CLI & MCP Server):**
  - Bundles the standalone `ceo-kit` CLI and MCP workflow engine with automatic multi-agent workflow and instruction provisioning across supported IDEs.
- **Native Frameless Window & Graceful Exit:**
  - Smooth desktop window controls (instant first-click response, Windows Snap, edge resizing, Windows 11 rounded corners/dark frame, and dynamic System Tray support across Windows, macOS, and Linux).
  - Ensures background monitoring stops safely and preferences are flushed to disk cleanly whenever closing the main window.
- **Instant Quota Synchronization at Startup (t = 0):**
  - Eliminates the 60-second cold-start delay by pulling fresh, live quota metrics directly from each supported IDE's provider (**Antigravity, ChatGPT app, Claude Code, ...**) in the first second of launching the application.
  - Operates unconditionally whether AutoSwitch is enabled or disabled, immediately populating accurate quota bars and status indicators across all account cards.
  - Instantly triggers autonomous account failover at launch if the active account is already depleted, ensuring seamless, zero-delay recovery without requiring manual user intervention.
- **Intelligent 3-Stage AutoSwitch Algorithm (v1.0.3.2):**
  - **Stage 1 (Detection):** Continuous real-time detection of 429 quota exhaustion errors and proactive background telemetry evaluations.
  - **Stage 2 (Candidate Screening & Anti-Thrashing Guard):** Enforces a strict **> 2%** weekly quota threshold (strictly rejecting all accounts <= 2%) and mandatory "AND" health condition (**5h > 2% AND Weekly > 2%**), completely eliminating rapid oscillating account switching loops (**Thrashing / Flapping Loop**).
  - **Stage 3 (Burn-down Sorter & Safe Preflight):** Rotates to the optimal backup account prioritizing the lowest healthy weekly quota (`w1 < w2`), with preflight quota validation ensuring the account is active and fresh before switching.
- **Intuitive Account Grid:** View your accounts at a glance with clear, distinctive status badges:
  - `[Active]`: Currently active account inside the corresponding IDE (**Antigravity, ChatGPT app, Claude Code, ...**).
  - `[Switch]`: Switch to this account instantly with a single click.
  - `[Needs OAuth]`: Reminds you to log into the IDE to grant authorization.
- **Safe Delete Button:** Clean up inactive accounts easily. Includes a danger confirmation dialog to protect against accidentally deleting the active account.
- **Autonomous AutoSwitch Toggle:** Seamlessly toggle automated account failover when quota is exhausted, ensuring non-stop developer productivity.
- **Real-Time Status Bar:** Live updates of the system state (`IDLE`, `EVALUATING`, `SWITCHING`, `SWITCHED`...).
- **Comprehensive Quota Dashboard:** Visually track remaining quota percentages across supported IDEs and AI providers (**Antigravity, ChatGPT app, Claude Code, ...**) for both 5-hour and Weekly reset windows. Progress bars dynamically shift color based on availability (green: plentiful, yellow: moderate, red: near exhaustion).
- **Instant Quota & Account Refresh:** Refresh the entire list or individual accounts in a split second.
- **3 Modern Themes:** Switch between **Dark**, **Light**, and **Warm** themes to suit your viewing preference.
- **Always-on-Top Pinning:** Keep the switcher floating on top while working to keep an eye on quotas.
- **Taskbar & System Tray Minimization:** Minimize directly to the Taskbar or System Tray (with automatic quote-strip pause while minimized/hidden) and restore cleanly without losing maximized state.

## Installation & Getting Started

### 1. Official Windows Distribution (MSI Installer)

**The CompanyS Pro** is distributed via official [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) as a versioned Windows Installer (`The_CompanyS_Pro_<version>-windows-amd64.msi`) with a Zero-Console desktop experience:
- Download `The_CompanyS_Pro_<version>-windows-amd64.msi` from the official [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) page and verify SHA-256 against `checksums.txt`.
- Run the installer to install cleanly (preserving user settings on upgrades) and launch the GUI.
- Subsequent updates check and install automatically via GitHub Releases.

### 2. macOS & Linux One-Line Install (No `sudo` Required)

Install the latest verified release for **macOS** (Apple Silicon & Intel) or **Linux** (`x64` & `ARM64`) in user space (or download the `.tar.gz` archives and `checksums.txt` directly from [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases)):

```sh
curl -fsSL https://raw.githubusercontent.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/main/install.sh | sh
```

### 3. Quick Start Guide

1. **Save an Account:** Sign in to your account inside your target IDE (**Antigravity**, **ChatGPT app**, **Claude Code**, ...), open **The CompanyS Pro**, and click **Refresh List** / **Add** to capture the active session. Repeat for any additional accounts.
2. **Switch Manually:** Click the **Switch** button on any saved account card to switch your active working account.
3. **Switch Automatically:** Turn on the **AutoSwitch** toggle. The application will monitor your quota and automatically rotate to the best available backup account when limits are reached—without manual input.

## Safety, Security & License

- **Local Account Privacy:** All account session data and OAuth tokens are stored securely on your local machine and never sent to third-party servers. Network checks are used strictly for IDE/account quota operations and official application updates via GitHub Releases.
- **Standard-Compliant:** The switching mechanism complies with the account switching conventions permitted by the supported IDEs (**Antigravity, ChatGPT app, Claude Code, ...**). It does not alter IDE source code or binaries and does not use API proxy wrappers.
- **Commercial License:** Copyright (c) 2026 Tam Nguyen / CheapApp. All Rights Reserved. Proprietary commercial software (not open-source or freeware). See [`LICENSE`](LICENSE).

## 📜 Release History

## [Version 0.1.0] - 2026-12-04
- **Independent Pro desktop identity & release channel:** Ships **The CompanyS Pro** as a standalone cross-platform installation (`The_CompanyS_Pro` on Windows, `The CompanyS Pro.app` on macOS, `the-company-s-pro` on Linux) distributed via `CheapApp-The-CompanyS-Pro-releases` with automatic background updates and full side-by-side coexistence alongside standard installations.
- **Autonomous Multi-Account Switcher & Failover Daemon:** Real-time 5-hour and weekly quota telemetry (`t = 0` instant startup sync), manual one-click switching, and 3-stage anti-thrashing autonomous failover (**> 2%** 5h & weekly guard + Burn-down Sorter) across **Antigravity** and **Codex**.
- **Multi-Module Shell, `Company → Software Room` & integrated `ceo-kit`:** Includes `ModuleHome`, tactile 3D Raised Keycap module navigation (`Accounts Manager` & `Company — Software Room`), interactive 4-tab bilingual guide workspace, bundled `ceo-kit` CLI/MCP workflow engine with automatic IDE provisioning, Dark/Light/Warm themes, and English/Vietnamese localization.
- **Release packages:** Windows MSI (`The_CompanyS_Pro_0.1.0-windows-amd64.msi`), Linux (`x64` / `ARM64`), macOS (Apple Silicon / Intel), POSIX installer (`install.sh`), and unified SHA-256 manifest (`checksums.txt`).
