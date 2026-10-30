# Build and Test

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## Prerequisites
- Stable Rust (edition per workspace `Cargo.toml`), `cargo`, `git`.
- Docker for runtime tests.
- Dashboard (Tauri 2) on Linux needs GTK 3 and WebKitGTK development packages.

## Everyday commands
```bash
git clone https://github.com/Vider06/GitRun.git && cd GitRun
cargo build                    # debug build of the workspace
cargo test --workspace         # unit + integration tests
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
./target/debug/gitrun --crates # confirm crate versions
```

Run one crate: `cargo test -p gitrun-core`. Run the CLI from source: `cargo run -p gitrun-cli -- doctor`.

## Scripts (`scripts/`)
| Script | Use |
|---|---|
| `install-server.sh` | Build and install from a checkout (root) |
| `build-deb.sh` | Build the .deb package |
| `build-release.sh` | Release build and manifest steps |
| `test-runtime-contracts.sh` | Runtime contract tests against Docker |
| `sync-markdown-version.py` | Check/sync [version markers](Developer-Version-Markers) |

## Dashboard
Rust backend: `crates/gitrun-dashboard-tauri/src-tauri`. Frontend files: `dist/index.html`, `dist/js/app.js`, `dist/js/views/*.js`, `dist/js/setup.js`. Dev run: `cargo tauri dev` from the dashboard crate (needs the Tauri CLI).

## CI
`.github/workflows/` contains CI, release and related workflows. CI must be green before merge; run fmt, clippy and tests locally first.

## Writing tests
- Put unit tests next to the code; integration tests in `tests/`.
- Test the failure paths: invalid input must fail closed with a clear error.
- Scheduler logic should be tested as pure functions on desired/actual state (see how `desired_count` and reconcile are tested).
