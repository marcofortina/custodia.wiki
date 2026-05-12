# Lite vs Full

Lite and Full are runtime profiles, not separate products. They apply independently from the deployment target: bare metal from source, bare metal from DEB/RPM packages or Kubernetes from a Git-built image plus Helm/manifests.

## Lite

Lite is for single-node or lab deployments:

- universal `custodia-server` binary;
- structured YAML config with `profile: lite`;
- SQLite storage;
- memory rate limiter;
- local CA bootstrap path;
- local backup/restore workflow.

Lite can run on Kubernetes only when the operator explicitly accepts one server replica, mandatory SQLite persistence on a PVC, PVC backup handling and local signer material for that environment. Lite without a PVC is unsafe because pod filesystem state can disappear on pod recreation, rescheduling or upgrade. A PVC is still not a backup; define a snapshot or cold file backup runbook before keeping real data there.

## Full

Full is for production-oriented deployments:

- same universal `custodia-server` binary;
- structured YAML config with `profile: full`;
- PostgreSQL-compatible storage;
- externalized operational dependencies;
- HA and production readiness checks.

Full can run on bare metal or Kubernetes. Kubernetes Full should use external PostgreSQL/CockroachDB, Valkey, real Kubernetes Secret management, PKCS#11/HSM signer integration and WORM/SIEM/object-lock evidence. SoftHSM and MinIO are acceptable substitutes only for dev/lab/smoke unless production controls are explicitly provided.

## Migration direction

Lite to Full is a planned migration path. Full to Lite is a downgrade-style migration and should be treated as a manual data movement/redeployment operation.

## References

- [Deployment matrix](https://github.com/marcofortina/custodia/blob/master/docs/DEPLOYMENT_MATRIX.md)

- [Lite install](https://github.com/marcofortina/custodia/blob/master/docs/LITE_INSTALL.md)
- [Lite config](https://github.com/marcofortina/custodia/blob/master/docs/LITE_CONFIG.md)
- [Lite to Full upgrade](https://github.com/marcofortina/custodia/blob/master/docs/LITE_TO_FULL_UPGRADE.md)
- [Lite backup/restore](https://github.com/marcofortina/custodia/blob/master/docs/LITE_BACKUP_RESTORE.md)
- [[Kubernetes Operations|Kubernetes-Operations]]
- [Database HA runbook](https://github.com/marcofortina/custodia/blob/master/docs/DATABASE_HA_RUNBOOK.md)
