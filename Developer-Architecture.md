# Architecture

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

GitRun is a Cargo workspace of focused crates plus a Tauri 2 desktop shell. One binary, `gitrun`, hosts the CLI, the scheduler entry point and the privileged helper entry points.

## Crates

| Crate | Role |
|---|---|
| `gitrun-cli` | The `gitrun` binary: clap commands, terminal console, dispatch to everything else |
| `gitrun-core` | Config (`config.rs`), settings and policy (`settings.rs`, `api_policy.rs`), command policy, workflow validation, compatibility, runner sizing (`runner.rs`) |
| `gitrun-scheduler` | Reconcile loop, GitHub client, Docker/runner lifecycle, VMs (`vm.rs`), Logic Containers, API service |
| `gitrun-smart-scheduler` | Kitty predictive layer and its settings |
| `gitrun-gsr` | `gitrun-api` launcher, GSR watchdog, API gate, in-runner agents |
| `gitrun-exe` | Execution backend for API operations |
| `gitrun-vault` | GitVault storage |
| `gitrun-updater` | Signed-manifest update, backup and rollback |
| `gitrun-setup` | First-run setup and runtime resources |
| `gitrun-recovery` | Standalone recovery utility |
| `gitrun-dashboard-tauri` | Desktop GUI: Rust backend in `src-tauri`, frontend in `dist` |

`gitrun --crates` prints every crate's version.

## Request flow: a workflow API call
1. Step runs `GitDockRun ...` in the runner (a symlink to the `gitrun-api` launcher chosen by invocation name).
2. Launcher validates arguments against the **argument contract** in `gitrun-core`, then connects to `GITRUN_API_SOCKET`.
3. The host API service asks the **GSR API gate** for authorization against the policy matrix and repository identity.
4. Allowed requests execute through `gitrun-exe`/scheduler backends; results stream back as events ending in a Finished event.

## Scheduler flow
`gitrun.service` runs `gitrun scheduler`: load config → poll GitHub → build desired state → **reconcile** (recover, top-up, scale-down) → persist state → sleep `GITRUN_POLL_INTERVAL`.

## Privilege model
- Dashboard and CLI run as the user.
- Root-only work happens in `gitrun-control.service` (Control Manager) and hidden `--*-root` commands that take validated input from private payload files.
- Services: `gitrun.service` (scheduler), `gitrun-gsr.service` (watchdog), `gitrun-control.service`.

## Design rules
Fail closed; bound every input and output size; write state atomically; never shell out with interpolated strings; unknown or stale telemetry is "unknown", never "healthy".

## State
Under `GITRUN_STATE_DIR`: settings (`gitrun-settings.json`), VM and Logic Container configs, Kitty state, scheduler state, hypervisor decisions, pid and lock files. Root-owned state is only written by validated privileged helpers.
