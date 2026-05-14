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

The repository includes a lab-only Kubernetes SoftHSM example under `deploy/k3s/softhsm/`. It is for disposable Full-profile PKCS#11 signer rehearsal only: it extends the image with SoftHSM/OpenSC tooling, initializes a filesystem-backed token on a lab PVC and renders Helm values with explicit PKCS#11 command delivery. Replace it with a real HSM/TPM/vendor PKCS#11 provider, managed PIN delivery and attestation evidence before making production claims.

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

Deployment bootstrap, namespace creation, Kubernetes Secrets, Helm values, CA/HSM placement, Web MFA bootstrap, admin browser certificate import, ingress, storage classes and backup plumbing remain runbook tasks outside the Web Console. The API/Web TLS Secret is also used by the signer pod, so the certificate must include the signer Service DNS names in its SANs. Full PKCS#11 signer deployments must explicitly deliver the configured signing command through a custom image or volume mount; the stock image alone is not a Full PKCS#11 signer image.

## Guardrails

Run the chart render guardrail before committing values changes:

```bash
make helm-check
```

The check renders the committed Full and Lite example values and verifies that unsafe combinations fail closed, including Lite without PVC, missing Web MFA Secret wiring, Full with SQLite and Full PKCS#11 without command delivery. After install, run [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] to verify cluster objects, then run [[Operational Readiness Smoke|Operational-Readiness-Smoke]] from an operator workstation to verify exposed `/live`, `/ready`, admin status/diagnostics, revocation status and Web login reachability without mutating cluster state.

## End-to-end client smoke

For Kubernetes, use the Web Console to create enrollment tokens and run the Alice/Bob portions of [[End-to-End Operator Smoke|End-to-End-Operator-Smoke]] from external client hosts. Do not `kubectl exec` into application pods for normal onboarding.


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
