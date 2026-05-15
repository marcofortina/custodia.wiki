# Release and Packaging Process

This page is the release-oriented overview. Exact commands and guardrails live in repository documentation and scripts.

## Release principles

- Never release binaries with `dev unknown unknown` metadata.
- Package manifests must include expected server binaries, client CLI artifacts, SDK source snapshots, systemd units, YAML examples under `/usr/share/doc/custodia`, the SQLite backup helper, manpages, and docs.
- Install smoke tests must run against a temporary `DESTDIR`.
- Systemd hardening and audit-log permission guardrails must pass. The server and signer units must keep restrictive defaults such as `NoNewPrivileges=true`, `PrivateDevices=true`, `ProtectSystem=strict`, `ProtectKernelTunables=true` and restricted address families.
- Generated manpages must match release metadata.
- Keyspace release guardrails must pass before publishing 0.1.0 artifacts.

## Suggested release checks

Use [[Release Readiness Matrix|Release-Readiness-Matrix]] as the final sign-off map before publishing artifacts, then follow [[Release Publishing|Release-Publishing]] for tag, draft release, asset upload and checksum verification. Complete [[Security Hardening Final Review|Security-Hardening-Final-Review]] before making a production-ready claim.

```bash
make
make check
make install-smoke
make release-check
VERSION=0.1.0 make release-metadata-check
VERSION=0.1.0 REVISION=1 PACKAGE_NAMES="server client sdk" make package-linux
make package-smoke
make package-install-smoke
make package-checksums
```

## References

- [Build metadata](https://github.com/marcofortina/custodia/blob/master/docs/BUILD_METADATA.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
- [Linux packages](https://github.com/marcofortina/custodia/blob/master/docs/LINUX_PACKAGES.md)
- [Release readiness matrix](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_READINESS_MATRIX.md)
- [API compatibility policy](https://github.com/marcofortina/custodia/blob/master/docs/API_COMPATIBILITY_POLICY.md)
- [Release publishing](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_PUBLISHING.md)
- [Release check](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_CHECK.md)
- [0.1.0 release notes](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_NOTES_0_1_0.md)
- [SDK release policy](https://github.com/marcofortina/custodia/blob/master/docs/SDK_RELEASE_POLICY.md)
- [SDK examples and compatibility matrix](https://github.com/marcofortina/custodia/blob/master/docs/SDK_EXAMPLES_AND_COMPATIBILITY.md)
- [SDK publishing readiness](https://github.com/marcofortina/custodia/blob/master/docs/SDK_PUBLISHING_READINESS.md)
- [SDK test vectors](https://github.com/marcofortina/custodia/blob/master/docs/SDK_TEST_VECTORS.md)

## End-to-end smoke

Before declaring a release candidate ready, run the repository runbook mapped by [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]]. It is intentionally opt-in because it installs binaries, starts services and creates real client profiles.


## Clean package install smoke

Before publishing release artifacts, validate DEB/RPM installation on disposable clean machines with [[Package Clean Install Smoke|Package-Clean-Install-Smoke]]. This complements extraction-based `make package-smoke` and verifies package-manager state, runtime directories, manpages and side-effect-free CLI entrypoints without starting services. For Debian/Ubuntu, use a full clean VM/container without `dpkg` `path-exclude` filters that discard `/usr/share/man` or `/usr/share/doc`; minimized images intentionally remove those files during install and are not valid package-layout smoke targets.


## Lite backup/restore smoke

Before promoting a Lite-capable release candidate, run [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]]. It validates the committed SQLite schema, backup helper and restore integrity on a disposable database. It does not replace off-host backup retention or live restore drills.


## Operational readiness smoke

Before promoting a release candidate, run [[Operational Readiness Smoke|Operational-Readiness-Smoke]] against the exposed bare-metal or Kubernetes endpoint. It validates `/live`, `/ready`, admin status/diagnostics, revocation status and optional Web login reachability using admin mTLS without mutating Custodia state.

## Server installation sign-off

Before publishing release notes, confirm the server install runbooks remain aligned: [[Bare-Metal Full Install|Bare-Metal-Full-Install]] and [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]].
