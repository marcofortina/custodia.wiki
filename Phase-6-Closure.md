# Phase 6 Closure

> Development-history page, not product documentation. For current product documentation, use the repository `README.md` and `docs/` directory.

Phase 6 closes the post-SDK hardening, packaging, runtime-configuration, diagnostics, and project-governance cleanup work that followed Phase 5.

## Scope

Phase 6 focused on making Custodia look and behave like a real installable product rather than only a source-tree implementation.

The scope included:

- web-console final polish and guardrails;
- build, install, package, and release metadata cleanup;
- a single universal server binary for Lite and Full deployments;
- generic systemd unit naming;
- signer runtime YAML configuration;
- real structured YAML configuration sections for server and signer;
- package/readiness/check input cleanup;
- release and reproducibility guardrails;
- offline and optional online doctor diagnostics;
- Wiki/project-history separation from product documentation.

## Completed work

### Deployment and Kubernetes addendum

Post-closure hardening clarified the release deployment model around bare-metal source installs, bare-metal DEB/RPM installs and Kubernetes installs from a Git-built image plus Helm chart. Lite and Full remain runtime profiles rather than separate products. Kubernetes guardrails now include Full/Lite example values, server plus signer Deployments, Lite PVC fail-closed checks and Web Console/API operations for enrollment, future client revocation, revocation status and audit JSONL evidence without entering application pods.


### Web console closure

The web console reached a stable 102% state with:

- single-card login and error layouts;
- generic 4xx/5xx error rendering;
- responsive navigation and polished runtime pages;
- client-side pagination for operational tables;
- AJAX-style refresh controls;
- local CSS/JS assets instead of inline style/script sprawl;
- final guardrails for layout, assets, pagination, and error pages.

### Build and install model

The build model was clarified around one product and one server binary:

- `make` defaults to `all`;
- `make all` runs tests, builds binaries, and builds manpages;
- `make install` supports `PREFIX`, `BINDIR`, `MANDIR`, and `DESTDIR`;
- the default server build is universal for both SQLite and PostgreSQL store backends;
- Lite and Full are runtime configuration profiles, not separate products or separate server binaries.

### Packaging and release hardening

The packaging path was hardened with:

- package manifest guardrails;
- install smoke guardrails;
- manpage generation and package installation;
- server/client/SDK package separation checks;
- release build metadata guardrails;
- reproducible build notes;
- package smoke checks for structured YAML examples installed under documentation paths and the SQLite backup helper.

### Systemd and runtime layout

The runtime service layout was normalized:

- `custodia-server.service` is the server unit name;
- `custodia-signer.service` is the signer unit name;
- obsolete `*-lite.service` example names were removed;
- the server unit uses `/etc/custodia/custodia-server.yaml`;
- the signer unit uses `/etc/custodia/custodia-signer.yaml`;
- signer configuration moved from many `Environment=` entries to YAML configuration;
- systemd hardening checks were added.

### Structured YAML configuration

Configuration moved from flat key/value examples to real structured YAML sections:

- server sections such as `server`, `storage`, `rate_limit`, `web`, `tls`, `deployment`, `signer`;
- signer sections such as `server`, `tls`, `admin`, `ca`, `revocation`, `audit`;
- structured identity lists for `bootstrap_clients`, `admin_client_ids`, and signer admin subjects;
- docs, parser tests, and package smoke guardrails aligned to the structured example shape.

Runtime configuration accepts the documented structured YAML sections. Flat top-level runtime scalar keys are rejected so examples, parser behavior and package smoke checks stay aligned.

### Permissions and operational diagnostics

Operational hardening improved with:

- `docs/FILE_PERMISSIONS.md`;
- audit-log permission guardrails;
- config validation commands for server and signer;
- config template rendering commands;
- `custodia-admin doctor` for read-only server/signer install diagnostics;
- `custodia-client doctor` for local client profile diagnostics;
- doctor documentation and command guardrails.

### Lite/Full migration planning

A runtime config migration planning command was added so operators can compare a source and target server configuration before moving between Lite and Full deployment shapes.

The tool is read-only and planning-oriented. It does not perform automatic data migration.

### Repository and project governance cleanup

Project-history documents were moved out of product documentation and into the Wiki:

- phase closure notes;
- implementation ledger;
- project-history index.

The repository now keeps product documentation in `docs/`, while the Wiki hosts development history and project narrative.

## Verification themes

Phase 6 emphasized guardrails over ad-hoc cleanup. Important verification categories include:

- Go unit tests for config parsing, signer config, doctor commands, and client diagnostics;
- shell syntax checks for packaging and release scripts;
- package smoke checks;
- install smoke checks;
- systemd hardening checks;
- audit-log permission checks;
- structured YAML example shape checks;
- manpage generation checks;
- release metadata checks.

Representative commands:

```bash
go test ./...
make
make check
make man
make install-smoke
bash -n scripts/package-linux.sh scripts/package-smoke.sh scripts/install-smoke.sh
```

## Current boundary

Phase 6 did not add new secret-management semantics. It hardened packaging, runtime configuration, installability, diagnostics, and release readiness.

Custodia remains:

- metadata/ciphertext/envelope-only on the server;
- client-side encryption/decryption only;
- signer-separated for CA operations;
- universal-binary for Lite/Full server deployments;
- configuration-driven rather than product-split.

## Still open

Nothing blocks the Phase 6 closure scope.

Future work outside this closure may include:

- package manifest refinements as public packaging targets evolve;
- release automation refinements after the first public tag;
- additional operator diagnostics if real deployments expose gaps;
- optional shell completions;
- optional SBOM/release artifact improvements if needed.

## Closure statement

Phase 6 is complete at repository level for build/install/package hardening, structured runtime configuration, diagnostic tooling, Wiki separation, and pre-release wording cleanup.
