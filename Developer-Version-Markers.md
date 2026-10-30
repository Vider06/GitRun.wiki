# Version Markers

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

**Version markers** are standardized text references that say which GitRun version a file refers to. They make versions recognizable and **machine-checkable**, so documentation cannot silently fall behind.

## Where to put them
Where the version is useful and is meant to follow the current release: READMEs, operational documentation, manifests and release metadata. **Not** on every file, and **not** on notes describing historical versions.

## Format
GitRun's checker (`scripts/sync-markdown-version.py`) recognises start/end markers around the version text:

```markdown
<!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->
```

Everything between the two comments is replaced by the current content of `version.txt`. The single-comment form `<!-- gitrun-version: 1.8.21 -->` is not what the script reads.

## Rules
- One uniform format, easy to find with a script.
- Markers sit inside operational text ("Applies to GitRun <marker>"), never inside code blocks you intend to copy.
- Historical entries (release history, changelog lines) carry **no** marker.

## In this wiki
Every operational page has one marker line. After a release, run the helper shipped with the wiki:

```bash
python3 tools/sync-wiki-version.py /path/to/GitRun/version.txt wiki/
```

It rewrites the text between markers in every `.md` file and prints which files changed. Use `--check` to fail CI when any marker is stale.
