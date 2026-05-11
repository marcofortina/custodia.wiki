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


## Access requests

The access request page is a metadata-only workflow view. Operators filter by `namespace/key`, request status, target client and requester client; generated `secret_id` values are not normal web-console inputs.

## References

- [Web console](https://github.com/marcofortina/custodia/blob/master/docs/WEB_CONSOLE.md)
- [Web MFA](https://github.com/marcofortina/custodia/blob/master/docs/WEB_MFA.md)
- [Web passkey](https://github.com/marcofortina/custodia/blob/master/docs/WEB_PASSKEY.md)
- [Security model](https://github.com/marcofortina/custodia/blob/master/docs/SECURITY_MODEL.md)
