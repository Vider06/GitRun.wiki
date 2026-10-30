# VMs and Logic Containers

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

**Logic Containers** let a job say *what it needs* ("a Windows build host") while GitRun decides *where it runs*. A rule matches job labels and selects a backend: a Docker image or a **VM**.

GitRun ships no guest images and installs no hypervisor. You provide the base disk image and the hypervisor (KVM/libvirt or VirtualBox).

## VM definition fields
| Field | Meaning |
|---|---|
| `name` | Unique VM name |
| `hypervisor` | `Kvm` or `VirtualBox` |
| `base_disk_image` | Path to your base image |
| `memory_mb`, `cpus` | Guest size |
| `docker_port` | Docker endpoint port inside the guest |
| `docker_tls_cert_dir` | Directory containing `ca.pem`, `cert.pem`, `key.pem` for authenticated Docker TLS |
| `activation` | Activation mode (below) |
| `is_windows` | Windows guest flag |

Manage definitions in **General settings → VM lifecycle** or the terminal console. Files are root-owned and written by validated privileged helpers.

## Activation modes
| Mode | Status |
|---|---|
| `Standard` | Supported |
| `AlwaysOnExperimental` | Supported, experimental |
| `EphemeralSnapshotRollback`, `EphemeralVm` | Reserved; current validation refuses them |

## Matching rules
Rules match on labels and name a backend (Docker image, or a VM by name). Edit them in the repository view (**Logic Containers matching rules**); they are saved through a validated, authenticated payload. Per container you control connect/read/write/execute/melt/mountable and the allowed melt targets.

## Hypervisor fallback
If a VM cannot start on its preferred hypervisor, a **pending hypervisor decision** appears: **Retry KVM** or **Use VirtualBox**. Nothing switches silently.

## Requirements checklist
- KVM: `virsh`, `qemu-img`, access to `/dev/kvm`.
- VirtualBox: `VBoxManage`.
- Docker TLS certificates present and readable by GitRun only.
- Network path from the host to the guest Docker port.

## Common failures
See [Common Errors](Troubleshooting-Common-Errors): "VM definition rejected", "Docker TLS directory missing", "hypervisor not found".
