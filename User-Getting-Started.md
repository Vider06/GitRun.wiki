# Getting Started

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## Requirements
- A dedicated Linux host with **Docker** running. Keep the host and the Docker API private.
- A GitHub credential allowed to manage self-hosted runners on the repositories you connect: a **Personal Access Token** or a **GitHub App** (App ID, Installation ID, private-key PEM path).
- For VM-backed jobs only: KVM/libvirt (`virsh`, `qemu-img`, `/dev/kvm`) or VirtualBox (`VBoxManage`), plus your own guest images. GitRun never ships guest images or installs a hypervisor.
- The prebuilt package is **Debian/Ubuntu amd64** only (not ARM64).

## Install (recommended: .deb)

```bash
VERSION="v1.8.21"   # check GitHub Releases for the newest tag
ASSET="GitRun-${VERSION}-linux-x86_64-deb.deb"
curl -fL --proto '=https' --tlsv1.2 \
  "https://github.com/Vider06/GitRun/releases/download/${VERSION}/${ASSET}" -o "${ASSET}"
sudo apt install "./${ASSET}"
```

APT resolves package dependencies. Docker is **not** installed for you. The package's post-install step keeps `/usr/local/bin/gitrun` as a symlink to the package-owned `/usr/bin/gitrun` (any previous file is preserved as `gitrun.legacy-<timestamp>`) and restarts any active GitRun service.

## Install from source
Only when you deliberately want to build the checkout yourself:

```bash
git clone https://github.com/Vider06/GitRun.git /opt/gitrun-source
cd /opt/gitrun-source
sudo ./scripts/install-server.sh
```

The installer must run as root and requires Docker, a reachable Docker daemon, **Docker Compose v2**, and Rust/Cargo. Other platform scripts live in `scripts/` (`install-macos.sh`, `install-windows.ps1`); the Linux host deployment is the supported control-plane target.

## First-run setup
Pick one interface; both use the same validated backend.

**Desktop GUI** (`gitrun dashboard`, or just `gitrun`): the wizard asks for
1. **Runner profile**: *Minimum* (lightweight tools; toolchains installed by workflows) or *Workbench* (Rust, Docker CLI/Buildx/Compose, PowerShell, GUI build libraries). Both include mandatory GSR protections.
2. **GitHub authentication**: PAT, or GitHub App (the private-key file is secured to mode `0600`).
3. **Repositories** in `owner/repository` form.
Then **Install and start GitRun** (privileged steps request administrator authorization).

**Terminal**:

```bash
gitrun setup --terminal     # guided wizard
gitrun doctor               # verify
gitrun manage               # keyboard-driven console for daily work
```

## Connect a repository

```bash
gitrun connect OWNER/REPOSITORY
```

Uses the configured GitHub authentication. Repositories live in `GITRUN_REPOSITORIES` (comma-separated, no duplicates).

## Use the runners in a workflow
Runner labels come from `GITRUN_RUNNER_LABELS` (code default `self-hosted,Linux,X64`; the example env file adds `gitrun-ci`).

```yaml
jobs:
  build:
    runs-on: [self-hosted, Linux, X64]
    steps:
      - uses: actions/checkout@v4
      - run: cargo test
```

## Recommended first-day checklist
1. `gitrun doctor` is clean.
2. Set `GITRUN_MIN_RUNNERS` / `GITRUN_MAX_RUNNERS` (or `GITRUN_HOST_PROFILE=small|standard|large`) for your hardware. See [Configuration](User-Configuration-Reference).
3. Review who can change workflows in each connected repo. A workflow can use everything inside its runner.
4. Keep **direct Docker-socket access disabled** unless you fully trust the repository.
5. Run `gitrun check-compatibility` against your workflows ([CLI Reference](User-CLI-Reference)).
6. Leave Kitty off until the deterministic scheduler behaves as expected ([Kitty](User-Kitty)).

## Where things live

| Path | Purpose |
|---|---|
| `/etc/gitrun/gitrun.env` | Main configuration (root-owned) |
| `/var/lib/gitrun` | State dir (`GITRUN_STATE_DIR`) |
| `/var/log/gitrun` | Logs (`GITRUN_LOG_DIR`) |
| `/run/gitrun/api.sock` | Workflow API socket (`GITRUN_API_SOCKET`) |
| `/usr/share/gitrun/library` | Main Library reference files |
| `gitrun.service` | Scheduler (`gitrun scheduler`) |
| `gitrun-gsr.service` | GSR watchdog (`gitrun gsr-watchdog`) |
| `gitrun-control.service` | Privileged Control Manager (`gitrun control-manager`) |

Next: [CLI Reference](User-CLI-Reference) · [Dashboard Guide](User-Dashboard-Guide) · [Troubleshooting](Troubleshooting-Common-Errors)
