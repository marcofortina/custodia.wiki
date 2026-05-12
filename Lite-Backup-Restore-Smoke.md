# Lite Backup/Restore Smoke

The Lite backup/restore smoke is the release-candidate rehearsal for SQLite Lite
metadata continuity. It is disposable and does not touch a live Custodia service.

Repository runbook:

- [docs/LITE_BACKUP_RESTORE_SMOKE.md](https://github.com/marcofortina/custodia/blob/master/docs/LITE_BACKUP_RESTORE_SMOKE.md)

## What it validates

- The committed SQLite Lite schema initializes a fresh database.
- The SQLite backup helper can create a usable `.backup` copy.
- The backup can be restored into a fresh database file.
- The restored database passes SQLite integrity checks.
- Server-side metadata continuity is preserved.

It does not prove off-host retention, encrypted backup storage, production backup
schedules or Kubernetes PVC snapshot correctness.

## Safe wiring check

```bash
make lite-backup-restore-smoke
```

## Disposable smoke

```bash
./scripts/lite-backup-restore-smoke.sh smoke
```

Expected result:

```text
lite-backup-restore-smoke: OK
```

## Production boundary

Live Lite restore remains a stopped-service operation. Operators must stop
`custodia-server`, restore the selected backup, fix ownership and permissions,
restart the service and run status plus audit verification.
