# Kubernetes Runtime Smoke

The Kubernetes runtime smoke validates an installed Custodia Helm release without mutating cluster state. It complements chart rendering and the install guide:

- `make helm-check` proves the chart renders and unsafe values fail closed;
- the runtime smoke proves the installed release has server/signer Deployments, Services, rollouts and Lite PVC state;
- Web Console checks prove normal online administration does not require `kubectl exec` into application pods.

The versioned runbook is [docs/KUBERNETES_RUNTIME_SMOKE.md](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_RUNTIME_SMOKE.md).

## Repository checks

Run these from the Git checkout before touching a cluster:

```bash
make helm-check
bash -n scripts/kubernetes-runtime-smoke.sh scripts/release-check.sh
./scripts/kubernetes-runtime-smoke.sh check-only
```

## Cluster smoke

Against an already installed release:

```bash
export CUSTODIA_K8S_NAMESPACE=custodia
export CUSTODIA_HELM_RELEASE=custodia
export CUSTODIA_K8S_PROFILE=full
export CUSTODIA_K8S_CONFIRM=YES
./scripts/kubernetes-runtime-smoke.sh cluster-check
```

Use `CUSTODIA_K8S_PROFILE=lite` for Lite clusters. Lite also requires the server PVC check to pass.

The helper is read-only: it does not create namespaces, install charts, read Secrets, exec into pods or change cluster state. If the namespace does not exist, complete the install guide first or set `CUSTODIA_K8S_NAMESPACE` to the namespace that already contains the installed release.

## Web Console smoke

After the cluster check, verify the Web Console over admin mTLS and Web MFA:

- status and diagnostics;
- client enrollment token creation;
- client metadata and future client revocation;
- revocation status, CRL PEM download and serial checks;
- audit views and JSONL export download;
- secret version/access metadata and future access-grant revocation.

For Alice/Bob encrypted client behavior, use the Kubernetes Web Console to create enrollment tokens and follow [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] from external client hosts.
