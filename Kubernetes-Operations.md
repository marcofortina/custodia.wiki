# Kubernetes Operations

Custodia Kubernetes installs use the same product model as bare metal:

- one universal server image built from the Git repository with `GO_BUILD_TAGS="sqlite postgres"`;
- separate `custodia-server` and `custodia-signer` Deployments from that image;
- runtime profile selected by configuration: Lite, Full or reviewed custom.

The versioned source of truth is the repository documentation:

- [Kubernetes install](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_INSTALL.md)
- [Kubernetes bootstrap material](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_BOOTSTRAP_MATERIAL.md)
- [Deployment matrix](https://github.com/marcofortina/custodia/blob/master/docs/DEPLOYMENT_MATRIX.md)
- [Kubernetes Lite backup and restore](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_LITE_BACKUP_RESTORE.md)
- [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]]
- [Kubernetes runtime smoke](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_RUNTIME_SMOKE.md)

## Profiles

Lite in Kubernetes is lab/single-replica oriented. It requires SQLite on a PersistentVolumeClaim and an external backup/snapshot plan. A PVC prevents pod-filesystem data loss, but it is not a backup. The image must include the SQLite backend, so the Kubernetes image build must keep `GO_BUILD_TAGS="sqlite postgres"` rather than relying on Dockerfile defaults.

Full is the production-oriented Kubernetes profile. It expects external PostgreSQL/CockroachDB, Valkey, signer/HSM controls and WORM/SIEM/object-lock evidence.

SoftHSM and MinIO are useful development substitutes when a real HSM or object-lock service is unavailable. They do not prove production controls by themselves.

The repository includes a lab-only Kubernetes SoftHSM example under `deploy/k3s/softhsm/`. It is for disposable Full-profile PKCS#11 signer rehearsal only: it extends the image with SoftHSM/OpenSC/OpenSSL tooling, stores the token on a lab PVC, imports the existing signer CA private key into the token and renders Helm values with explicit PKCS#11 command delivery. Replace it with a real HSM/TPM/vendor PKCS#11 provider, managed PIN delivery and attestation evidence before making production claims.

The repository also includes a lab-only Kubernetes MinIO/Object Lock example under `deploy/k3s/minio/`. It creates a PVC-backed MinIO instance, initializes the `custodia-audit` bucket with versioning and `COMPLIANCE` retention, and documents local or in-cluster smoke evidence. Replace it with governed WORM/SIEM/Object Lock storage, retention monitoring, backup and operational ownership before making production audit-retention claims.

## Operator rule

Normal online administration should not require `kubectl exec` into application pods. Use the Web Console/API over admin mTLS and Web MFA for:

- status and diagnostics;
- client metadata;
- one-shot client enrollment tokens;
- future client revocation;
- client-CRL/revocation status;
- CRL PEM download and certificate serial checks;
- secret version/access metadata and future access-grant revocation;
- access request views;
- audit views, JSONL downloads and hash-chain verification.

Deployment bootstrap, namespace creation, Kubernetes Secrets, Helm values, CA/HSM placement, Web MFA bootstrap, admin browser certificate import, ingress/gateway wiring, storage classes and backup plumbing remain runbook tasks outside the Web Console. The optional Helm bootstrap check Job validates only non-secret runtime wiring and must not create or read CA/HSM keys, Web MFA material, mTLS Secrets, database credentials or Valkey credentials. The API/Web TLS Secret is also used by the signer pod, so the certificate must include the signer Service DNS names in its SANs. If API/Web are exposed through Ingress or Gateway, the same certificate/SAN plan must include the external API/Web hostnames. Full PKCS#11 signer deployments must explicitly deliver the configured signing command through a custom image or volume mount; the stock image alone is not a Full PKCS#11 signer image.

## Bootstrap check Job

The chart exposes an optional `bootstrapJob.enabled` switch for a non-secret bootstrap check Job. It is disabled by default and, when enabled, reads ConfigMap-derived runtime settings only. It is intended to catch obvious profile/backend wiring mistakes after install, not to provision sensitive material.

Keep these operator-owned and outside default chart automation:

- CA/HSM key custody;
- Web MFA/session material;
- mTLS Secrets;
- database credentials;
- Valkey credentials.

After enabling the Job for a smoke run, require it in the runtime smoke with `CUSTODIA_BOOTSTRAP_JOB_REQUIRED=YES`.

## Ingress, NetworkPolicy and service exposure

The Helm chart now includes optional API/Web Ingress rendering, disabled by default. Use it only after the platform ingress or gateway has been configured for the intended HTTPS upstream, mTLS/pass-through behavior, external DNS and certificate SAN lifecycle. Enabling chart Ingress requires `ingress.backendProtocolAcknowledged=true`; this is an explicit operator acknowledgement, not a security bypass.

Do not combine chart Ingress with `service.type=NodePort` or `service.type=LoadBalancer`. The chart fails closed for that combination: production-style ingress/gateway exposure should front the internal ClusterIP Service. The committed lab NodePort remains a disposable smoke path for external client enrollment only.

The signer must stay internal. Do not expose the signer with Ingress, NodePort or LoadBalancer. Its Service should remain `ClusterIP` on port `9444`, and NetworkPolicy should restrict signer ingress to the same-release server pods.

NetworkPolicy is chart-managed only at the application boundary. Platform teams still own CNI enforcement, ingress namespace selectors, gateway policy, DNS, certificate lifecycle, node isolation and any cluster-wide default-deny posture. When NetworkPolicies are part of the installed release, require them during smoke with `CUSTODIA_NETWORK_POLICY_REQUIRED=YES`.

## Guardrails

Run the chart render guardrail before committing values changes:

```bash
make helm-check
```

The check renders the committed Full and Lite example values, renders the bootstrap Job pattern, renders the hardened ingress example and verifies that unsafe combinations fail closed, including Lite without PVC, missing Web MFA Secret wiring, Full with SQLite, Full PKCS#11 without command delivery, ingress without explicit backend protocol acknowledgement and ingress combined with NodePort/LoadBalancer service exposure. After install, run [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] to verify cluster objects, ConfigMap/backend coherence, pod readiness, signer Service exposure, optional NetworkPolicy presence and optional bootstrap Job completion. Then run [[Operational Readiness Smoke|Operational-Readiness-Smoke]] from an operator workstation to verify exposed `/live`, `/ready`, admin status/diagnostics, revocation status and Web login reachability without mutating cluster state.

## End-to-end client smoke

For Kubernetes, use the Web Console to create enrollment tokens and run the Alice/Bob portions of [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] from external client hosts. Do not `kubectl exec` into application pods for normal onboarding.

For the lab-only SoftHSM runtime smoke, expose the server API through the committed lab NodePort manifest, then enroll from an external client host with a fresh `client_id`. The signer Service stays internal `ClusterIP` and mTLS-only; do not expose the signer as NodePort or ingress for the normal smoke path.

The client sequence is:

```bash
custodia-client mtls enroll --client-id CLIENT_ID --server-url https://NODE_IP:30443 --enrollment-token TOKEN --insecure
custodia-client key generate --client-id CLIENT_ID
custodia-client config write --client-id CLIENT_ID
custodia-client config check --client-id CLIENT_ID
custodia-client doctor --client-id CLIENT_ID --online
```

`--insecure` is only for disposable labs with an untrusted local CA. Production-style client hosts should trust the Custodia CA first and use the governed external API endpoint.


## CockroachDB and Valkey lab dependencies

The repository includes lab-only Kubernetes examples for the Full-profile
database and coordination dependencies:

- `deploy/k3s/cockroachdb/` provides an insecure CockroachDB rehearsal profile
  for the PostgreSQL-compatible store path.
- `deploy/k3s/valkey/` provides a single-pod Valkey rehearsal profile and the
  `custodia-valkey` Secret expected by the Helm chart.

Use these examples only for disposable lab, CI or smoke testing unless they are
independently governed like production infrastructure. Production deployments
must replace them with managed or operator-governed PostgreSQL/CockroachDB and
Valkey services with HA, backups, monitoring, network policy, credential
rotation and incident-response evidence.

## MinIO/Object Lock audit lab

The `deploy/k3s/minio/` lab example is a disposable audit-shipment evidence
rehearsal. It provides a Secret example, PVC, Deployment, internal Service and
init Job that creates the audit bucket, enables versioning and configures
Object Lock `COMPLIANCE` retention for 30 days.

Use it to prove the Object Lock workflow in a lab only. The local smoke path
uses `make minio-object-lock-smoke` when `mc` is installed on the operator
workstation. If `mc` is not installed locally, use the documented in-cluster
`minio/mc` fallback so the smoke stays copyable without turning MinIO into a
public service.

Production must replace this with governed object-lock infrastructure: durable
storage, retention governance, monitoring, backups, credential rotation,
network policy and incident-response evidence. #33 remains separate for
ingress, NetworkPolicy and resource hardening.
