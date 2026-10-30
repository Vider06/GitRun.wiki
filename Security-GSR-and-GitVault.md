# GSR and GitVault

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## GSR layers
1. **Workflow validation** (`GITRUN_GSR_WORKFLOW_VALIDATION_ENABLED`): static checks on workflows before they run; optional **zizmor** analysis after explicit license acceptance.
2. **API gate**: each Git*Run call is authorized against the policy matrix and repository identity.
3. **Command policy**: an agent and exec supervisor in the runner evaluate commands against the **baseline blacklist** (destructive patterns), your **blacklist** and optional **whitelist**.
4. **Watchdog and host poller** (`gitrun-gsr.service`): watches the runner process and host signals; emits security events to the dashboard Logs.

## Violation actions (`GITRUN_GSR_VIOLATION_ACTION`)
| Value | Effect |
|---|---|
| `log_only` | Record the event; allow |
| `kill` (default) | Terminate the offending job |
| `kill_and_ban` | Terminate and ban the runner from further work |

Start with `log_only` when writing custom lists, switch to `kill` once you see no false positives.

## Custom lists
Blacklist = deny matches. Whitelist = allow only matches (strict mode). Entries are pattern lines; keep them narrow and review the **Security events** log after each change.

## GitVault
- Directory from `GITRUN_VAULT_DIR`; empty means disabled.
- Scopes: **repository**, **group**, **global**; groups are listed in `GITRUN_VAULT_GROUPS` and per repository.
- Dashboard shows metadata only. Values are write-only from the UI.
- Workflows read through `GitVaultRun`; the value is delivered on stdout only, never in framing lines.
- Rotate by writing a new value to the same name; delete removes it.

## Operational rules
- Give each repository only the vault groups it needs.
- Never print a secret; shell `set -x` will leak it.
- Back up the vault directory with the same care as the host's other secrets.
