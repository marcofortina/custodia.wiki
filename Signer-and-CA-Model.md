# Signer and CA Model

`custodia-signer` is a dedicated certificate-signing process. It is intentionally separate from `custodia-server`.

## Responsibilities

The signer:

- accepts admin-authorized client CSR signing requests;
- validates admin mTLS subjects;
- signs client certificates with configured CA material or provider;
- writes signer-specific audit events;
- does not store secrets or handle client plaintext.

## Runtime configuration

The signer reads:

```text
/etc/custodia/custodia-signer.yaml
```

The packaged systemd unit runs:

```text
custodia-signer --config /etc/custodia/custodia-signer.yaml
```

## Security boundary

The signer is the place where CA private key material or CA provider access is configured. The vault server should not need CA signing key access for normal secret operations.

## References

- [CA signing service](https://github.com/marcofortina/custodia/blob/master/docs/CA_SIGNING_SERVICE.md)
- [Lite CA bootstrap](https://github.com/marcofortina/custodia/blob/master/docs/LITE_CA_BOOTSTRAP.md)
- [PKCS#11 / SoftHSM](https://github.com/marcofortina/custodia/blob/master/docs/PKCS11_SOFTHSM.md)
- [CRL/OCSP runbook](https://github.com/marcofortina/custodia/blob/master/docs/CRL_OCSP_RUNBOOK.md)
