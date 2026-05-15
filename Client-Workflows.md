# Client Workflows

Custodia clients authenticate to the server with mTLS and encrypt/decrypt secret values locally with application crypto keys.

Custodia client workflows address secrets by `namespace + key`, with `namespace=default` when omitted. The detailed semantics are tracked in [[Secret Keyspace Model|Secret-Keyspace-Model]].

## Client-only install

Client hosts install only the `custodia-client` package or run the source client-only install path. Alice/Bob hosts do not need `/etc/custodia`, `/var/lib/custodia`, `/var/log/custodia`, a `custodia` service user or server systemd units. The package installs the CLI, manpage and client smoke documentation under `/usr/share/doc/custodia-client/`.

## Common workflow

1. Admin creates a short-lived one-shot enrollment token with `custodia-admin client enrollment create --ttl 15m`.
2. Admin transfers the printed server URL and enrollment token to the client host. The server URL comes from the server YAML `server.url` value, must be reachable from the client host and must match the server certificate SAN.
3. Client enrolls with `custodia-client mtls enroll --client-id ID --server-url URL --enrollment-token TOKEN`. TLS verification is enabled by default; `--insecure` is only for disposable first-run labs with an untrusted local CA. For real remote clients, follow [[Client Trusted CA|Client-Trusted-CA]] first and remove `--insecure`.
4. The client mTLS private key and CSR are generated locally; only the CSR plus token are submitted to Custodia.
5. Client generates a local X25519 application crypto key with `custodia-client key generate --client-id ID`.
6. Client writes a local JSON profile with `custodia-client config write --client-id ID`; the server URL is read from the enrolled profile.
7. Client validates the standard profile with `custodia-client doctor --client-id ID --online`.
8. Client creates encrypted secrets with `custodia-client secret put --client-id ID --key KEY [--namespace NS]`.
9. Client reads and decrypts locally with `custodia-client secret get --client-id ID --key KEY [--namespace NS]`.
10. Client shares by rewrapping the DEK for another recipient with `custodia-client secret share --client-id ID --key KEY [--namespace NS]`.
11. Owners revoke future access with `custodia-client secret access revoke --client-id ID --key KEY --target-client-id TARGET --yes`.
12. Destructive deletes require `custodia-client secret delete --client-id ID --key KEY --yes`; owners must revoke active shares first or use `--cascade`.

## Standard client profile

Enrollment and client files are per Linux user under `$XDG_CONFIG_HOME/custodia/<client_id>`, or `$HOME/.config/custodia/<client_id>` when `XDG_CONFIG_HOME` is not set. Client-only hosts do not need `/etc/custodia`, `/var/lib/custodia`, `/var/log/custodia`, a `custodia` service user or server systemd units.

## Smoke workflow

The first-run smoke path no longer requires copying generated `secret_id` values between clients. Alice and Bob use the same namespace/key pair, and Bob resolves the shared secret from his visible keyspace after Alice grants access.

The canonical first-run encrypted workflow is the Alice/Bob runbook:

- [Alice/Bob encrypted secret smoke test](https://github.com/marcofortina/custodia/blob/master/docs/CUSTODIA_ALICE_BOB_SMOKE.md)
- [Client trusted CA setup](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_TRUSTED_CA.md)

## SDKs

- [Client libraries matrix](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_LIBRARIES.md)
- [SDK examples and compatibility matrix](https://github.com/marcofortina/custodia/blob/master/docs/SDK_EXAMPLES_AND_COMPATIBILITY.md)
- [SDK test vectors](https://github.com/marcofortina/custodia/blob/master/docs/SDK_TEST_VECTORS.md)
- [Go SDK](https://github.com/marcofortina/custodia/blob/master/docs/GO_CLIENT_SDK.md)
- [Python SDK](https://github.com/marcofortina/custodia/blob/master/docs/PYTHON_CLIENT_SDK.md)
- [Node.js / TypeScript SDK](https://github.com/marcofortina/custodia/blob/master/docs/NODE_CLIENT_SDK.md)
- [Java SDK](https://github.com/marcofortina/custodia/blob/master/docs/JAVA_CLIENT_SDK.md)
- [C++ SDK](https://github.com/marcofortina/custodia/blob/master/docs/CPP_CLIENT_SDK.md)
- [Rust SDK](https://github.com/marcofortina/custodia/blob/master/docs/RUST_CLIENT_SDK.md)
- [Bash SDK helper](https://github.com/marcofortina/custodia/blob/master/docs/BASH_SDK.md)
