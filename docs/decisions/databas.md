# Decision: PostgreSQL source, MongoDB read copy

**Status:** The original M3 proposal to make MongoDB the tour source of truth is not implemented on `main`.

## Current implementation

PostgreSQL owns users, guides, tours, photos, and `tour_logs`. The REST tour routes and seed script read and write those tables. GraphQL reads tour records from PostgreSQL; its `Tour.logs` field reads the MongoDB copy through a DataLoader.

When `MIGRATE_LOGS_ON_START=1`, `migrateLogs()` copies each current PostgreSQL tour and its log points into MongoDB with an upsert. It verifies total tour and point counts. It does not remove MongoDB documents whose PostgreSQL tours were deleted, so stale copies can remain. MongoDB is therefore a derived read copy, not the authoritative store or a complete document-model migration.

The earlier proposal to move all tour reads and writes to one MongoDB document no longer describes the code: REST create/delete and detail/list routes still use PostgreSQL, as do seeding and photo metadata. MongoDB receives migration-driven copies, not application writes, so PostgreSQL remains the source of truth.

## Consequences

When the optional migration runs, tours and logs are duplicated; repeated runs update current copies but leave stale MongoDB documents after deletions. The REST tour list still has the N+1 query pattern; the Vue list uses GraphQL DataLoaders instead.

## Vad som hade fått oss att byta

- Make MongoDB authoritative only after tour CRUD, seeding, deletion cleanup, and restart behavior all use MongoDB and parity tests pass.
- Revisit the split if GraphQL no longer needs MongoDB for tour logs.
