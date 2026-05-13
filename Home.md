# Custodia Wiki

Custodia is a privacy-first, metadata-only vault for encrypted secrets. The server authenticates clients with mTLS, authorizes access, stores opaque ciphertext and recipient envelopes, and never handles plaintext, DEKs, application private keys, or client-side trust decisions.

This Wiki is the public project portal. It is intentionally separated from the repository's versioned product documentation:

- **Product documentation:** https://github.com/marcofortina/custodia/tree/master/docs
- **Current code and releases:** https://github.com/marcofortina/custodia
- **Planning and active work:** GitHub Projects
- **Development history and phase closure notes:** this Wiki

## Quick links

- **Install Custodia:** [[Start Here|Start-Here]]
- **Understand the architecture:** [[Architecture Overview|Architecture-Overview]]
- **Understand the security boundary:** [[Security Principles|Security-Principles]]
- **Choose deployment target and profile:** [[Deployment Matrix|Deployment-Matrix]]
- **Choose Lite or Full:** [[Lite vs Full|Lite-vs-Full]]
- **Configure server and signer:** [[Configuration Guide|Configuration-Guide]]
- **Create clients and secrets:** [[Client Workflows|Client-Workflows]]
- **Diagnose an installation:** [[Diagnostics and Troubleshooting|Diagnostics-and-Troubleshooting]]
- **Run Kubernetes runtime smoke:** [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]], [[Operational Readiness Smoke|Operational-Readiness-Smoke]]
- **Run release-candidate smoke:** [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]]
- **Run Lite backup/restore smoke:** [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]]
- **Package or release Custodia:** [[Release Readiness Matrix|Release-Readiness-Matrix]] · [[Release Publishing|Release-Publishing]] · [[Release and Packaging Process|Release-and-Packaging-Process]]
- **See project history:** [[Project History|Project-History]] · [[Phase 6 Closure|Phase-6-Closure]]

## Wiki rule

This Wiki provides orientation, project history, and narrative explanations. Exact commands, schemas, package contents, and security-sensitive runbooks remain versioned in the repository under `docs/`.


## Repository cleanup status

The repository should keep current product documentation under `docs/`. Development-history pages such as phase closures and the implementation ledger belong in this Wiki, with only a small repository bridge page at `docs/PROJECT_HISTORY.md`.

## Release smoke checks

- [[Release Readiness Matrix|Release-Readiness-Matrix]] maps repository, package, deployment, endpoint and evidence gates.
- [[Security Hardening Final Review|Security-Hardening-Final-Review]] records the final human security review before a production-ready claim.
- [[Package Clean Install Smoke|Package-Clean-Install-Smoke]] documents disposable clean-machine validation for DEB/RPM release artifacts.
- [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]] documents disposable SQLite Lite backup/restore validation.

## Server installation runbooks

- [[Bare-Metal Full Install|Bare-Metal-Full-Install]]
- [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]]
