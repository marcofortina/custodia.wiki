# Architecture Decisions

This page summarizes major decisions. Detailed implementation history lives in the phase closure pages and implementation ledger.

## One product, one server binary

Custodia Lite and Full are runtime profiles selected by configuration. They are not separate products and not separate server executables.

## Structured YAML runtime config

Runtime configuration is structured YAML for `custodia-server` and `custodia-signer`.

Checker `.env.example` files are not runtime configuration; they are explicit inputs for offline readiness/check tooling.

## Signer separation

Client certificate signing is handled by `custodia-signer`, not by the vault server.

## Metadata-only server boundary

The server must never become a decryption service or a public-key trust oracle. It may store application public-key metadata for discovery, but not private keys, DEKs, plaintext or trust decisions.

## Client crypto remains local

The client ecosystem supports local encryption/decryption and shares only opaque payloads with the server.

## Packaging is product-critical

Systemd units, manpages, install smoke tests, package manifests, and file permission docs are treated as first-class product artifacts.
