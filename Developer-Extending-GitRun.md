# Extending GitRun

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. Recipes for the most common contributions. Follow each recipe's existing sibling as the pattern.

## Add a CLI command
1. `crates/gitrun-cli/src/main.rs`: add a variant to `enum Command` with a doc comment (it becomes `--help`).
2. Add the match arm in `main()` and the `run_*` function.
3. Add the variant to the exhaustive validation-state mapping (the compiler will point to it).
4. Return exit codes consistently: 0 ok, 1 failed, 2 config error.
5. Add tests and update [CLI Reference](User-CLI-Reference).

## Add or change a configuration variable
1. `gitrun-core/src/config.rs`: field in `Config`, value in `Default`, parsing in the env loader, rules in `validate()`.
2. `config/config.example.env`: document it.
3. If the GUI/TUI edits it, wire the save path; scalar fields appear in the structured editor.
4. Update [Configuration Reference](User-Configuration-Reference).

## Add a Git*Run API or operation
Touch points, in order:
1. `gitrun-core/src/api_policy.rs`: `GitRunApi`/`GitRunOperation`, the `ALL` list, `as_str`, `supports_operation`, `argument_contract`.
2. `gitrun-gsr/src/bin/gitrun-api.rs`: map the invocation name and parse the flags.
3. Runner image Dockerfile: add the symlink name to the launcher.
4. GSR API gate: authorization for the new operation.
5. Execution backend (`gitrun-exe` / scheduler API service): implement it with bounded input/output.
6. `gitrun api-policy` operation list in the CLI (keep it identical to the core list).
7. Settings and dashboard policy UI.
8. Tests for allowed, denied and malformed calls; update [Workflow API Reference](Workflow-API-Reference).

New operations must be **denied by default**.

## Add a dashboard screen
1. Create `dist/js/views/<name>.js`; register it in `dist/js/app.js` navigation and add the nav item in `dist/index.html`.
2. Backend: add a `#[tauri::command]` in `src-tauri/src/lib.rs`, register it in the invoke handler, and allow it in `permissions/dashboard.toml`.
3. Anything needing root must call the Control Manager or a `--*-root` helper; never run privileged code in the UI process.
4. Escape every dynamic string you render; show "unknown" for missing telemetry.

## Add a Kitty setting
Add the field and default to `KittySettings` in `gitrun-smart-scheduler`, validate it, expose it in `app-settings.js` and the save command, and document it in [Kitty](User-Kitty).

## Change VM or Logic Container behaviour
Edit `gitrun-scheduler/src/vm.rs` / `logic_containers.rs`. Validation runs both in the dashboard path and in the privileged writer; keep both consistent. Update [VMs and Logic Containers](User-VMs-and-Logic-Containers).

## Definition of done
Tests pass, fmt/clippy clean, docs and wiki pages updated, no new always-on capability, version markers consistent ([Version Markers](Developer-Version-Markers)).
