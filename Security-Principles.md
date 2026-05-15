# Security Principles

Custodia's security model is built around a simple boundary: the server stores and authorizes opaque encrypted material, while clients perform application cryptography locally.

## Non-negotiable boundaries

- No plaintext on the server.
- No DEKs on the server.
- No application private keys on the server.
- Server-published application public keys are discovery metadata only.
- No server-side trust resolution for recipient encryption keys.
- No web console rendering of ciphertext, envelopes, DEKs, private keys, or plaintext.

## Trust surfaces

| Surface | Security role |
| --- | --- |
| mTLS | Client/operator authentication. |
| Grants | Server-side authorization for future reads/shares/updates. |
| Visible keyspace | Per-client `namespace/key` view that prevents ambiguous shared-secret lookups. |
| Client crypto key | Local application encryption/decryption identity. |
| Signer CA | Certificate issuance boundary. |
| Audit chain | Metadata integrity and operator evidence. |
| Web MFA | Operator web console protection. |

## Revocation model

Grant revocation stops future server-side reads. Material already downloaded by a client may remain decryptable offline. Strong revocation requires creating a new encrypted secret version with only the remaining authorized recipients.

## References

- [Security model](https://github.com/marcofortina/custodia/blob/master/docs/SECURITY_MODEL.md)
- [Threat model](https://github.com/marcofortina/custodia/blob/master/docs/THREAT_MODEL.md)
- [Client crypto specification](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CRYPTO_SPEC.md)
- [[Secret Keyspace Model|Secret-Keyspace-Model]]
- [File permissions](https://github.com/marcofortina/custodia/blob/master/docs/FILE_PERMISSIONS.md)
- [Doctor diagnostics](https://github.com/marcofortina/custodia/blob/master/docs/DOCTOR.md)


## Web Console browser mutation guardrails

The Web Console is metadata-only and requires admin mTLS plus the configured web authentication layer. Mutating browser requests under `/web/` also enforce a same-origin Web Console mutation guard using `Origin` or `Referer` when those headers are present. The pre-session `POST /web/login` handoff is exempt so it can reach mTLS/Web MFA validation before a Web session exists. This complements `SameSite=Strict` session cookies and CSP; it does not replace mTLS authorization, audit logging or deployment-specific penetration testing.
