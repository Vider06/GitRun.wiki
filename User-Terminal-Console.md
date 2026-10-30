# Terminal Console (`gitrun manage`)

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

`gitrun manage` is a full-screen, keyboard-driven console (Ratatui) for servers without a desktop. It requires an interactive terminal; run non-interactively it refuses to start.

## Sections
Live overview · repository details · runners and scheduler · Kitty and host resources · privacy/security · GitVault · GitSecureRun · logs · recovery · global configuration (structured editor) · VM definitions · Logic Containers · service controls.

## Behaviour
- Configuration is edited through a **structured editor** that validates before saving, never by hand-editing text.
- Logs can be copied from the log view; when the terminal blocks the clipboard, the console falls back to OSC 52.
- The mascot panel needs a terminal of at least about 110×24 and is skipped on smaller ones (`--no-cat` disables it).
- It runs the same **nine baseline checks** as the dashboard's baseline-check panel.
- Privileged operations delegate to the Control Manager; the console itself does not run as root.

## When to use which
| Task | Best tool |
|---|---|
| Daily monitoring on a headless host | `gitrun manage` |
| Scripts and CI | `gitrun` subcommands ([CLI](User-CLI-Reference)) |
| Policy review with explanations | Dashboard ([Dashboard Guide](User-Dashboard-Guide)) |
