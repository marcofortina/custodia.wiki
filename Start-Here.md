# Start Here

Use this page as the short navigation map for first-time readers.

## New user path

1. Read [[What is Custodia?|What-is-Custodia]].
2. Read [[Security Principles|Security-Principles]].
3. Choose [[Deployment Matrix|Deployment-Matrix]] and [[Lite vs Full|Lite-vs-Full]]. For Kubernetes, also read [[Kubernetes Operations|Kubernetes-Operations]].
4. Follow the repository quickstart: [docs/QUICKSTART.md](https://github.com/marcofortina/custodia/blob/master/docs/QUICKSTART.md).
5. Validate configuration with `custodia-server config validate` and `custodia-signer config validate`.
6. Run diagnostics with [docs/DOCTOR.md](https://github.com/marcofortina/custodia/blob/master/docs/DOCTOR.md).
7. Run the Alice/Bob smoke workflow: [docs/CUSTODIA_ALICE_BOB_SMOKE.md](https://github.com/marcofortina/custodia/blob/master/docs/CUSTODIA_ALICE_BOB_SMOKE.md). On client-only hosts, install only `custodia-client`; do not install server packages unless the host is intentionally also a server/admin node. For production-style client enrollment without `--insecure`, follow [[Client Trusted CA|Client-Trusted-CA]].

## Operator path

- [[Configuration Guide|Configuration-Guide]]
- [[Signer and CA Model|Signer-and-CA-Model]]
- [[Diagnostics and Troubleshooting|Diagnostics-and-Troubleshooting]]
- [[Deployment Matrix|Deployment-Matrix]]
- [[Installation and Packaging|Installation-and-Packaging]]
- [File permissions reference](https://github.com/marcofortina/custodia/blob/master/docs/FILE_PERMISSIONS.md)

## Contributor path

- [[GitHub Projects Workflow|GitHub-Projects-Workflow]]
- [[Roadmap]]
- [[Architecture Decisions|Architecture-Decisions]]
- [[Project History|Project-History]]
- https://github.com/marcofortina/custodia/blob/master/CONTRIBUTING.md

## Release-candidate smoke

- [[Release Readiness Matrix|Release-Readiness-Matrix]] gives the final sign-off order for repository, package, deployment, endpoint and evidence gates.
- [[Release Publishing|Release-Publishing]] covers tag, draft release, asset upload and checksum verification.
- [[Security Hardening Final Review|Security-Hardening-Final-Review]] is the final human security checklist before a production-ready claim.
- [[Package Clean Install Smoke|Package-Clean-Install-Smoke]] validates DEB/RPM package-manager installation on disposable clean machines.
- [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] validates that the public Quickstart still works across server/admin, Alice, Bob, Web Console checkpoints and Lite backup.
- [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]] validates SQLite Lite backup helper and restore integrity on a disposable database.
- [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] validates an already installed Kubernetes release without entering application pods.
- [[Operational Readiness Smoke|Operational-Readiness-Smoke]] validates exposed operator endpoints for a running release candidate.

## Server install deep dives

- [[Bare-Metal Full Install|Bare-Metal-Full-Install]]
- [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]]
