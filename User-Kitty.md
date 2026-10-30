# Kitty Smart Scheduler

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->.

**Kitty** is GitRun's optional predictive layer. It looks at queue history and workflow patterns and can *suggest or pre-warm* capacity. The deterministic scheduler ([Runners and Scaling](User-Runners-and-Scaling)) remains the authority: Kitty never raises the pool above `GITRUN_MAX_RUNNERS`, never touches busy runners, and every decision is bounded and logged.

## Where to configure
**App settings → Kitty** in the dashboard, or the terminal console. Settings are validated; unsafe ownership of the Kitty state files is rejected.

## Concepts
- **Warm pool**: keep a few runners ready ahead of predicted demand, with a minimum hold time (UI range 300–3600 s).
- **Dispatch**: allow Kitty to act on predictions rather than only report them.
- **Fast-stop guard**: an optional maximum runtime after which runaway runs can be flagged; `0` means disabled.
- **Workflow model**: status of the learned model is shown in App settings.

## Adoption path
1. Run the deterministic scheduler for a while and watch queue times.
2. Enable Kitty in observe/advisory mode and compare its suggestions.
3. Enable dispatch only after its suggestions match what you would do manually.

Kitty is advisory by design. If it misbehaves, disabling it returns GitRun to the plain `clamp(busy+queued, min, max)` behaviour with no data loss.
