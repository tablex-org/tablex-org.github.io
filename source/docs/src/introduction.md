# Introduction

tablex is a database client for macOS, Linux and Windows. It is written in Rust and built for speed: results travel from the driver to the grid as Apache Arrow, and the grid is virtualized, so it only draws the rows in view.

These pages cover the main features of tablex. What each version added is in its [release notes](https://github.com/tablex-org/tablex/releases).

## Databases

tablex connects to 48 databases and services through 19 drivers. A database that speaks another one's protocol uses that driver: **New Connection** has an entry for it, with its port, user and database filled in, and TLS turned on where the service takes only TLS connections.

| Category | Database | Driver |
|---|---|---|
| Relational | PostgreSQL | PostgreSQL |
|  | MySQL | MySQL |
|  | MariaDB | MariaDB |
|  | SQL Server | SQL Server |
|  | Oracle | Oracle |
|  | IBM Db2 | IBM Db2 |
|  | Firebird (3, 4 and 5) | Firebird |
|  | CockroachDB | PostgreSQL |
|  | YugabyteDB | PostgreSQL |
|  | Neon | PostgreSQL |
|  | Supabase | PostgreSQL |
|  | TiDB | MySQL |
|  | SingleStore | MySQL |
|  | PlanetScale | MySQL |
|  | Dolt | MySQL |
|  | OceanBase | MySQL |
|  | PolarDB for MySQL | MySQL |
|  | PolarDB for PostgreSQL | PostgreSQL |
|  | openGauss | PostgreSQL |
|  | Azure SQL Database | SQL Server |
|  | Google Cloud Spanner | Spanner |
| Analytics | ClickHouse | ClickHouse |
|  | DuckDB | DuckDB |
|  | Trino | Trino |
|  | Amazon Redshift | PostgreSQL |
|  | Materialize | PostgreSQL |
|  | StarRocks | MySQL |
|  | Apache Doris | MySQL |
|  | Databend | MySQL |
| Time series | TimescaleDB | PostgreSQL |
|  | QuestDB | PostgreSQL |
| Embedded | SQLite | SQLite |
|  | PGlite | PostgreSQL |
| Document | MongoDB | MongoDB |
|  | FerretDB | MongoDB |
| Wide-column | Apache Cassandra | Cassandra |
|  | ScyllaDB | Cassandra |
| Search | Elasticsearch | Elasticsearch |
|  | OpenSearch | Elasticsearch |
| Message queues | Apache Kafka | Kafka |
|  | NATS | NATS |
| Key-value | Redis (single server, Sentinel, Cluster) | Redis |
|  | Valkey | Redis |
|  | Dragonfly | Redis |
|  | KeyDB | Redis |
|  | Amazon DynamoDB | DynamoDB |
|  | Amazon ElastiCache | Redis |
|  | Amazon MemoryDB | Redis |

What a server does not have is turned off instead of showing an error: for example, Amazon Redshift has no process list, and Materialize and QuestDB list tables, views and their columns only.

Each database has its own driver. Drivers are not part of the app download. You install the ones you need from **Driver Manager**, inside the app. See [Drivers](drivers.md).

## What you can do

- Keep your connections in a tree, with folders, search, SSH tunnels, and import from other database tools.
- Browse and edit data in a grid. Edits wait as staged changes until you apply them.
- Write SQL and MongoDB scripts in editors with completion, query history and saved scripts.
- Use the app in English, Vietnamese or Simplified Chinese (简体中文).
- Work in tabs and split panes, use the command palette, and draw table and database diagrams.
- Build dashboards from your own queries, and watch a server with its dashboard and process list, for the databases that have one.
- Compare schemas and data, move data between databases, import and export files, back up and restore, and schedule tasks.
- Ask an [AI assistant](assistant.md) about your schema and data. It only sees what you allow for each connection, and it asks before it changes anything.
- Let other AI tools use your saved connections through [tablex-mcp](tablex-mcp.md).

## Requirements

- **macOS:** macOS 12 or later, on a Mac with Apple silicon (M1 and later) or an Intel processor. There is a download for each.
- **Linux (preview):** x86_64 or aarch64, glibc 2.31 or newer (Debian 11, Ubuntu 20.04, RHEL 9 and later), a Wayland or X11 session, and a Vulkan or OpenGL driver.
- **Windows (preview):** Windows 10 or 11 on x86_64, or Windows 11 on ARM (aarch64).

The Linux and Windows builds are previews. They do not update themselves: tablex tells you about a new release and opens its page. See [Install and first launch](install.md).

On Linux and Windows, use Ctrl where these pages say ⌘. For example, ⌘K is Ctrl+K.

tablex is free and open source under the Apache-2.0 licence (0.1.18 and earlier: AGPL-3.0).

## Links

- [Download the latest release](https://github.com/tablex-org/tablex/releases/latest)
- [Source code on GitHub](https://github.com/tablex-org/tablex)
- [Report a bug or ask for a feature](https://github.com/tablex-org/tablex/issues)

## Where to start

1. [Install tablex and open it for the first time.](install.md)
2. [Install the driver for your database.](drivers.md)
3. [Add a connection.](connections.md)
