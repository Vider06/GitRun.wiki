# Diagnostic Playbooks

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

## 1. "My jobs never start"
1. `gitrun doctor`: anything red? Fix that first.
2. Dashboard Overview: are runners listed as online? If none, check the credential and `GITRUN_REPOSITORIES`.
3. Compare the workflow's `runs-on` with `gitrun config | grep -i labels`.
4. `journalctl -u gitrun.service -n 100` for GitHub or Docker errors.
5. Verify desired size: `gitrun desired MIN MAX BUSY QUEUED`.
Expected result: runners online, queued count falls to 0.

## 2. "A job was killed and I don't know why"
1. Dashboard → Logs → Security events; find the matching time.
2. Identify the rule (baseline, custom blacklist, whitelist, API gate).
3. Set `GITRUN_GSR_VIOLATION_ACTION=log_only` temporarily, re-run, read the event details.
4. Fix the workflow or narrow your list; restore `kill`.

## 3. "GitDockRun / API call denied"
1. `gitrun api-policy GitDockRun --operation execute`: is it supported and enabled?
2. `gitrun settings`: global vs repository policy.
3. Repository view → Detected GitDockRun calls; enable exactly those.
4. Re-run. A repository override cannot exceed the global policy.

## 4. "Everything broke after an update"
1. `gitrun doctor`.
2. `sudo gitrun fix-update` if the update machinery is damaged.
3. `sudo gitrun rollback <backup-path>` to return to the previous working state.
4. `gitrun update --check` before trying again.

## 5. "Host is overloaded"
1. Overview → Host resource pressure; read CPU/memory/disk against thresholds.
2. Lower `GITRUN_MAX_RUNNERS` or per-container limits.
3. Free disk: Docker images/volumes (`docker system df`), runner homes.
4. Consider `GITRUN_HOST_PROFILE=small`.

## 6. "Is my workflow compatible?"
`gitrun check-compatibility .github/workflows` → fix each finding by its code (see [CLI Reference](User-CLI-Reference)).

## 7. Collect a support bundle
```bash
gitrun --crates
gitrun doctor
gitrun config            # contains no token field
journalctl -u gitrun.service -u gitrun-gsr.service -n 200 --no-pager
```
Redact repository names if private before posting.
