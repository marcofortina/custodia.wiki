# Signer and CA Model

`custodia-signer` is a dedicated certificate-signing process. It is intentionally separate from `custodia-server`.

## Responsibilities

The signer:

- accepts admin-authorized client CSR signing requests;
- validates admin mTLS subjects;
- signs client certificates with configured CA material or provider;
- writes signer-specific audit events;
- does not store secrets or handle client plaintext.

## Lite bootstrap SANs

`custodia-admin ca bootstrap-local --server-name NAME` creates the first-run server certificate with SANs for the requested name, loopback compatibility SANs and any non-loopback IP address resolved from `NAME`. Do not use `localhost` as `NAME`; use the DNS name clients and browsers will actually use. IP addresses are supported, but DNS is strongly recommended for operational stability.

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
