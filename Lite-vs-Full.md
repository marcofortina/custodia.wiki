# Lite vs Full

Lite and Full are runtime profiles, not separate products.

## Lite

Lite is for single-node or lab deployments:

- universal `custodia-server` binary;
- structured YAML config with `profile: lite`;
- SQLite storage;
- memory rate limiter;
- local CA bootstrap path;
- local backup/restore workflow.

## Full

Full is for production-oriented deployments:

- same universal `custodia-server` binary;
- structured YAML config with `profile: full`;
- PostgreSQL-compatible storage;
- externalized operational dependencies;
- HA and production readiness checks.

## Migration direction

Lite to Full is a planned migration path. Full to Lite is a downgrade-style migration and should be treated as a manual data movement/redeployment operation.

## References

- [Lite install](https://github.com/marcofortina/custodia/blob/master/docs/LITE_INSTALL.md)
- [Lite config](https://github.com/marcofortina/custodia/blob/master/docs/LITE_CONFIG.md)
- [Lite to Full upgrade](https://github.com/marcofortina/custodia/blob/master/docs/LITE_TO_FULL_UPGRADE.md)
- [Lite backup/restore](https://github.com/marcofortina/custodia/blob/master/docs/LITE_BACKUP_RESTORE.md)
- [Database HA runbook](https://github.com/marcofortina/custodia/blob/master/docs/DATABASE_HA_RUNBOOK.md)
