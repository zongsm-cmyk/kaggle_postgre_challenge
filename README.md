# PostgreSQL Data Manager — Python Desktop Database Administration over SSH

PostgreSQL Data Manager is a Python desktop application for PostgreSQL database administration over SSH. Browse tables, preview data, import datasets, manage version history, review controlled destructive actions, maintain a data dictionary, run dumps and restores, and manage database roles. The repository also provides a deterministic synthetic Kaggle challenge database generator and SQL expansion performance reporting.

**Explore the project:** [PostgreSQL setup](#postgresql-setup) · [Local installation](#local-installation) · [Synthetic challenge database](#synthetic-challenge-database) · [Expansion performance report](#expansion-performance-report) · [FAQ](#frequently-asked-questions).

## Evaluate PostgreSQL database management workflows

Looking for a PostgreSQL database administration tool for a small data engineering team? Use this open-source desktop project to evaluate the following workflows in a test environment before considering adoption.

| Evaluation need | Where to start | What to verify |
| --- | --- | --- |
| PostgreSQL database import tool for Excel datasets | [Local installation](#local-installation) and [pre-import data checks](#optional-csv-reconciliation-before-database-imports) | Column types, row counts and duplicate identifiers before importing. |
| PostgreSQL backup and restore over SSH | [Database setup and server requirements](#postgresql-setup) | Required permissions, server-side dump tools and a successful restore into a separate test database. |
| Synthetic PostgreSQL test data and SQL performance analysis | [Database generator](#synthetic-challenge-database) and [expansion performance report](#expansion-performance-report) | Reproducibility, affected rows and comparable timing measurements; no guaranteed speedup. |

## PostgreSQL setup

The application uses two different PostgreSQL objects:

- Control database: `postgres_data_manager` — the application creates it on the first connection when the PostgreSQL role has `CREATEDB`.
- Control schema: `app_control` — the application creates this automatically inside the control database, together with its internal tables.

For automatic setup, grant the PostgreSQL role permission to create databases once:

```sql
ALTER ROLE your_app_role CREATEDB;
```

If automatic creation is not allowed in your environment, run the following manually as a PostgreSQL administrator, replacing `your_app_role` with the PostgreSQL username entered in the connection window:

```sql
CREATE DATABASE postgres_data_manager OWNER your_app_role;
```

If the database already exists under another owner, grant the application role access instead:

```sql
GRANT CONNECT, CREATE ON DATABASE postgres_data_manager TO your_app_role;
```

The role must be able to connect to `postgres_data_manager` and create the `app_control` schema. The same `CREATEDB` permission also enables the optional database-creation button in the application.

The SSH server must provide the PostgreSQL command-line tools used by the application, including `psql`, `pg_dump`, and `pg_restore`.

## Configuration

Defaults can be overridden without changing the source code:

| Environment variable | Default | Purpose |
|---|---|---|
| `PDM_CONTROL_DB` | `postgres_data_manager` | Control database name |
| `PDM_CONTROL_SCHEMA` | `app_control` | Internal control schema |
| `PDM_LEGACY_CONTROL_SCHEMA` | `app_control_legacy` | Optional legacy schema inspected during migration |
| `PDM_REMOTE_STORAGE_DIR` | `postgres_data_manager_storage` | Storage directory under the SSH user's home |
| `PDM_LOCAL_STORAGE_DIR` | `PostgreSQL Data Manager` | Local application-data directory |
| `PDM_APP_TITLE` | `PostgreSQL Data Manager` | Window title |

Changing these variables does not rename existing PostgreSQL objects. Migrate or rename existing databases and schemas before pointing the application at new names.

## Local installation

Python 3.10 or newer is recommended.

```bash
python -m pip install -r requirements.txt
python main.py
```

On Windows, remembered credentials are encrypted for the current Windows user with DPAPI and stored under the configured local application-data directory.

## Synthetic challenge database

[`generate_database.py`](./generate_database.py) creates the deterministic `kaggle_challenge` database used to exercise the Manager with synthetic data. See [GENERATE_DATABASE_README.md](./GENERATE_DATABASE_README.md) for the Linux server setup, SSH tunnel command, resume behavior, generated metadata, and the six expansion recipes in [`SQL files`](./SQL%20files/).

## Expansion performance report

After a successful cross-table **Expand** operation, the application displays a detailed English-language performance report. It includes preparation and preflight work, destination locks, source-manifest scanning, every destination statement, affected-row counts, version registration, commits, cache invalidation, and interface refresh.

Local work is measured with per-thread CPU time. Remote command work is clocked on the Linux server, and expansion statements are clocked inside PostgreSQL. SSH connection and result-return transit are therefore excluded from the measured processing total. The report can be exported as a UTF-8 `.txt` file.

## Optional CSV reconciliation before database imports

When two CSV exports should contain the same records, compare them before importing: confirm UTF-8 encoding and matching column names, choose a stable unique key, isolate duplicate keys, and review missing or changed rows. Do not silently merge duplicate identifiers or overwrite source files.

The optional commercial CSV comparison tool is not promoted while acceptance checks are pending. The free pre-import checklist above remains available.

## Main dependencies

- CustomTkinter
- Paramiko
- pandas
- ReportLab
- openpyxl and xlrd for Excel imports

## Frequently asked questions

### What is PostgreSQL Data Manager?

A Python desktop application for administering PostgreSQL databases over SSH. It supports table previews, data imports, version history, role management, database dumps and restores. See the [project setup](#postgresql-setup).

### What do I need to connect to PostgreSQL over SSH?

A reachable SSH server with PostgreSQL command-line tools (`psql`, `pg_dump` and `pg_restore`), and a PostgreSQL role with access to the control database and schema. Python 3.10 or newer is recommended for the desktop application. Review [installation](#local-installation) and [database permissions](#postgresql-setup) before connecting.

### Can I import Excel files and check CSV data before importing?

The project lists pandas, openpyxl and xlrd among its dependencies for data handling and Excel imports. For CSV exports, use the [pre-import reconciliation checklist](#optional-csv-reconciliation-before-database-imports) to review encoding, column names, stable keys and discrepancies before importing.

### How can I generate synthetic PostgreSQL data for a Kaggle challenge?

The repository includes [generate_database.py](./generate_database.py), a deterministic synthetic database generator for `kaggle_challenge`. The [generator guide](./GENERATE_DATABASE_README.md) documents Linux setup, the SSH tunnel, resume behavior and SQL expansion recipes.

### What does the SQL expansion performance report measure?

It reports preflight work, locks, statements, affected rows, commits and interface refresh. Local CPU time, remote command work and PostgreSQL statement timings are measured separately from SSH connection and result-return transit. See the [expansion performance report](#expansion-performance-report). These measurements do not establish a guaranteed speedup.

### Is PostgreSQL Data Manager open source?

The repository is licensed under [Apache License 2.0](./LICENSE). Start with the [local installation guide](#local-installation) and review the requirements for your environment.

## License

Licensed under the [Apache License 2.0](./LICENSE).
