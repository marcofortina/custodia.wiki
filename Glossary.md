# Glossary

| Term | Meaning |
| --- | --- |
| DEK | Data encryption key used by client-side encryption. Not stored by the server. |
| Envelope | Opaque recipient-specific wrapped material stored by the server but interpreted by clients. |
| Lite | Single-node profile using SQLite and local operational defaults. |
| Full | Production-oriented profile using PostgreSQL-compatible storage and external operational dependencies. |
| mTLS | Mutual TLS, used for client/operator authentication. |
| Recipient | Client identity that can decrypt a secret version locally if it has the right envelope and key. |
| Signer | Dedicated `custodia-signer` service for client certificate signing. |
| Grant | Server-side authorization metadata controlling future access. |
| Strong revocation | Creating a new encrypted version excluding a revoked recipient. |
| Metadata-only | Server boundary: the server handles metadata/ciphertext/envelopes but not plaintext or DEKs. |
