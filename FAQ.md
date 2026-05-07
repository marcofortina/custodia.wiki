# FAQ

## Is Lite a different product?

No. Lite is a runtime profile selected by configuration. The server binary is universal.

## Does Custodia decrypt secrets server-side?

No. Encryption and decryption remain client-side.

## Does the server store public keys?

No. Recipient public keys are managed outside the server and provided locally during client crypto operations.

## Can grant revocation invalidate already downloaded secrets?

No. Grant revocation stops future server-side reads. Strong revocation requires creating a new encrypted version without the revoked recipient.

## Why is there a separate signer service?

To isolate client certificate signing and CA-key access from normal vault/server operations.

## Where are exact install commands?

Use [docs/QUICKSTART.md](https://github.com/marcofortina/custodia/blob/master/docs/QUICKSTART.md).

## Where is troubleshooting documented?

Use [docs/DOCTOR.md](https://github.com/marcofortina/custodia/blob/master/docs/DOCTOR.md).
