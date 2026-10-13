# SentinelGo

SentinelGo is a single, dependency-free Go agent that collects hardware inventory, security posture, encryption status and audit logs from Windows, macOS and Linux endpoints. It reports them to a Supabase backend. It runs as a native service (Windows Service, systemd, launchd) and updates itself from signed releases.

This wiki holds **process and operational knowledge**: how we work on the repo, keep it secure and ship it. Code-level documentation lives in the repository's [`docs/`](https://github.com/BrainStation-23/SentinelGo/tree/main/docs) folder, next to the code it describes, so it stays in sync with that code.

## Wiki pages

| Page | What it covers |
|---|---|
| [[Security & Code Scanning\|Security-and-Code-Scanning]] | Which scanners run, how alerts are triaged, workflow hardening rules, `#nosec` conventions, the PR auto-merge flow |
| [[Roadmap]] | What the platform (agent + backend) does today, everything delivered since May 2026, and what comes next: hardening, enrollment, compliance, enforcement, MDM |
| [[MDM Assessment\|MDM-Assessment]] | What MDM is, what it unlocks (especially on macOS), prerequisites, build-vs-adopt, discovery gate |
| [[DLP Assessment\|DLP-Assessment]] | What DLP covers, what we could build by tier, and why it is deferred |

## Repository documentation

| Document | What it covers |
|---|---|
| [Project overview](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/08-project-overview.md) | Architecture, package layout, runtime flow |
| [System architecture](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/09-system-architecture.md) | Components and how they interact |
| [Main module](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/01-main-module.md) | CLI, flag parsing, service entry point |
| [Config module](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/02-config-module.md) | Configuration schema and validation |
| [OS info module](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/05-osinfo-module.md) | Cross-platform hardware metrics |
| [Service module](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/06-service-module.md) | Service lifecycle and auth |
| [Updater module](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/07-updater-module.md) | Self-update flow |
| [Audit logs architecture](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/audit-logs-architecture.md) | Audit-log pipeline end to end |
| [Agent commands guide](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/agent-commands-guide.md) | Remote task / command handling |
| [Testing](https://github.com/BrainStation-23/SentinelGo/blob/main/docs/testing.md) | How the test suite is organised |
| [Installation](https://github.com/BrainStation-23/SentinelGo/blob/main/installation-doc/INSTALLATION.md) | Per-OS install steps |
| [SECURITY.md](https://github.com/BrainStation-23/SentinelGo/blob/main/SECURITY.md) | Vulnerability reporting and security architecture |
| [CONTRIBUTING.md](https://github.com/BrainStation-23/SentinelGo/blob/main/CONTRIBUTING.md) | Dev workflow, commit style, PR checklist |

## Hard rules (from `CLAUDE.md` / `CONTRIBUTING.md`)

- **No cgo, ever.** Every build uses `CGO_ENABLED=0`. `make check-no-cgo` enforces this in the pre-release gate.
- Validate platform-specific code on every target with `make verify-cross`.
- Never hardcode Supabase credentials or API keys.
- Never edit `release/` by hand. Use `make release VERSION=vX.Y.Z`.
