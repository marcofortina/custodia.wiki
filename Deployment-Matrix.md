# Deployment Matrix

Custodia has one server/signer product and two independent choices:

1. deployment target;
2. runtime profile.

The deployment target decides how `custodia-server` and `custodia-signer` are installed and operated. The runtime profile decides which dependencies the same binaries use at runtime.

## Deployment targets

| Target | Install method | Notes |
| --- | --- | --- |
| Bare metal | Source install from a Git clone | Maintainers, developers, packagers and local testing. Use [[Bare-Metal Full Install|Bare-Metal-Full-Install]] for Full. |
| Bare metal | DEB/RPM packages | Recommended operator and first-run path. Use [[Bare-Metal Full Install|Bare-Metal-Full-Install]] for Full. |
| Kubernetes | Image built from a Git clone, then Helm/manifests | Cluster path. Prepare Secrets with [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]] and avoid `kubectl exec` for normal online administration. |

## Runtime profiles

| Profile | Notes |
| --- | --- |
| Lite | SQLite, local audit, Web MFA/TOTP, mTLS, client-side crypto and file-backed local CA/signing material. |
| Full | PostgreSQL/CockroachDB, Valkey, PKCS#11/HSM signer integration, WORM/SIEM/object-lock evidence and production readiness gates. |
| Custom | Explicit operator-owned composition. |

Lite/Full/custom are selected by configuration, not by different products or binaries.

## Valid combinations

- bare metal + Lite;
- bare metal + Full;
- Kubernetes + Lite;
- Kubernetes + Full.

Kubernetes + Lite is a lab/small-deployment path only when SQLite persistence, one server replica, a mandatory PVC and local signer material are intentionally accepted. Lite-capable release candidates should also pass [[Lite Backup/Restore Smoke|Lite-Backup-Restore-Smoke]]. The Helm chart must fail closed if Lite is rendered without persistent storage because SQLite data must not live on the pod filesystem. Kubernetes + Full is the production target. The repository Kubernetes guide is [docs/KUBERNETES_INSTALL.md](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_INSTALL.md); operational notes are summarized in [[Kubernetes Operations|Kubernetes-Operations]].

## Kubernetes substitutes

- SoftHSM can stand in for a real HSM only for dev/lab/CI rehearsal. The Kubernetes lab example under `deploy/k3s/softhsm/` imports existing lab signer CA material into a filesystem-backed token and must not be used as production HSM evidence unless independently governed.
- MinIO with Object Lock can stand in for a production object-lock service only for dev/smoke unless production durability, retention, monitoring, backup and operational controls are explicitly provided. The Kubernetes lab example under `deploy/k3s/minio/` creates a PVC-backed MinIO instance and initializes a `COMPLIANCE` retention bucket for audit-shipment evidence rehearsal.
- CockroachDB and Valkey lab manifests are rehearsal profiles, not managed database/cache platforms.

## Admin surface expectation

Bare-metal operators may run `custodia-admin` locally. Kubernetes operators should use the admin API/Web Console for normal online metadata operations instead of entering pods, including client onboarding, client revocation, secret version/access inspection, future access-grant revocation, audit views, revocation status, CRL PEM download and certificate serial checks. The chart runs `custodia-server` and `custodia-signer` as separate Deployments from the same Git-built image. Bootstrap, Kubernetes Secret creation, Helm values, CA material placement, ingress/gateway policy and backup plumbing remain deployment tasks outside the Web Console. The optional bootstrap check Job validates non-secret runtime wiring only; it is not a Secret or CA/HSM provisioning mechanism. The optional Ingress template is API/Web-only and disabled by default; the signer remains internal `ClusterIP`. Run `make helm-check` before committing chart values changes. The chart must fail closed for Lite without PVC, missing Web MFA Secret wiring, Full PKCS#11 without command delivery, ingress without backend protocol acknowledgement and ingress combined with NodePort/LoadBalancer service exposure. Then run [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] against the installed release before promotion.


## Full dependency lab examples

For Full-profile Kubernetes smoke, the repo contains lab-only CockroachDB,
Valkey, SoftHSM and MinIO/Object Lock examples under
`deploy/k3s/cockroachdb/`, `deploy/k3s/valkey/`, `deploy/k3s/softhsm/`
and `deploy/k3s/minio/`. These examples are useful to rehearse Helm Secret
wiring, PKCS#11 command delivery, signer certificate signing, object-lock audit
shipment evidence and runtime smoke, but they are not production
infrastructure evidence unless independently governed.
