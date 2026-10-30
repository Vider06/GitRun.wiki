# Updates, Rollback and Recovery

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## How updates are trusted
Official releases publish a **signed manifest** (Ed25519, key id `gitrun-release-ed25519-v1`). GitRun verifies signature, checksum, executable and services before applying. `GITRUN_UPDATE_SIGNATURE_REQUIRED` must stay `true`.

## Everyday commands
```bash
gitrun update --check           # read-only: what is newest?
sudo gitrun update              # apply GitRun update (+ doctor gate)
sudo gitrun update --only-containers   # refresh the permanent runner pool only
sudo gitrun update --force      # skips ONLY the post-update doctor gate
```

## When an update goes wrong
| Symptom | Action |
|---|---|
| Update stops with a signature/checksum error | Do not bypass. Confirm the manifest URL and `GITRUN_UPDATE_PUBLIC_KEY_*` |
| Services unhealthy after update | `gitrun doctor`, then `sudo gitrun rollback <BACKUP_PATH>` |
| Update integration itself is broken | `sudo gitrun fix-update` (repairs it, then applies the latest release if newer) |
| Need a clean replacement | `sudo gitrun reinstall` (verified download of the latest official release) |
| Remove everything | `sudo gitrun uninstall` (services, runtime resources, package registration, app data) |

## Doctor
`gitrun doctor` checks: Git and Docker executables, Docker daemon reachability, CLI binary, config-file ownership/permissions, configuration validity, JSON state files, systemd units, and the Control Manager socket.

## Recovery utility
A standalone Recovery utility can repair the unit files (`gitrun.service`, `gitrun-gsr.service`) and protected state when the dashboard itself cannot start. State it manages is protected: unauthorized changes are rejected rather than silently repaired.

## Backups
Updates create a restorable backup before changing anything. Keep `/etc/gitrun/gitrun.env` and `/var/lib/gitrun` in your host backup plan; GitVault data is encrypted at rest but is not a substitute for backups.
