# PostgreSQL commands

Documentation: [PostgreSQL](../03-Databases/PostgreSQL.md).

## Describing a table in psql

Purpose: lists columns, types, indexes and constraints for one table.

```sql
\d+ orders
```

Notes:

- psql-only; equivalent portable query:

```sql
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_name = 'orders'
ORDER BY ordinal_position;
```

- `\d` without an argument lists all relations in the current schema.

## Terminating connections before dropping a database

Purpose: `DROP DATABASE` fails while sessions are connected.

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'target_db' AND pid <> pg_backend_pid();

DROP DATABASE target_db;
```

Notes:

- `DROP DATABASE` cannot run inside a transaction block.
- `pg_stat_activity` lists the remaining connections before a retry.
