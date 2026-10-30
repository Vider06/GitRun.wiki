# Runners and Scaling

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## The sizing rule
`desired = clamp(busy + queued, MIN, MAX)`

Check any scenario with `gitrun desired MIN MAX BUSY QUEUED`.

## Permanent vs dynamic
- **Permanent runners** (`GITRUN_MIN_RUNNERS`) are the always-ready floor.
- **Dynamic runners** are added when demand exceeds the floor, up to `GITRUN_MAX_RUNNERS`, and removed after `GITRUN_IDLE_TIMEOUT` seconds idle.
- Jobs routed to a dock target or a Logic Container rule need **dedicated dynamic runners** with routing markers.

## One scheduler cycle (every `GITRUN_POLL_INTERVAL` s)
1. Read repository state from GitHub (queued jobs, runners). Per-repo rate-limit backoff protects the API.
2. Drop containers that have exited.
3. **Recovery pass**: busy runners are *never* touched. Offline or non-running managed runners are restarted, and missing registrations recreated, after `GITRUN_CONTAINER_RECOVERY_COOLDOWN`.
4. **Top-up**: bring permanents to the minimum first, then dynamic overflow toward the desired count.
5. **Scale-down**: remove idle dynamic runners after the idle timeout, back toward the minimum.
6. Host **resource pressure** (CPU/memory/disk/paths) can hold new work; stale telemetry is treated as unknown.

## Isolation choices
| Setting | Effect |
|---|---|
| `GITRUN_EPHEMERAL=true` | One job, then the runner is gone: strongest per-job isolation, slower startup |
| `GITRUN_RUNNER_HOME_BACKEND=volume` | Hardened default; removed with the container |
| `GITRUN_RUNNER_ROOTFS_READ_ONLY=true` | Package installs into the root filesystem fail by design |
| `GITRUN_SHARED_CACHE_SCOPE=runner` | Cache is not shared across runners |

## Host profiles
`GITRUN_HOST_PROFILE` = `small`, `standard` or `large` selects a sizing preset so min/max/resources suit the machine. Explicit values you set still win.

## GTUU (permanent-runner maintenance)
When a new runner image is available, GTUU replaces **permanent** containers **one at a time**, keeps the old runner until its replacement is online, and skips busy runners. Dynamic runners pick up the new image naturally. A lock file prevents concurrent runs. Schedule with `GITRUN_AUTO_CONTAINER_UPDATE`, `GITRUN_CONTAINER_UPDATE_TIME`, `GITRUN_GTUU_SCHEDULE_TIMEZONE`; run by hand with `gitrun gtuu`.

## Sizing guidance
- Start at min 1–2 on a small box; raise only when queue time hurts.
- Memory per runner × max must fit in host RAM with headroom: `GITRUN_CONTAINER_MEMORY` × `GITRUN_MAX_RUNNERS`.
- Heavy builds: raise `GITRUN_CONTAINER_CPUS`/memory and lower max rather than the reverse.
