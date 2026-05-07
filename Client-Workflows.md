# Client Workflows

Custodia clients authenticate to the server with mTLS and encrypt/decrypt secret values locally with application crypto keys.

## Common workflow

1. Admin issues an mTLS client certificate.
2. Client generates a local X25519 application crypto key.
3. Client writes a local JSON profile with `custodia-client config write`.
4. Client validates the profile with `custodia-client doctor --config`.
5. Client creates encrypted secrets with `custodia-client secret put`.
6. Client reads and decrypts locally with `custodia-client secret get`.
7. Client shares by rewrapping the DEK for another recipient with `custodia-client secret share`.
8. Client rotates by creating a new encrypted version.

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
- [Bash transport helper](https://github.com/marcofortina/custodia/blob/master/docs/BASH_TRANSPORT_HELPER.md)
