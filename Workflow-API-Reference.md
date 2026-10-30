# Workflow API Reference

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

Inside a GitRun runner, workflows call small commands (the **Git*Run APIs**) that talk to the host over a Unix socket (`GITRUN_API_SOCKET`, default `/run/gitrun/api.sock`). Every call is checked by the **policy matrix** and by GSR before anything happens. **By default every API is denied**; an operator must enable what a repository needs ([Policy](Workflow-Policy-and-Permissions)).

## The ten APIs

| API | Operations | Purpose |
|---|---|---|
| `GitVaultRun` | read, write, delete, list | Secrets from GitVault |
| `GitDockRun` | connect, disconnect, read, write, execute, melt, mount, unmount | Work with a logical container without the Docker socket |
| `GitSaveRun` | file, logs | Save a workspace file or the job log as an artifact |
| `GitRegisterRun` | register | Register a named entry point (optionally permanent) |
| `GitInstallRun` | install, update | Install or update a package through the controlled path |
| `GitReadRun` | read | Controlled read |
| `GitWriteRun` | write | Controlled write |
| `GitVerifyRun` | verify | Verify a path |
| `GitStatusRun` | status | Report status |
| `GitDispatchRun` | plan | Opt-in: choose a unique per-occurrence runner route |

`gitrun api-list` prints this list from the installed build.

## Argument contracts (required → accepted)

| API / operation | Arguments |
|---|---|
| GitVaultRun read, delete | `name` |
| GitVaultRun write | `name`, `value` |
| GitVaultRun list | none |
| GitDockRun connect, disconnect | `job` |
| GitDockRun read | `path` |
| GitDockRun write | `path`, `value` |
| GitDockRun execute | `command` |
| GitDockRun melt | optional `target` |
| GitDockRun mount | `source`, `target`, `read_only` |
| GitDockRun unmount | `mount_id` |
| GitSaveRun file | `path` |
| GitSaveRun logs | `namefile` |
| GitRegisterRun register | `name`, `entry`, `permanent` |
| GitInstallRun install | `package` (+ optional `version`) |
| GitInstallRun update | `package` |
| GitVerifyRun verify | `path` |

Unknown arguments are rejected (`unknown argument: ...`); missing ones fail with `missing argument: ...`.

## Command-line grammar (launcher)
- `GitDockRun` operations other than connect need `--docked <container-id>`; connect/disconnect use `--job <name>`.
- `--read PATH` (alias `--get`), `--write PATH --value V`, `--melt [--target T]`, `--mount SRC --target <container-path>`, `--unmount ID`.
- `--execute CMD ...` **consumes every remaining argument** as the command; put it last.
- `GitSaveRun --file PATH` or `GitSaveRun --logs --namefile NAME`.
- `GitRegisterRun --name N --entry PATH [--permanent]`.
- `GitDispatchRun --plan --target-job ID --target-workflow PATH --target-labels a,b` (all three targets required).

Dispatch constraints: workflow path must be under `.github/workflows/`, end in `.yml`/`.yaml`, with no `..` and no backslashes; job id ≤ 128 chars of letters, digits, `_`, `-`; at most 32 labels, each ≤ 128 chars of letters, digits, `_ - .`, and none starting `gitrun-route-` or `gitrun-job-`.

## Required environment (set by the runner)
`GITHUB_REPOSITORY` and `RUNNER_NAME` are required. `GITHUB_WORKFLOW` and `GITHUB_JOB` default to `unknown`; `GITHUB_RUN_ID` is optional.

## Output
Calls print framing lines such as `GITRUN <API>`, `GSR VALIDATE: PASS` and a final result. For **secret reads** the value goes to stdout while framing goes to stderr, so `$(GitVaultRun ...)` captures only the secret. Never echo secrets into logs; GitHub masks only values it knows about.

## Example (illustrative)
```yaml
steps:
  - run: GitDockRun --job build-env --connect
  - run: GitDockRun --docked "$ID" --execute make test
  - run: GitSaveRun --logs --namefile test.log
```

Exact flag spelling per operation can be confirmed with `gitrun api-list` and, for your policy, `gitrun api-policy <API> --operation <op>`.
