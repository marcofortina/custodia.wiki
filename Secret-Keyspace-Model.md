# Secret Keyspace Model

This page summarizes the namespace/key addressing model used by normal Custodia client workflows. Generated `secret_id` values may still exist as compatibility/internal identifiers, but user-facing create/read/share/update/delete flows should use namespace/key.

## User-facing identity

Client workflows address secrets with:

```text
namespace + key
```

`namespace` is a generic client-provided string. When omitted, Custodia uses `default`.
The `key` is the logical key chosen by the client. The value remains opaque client-side ciphertext; the server does not decrypt, validate or interpret it.

## Visible keyspace

Every client has a visible keyspace where `namespace/key` must be unique. This removes the need for shared-secret readers to know the owner client id.

Example:

```text
alice owns db01/user:sys
alice shares db01/user:sys to bob
bob runs: custodia-client secret get --namespace db01 --key user:sys
```

Bob cannot also create or receive another visible `db01/user:sys` while that shared secret is visible to him.

## Conflict rules

- `put` fails when the caller already sees the same `namespace/key`.
- `share` fails when the target already sees the same `namespace/key`.
- Shared readers do not pass `owner-client-id` in the normal workflow.
- `update` creates a new version of the resolved owner secret.

Recommended conflict messages:

```text
409 Conflict: namespace/key already exists in your accessible keyspace
409 Conflict: target client already has namespace/key in its accessible keyspace
```

## Delete and revoke

`revoke` is owner/admin controlled and removes another client's future visibility/access.

`delete` depends on ownership:

- owner + no active shares: delete the secret;
- owner + active shares: fail unless `--cascade` is supplied;
- non-owner shared recipient: remove only the caller's own visibility/access.

This lets Bob remove Alice's shared key from his keyspace without deleting Alice's secret.

## Crypto boundary

Recipient envelopes remain per version and per recipient. The server stores ciphertext, crypto metadata and opaque encrypted envelopes only. It never sees plaintext, DEKs, application private keys or public-key directory state.

The repository-level implementation guide is [`docs/SECRET_KEYSPACE_MODEL.md`](https://github.com/marcofortina/custodia/blob/master/docs/SECRET_KEYSPACE_MODEL.md).
