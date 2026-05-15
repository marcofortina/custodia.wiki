# Release Readiness Matrix

This page is the wiki-level orientation for release-candidate sign-off. Exact
commands live in the repository documentation, especially
[docs/RELEASE_READINESS_MATRIX.md](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_READINESS_MATRIX.md).

## Gates

| Gate | Purpose |
| --- | --- |
| Repository baseline | `make release-check` validates tests, builds, language checks and repository guardrails. |
| Helm render safety, including Web MFA Secret and PKCS#11 delivery guardrails | `make helm-check` validates Full/Lite examples and fail-closed unsafe chart combinations. |
| Package payload smoke | `make package-smoke` validates package payload layout before install. |
| Release publishing | [[Release Publishing|Release-Publishing]] validates tag, draft release, uploaded assets and downloadable checksums. |
| Package clean install smoke | [[Package Clean Install Smoke|Package-Clean-Install-Smoke]] validates DEB/RPM package-manager installation on disposable clean machines. |
| Lite backup/restore smoke | [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]] validates SQLite Lite backup and restore on disposable data. |
| End-to-end operator smoke | [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] validates the public source/bare-metal first-use path. |
| Kubernetes runtime smoke | [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] validates an already installed Kubernetes release without entering pods. |
| Operational readiness smoke | [[Operational Readiness Smoke|Operational-Readiness-Smoke]] validates live/readiness/status/diagnostics/revocation endpoints. |
| Production readiness gate | Repository `docs/PRODUCTION_READINESS_GATE.md` validates production configuration declarations. |
| Security hardening final review | [[Security Hardening Final Review|Security-Hardening-Final-Review]] records the human security review before a production-ready claim. |
| External evidence gate | Repository `docs/PRODUCTION_EVIDENCE.md` validates references to HSM, WORM, HA, backup, revocation and release evidence. |

## Principle

No single command proves production readiness. Repository checks prove the code
and artifacts; smoke runbooks prove first-use and deployment paths; production
readiness and evidence gates prove external infrastructure assumptions.

## Stop conditions

Stop promotion when any of these happens:

- release checks fail;
- Helm unsafe combinations render;
- package manifests miss expected binaries, docs, manpages, units or examples;
- release assets miss `SHA256SUMS`, `artifacts-manifest.json`, `release-provenance.json` or `custodia-sbom.spdx.json`;
- clean-install package smoke runs on a minimized image that drops `/usr/share/doc` or `/usr/share/man`;
- Kubernetes Lite has no PVC or has more than one server replica;
- operational readiness cannot reach the expected TLS/mTLS endpoints;
- the final security hardening review has open critical findings;
- production/evidence gates point to placeholders or missing files.

## Boundaries

Custodia remains metadata-only. Production evidence must not be replaced by
server-side plaintext handling, DEK unwrap paths, private-key custody,
server-side recipient-envelope generation or public-key trust decisions.

## Kubernetes bootstrap material gate

Before Helm install, verify [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]] has been followed for namespace creation, mTLS, signer, Web MFA, admin browser certificate package handling and Full PKCS#11 delivery decisions.
