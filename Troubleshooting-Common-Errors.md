# Common Errors and Fixes

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. First step for almost everything: `gitrun doctor`, then check **Dashboard → Logs**.

## Workflow API errors (inside a job)

| Message | Cause | Fix |
|---|---|---|
| `required environment variable ... is missing` | `GITHUB_REPOSITORY` or `RUNNER_NAME` not set: the command ran outside a GitRun runner | Run it in a job on a GitRun runner |
| `cannot connect to GitRun API service at ...` | Socket missing/unreachable or scheduler down | `systemctl status gitrun.service`; check `GITRUN_API_SOCKET` and the runner's socket mount |
| `GitRun API connection closed before the Finished event` | Service restarted or request was killed mid-call | Re-run; check `journalctl -u gitrun.service` and GSR security events |
| `API ... is not enabled` / denied result | Default-deny policy | Enable the API/operation globally, then for the repo ([Policy](Workflow-Policy-and-Permissions)) |
| `unknown argument: X` | Flag not part of that operation's contract | Use only the arguments in the [API contract](Workflow-API-Reference) |
| `missing argument: name` (or `value`, `path`) | Required argument absent | Add it |
| `this GitDockRun operation requires --docked <id>` | Missing container id | Connect first and pass the id with `--docked` |
| `--docked requires a container id` / `--job requires a job name` | Flag given without a value | Provide the value |
| `--mount requires --target <container-path>` | Mount without target | Add `--target` |
| `--logs requires --namefile <file>` | GitSaveRun logs without a name | Add `--namefile` |
| `GitRegisterRun requires --name <name> --entry <path>` | Incomplete register call | Supply both |
| `GitDispatchRun requires --plan` / `... requires --target-job, --target-workflow and --target-labels` | Incomplete dispatch call | Provide all three targets; obey the [dispatch constraints](Workflow-API-Reference) |
| `--execute` runs the wrong thing | `--execute` swallows all following arguments | Put it last |

## Install, setup, config

| Symptom | Cause | Fix |
|---|---|---|
| Installer says Docker Compose missing | Compose v2 required | Install the Compose v2 plugin |
| `gitrun` not found after apt install | Symlink issue | `ls -l /usr/local/bin/gitrun`; reinstall the package |
| `gitrun config` exits 2 | Invalid value in `gitrun.env` | Read the message; fix that key; min must be ≤ max; `GITRUN_VAULT_DIR` etc. must be valid |
| `GITRUN_REPOSITORIES` rejected | Bad `owner/repo` or duplicates | Use `owner/repository`, comma-separated, no duplicates |
| Disabling a sandbox setting fails validation | Needs the unsafe gate | Prefer keeping hardening on; otherwise set `GITRUN_GSR_ALLOW_UNSAFE_RUNNER=true` knowingly |
| `tmpfs` home backend rejected | tmpfs home needs a writable rootfs | Use `volume` (default) |
| Docker seccomp error mentioning a file named `default` | Wrote `seccomp=default` | Set `GITRUN_RUNNER_SECCOMP_PROFILE=default` only |
| Config file warnings in `doctor` | Config not root-owned or too open | `sudo chown root:root /etc/gitrun/gitrun.env && sudo chmod 640 /etc/gitrun/gitrun.env` |
| GitHub App auth fails | Wrong IDs, or key unreadable | Check App ID, Installation ID, key path and mode `0600` |

## Runners and GitHub

| Symptom | Cause | Fix |
|---|---|---|
| Jobs stay queued, no runners | Labels mismatch | `runs-on` must match `GITRUN_RUNNER_LABELS` |
| No runners appear; GitHub 403/404 | Credential lacks runner administration on the repo | Grant "Administration: read/write" (App) or the PAT scope for self-hosted runners |
| Rate-limit messages | Too many repos / too fast polling | Raise `GITRUN_POLL_INTERVAL`, fewer repos per credential |
| Runner offline but stays offline | Recovery cooldown or disabled recovery | Check `GITRUN_AUTO_CONTAINER_RECOVERY`, wait the cooldown, `gitrun gtuu --check` |
| Runners at max but queue grows | Max too low or resource pressure | Raise max within host capacity; review pressure thresholds |
| Pool never scales down | Busy runners or idle timeout too long | Lower `GITRUN_IDLE_TIMEOUT`; permanents never go below min |
| Runner containers cannot reach each other (by design) | ICC disabled | Use service containers inside the job or GitDockRun, not cross-runner traffic |

## Inside jobs

| Symptom | Cause | Fix |
|---|---|---|
| `apt install` / `apk add` fails: read-only file system | Read-only rootfs | Use a runner image with the tool, or install into the runner home |
| `docker: command not found` / permission denied on socket | No direct Docker access by default | Use GitDockRun, or enable direct socket for that repo only if fully trusted |
| `sudo: ... ` fails | no-new-privileges + dropped caps | Remove sudo |
| Job killed immediately | GSR command policy | Check Security events; adjust list or fix the command; try `log_only` while tuning |
| Out of space in runner home | `GITRUN_RUNNER_HOME_SIZE` too small | Increase it; clean workspace in workflows |
| OOM kills | Memory cap | Raise `GITRUN_CONTAINER_MEMORY` (and lower max) |

## Updates

| Symptom | Fix |
|---|---|
| Signature/checksum failure | Never bypass. Check manifest URL and update public key; `gitrun update --check` |
| Update applied, doctor red | `sudo gitrun rollback <backup>` |
| Update tooling broken | `sudo gitrun fix-update` |
| Permanent runners old image | `sudo gitrun gtuu --rebuild` |

## VMs

| Symptom | Fix |
|---|---|
| VM definition rejected | Read the validation message; use `Standard` or `AlwaysOnExperimental` activation; supply Docker TLS directory with `ca.pem`, `cert.pem`, `key.pem` |
| Hypervisor not found | Install `virsh`/`qemu-img`/KVM or `VBoxManage` |
| Pending hypervisor decision | Choose *Retry KVM* or *Use VirtualBox* in General settings |

## Dashboard

| Symptom | Fix |
|---|---|
| Overview shows "unknown"/stale telemetry | Scheduler not running: `sudo systemctl restart gitrun.service` |
| Privileged action does nothing | `gitrun-control.service` not running; `systemctl status gitrun-control` |
| GitSecureRun shows watchdog missing | `sudo systemctl restart gitrun-gsr.service`; check the Logs → Service journal |
| `gitrun api-policy` says unknown operation | Use an operation listed by `gitrun api-list` |

If none of this helps, gather `gitrun doctor`, `gitrun --crates` and the relevant journal lines and open an issue.
