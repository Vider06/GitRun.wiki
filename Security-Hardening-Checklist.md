# Hardening Checklist

Applies to GitRun <!-- gitrun-version:start -->1.8.21<!-- gitrun-version:end -->. Tick every item before production.

## Host
- [ ] Dedicated Linux host; Docker API not exposed on the network.
- [ ] `/etc/gitrun/gitrun.env` owned by root, not group/world writable.
- [ ] Host patched; automatic security updates on.
- [ ] Firewall: only needed outbound access (GitHub, your registries).

## GitRun
- [ ] `GITRUN_UPDATE_SIGNATURE_REQUIRED=true`.
- [ ] `GITRUN_GSR_ALLOW_UNSAFE_RUNNER=false`, socket hardening `true`.
- [ ] `GITRUN_RUNNER_ROOTFS_READ_ONLY=true`, home backend `volume`.
- [ ] `GITRUN_SHARED_CACHE_SCOPE=runner`.
- [ ] Runner network keeps inter-container communication disabled.
- [ ] No `seccomp=default` typo: profile value is `default`.

## Policy
- [ ] All APIs disabled except those a repo needs.
- [ ] Direct Docker socket access off for every repository.
- [ ] GitDockRun mounts: read-only, narrow, sensitive paths denied.
- [ ] GSR violation action set to `kill`; custom lists reviewed.

## Credentials
- [ ] GitHub App or fine-grained PAT limited to the connected repositories.
- [ ] App private key file mode `0600`.
- [ ] Vault groups assigned per repository, not globally.

## Process
- [ ] `gitrun doctor` run after every change.
- [ ] Security events reviewed weekly.
- [ ] Riskier repositories use `GITRUN_EPHEMERAL=true` or VM-backed jobs.
- [ ] Rollback path tested once (`gitrun rollback`).
