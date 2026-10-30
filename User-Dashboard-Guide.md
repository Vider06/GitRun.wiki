# Dashboard Guide

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. Launch with `gitrun` or `gitrun dashboard` (a desktop entry is installed too). The dashboard runs **unprivileged**; anything needing root goes through the Control Manager and asks for authorization.

Data freshness: runner state is cached about 60 s; repository metadata (stars, PR totals) about 5 min; workflow-run lists use the latest 100 runs per repository. Unknown or stale telemetry is labelled as such.

The sidebar groups: **Overview**, **Repositories** (one entry per connected repo), **Operations** (Privacy & Security, GitVault, GitSecureRun, Logs, Recovery), **General settings**, **App settings**.

## First-run wizard and tour
On a fresh install the setup wizard runs (see [Getting Started](User-Getting-Started)). A short guided tour can be replayed from **App settings**.

## Overview
- **Warnings** at the top (missing config, service down, stale telemetry).
- **Repository cards**: runners, queued/in-progress counts, quick links.
- **Observed runners**: every runner GitHub reports, with Permanent / Dynamic kind and status.
- **Recent workflow runs** with totals: queued, in progress, succeeded, failed, cancelled.
- **Fast Stop**: cancel an entire workflow run (all jobs). Requires confirmation.
- **Host resource pressure**: CPU, memory and critical filesystems against your thresholds; a live sample vs unknown/stale is shown explicitly. A **CPU history** chart covers the last 15 minutes.
- **Status cards**: GSR watchdog, GitVault, security events (critical in last 24 h), telemetry freshness, min/max targets, busy runners.

## Repository view (`repo:OWNER/REPO`)
- **Runner inventory** for the repository.
- **Permanent runner settings**.
- **Logic Containers matching rules** (global; saved immediately). See [VMs and Logic Containers](User-VMs-and-Logic-Containers).
- **Docker policy**: *Direct Docker socket access* toggle; allowed GitDockRun **job names**; allowed **logical containers**; **GitDockRun host mounts** with source rules (allow descendants, read-only only, allow/deny).
- **GitVault groups** the repository may use.
- **Workflow API overrides** per API: *Inherit*, or explicit allow / operation allowlist. An override can only narrow what the global policy enables.
- **Logic container policies**: per-container connect/read/write/execute/melt/mountable, plus allowed melt targets.
- **Detected GitDockRun calls**: what the repo's workflows actually require, so you can open exactly that and nothing more.
- **Save changes** applies repository policy atomically.

## Privacy & Security
- **Execution risk map**: a plain-language view of what a job can reach.
- **Global API allowlists**: enable APIs and operations (**Save API policy**). Default is everything denied.
- **Runner isolation & resource pressure**: network, seccomp, AppArmor, read-only rootfs, Hyper-V isolation, pressure thresholds and paths, cache scope.
- **GSR command & workflow policy**: enable policy, baseline blacklist, custom blacklist/whitelist, violation action (log only / terminate job / terminate and ban runner), workflow validation.
- **Dangerous global controls**: socket hardening and the unsafe-runner gate. These show warnings; leave them off.

## GitVault
Lists secret **metadata only** (name, scope, timestamps). You can add or replace a secret (the value is never read back) and delete one. Scopes: repository, group, global. See [GSR and GitVault](Security-GSR-and-GitVault).

## GitSecureRun
Watchdog status (process-name check, watched runner PID), the event timeline, and the optional **zizmor** panel (enable/disable; license acceptance is explicit).

## Logs
- **Security events** from GSR sources (vault, watchdog, host poller, command agent, exec supervisor).
- **Service journal** for `gitrun.service` and `gitrun-gsr.service`, with reload.

## Recovery
Health checks, **Check for updates**, and a pointer to the standalone Recovery utility. Details: [Updates and Recovery](User-Updates-and-Recovery).

## General settings
- Health check, update check, installed version.
- **Runner settings**: min/max, poll interval, idle timeout.
- **Update policy**: automatic container updates and time, automatic recovery, runner image.
- **Capacity**: host profile, labels, CPU/memory/PIDs, runner-home size and backend, timezone, cooldown, ephemeral, disable self-update.
- **Pending hypervisor decisions**: *Retry KVM* or *Use VirtualBox* when a VM could not start on its preferred hypervisor.
- **VM lifecycle**: add/edit VM definitions (activation mode, memory, CPUs, base disk image, Docker TLS directory, Windows guest flag).
- **Update eligible permanent runners** (GTUU now).

## App settings
- **Kitty** smart-scheduler settings ([Kitty](User-Kitty)) and Workflow Model status.
- **Appearance**: dark (default) or follow system; compact density. Stored locally.
- **Companion** (terminal mascot), **guided tour**.
- **Service controls**: start/stop/restart units.
- **Baseline check** (the same checks as the terminal console).
- **Support** links and **installation management** (Reinstall / Uninstall).
