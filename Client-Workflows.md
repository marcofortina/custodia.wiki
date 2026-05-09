# Client Workflows

Custodia clients authenticate to the server with mTLS and encrypt/decrypt secret values locally with application crypto keys.

## Common workflow

1. Client generates an mTLS key and CSR with `custodia-client mtls generate-csr`.
2. Admin signs the CSR with `custodia-admin client sign-csr` and returns the certificate plus public CA certificate.
3. Client generates a local X25519 application crypto key.
4. Client writes a local JSON profile with `custodia-client config write`.
5. Client validates the profile with `custodia-client doctor --config`.
6. Client creates encrypted secrets with `custodia-client secret put`.
7. Client reads and decrypts locally with `custodia-client secret get`.
8. Client shares by rewrapping the DEK for another recipient with `custodia-client secret share`.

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
