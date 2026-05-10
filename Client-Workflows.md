# Client Workflows

Custodia clients authenticate to the server with mTLS and encrypt/decrypt secret values locally with application crypto keys.

## Common workflow

1. Client generates an mTLS key and CSR with `custodia-client mtls generate-csr --client-id ID`.
2. Admin signs the CSR with `custodia-admin client sign-csr` and returns the certificate plus public CA certificate.
3. Client installs the returned public material with `custodia-client mtls install-cert --client-id ID`.
4. Client generates a local X25519 application crypto key with `custodia-client key generate --client-id ID`.
5. Client writes a local JSON profile with `custodia-client config write --client-id ID --server-url URL`.
6. Client validates the standard profile with `custodia-client doctor --client-id ID --online`.
7. Client creates encrypted secrets with `custodia-client secret put --client-id ID`.
8. Client reads and decrypts locally with `custodia-client secret get --client-id ID`.
9. Client shares by rewrapping the DEK for another recipient with `custodia-client secret share --client-id ID`.

## Standard client profile

Client files are per Linux user under `$XDG_CONFIG_HOME/custodia/<client_id>`, or `$HOME/.config/custodia/<client_id>` when `XDG_CONFIG_HOME` is not set. Client-only hosts do not need `/etc/custodia`, `/var/lib/custodia`, `/var/log/custodia`, a `custodia` service user or server systemd units.

## Smoke workflow

The canonical first-run encrypted workflow is the Alice/Bob runbook:

- [Alice/Bob encrypted secret smoke test](https://github.com/marcofortina/custodia/blob/master/docs/CUSTODIA_ALICE_BOB_SMOKE.md)

## SDKs

- [Client libraries matrix](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_LIBRARIES.md)
- [Go SDK](https://github.com/marcofortina/custodia/blob/master/docs/GO_CLIENT_SDK.md)
- [Python SDK](https://github.com/marcofortina/custodia/blob/master/docs/PYTHON_CLIENT_SDK.md)
- [Node.js / TypeScript SDK](https://github.com/marcofortina/custodia/blob/master/docs/NODE_CLIENT_SDK.md)
- [Java SDK](https://github.com/marcofortina/custodia/blob/master/docs/JAVA_CLIENT_SDK.md)
- [C++ SDK](https://github.com/marcofortina/custodia/blob/master/docs/CPP_CLIENT_SDK.md)
- [Rust SDK](https://github.com/marcofortina/custodia/blob/master/docs/RUST_CLIENT_SDK.md)
- [Bash SDK helper](https://github.com/marcofortina/custodia/blob/master/docs/BASH_SDK.md)
