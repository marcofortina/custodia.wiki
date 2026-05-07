# What is Custodia?

Custodia is a REST vault for encrypted secrets where application cryptography stays client-side.

The server is responsible for:

- authenticating clients with mTLS;
- enforcing authorization and grant metadata;
- storing ciphertext and opaque recipient envelopes;
- exposing metadata, audit, diagnostics, and admin workflows;
- running Lite or Full profiles from configuration.

The server is deliberately **not** responsible for:

- plaintext handling;
- DEK generation or wrapping;
- private key management for clients;
- public-key discovery or trust decisions;
- application decryption.

## Product promise

Custodia should behave like a vault/control plane for encrypted material, not like a decryption service. If a feature requires the server to understand client-side encryption keys or plaintext, it is outside the core boundary.

## Current product documentation

- [Security model](https://github.com/marcofortina/custodia/blob/master/docs/SECURITY_MODEL.md)
- [API reference](https://github.com/marcofortina/custodia/blob/master/docs/API.md)
- [Client crypto specification](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CRYPTO_SPEC.md)
- [Encrypted client CLI](https://github.com/marcofortina/custodia/blob/master/docs/CUSTODIA_CLIENT_CLI.md)
