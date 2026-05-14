# Web Console

The Custodia web console is an admin metadata console. It is not a secret browser and not a decryption surface.

## Boundary

The web console must not render:

- plaintext;
- ciphertext;
- recipient envelopes;
- DEKs;
- private keys;
- key discovery endpoints.

## Security posture

The console supports Web MFA/TOTP and metadata-only operational views. It should be treated as an operator control plane, not a client crypto surface.

## Operational dashboard

The `/web/` landing page is the operational dashboard. It aggregates metadata-only status and release-readiness signals without requiring `kubectl exec` into application pods:

- server status;
- diagnostics summary;
- revocation status;
- audit export shortcut;
- client enrollment shortcut;
- configured production evidence hints such as deployment mode, database HA target and audit shipment sink.

Dashboard errors are actionable. Degraded store or rate-limiter state links to Operational Status, invalid CRL state links to Revocation Status and audit/enrollment shortcuts point to existing Web Console workflows. The dashboard still never renders plaintext, ciphertext, recipient envelopes, DEKs, private keys or key discovery endpoints.


## Client drilldown

The Clients page links each client id to an admin-only detail page. The detail page is metadata-only and shows:

- the client-visible `namespace/key` entries;
- whether each entry is owned by the client or shared with the client;
- the owner client id;
- effective permission bits rendered as labels;
- active share metadata for secrets owned by the client.

The page does not render plaintext, ciphertext, recipient envelopes, DEKs or private keys. `namespace/key` is always shown together with the client context because keyspace tuples are not globally unique. Active client detail pages also provide future client revocation; this disables future server-side access but does not claw back material already downloaded by the client.

## Access requests

The Secret Metadata page is the browser workflow for version and access inspection. Operators filter by `namespace/key`, optionally pin the owner client id, inspect version metadata, inspect active access grants and revoke a target client's future access. The revoke form carries the owner client id explicitly so an ambiguous keyspace lookup cannot revoke the wrong record. The page still never renders plaintext, ciphertext, recipient envelopes, DEKs or private keys.

The access request page is a metadata-only workflow view. Operators filter by `namespace/key`, request status, target client and requester client; generated `secret_id` values are not normal web-console inputs.

## References

- [Web console](https://github.com/marcofortina/custodia/blob/master/docs/WEB_CONSOLE.md)
- [Web MFA](https://github.com/marcofortina/custodia/blob/master/docs/WEB_MFA.md)
- [Web passkey](https://github.com/marcofortina/custodia/blob/master/docs/WEB_PASSKEY.md)
- [Security model](https://github.com/marcofortina/custodia/blob/master/docs/SECURITY_MODEL.md)


## Client enrollments and revocation

The Web Console includes a metadata-only Client Enrollments page for creating one-shot onboarding tokens without shell access to a server or Kubernetes pod. It mirrors `custodia-admin client enrollment create`: the token is shown once, expires quickly, and the client still generates its mTLS private key and CSR locally.

The Web Console also exposes client-CRL status, CRL PEM downloads, CRL serial checks, future client revocation, secret version/access metadata, future access-grant revocation and browser-downloadable audit JSONL exports for Kubernetes-safe online administration. These operations stay metadata-only: strong secret revocation still requires creating a new encrypted version excluding the revoked client. Audit exports include SHA-256 and event-count headers so operators can capture evidence without entering application pods. Browser mutations are protected by admin mTLS, Web MFA/session cookies, `SameSite=Strict`, Content Security Policy and a same-origin mutation guard that rejects mismatched `Origin`/`Referer` headers when browsers provide them. The pre-session `POST /web/login` handoff is allowed to reach mTLS/Web MFA validation so browser-origin quirks cannot lock out administrators before a Web session exists.
