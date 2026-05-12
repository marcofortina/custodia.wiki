# Roadmap

This page is a high-level roadmap. The authoritative work queue should live in GitHub Projects.

## First public release goals

- Stable Lite install path.
- Universal server binary supporting SQLite and PostgreSQL backends.
- Structured YAML runtime configuration for server and signer.
- DEB/RPM packaging with systemd units, manpages, and package smoke guardrails.
- Encrypted client CLI for put/get/share/version/revoke/delete.
- Admin and client doctor diagnostics.
- Security model and file permission documentation.
- Release metadata and reproducible build notes.

## Future areas

- More operational diagnostics.
- Optional YAML conversion for offline checker input files.
- Shell completions.
- Stronger release artifact metadata.
- Additional deployment examples.
- Expanded production-readiness runbooks.

## Non-goals

- Server-side plaintext processing.
- Server-side DEK handling.
- Server-side public-key trust decisions.
- Web console private-key bundle export.
