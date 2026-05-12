# Bare-Metal Full Install

Use this page when installing `custodia-server` plus `custodia-signer` on a bare-metal or VM host with the Full profile. The repository source of truth is [docs/BARE_METAL_FULL_INSTALL.md](https://github.com/marcofortina/custodia/blob/master/docs/BARE_METAL_FULL_INSTALL.md).

## Boundary

Full is not a bigger Lite. It requires external production dependencies:

- PostgreSQL/CockroachDB-compatible store;
- Valkey-compatible rate limiter;
- PKCS#11/HSM or equivalent signer custody;
- WORM/SIEM/object-lock audit evidence;
- production readiness and evidence gates.

Do not run Full with SQLite, memory rate limiting or a missing PKCS#11 signing bridge.

## Source install path

For a server-only source host:

```bash
make build-server man
sudo make install-server PREFIX=/usr/local
```

Then create the `custodia` runtime user/directories and copy the Full examples from `/usr/local/share/doc/custodia/` into `/etc/custodia/` before editing them. Without this copy step, `/etc/custodia/custodia-server.yaml` does not exist on a source install. Set `CUSTODIA_DOC_DIR=/usr/local/share/doc/custodia` for later production-readiness template copies, and set `CUSTODIA_SERVER_NAME` before endpoint smoke commands so derived URLs do not expand to an empty host. After that, place TLS/client-CA/signer material, edit `/etc/custodia/custodia-server.yaml` and `/etc/custodia/custodia-signer.yaml`, configure Web MFA, validate configs and run production checks before starting systemd.

## Package install path

Install `custodia-server`, copy the Full YAML examples from `/usr/share/doc/custodia/`, set `CUSTODIA_DOC_DIR=/usr/share/doc/custodia`, set `CUSTODIA_SERVER_NAME` before endpoint smoke commands, replace every placeholder and validate before starting services.

## Required verification

```bash
sudo -u custodia custodia-server config validate --config /etc/custodia/custodia-server.yaml
sudo -u custodia custodia-signer config validate --config /etc/custodia/custodia-signer.yaml
sudo cp "$CUSTODIA_DOC_DIR/production-readiness.env.example" /etc/custodia/production-readiness.env
sudo editor /etc/custodia/production-readiness.env
sudo custodia-admin production check --env-file /etc/custodia/production-readiness.env
sudo systemctl enable --now custodia-server custodia-signer
sudo -u custodia custodia-admin doctor
```

For source installs set `CUSTODIA_DOC_DIR=/usr/local/share/doc/custodia`; for package installs set `CUSTODIA_DOC_DIR=/usr/share/doc/custodia`. The production readiness env file is offline evidence input, not a systemd runtime `EnvironmentFile`.

The Full example includes passkey fields. Keep the first rehearsal TOTP-only by setting `web.passkey_enabled: false` unless a WebAuthn/passkey assertion verifier is already installed and configured.

For endpoint verification, use [[Operational Readiness Smoke|Operational-Readiness-Smoke]]. Source installs have `/usr/local/sbin/custodia-operational-readiness-smoke`; package installs have `/usr/sbin/custodia-operational-readiness-smoke`, so package-only hosts do not need the Git checkout for this final server smoke.
