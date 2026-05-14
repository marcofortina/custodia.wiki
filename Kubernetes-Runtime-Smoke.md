# Kubernetes Runtime Smoke

The Kubernetes runtime smoke validates an installed Custodia Helm release without mutating cluster state. It complements chart rendering and the install guide:

- `make helm-check` proves the chart renders, the bootstrap Job pattern renders and unsafe values fail closed;
- the runtime smoke proves the installed release has server/signer Deployments, Services, rollouts, ConfigMap/backend coherence, pod readiness, signer Service exposure and Lite PVC state;
- MinIO/Object Lock lab smoke proves disposable audit-shipment retention evidence when using the lab substitute;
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
# Set this only when bootstrapJob.enabled=true was installed and must be proven.
# export CUSTODIA_BOOTSTRAP_JOB_REQUIRED=YES
# Set this only when NetworkPolicies are expected in the installed release.
# export CUSTODIA_NETWORK_POLICY_REQUIRED=YES
./scripts/kubernetes-runtime-smoke.sh cluster-check
```

Use `CUSTODIA_K8S_PROFILE=lite` for Lite clusters. Lite also requires the server PVC check to pass.

For hardened Kubernetes smoke after enabling NetworkPolicy in Helm values, expect:

- server and signer Deployments rolled out;
- server and signer pods `1/1 Running`;
- `custodia-custodia-server` and `custodia-custodia-signer` NetworkPolicies present;
- signer Service still reported as `ClusterIP signer=9444`;
- no signer Ingress, NodePort or LoadBalancer exposure.

The helper is read-only: it does not create namespaces, install charts, read Secrets, exec into pods or change cluster state. It validates ConfigMap profile/backend coherence, waits for server and signer Deployments, checks selected pods are Ready, verifies the signer Service remains internal `ClusterIP`, and can require the optional bootstrap check Job to be completed when `CUSTODIA_BOOTSTRAP_JOB_REQUIRED=YES` is set. When `CUSTODIA_NETWORK_POLICY_REQUIRED=YES` is set, it also requires the server and signer NetworkPolicies to exist. If the namespace does not exist, complete the install guide first or set `CUSTODIA_K8S_NAMESPACE` to the namespace that already contains the installed release.

## Full dependency and SoftHSM lab smoke

For Full-profile lab smoke, the repository contains lab-only CockroachDB, Valkey and SoftHSM examples. These examples prove wiring and certificate-signing behavior on a real cluster; they are not production evidence unless independently governed.

A successful SoftHSM signer smoke should prove:

- CockroachDB pods are Ready and the schema init Job completed;
- Valkey is Ready and the `custodia-valkey` Secret is present;
- SoftHSM init Job completed and the token PVC is Bound;
- the signer pod is Ready and uses `signer.keyProvider=pkcs11`;
- a direct PKCS#11 bridge call returns a DER ECDSA signature;
- client enrollment succeeds through the server API;
- `custodia-client config check` and `custodia-client doctor --online` pass.

Use the lab NodePort only for the server API smoke endpoint, for example `https://NODE_IP:30443`. Keep the signer Service internal `ClusterIP` and mTLS-only. Port-forwarding the signer is a diagnostic isolation step, not the normal runtime smoke path.

After `mtls enroll`, complete the client profile before running the online doctor:

```bash
custodia-client key generate --client-id CLIENT_ID
custodia-client config write --client-id CLIENT_ID
custodia-client config check --client-id CLIENT_ID
custodia-client doctor --client-id CLIENT_ID --online
```

## MinIO/Object Lock audit lab smoke

For audit-shipment evidence rehearsal, the repository contains a lab-only
MinIO/Object Lock example under `deploy/k3s/minio/`. A successful smoke should
prove:

- the MinIO Secret was created from reviewed lab credentials;
- the MinIO PVC is Bound;
- the MinIO pod is `1/1 Running`;
- the MinIO Service remains internal `ClusterIP`;
- the init Job completed;
- the bucket has versioning enabled and Object Lock `COMPLIANCE` retention
  configured for 30 days;
- either `make minio-object-lock-smoke` passes from a workstation with `mc`, or
  the documented in-cluster `minio/mc` fallback prints
  `custodia MinIO Object Lock smoke OK`.

This is lab evidence only. Production still requires governed WORM/SIEM/Object
Lock infrastructure, durable storage, retention monitoring, backups, credential
rotation and operational ownership.

## Web Console smoke

After the cluster check, verify the Web Console over admin mTLS and Web MFA:

- status and diagnostics;
- client enrollment token creation;
- client metadata and future client revocation;
- revocation status, CRL PEM download and serial checks;
- audit views and JSONL export download;
- secret version/access metadata and future access-grant revocation.

For Alice/Bob encrypted client behavior, use the Kubernetes Web Console to create enrollment tokens and follow [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] from external client hosts.
