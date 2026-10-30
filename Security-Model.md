# Security Model

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

> **Trust statement.** GitRun reduces risk for trusted or semi-trusted repositories. It does **not** make arbitrary untrusted code safe on a sensitive host. Keep GitRun hosts dedicated, patched and network-segmented.

## Trust boundaries
| Boundary | Protection |
|---|---|
| Workflow → runner container | Dropped capabilities, no-new-privileges, read-only root filesystem, PID/CPU/memory limits, private runner network |
| Runner → host | No Docker socket by default; the Git*Run API over a Unix socket instead, gated by policy and GSR |
| Dashboard → root actions | Unprivileged UI; privileged helpers via the Control Manager with validated input |
| Updates | Signed manifest (Ed25519), checksum, executable and service checks |
| Secrets | GitVault: encrypted at rest, metadata-only listing, no value read-back |

## Runner container hardening (defaults)
Capabilities dropped (a minimal set added back), `no-new-privileges`, read-only root with explicit writable mounts (runner home, cache, runtime), a small tmpfs for `/tmp`, seccomp `default`, optional AppArmor, and a dedicated Docker network with inter-container communication disabled.

## GSR layers
GSR (GitSecureRun) is mandatory in both runner profiles and works in four layers: workflow validation before jobs, the API gate, a command agent and exec supervisor inside runners, and a host-side watchdog/poller that raises security events. See [GSR and GitVault](Security-GSR-and-GitVault).

## Default-deny
Every Git*Run API is denied until enabled; repository policy can only narrow it.

## Dangerous switches
Disabling socket hardening, read-only rootfs or Hyper-V isolation requires the **unsafe-runner gate** (`GITRUN_GSR_ALLOW_UNSAFE_RUNNER=true`). Treat that gate as "this host is now a shared trust zone".

## What GitRun does not protect against
- A malicious workflow in a repository you allowed direct Docker-socket access to: the socket is root-equivalent.
- Poisoned shared caches when you widen `GITRUN_SHARED_CACHE_SCOPE`.
- A compromised GitHub credential: scope PATs/Apps to the minimum (runner administration on the specific repos).
- Kernel or hypervisor escapes: keep the host patched; prefer `GITRUN_EPHEMERAL=true` or VM-backed jobs for riskier code.

## Reporting
Follow the repository's [SECURITY.md](https://github.com/Vider06/GitRun/blob/main/SECURITY.md). Do not open public issues for exploitable bugs.
