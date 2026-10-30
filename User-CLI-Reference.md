# CLI Reference

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. Running `gitrun` with no subcommand opens the desktop dashboard.

## Global options

| Option | Meaning |
|---|---|
| `-V`, `-v`, `--version` | Print the GitRun version plus every workspace crate version |
| `--version --gitrun` | Print only the GitRun program version (`--gitrun` requires `--version`) |
| `--crate NAME` | Print one crate's version |
| `--crates` | Print GitRun and every crate version |
| `--no-cat` | Hidden. Disables terminal mascot rendering for delegated processes |

## Command summary

| Command | Purpose | Needs root? |
|---|---|---|
| `gitrun` / `gitrun dashboard` | Open the desktop GUI | no |
| `gitrun manage` | Interactive terminal console (needs a real TTY) | some actions |
| `gitrun setup [--terminal]` | Check dependencies, prepare directories; `--terminal` runs the full wizard | yes for install |
| `gitrun connect OWNER/REPO` | Add a repository using the configured credential | no |
| `gitrun doctor` | Health check of config, tools, units and state | no |
| `gitrun config` | Print the active configuration as JSON | no |
| `gitrun status --runner ID` | Inspect one GitHub runner and its GitRun container | no |
| `gitrun desired MIN MAX BUSY QUEUED` | Compute the desired pool size (tooling/tests) | no |
| `gitrun fast-stop OWNER/REPO RUN_ID --yes` | Force-cancel a whole workflow run | no |
| `gitrun update [--check\|--only-containers\|--force] [MANIFEST_URL]` | Check/apply signed updates | yes to apply |
| `gitrun gtuu [...]` | Inspect or repair permanent runner containers | yes |
| `gitrun fix-update` | Repair update integration, then apply the latest release if newer | yes |
| `gitrun reinstall` | Download, verify and reinstall the latest official release | yes |
| `gitrun uninstall` | Remove services, runtime resources, package registration and app data | yes |
| `gitrun rollback BACKUP_PATH` | Restore a pre-update backup | yes |
| `gitrun check-compatibility [PATH]` | Scan workflows for patterns the runner sandbox blocks | no |
| `gitrun settings` | Print the effective GitRun policy settings JSON | no |
| `gitrun api-list` | List the Git*Run APIs and their operations | no |
| `gitrun api-policy API [--operation OP] [--enabled BOOL]` | Query the policy matrix (read-only) | no |
| `gitrun scheduler` | Run the scheduler loop (what `gitrun.service` executes) | service |
| `gitrun cat` | Terminal mascot easter egg | no |

Internal entry points exist for systemd and the privileged helpers (`gsr-watchdog`, `control-manager`, and hidden `--*-root` commands). Do not call them by hand; they are the privilege boundary used by the dashboard.

## Details

### `gitrun config`
Prints the validated active configuration as JSON. The printed structure contains no GitHub token field.

### `gitrun desired MIN MAX BUSY QUEUED`
Prints `clamp(BUSY + QUEUED, MIN, MAX)`: never below the minimum, never above the maximum. Example: `gitrun desired 3 8 2 4` → `6`.

### `gitrun status --runner ID`
Looks the runner ID up across all configured repositories and prints runner id/name, repository, GitHub status, busy flag, container, validation state and cat state. Exit code **1** if the runner is not found.

### `gitrun fast-stop OWNER/REPO RUN_ID --yes`
Force-cancels **every job** of the workflow run. The repository must already be configured; `--yes` is mandatory (acknowledgement). Exit code **2** on configuration errors. Also available as the **Fast Stop** panel on the dashboard Overview.

### `gitrun update`
| Flag | Effect |
|---|---|
| `--check` | Compare the current release and runner image; downloads and applies nothing |
| `--only-containers` | Update only the permanent runner pool, not GitRun itself |
| `--force` | Skip only the post-update doctor gate. Signed-manifest, checksum, executable and service checks stay on |
| `MANIFEST_URL` | Inspect this manifest instead of the latest GitHub release |

`--check` conflicts with `--only-containers`; `--force` conflicts with both. See [Updates and Recovery](User-Updates-and-Recovery).

### `gitrun gtuu`
GitRun's permanent-runner maintenance tool.

| Flag | Effect |
|---|---|
| `--check` | Read-only image and permanent-container inventory (all configured repos by default) |
| `--rebuild` | Force a fresh, validated local runner image build before reconciling |
| `--repo OWNER/REPO` | Limit to one configured repository (conflicts with `--all`) |
| `--all` | Explicitly select every configured repository |
| `--force` | Reconcile even if image IDs match; **busy runners are never touched** |

`--check` conflicts with `--rebuild` and `--force`.

### `gitrun check-compatibility [PATH]`
Reads `*.yml` / `*.yaml` workflows (default: the repository workflow directory), evaluates them against the **first configured repository's effective settings**, and exits **1** if any file is *Incompatible*. Finding codes:

| Code | Meaning | Typical fix |
|---|---|---|
| `docker-command` | Workflow calls `docker` directly | Use `GitDockRun` or enable the repo's direct socket policy (high trust only) |
| `docker-socket` | References the Docker socket | Same as above |
| `package-install` | `apt`/`apk`-style install on a read-only rootfs | Use a runner image that already has the tool, or install into the runner home |
| `privileged-container` | Requests a privileged container | Remove it; privileged mode is not provided |
| `sudo` | Uses `sudo` | Runner containers drop capabilities and set no-new-privileges; remove it |

### `gitrun settings` and `gitrun api-list`
`settings` prints `{state_dir}/gitrun-settings.json`, or the **secure default** (every API denied) if the file does not exist. `api-list` lists the ten APIs and their supported operations.

### `gitrun api-policy API [--operation OP] [--enabled BOOL]`
Read-only. Prints whether an API (and optionally one operation) is supported and its policy state. `--enabled` only reports the requested state; it never changes anything. Change policy in the dashboard or the settings file ([Workflow Policy](Workflow-Policy-and-Permissions)).

Operations: `read`, `write`, `connect`, `execute`, `melt`, `mount`, `unmount`, `install`, `register`, `verify`, `plan`.

### `gitrun rollback BACKUP_PATH`
Restores the backup produced before an update. Use only when an update left GitRun unhealthy and `gitrun doctor` cannot be made clean.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Operation failed (e.g. runner not found, incompatible workflow, failed check) |
| 2 | Configuration error |

See [Common Errors](Troubleshooting-Common-Errors) for message-by-message fixes.
