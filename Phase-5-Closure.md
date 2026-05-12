# Phase 5 Closure

> Development-history page. This is not current product documentation. For current product docs, see [[Documentation Map|Documentation-Map]] and the repository [`docs/`](https://github.com/marcofortina/custodia/tree/master/docs).

---

# Custodia Phase 5 closure tracker

Phase 5 tracks official client libraries and client-side cryptography.

## Closed in this block

- Client libraries specification added to the repository.
- Shared client crypto specification added.
- Client crypto test-vector scaffold added.
- Go transport client public SDK types added so external consumers do not need to import `custodia/internal/*`.
- Go transport public methods added for opaque payload operations.
- Go operational SDK public response types and methods added for status, diagnostics, revocation and audit metadata.
- Public Go transport files no longer import `custodia/internal/*`.
- Go helpers that expose internal model types are documented as monorepo-only helpers.
- External Go consumer compile guard added for public transport types and methods.
- Go and Python transport SDK guides added.
- Python typed transport payload helpers and tests added.
- Client crypto metadata validator added for the v1 scaffold.
- Deterministic metadata/AAD fixtures added with canonical AAD and SHA-256 checks.
- Deterministic AES-256-GCM ciphertext and HPKE-v1 recipient envelope fixtures added for the shared v1 crypto vectors.
- Public Go crypto dependency interfaces added for high-level crypto helpers.
- Go high-level crypto client added for local create/read/share/version flows.
- Go X25519 helper added for local HPKE-v1 envelope opening without exposing internal packages.
- Python high-level crypto client added for local create/read/share/version flows.
- Python crypto vector tests added against the shared deterministic AES-256-GCM and HPKE-v1 fixtures.
- External Go consumer compile guard extended to the high-level crypto client surface.
- `make test-client-crypto` added for focused client-crypto fixture validation.
- Java transport client added for opaque REST/mTLS payloads with a Java test target.
- Java high-level crypto client added for local create/read/share/version flows.
- C++ transport client added for opaque REST/mTLS payloads with a libcurl-backed C++ test target.
- C++ high-level crypto client added for local create/read/share/version flows with OpenSSL-backed AES-GCM/X25519/HKDF primitives.
- Rust transport client added for opaque REST/mTLS payloads with a focused test target.
- Rust high-level crypto client added for local create/read/share/version flows.
- Bash sourceable helper added in the SDK package as a wrapper around `custodia-client`, without native Bash cryptography.

## SDK capability matrix

| Client | Transport REST/mTLS | High-level crypto | Notes |
| --- | --- | --- | --- |
| Go | Yes | Yes | Public transport/operational/crypto surface in `pkg/client`. |
| Python | Yes | Yes | Typed transport helpers and crypto wrapper in `clients/python`. |
| Node.js / TypeScript | Yes | Yes | Runtime JavaScript plus TypeScript declarations in `clients/node`. |
| Java | Yes | Yes | `java.net.http` transport plus local crypto wrapper. |
| C++ | Yes | Yes | libcurl transport plus OpenSSL-backed local crypto wrapper. |
| Rust | Yes | Yes | reqwest/rustls transport plus local crypto wrapper. |
| Bash | Via `custodia-client` | Delegates to `custodia-client` | Sourceable helper for shell scripts; no native Bash crypto. |

## Still open

- None for the repository-level Phase 5 scope.

Future work outside this closure: public package publishing and semver/release process hardening.

## Planning-spec reconciliation

The repository source of truth for client implementation status is this closure tracker plus [`docs/CLIENT_LIBRARIES.md`](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_LIBRARIES.md), [`docs/CLIENT_CRYPTO_SPEC.md`](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CRYPTO_SPEC.md) and [`docs/SDK_RELEASE_POLICY.md`](https://github.com/marcofortina/custodia/blob/master/docs/SDK_RELEASE_POLICY.md). External planning notes are non-authoritative until synchronized into those documents.

Any future external client roadmap must be synchronized back into those repository documents before it is treated as current implementation status.

## Current boundary

Go provides public transport, operational and high-level crypto SDK surfaces. Python provides typed transport helpers plus a high-level crypto wrapper. Node.js / TypeScript provides transport and high-level crypto clients for opaque REST payloads with TypeScript declarations. Java, C++, and Rust provide transport and high-level crypto clients. Go, Python, Node.js, Java, C++ and Rust high-level clients encrypt/decrypt locally, create HPKE-v1 recipient envelopes, share existing DEKs locally and send only opaque payloads to the server. Bash is a sourceable helper around `custodia-client`. Native Bash remains non-crypto; encrypted commands delegate to the Go client CLI. Deterministic crypto fixtures cover canonical AAD, AES-256-GCM ciphertext and HPKE-v1 recipient envelopes.

The server remains metadata/ciphertext/envelope/public-key-metadata-only. Custodia must not become a decryption service or public-key trust oracle.

## Verification

Run:

```bash
make test-client-crypto
go test -p=1 -timeout 60s ./pkg/client ./internal/clientcrypto
go test -p=1 -timeout 60s ./...
python3 -m py_compile clients/python/custodia_client/__init__.py clients/python/custodia_client/types.py clients/python/custodia_client/crypto.py
python3 -m unittest discover -s clients/python/tests
node --check clients/node/src/index.js
npm test --prefix clients/node
make test-java-client
make test-cpp-client
make test-rust-client
make test-bash-client
```

Phase 5 is complete at repository level for Go, Python, Node.js/TypeScript, Java, C++ and Rust transport plus high-level crypto. Bash is included as a post-roadmap sourceable helper in the SDK package. Package publishing and release support policies remain future work outside this closure.

## Post-closure release policy

SDK release, versioning and publication rules are tracked in [`docs/SDK_RELEASE_POLICY.md`](https://github.com/marcofortina/custodia/blob/master/docs/SDK_RELEASE_POLICY.md). Phase 5 closes repository-level SDK implementation and verification; public registry publication is a release-management step, not a server crypto-boundary change.
