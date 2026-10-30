# Contributing and Releases

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## Workflow
1. Open or find an issue (templates exist for bugs, features, documentation, support and repository maintenance).
2. Fork, branch from `main`, make a focused change.
3. Run fmt, clippy, tests locally ([Build and Test](Developer-Build-and-Test)).
4. Update docs and the matching wiki page.
5. Open a PR using the template; describe behaviour, risks and tests.
6. Respond to review; CI must be green.

## Expectations
- Security-sensitive changes (policy, GSR, updater, vault, privilege boundary) need extra care and tests for the denial paths.
- Do not widen defaults; features that increase access ship disabled.
- Report vulnerabilities privately via `SECURITY.md`.
- Be respectful; see the repository's code of conduct and governance document.

## Release process (maintainers)
1. Update `version.txt` and crate versions; run `scripts/sync-markdown-version.py` so documentation markers match.
2. Add the release to `docs/RELEASE_HISTORY.md`.
3. Build with `scripts/build-release.sh` / `build-deb.sh`.
4. Generate and **sign** the release manifest (Ed25519). Validate it against `release/release-manifest.schema.json`.
5. Publish the GitHub release with the .deb and manifest.
6. Verify on a clean host: install, `gitrun doctor`, `gitrun update --check`.
7. Update this wiki's version markers ([Version Markers](Developer-Version-Markers)).
