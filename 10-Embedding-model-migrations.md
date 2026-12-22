# 10. Embedding-model migrations

Parent: [OriaHS: Complete Guide](https://github.com/Reider85/OriaHS/wiki/Home)

The migration framework supports blue-green embedding-model replacement with canary validation, snapshotting, backfill, promotion, and rollback. It is implemented by `MigrationService` and the CLI in `app/migration/__main__.py`.

> In the example environment, `MIGRATION_FRAMEWORK_ENABLED=false` is set to keep the migration tooling opt-in. The code default is `true`; see [`ENV.md`](https://github.com/Reider85/OriaHS/blob/main/analitics/ENV.md) for the full list of migration settings.

## Pages

- [10.1 Lifecycle](https://github.com/Reider85/OriaHS/wiki/10.1-Lifecycle)
- [10.2 Commands](https://github.com/Reider85/OriaHS/wiki/10.2-Commands)
- [10.3 Migration settings overview](https://github.com/Reider85/OriaHS/wiki/10.3-Migration-settings-overview)
