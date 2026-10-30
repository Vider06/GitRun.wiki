# Configuration Reference

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

GitRun reads `/etc/gitrun/gitrun.env` (override with `GITRUN_CONFIG_FILE`). The file is root-owned; **do not make it group- or world-writable**. Validate any edit with:

```bash
gitrun config   # prints the parsed config; invalid values fail with an explicit message
gitrun doctor
sudo systemctl restart gitrun.service gitrun-gsr.service
```

Prefer changing settings in the dashboard (**General settings**, **App settings**, **Privacy & Security**): they validate, back up and write atomically.

## Authentication
| Variable | Default | Notes |
|---|---|---|
| `GITHUB_TOKEN` | empty | PAT. Use **either** a PAT **or** the App fields |
| `GITRUN_GITHUB_APP_ID` | empty | GitHub App ID |
| `GITRUN_GITHUB_APP_INSTALLATION_ID` | empty | Installation ID |
| `GITRUN_GITHUB_APP_PRIVATE_KEY_PATH` | empty | PEM path; must not be readable by others |
| `GITRUN_GITHUB_CONNECT_TIMEOUT` | `5` | seconds |
| `GITRUN_GITHUB_REQUEST_TIMEOUT` | `20` | seconds |

## Repositories
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_REPOSITORIES` | empty | Comma-separated `owner/repo`; no duplicates |
| `GITRUN_DEFAULT_REPOSITORY` | unset | Legacy single-repo fallback, used only if the list is empty |

## Pool policy
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_HOST_PROFILE` | `standard` | `small`, `standard` or `large` sizing preset |
| `GITRUN_MIN_RUNNERS` | `3` | Permanent pool size. Must be ≤ max |
| `GITRUN_MAX_RUNNERS` | `8` | Hard ceiling including dynamic runners |
| `GITRUN_IDLE_TIMEOUT` | `120` | Seconds before an idle dynamic runner may be removed |
| `GITRUN_POLL_INTERVAL` | `5` | Scheduler cycle seconds |
| `GITRUN_EPHEMERAL` | `false` | One job per runner for stronger isolation |
| `GITRUN_DISABLE_UPDATE` | `false` | Set `true` only when updates are handled by image/GTUU |
| `GITRUN_RUNNER_IMAGE` | `gitrun-runner:latest` | Image used for runner containers |
| `GITRUN_RUNNER_LABELS` | `self-hosted,Linux,X64` (example file adds `gitrun-ci`) | Labels workflows target. Labels starting `gitrun-route-` / `gitrun-job-` are reserved |

## Recovery and updates
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_AUTO_CONTAINER_RECOVERY` | `true` | Restart/recreate managed runners that are offline while jobs are queued |
| `GITRUN_CONTAINER_RECOVERY_COOLDOWN` | `60` | Seconds between recovery attempts per runner |
| `GITRUN_AUTO_CONTAINER_UPDATE` | `false` | Scheduled GTUU maintenance |
| `GITRUN_CONTAINER_UPDATE_TIME` | `03:00` | Daily GTUU time (`HH:MM`) |
| `GITRUN_GTUU_SCHEDULE_TIMEZONE` | `utc` | `utc` or `local` |
| `GITRUN_UPDATE_PUBLIC_KEY_HEX` | official key | Ed25519 public key for release manifests |
| `GITRUN_UPDATE_PUBLIC_KEY_ID` | `gitrun-release-ed25519-v1` | Key identifier |
| `GITRUN_UPDATE_SIGNATURE_REQUIRED` | `true` | Keep `true` |

## Resources and storage
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_CONTAINER_CPUS` | `1` | Per runner container |
| `GITRUN_CONTAINER_MEMORY` | `1g` | Per runner container |
| `GITRUN_CONTAINER_PIDS` | `1024` | PID limit |
| `GITRUN_RUNNER_HOME_SIZE` | `8g` | Runner home size |
| `GITRUN_RUNNER_HOME_BACKEND` | `volume` | `volume` (hardened default) or legacy `tmpfs` (needs a writable rootfs) |
| `GITRUN_SHARED_CACHE_VOLUME` | `gitrun-runner-shared` | Package-manager cache volume |
| `GITRUN_SHARED_CACHE_SCOPE` | `runner` | Broader scopes are explicit trust decisions; a shared cache can carry poisoned artifacts between jobs |
| `GITRUN_STATE_DIR` | `/var/lib/gitrun` | State |
| `GITRUN_LOG_DIR` | `/var/log/gitrun` | Logs |

## Sandbox
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_RUNNER_ROOTFS_READ_ONLY` | `true` | Read-only root filesystem |
| `GITRUN_RUNNER_WINDOWS_HYPERV_ISOLATION` | `true` | Hyper-V isolation for Windows runners |
| `GITRUN_RUNNER_NETWORK` | `gitrun-runner` | Docker network. Inter-container communication must stay disabled on it |
| `GITRUN_RUNNER_SECCOMP_PROFILE` | `default` | Docker built-in profile. **Never** write `seccomp=default` (Docker reads it as a file path) |
| `GITRUN_RUNNER_APPARMOR_PROFILE` | empty | Optional host-specific profile name |

Disabling a sandbox control requires `GITRUN_GSR_ALLOW_UNSAFE_RUNNER=true` as well; see [Hardening](Security-Hardening-Checklist).

## Resource pressure
| Variable | Default |
|---|---|
| `GITRUN_RESOURCE_PRESSURE_ENABLED` | `true` |
| `GITRUN_RESOURCE_PRESSURE_CPU_PERCENT` | `90` |
| `GITRUN_RESOURCE_PRESSURE_MEMORY_PERCENT` | `90` |
| `GITRUN_RESOURCE_PRESSURE_DISK_PERCENT` | `90` |
| `GITRUN_RESOURCE_PRESSURE_PATHS` | `/var/lib/gitrun;/var/lib/docker` (semicolon-separated) |

Unknown or stale telemetry is shown as unknown, never as a healthy reading.

## GitVault and GSR
| Variable | Default | Notes |
|---|---|---|
| `GITRUN_VAULT_DIR` | empty | Vault directory; empty = disabled |
| `GITRUN_VAULT_GROUPS` | empty | Group membership |
| `GITRUN_GSR_DOCKER_SOCKET_HARDENING` | `true` | |
| `GITRUN_GSR_ALLOW_UNSAFE_RUNNER` | `false` | Master unsafe gate |
| `GITRUN_GSR_COMMAND_POLICY_ENABLED` | `true` | |
| `GITRUN_GSR_COMMAND_BASELINE_BLACKLIST_ENABLED` | `true` | Built-in destructive-pattern blacklist |
| `GITRUN_GSR_COMMAND_BLACKLIST_ENABLED` / `_BLACKLIST` | `false` / empty | Your own patterns |
| `GITRUN_GSR_COMMAND_WHITELIST_ENABLED` / `_WHITELIST` | `false` / empty | Allow-only mode |
| `GITRUN_GSR_VIOLATION_ACTION` | `kill` | `log_only`, `kill`, `kill_and_ban` |
| `GITRUN_GSR_WORKFLOW_VALIDATION_ENABLED` | `true` | |
| `GITRUN_GSR_ZIZMOR_ENABLED` | `false` | Needs license acceptance |
| `GITRUN_GSR_ZIZMOR_LICENSE_ACCEPTED` | `false` | Set only through the dashboard consent flow |

## Service and socket
`GITRUN_API_SOCKET` (default `/run/gitrun/api.sock`) is read by the in-runner API launcher. `GITRUN_CONFIG_FILE` overrides the config path.

Next: [Dashboard Guide](User-Dashboard-Guide) · [Runners and Scaling](User-Runners-and-Scaling)
