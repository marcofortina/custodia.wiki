# End-to-End Operator Smoke

Use this page when validating a Custodia release candidate across the public
Quickstart workflow. The canonical versioned runbook lives in the repository:

- [docs/END_TO_END_OPERATOR_SMOKE.md](https://github.com/marcofortina/custodia/blob/master/docs/END_TO_END_OPERATOR_SMOKE.md)

The smoke is intentionally opt-in because it installs binaries, starts services,
creates real client profiles and writes Lite backup artifacts. Run it only on
disposable release-candidate hosts or VM snapshots.

## Roles

- Server/admin host: source install, Lite bootstrap, Web MFA, systemd, admin status and diagnostics.
- Alice client host: source install, enrollment, key publish, put/get and share source.
- Bob client host: source install, enrollment, key publish and share target.
- Kubernetes: use the Web Console for enrollment tokens and run Alice/Bob from external client hosts.

Do not `kubectl exec` into application pods for normal client onboarding.
