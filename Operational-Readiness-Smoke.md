# Operational Readiness Smoke

The operational readiness smoke is a read-only release-candidate check against a running Custodia server. It proves that operator-facing visibility endpoints are reachable before a release is promoted.

Repository source of truth: [docs/OPERATIONAL_READINESS_SMOKE.md](https://github.com/marcofortina/custodia/blob/master/docs/OPERATIONAL_READINESS_SMOKE.md).

## Scope

The smoke checks:

- `/live`;
- `/ready`;
- `/v1/status` with admin mTLS;
- `/v1/diagnostics` with admin mTLS;
- `/v1/revocation/status` with admin mTLS;
- optionally `/web/login` with admin mTLS.

It does not create clients, create enrollment tokens, read/write secrets, revoke access, read Kubernetes Secrets or enter application pods.

## Safe wiring check

```bash
make operational-readiness-smoke
```

This only verifies that the script and runbook are present.

## Bare-metal endpoint check

```bash
export CUSTODIA_OPERATIONAL_CONFIRM=YES
export CUSTODIA_SERVER_URL=https://SERVER_IP_OR_HOSTNAME:8443
export CUSTODIA_WEB_URL=https://SERVER_IP_OR_HOSTNAME:9443
export CUSTODIA_ADMIN_CERT=/etc/custodia/admin.crt
export CUSTODIA_ADMIN_KEY=/etc/custodia/admin.key
export CUSTODIA_CA_CERT=/etc/custodia/ca.crt
```

From a source checkout:

```bash
sudo -E ./scripts/operational-readiness-smoke.sh endpoint-check
```

After `sudo make install-server`:

```bash
sudo -E /usr/local/sbin/custodia-operational-readiness-smoke endpoint-check
```

After a DEB/RPM package install:

```bash
sudo -E /usr/sbin/custodia-operational-readiness-smoke endpoint-check
```

Bare-metal bootstrap intentionally restricts `/etc/custodia` and `admin.key`.
Use `sudo -E` for this local server smoke, or copy `admin.crt`, `admin.key`
and `ca.crt` into an operator-only temporary directory and point the environment
variables there.

The host must match a SAN in the server certificate. Do not use `localhost` for a remote operator smoke.

## Kubernetes endpoint check

First run [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]]. Then expose the API and Web Console through the intended ingress, load balancer or temporary port-forward and run the operational readiness smoke from an operator workstation.

The helper does not use `kubectl exec`, does not read Kubernetes Secrets and does not install Helm releases.

## Expected result

```text
operational-readiness-smoke: OK
```

Failures are release-candidate blockers because they indicate that operators cannot see readiness, diagnostics or revocation posture through the documented surfaces.
