# Admin Workflows

`custodia-admin` is the operator CLI.

## Core workflows

- Check local version and server version.
- Create/list/revoke client metadata.
- Issue client mTLS material through the signer.
- Extract and bundle signed client certificates.
- Export and verify audit metadata.
- Inspect secret version/access metadata by `namespace/key`.
- Create, activate and revoke pending access grants by `namespace/key`.
- Plan Lite/Full config migrations.
- Run installation diagnostics with `custodia-admin doctor` using the standard `/etc/custodia` configs by default.

## Important rule

Commands that read `/etc/custodia/admin.key` should run as the `custodia` service user where documented. Standard local admin reads derive the server URL and admin mTLS paths from `/etc/custodia/custodia-server.yaml`:

```bash
sudo -u custodia custodia-admin status read
sudo -u custodia custodia-admin diagnostics read
```

Root remains appropriate for installation, file ownership changes, systemctl operations, and package management.

## References

- [Client certificate lifecycle](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_CERTIFICATE_LIFECYCLE.md)
- [Doctor diagnostics](https://github.com/marcofortina/custodia/blob/master/docs/DOCTOR.md)
- [Audit export integrity](https://github.com/marcofortina/custodia/blob/master/docs/AUDIT_EXPORT_INTEGRITY.md)
- [Lite to Full upgrade](https://github.com/marcofortina/custodia/blob/master/docs/LITE_TO_FULL_UPGRADE.md)


## Client enrollment tokens

Bare-metal operators may create one-shot client enrollment tokens with `custodia-admin client enrollment create` and may run `custodia-admin client revoke`, `custodia-admin revocation status`, CRL fetch/check commands or audit export commands locally. Kubernetes operators should use the Web Console/API for these online metadata operations and browser-downloadable audit JSONL evidence instead of entering pods. Bootstrap, CA material placement, Kubernetes Secrets and Helm values remain deployment tasks.

## Web Secret Metadata

The Web Console exposes Secret Metadata for Kubernetes-safe online administration. Operators search by `namespace/key`, optionally specify the owner client id, inspect version metadata, inspect active access grants and revoke future access for a target client. The workflow is metadata-only and does not render plaintext, ciphertext, recipient envelopes, DEKs or private keys.


## Operational readiness

Use [[Operational Readiness Smoke|Operational-Readiness-Smoke]] after installation to verify `/live`, `/ready`, admin status/diagnostics, revocation status and Web login reachability from an operator workstation.
