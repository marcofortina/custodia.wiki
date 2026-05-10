# Configuration Guide

Custodia runtime configuration lives in structured YAML files:

```text
/etc/custodia/custodia-server.yaml
/etc/custodia/custodia-signer.yaml
```

Client profiles are separate and per Linux user:

```text
$XDG_CONFIG_HOME/custodia/client_alice/client_alice.config.json
$HOME/.config/custodia/client_alice/client_alice.config.json
```

That client profile is not daemon runtime configuration; it is a local convenience profile used by `custodia-client --client-id client_alice`.

## Server configuration

The server config controls:

- server listener addresses;
- external API URL used by remote clients and enrollment tokens;
- storage backend and database URL;
- rate limiting;
- web console and MFA posture;
- TLS and client CA paths;
- deployment profile and mode;
- bootstrap/admin identities;
- signer integration defaults.

The `server.url` value in the server YAML must be the HTTPS API URL that remote clients can reach. `custodia-admin client enrollment create` prints that configured URL with each enrollment token.

## Signer configuration

The signer config controls:

- signer listener address;
- signer TLS/mTLS files;
- admin signing subjects;
- CA provider and CA material paths;
- revocation CRL path;
- signer audit log path.

## Validate and render

Use:

```bash
custodia-server config validate --config /etc/custodia/custodia-server.yaml
custodia-signer config validate --config /etc/custodia/custodia-signer.yaml
custodia-server config render --profile lite
custodia-server config render --profile full
custodia-signer config render
```

## References

- [Configuration reference](https://github.com/marcofortina/custodia/blob/master/docs/CONFIG_REFERENCE.md)
- [File permissions](https://github.com/marcofortina/custodia/blob/master/docs/FILE_PERMISSIONS.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
