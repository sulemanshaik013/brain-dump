# PostgreSQL

SQL basics, catalog inspection, event triggers and maintenance operations.

## Official documentation

- [CREATE EVENT TRIGGER](https://www.postgresql.org/docs/current/sql-createeventtrigger.html) - event triggers fire on DDL events (e.g. `ddl_command_end`), unlike row triggers.

## Guides and tutorials

- [PostgreSQL SELECT (postgresqltutorial)](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-select/)
- [List all columns of a specific table](https://www.commandprompt.com/education/postgresql-list-all-columns-of-a-specific-table/) - `\d` in psql vs `information_schema.columns`.
- [Drop a database (phoenixnap)](https://phoenixnap.com/kb/postgresql-drop-database) - `DROP DATABASE` needs no active connections; `pg_terminate_backend` first.
