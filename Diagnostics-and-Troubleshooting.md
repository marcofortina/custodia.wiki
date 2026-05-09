# Diagnostics and Troubleshooting

Custodia provides focused validation and doctor commands.

## Config validation

```bash
custodia-server config validate --config /etc/custodia/custodia-server.yaml
custodia-signer config validate --config /etc/custodia/custodia-signer.yaml
```

## Admin doctor

```bash
custodia-admin doctor   --server-config /etc/custodia/custodia-server.yaml   --signer-config /etc/custodia/custodia-signer.yaml
```

Add systemd and network checks when needed:

```bash
custodia-admin doctor   --server-config /etc/custodia/custodia-server.yaml   --signer-config /etc/custodia/custodia-signer.yaml   --systemd   --network
```

## Client doctor

```bash
custodia-client doctor --config client_alice.config.json
custodia-client doctor --config client_alice.config.json --online
```

The default client doctor is offline. The online check uses the configured non-admin mTLS identity and performs a lightweight current-client reachability check; it is not a secret put/get smoke test.

## References

- [Doctor runbook](https://github.com/marcofortina/custodia/blob/master/docs/DOCTOR.md)
- [File permissions](https://github.com/marcofortina/custodia/blob/master/docs/FILE_PERMISSIONS.md)
- [Release check](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_CHECK.md)
- [Production checklist](https://github.com/marcofortina/custodia/blob/master/docs/PRODUCTION_CHECKLIST.md)
