# GitRun Wiki

## ATTENTION! This version is DEPRECATED and based on a older version.

**Your self-hosted GitHub Actions runners, under your control.**

This wiki documents GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. Everything here was checked against the source tree of that version. Published packages are on [GitHub Releases](https://github.com/Vider06/GitRun/releases); a source version does not prove a signed release exists.

GitRun is a Rust-native control plane for self-hosted GitHub Actions runners. It provisions and scales Docker runners, can route selected jobs to VMs (KVM/libvirt or VirtualBox), and keeps secrets (GitVault), security policy (GSR), recovery and updates in one desktop dashboard (Tauri 2) and one CLI. No Kubernetes is required.

## Pick your path

| I am… | Start here |
|---|---|
| **An operator** installing and running GitRun | [User: Getting Started](User-Getting-Started) |
| **A workflow author** using the Git*Run API | [Workflow API Reference](Workflow-API-Reference) |
| **A security reviewer** | [Security Model](Security-Model) |
| **A contributor** who wants to change GitRun | [Developer: Architecture](Developer-Architecture) |
| **Stuck on an error** | [Troubleshooting: Common Errors](Troubleshooting-Common-Errors) |

## User guide
- [Getting Started](User-Getting-Started): install, first-run setup, first repository
- [CLI Reference](User-CLI-Reference): every command and flag
- [Configuration Reference](User-Configuration-Reference): every environment variable
- [Dashboard Guide](User-Dashboard-Guide): every GUI screen
- [Terminal Console (TUI)](User-Terminal-Console): `gitrun manage`
- [Runners and Scaling](User-Runners-and-Scaling): how pools are sized and recovered
- [VMs and Logic Containers](User-VMs-and-Logic-Containers): Windows and VM-backed jobs
- [Updates, Rollback and Recovery](User-Updates-and-Recovery)
- [Kitty Smart Scheduler](User-Kitty)

## Workflow authors
- [Workflow API Reference](Workflow-API-Reference): the ten Git*Run commands
- [Workflow Policy and Permissions](Workflow-Policy-and-Permissions)

## Security
- [Security Model](Security-Model)
- [GSR and GitVault](Security-GSR-and-GitVault)
- [Hardening Checklist](Security-Hardening-Checklist)

## Developers
- [Architecture](Developer-Architecture)
- [Build and Test](Developer-Build-and-Test)
- [Extending GitRun: recipes for new commands, APIs, settings and screens](Developer-Extending-GitRun)
- [Contributing and Releases](Developer-Contributing-and-Release)
- [Version Markers](Developer-Version-Markers)

## Troubleshooting
- [Common Errors and Fixes](Troubleshooting-Common-Errors): exact messages, causes, fixes
- [Diagnostic Playbooks](Troubleshooting-Playbooks): step-by-step investigations

> GitRun manages trusted infrastructure. Its controls reduce risk; they do not make arbitrary untrusted workflows safe on a sensitive host. Read the [Security Model](Security-Model) before production use.
