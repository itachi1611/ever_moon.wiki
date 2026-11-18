# Data Storage

Decision: [ADR 0003](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0003-local-database-drift.md). Plan: [plan 0004](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0004-anniversary-storage.md).

## What is stored where

| Data | Store |
|---|---|
| Anniversaries | Drift (SQLite), `AppDatabase` in `lib/storage/database/` |
| Settings (language, theme, sound, vibrate, system-event switches, intro done) | `shared_preferences` and `get_storage` through `AppPreference` and `AppStorage` |

## The anniversary record

- A client-generated **UUID v4** primary key, so sync can be added later without changing ids.
- `createdAt` and `updatedAt` in UTC, stored to the second; `deletedAt` is null until a **soft delete**.
- Lunar day (1 to 30) and month (1 to 12), optional death year, `diedInLeapMonth`.
- Reminder fields: on or off, days before (0 to 30 in the table; the UI offers 0, 1, 3, 7) and the time as minutes after midnight (0 to 1439; default 420, which is 07:00).
- Optional address and note.

The database enforces what it can: CHECK constraints reject an impossible lunar day, month, days-before or minute. See [Anniversary Rules](Anniversary-Rules) for the meaning of the fields.

## Soft delete

Delete sets `deletedAt` and `updatedAt`. Soft-deleted rows disappear from reads and the list but stay in the table until a later cleanup or a sync step removes them.

## Repository

`AnniversaryRepository` (`lib/repositories/`) is the only access path. It offers create, update, delete, `findById` and a `watchAll()` stream that emits a new list after each write; the list screen and the reminder sync listen to it. A leap flag that cannot apply is stored as false.

## Schema versions and migrations

Current schema version: **2**. Version 2 added the reminder fields and the address; migrated rows get 0 days before, 07:00 and no address.

To change a table:

1. Edit the table and bump `schemaVersion`.
2. Run `fvm dart run drift_dev make-migrations` (snapshots in `drift_schemas/`, steps in `app_database.steps.dart`, generated tests under `test/drift/`).
3. Write the new step in `AppDatabase.migration` and fill in the data test in `test/drift/app_database/migration_test.dart`.
4. Commit the snapshots, the steps file and the tests. `*.g.dart` is generated and gitignored.

`drift` and `drift_dev` must move together (2.35.x). After a fresh clone or a table change run `fvm dart run build_runner build` before `analyze` and `test`.

## Tests

Data tests run against an in-memory SQLite database, not mocks. See [Testing](Testing).
