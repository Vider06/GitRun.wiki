# Workflow Policy and Permissions

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## Model
Policy lives in `{state_dir}/gitrun-settings.json` (default `/var/lib/gitrun/gitrun-settings.json`).

1. **Global** policy: which APIs and operations exist at all. **Default: nothing enabled.**
2. **Per-repository** policy: may further *allow within* what global enables, or *inherit*. A repository can never exceed the global policy.
3. **Docker policy** per repository: direct socket access, allowed GitDockRun job names, allowed logical containers, host-mount rules.
4. **GSR** still validates each request regardless of policy.

## Change it
- Dashboard: **Privacy & Security → Global API allowlists** and each **Repository** view.
- Inspect: `gitrun settings`, `gitrun api-policy GitDockRun --operation execute`.
- Do not edit the JSON while the services run unless you must; the dashboard writes atomically and validates.

## Host mounts (GitDockRun mount)
Rules name a `source` path, whether descendants are covered (`recursive`), `read_only` and `allow`. Principle of least privilege: allow only read-only, narrow paths; deny sensitive paths such as `/etc`, `/var/lib/docker` and home directories.

## Logic container policy
Per container: connect, read, write, execute, melt, mountable and the allowed melt targets. Start with read-only and add execute only when needed.

## Practical recipe
1. Run `gitrun check-compatibility` on the repo's workflows.
2. Open the repository view and read **Detected GitDockRun calls**.
3. Enable only those operations, globally then per repo.
4. Re-run the workflow; failures name the denied API/operation. See [Common Errors](Troubleshooting-Common-Errors).
