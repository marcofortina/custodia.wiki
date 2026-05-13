# Client Trusted CA

Use this page when a real remote client must enroll without `--insecure`. The repository source of truth is [docs/CLIENT_TRUSTED_CA.md](https://github.com/marcofortina/custodia/blob/master/docs/CLIENT_TRUSTED_CA.md).

Disposable labs can use `--insecure` for first-run bootstrap with an untrusted local CA. Production-style client hosts should trust the Custodia server CA before running `custodia-client mtls enroll`.

## Client workflow

1. Transfer the Custodia CA certificate to the client host through a trusted operator channel.
2. Add it to the OS trust store.
3. Verify `https://SERVER:8443/live` with normal TLS verification.
4. Enroll with `custodia-client mtls enroll` without `--insecure`.

## Debian or Ubuntu

```bash
export CUSTODIA_SERVER_URL="https://custodia.example.internal:8443"
export CUSTODIA_CA_FILE="$HOME/custodia-ca.crt"

sudo install -m 0644 "$CUSTODIA_CA_FILE" /usr/local/share/ca-certificates/custodia-ca.crt
sudo update-ca-certificates
curl --fail --silent --show-error "$CUSTODIA_SERVER_URL/live"
```

## Fedora, RHEL or compatible

```bash
export CUSTODIA_SERVER_URL="https://custodia.example.internal:8443"
export CUSTODIA_CA_FILE="$HOME/custodia-ca.crt"

sudo install -m 0644 "$CUSTODIA_CA_FILE" /etc/pki/ca-trust/source/anchors/custodia-ca.crt
sudo update-ca-trust extract
curl --fail --silent --show-error "$CUSTODIA_SERVER_URL/live"
```

Do not fetch the CA certificate from the same unauthenticated HTTPS endpoint you are trying to trust. Use the normal operator trust channel.
