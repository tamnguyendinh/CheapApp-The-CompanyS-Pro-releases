# 📋 Changelog - The CompanyS Pro

All notable changes, new features, improvements, and bug fixes across releases of **The CompanyS Pro** are documented in this file.

---

## [Version 0.1.1] - 2026-12-05

### Dual-Pillar Documentation, 1-Doc Changelog SSOT & Release Hygiene Gates
- **Dual-Pillar Product Documentation (`README.md`, `README_EN.md`, `README_VN.md`):** Reorganized English and Vietnamese documentation around **The CompanyS Pro**'s two core pillars — **Company (`CEO-Kit` — AI Software Engineering Room)** (9 specialist lanes, bundled CLI & MCP server, automatic provisioning & startup `Self-Heal` across 5 AI tools, interactive 4-tab Software Room workspace) and **Accounts Manager** (instant `t = 0` quota sync, 3-stage anti-thrashing AutoSwitch, Codex Reset Usage, and safety guards) — alongside shared Desktop Shell & UX highlights and dual-pillar Quick Start guides.
- **Single-Source Changelog (`change.md` SSOT) & README Hygiene:** Consolidated all release history exclusively into `change.md` (linked from all `README*.md` headers and footer notices), removing duplicated release history sections from `README.md`, `README_EN.md`, and `README_VN.md` while keeping `README.md` byte-identical to `README_EN.md`.
- **Hardened Release Pipeline Pre-Flight Gates:** Updated version bump and release publishing automation with automated pre-flight verification and regression tests enforcing `change.md` SSOT coverage, README version-header synchronization, `README.md == README_EN.md` parity, and strict absence of embedded release history in README files.
- **Release packages:** Windows MSI (`The_CompanyS_Pro_0.1.1-windows-amd64.msi`), Linux (`x64` / `ARM64`), macOS (Apple Silicon / Intel), POSIX installer (`install.sh`), and unified SHA-256 manifest (`checksums.txt`).

---

## [Version 0.1.0] - 2026-12-04

### Initial Release of The CompanyS Pro
- **Independent Pro desktop identity & release channel:** Ships **The CompanyS Pro** as a standalone cross-platform installation (`The_CompanyS_Pro` on Windows, `The CompanyS Pro.app` on macOS, `the-company-s-pro` on Linux) distributed via `CheapApp-The-CompanyS-Pro-releases` with automatic background updates and full side-by-side coexistence alongside standard installations.
- **Autonomous Multi-Account Switcher & Failover Daemon:** Real-time 5-hour and weekly quota telemetry (`t = 0` instant startup sync), manual one-click switching, and 3-stage anti-thrashing autonomous failover (**> 2%** 5h & weekly guard + Burn-down Sorter) across **Antigravity** and **Codex**.
- **Multi-Module Shell, `Company → Software Room` & integrated `ceo-kit`:** Includes `ModuleHome`, tactile 3D Raised Keycap module navigation (`Accounts Manager` & `Company — Software Room`), interactive 4-tab bilingual guide workspace, bundled `ceo-kit` CLI/MCP workflow engine with automatic IDE provisioning, Dark/Light/Warm themes, and English/Vietnamese localization.
- **Release packages:** Windows MSI (`The_CompanyS_Pro_0.1.0-windows-amd64.msi`), Linux (`x64` / `ARM64`), macOS (Apple Silicon / Intel), POSIX installer (`install.sh`), and unified SHA-256 manifest (`checksums.txt`).
