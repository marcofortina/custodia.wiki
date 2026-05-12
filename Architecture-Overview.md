# Architecture Overview

Custodia is composed of four main executables:

| Executable | Purpose |
| --- | --- |
| `custodia-server` | Vault/API/web process. Stores metadata, ciphertext, recipient envelopes, audit metadata, and runtime state. |
| `custodia-signer` | Dedicated CA signing process for admin-approved client CSR signing. |
| `custodia-admin` | Operator/admin CLI for metadata, certificates, migration planning, diagnostics, and release-support operations. |
| `custodia-client` | End-user/client CLI for local crypto workflows, encrypted put/get/share/version, and client profile diagnostics. |

## Runtime split

The server and signer are separate processes because the signer holds CA-signing responsibilities. The vault server should not need CA private key access for normal secret operations.

## Lite and Full

Lite and Full are not separate products and not separate binaries. Custodia builds a universal server binary. Runtime behavior is selected by configuration:

- Lite: single-node profile, SQLite storage, memory rate limiter, local operational footprint.
- Full: production-oriented profile, PostgreSQL-compatible storage, external backing services and stronger deployment posture.

See [[Lite vs Full|Lite-vs-Full]].

## Key design boundaries

- mTLS client identity is operational identity.
- Application encryption identity is client-side and outside server trust decisions.
- Recipient public keys can be discovered from server-published metadata or pinned externally, but trust and pinning decisions remain client/application responsibilities.
- The signer is admin-only and isolated from secret storage flows.

## References

- [Structured configuration reference](https://github.com/marcofortina/custodia/blob/master/docs/CONFIG_REFERENCE.md)
- [CA signing service](https://github.com/marcofortina/custodia/blob/master/docs/CA_SIGNING_SERVICE.md)
- [Client certificate lifecycle](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CERTIFICATE_LIFECYCLE.md)
- [Client crypto specification](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CRYPTO_SPEC.md)
