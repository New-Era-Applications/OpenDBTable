<div align="center">

<img src="assets/readme/hero.svg" width="100%" alt="OpenDBTable: the name set in geometric letters beside twelve tiles, one for each category of target databases">

# OpenDBTable

**A desktop app for connecting to SQL and NoSQL databases,<br>designed for macOS, Windows, and Linux.**

[Overview](#overview) &nbsp;·&nbsp; [Target databases](#target-databases) &nbsp;·&nbsp; [Roadmap](#roadmap) &nbsp;·&nbsp; [Getting started](#getting-started) &nbsp;·&nbsp; [Development](#development)<br>
[Security](#security) &nbsp;·&nbsp; [Contributing](#contributing) &nbsp;·&nbsp; [Support](#support) &nbsp;·&nbsp; [FAQ](#faq) &nbsp;·&nbsp; [License](#license)

</div>

> [!IMPORTANT]
> **The project is at its starting point.** This repository contains the project skeleton and its first internal packages: there are no usable features and no downloadable release yet.
> macOS, Windows, and Linux are the target platforms; none of them is supported yet.
> Anything that has not been decided is marked _To be determined_.

## Overview

OpenDBTable aims to bring connections to two families of databases together in a single desktop app for macOS, Windows, and Linux.

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/readme/tile-relational.svg" width="72" alt="">

**SQL**

Relational databases, organized into tables and queried with SQL.

</td>
<td width="50%" valign="top">

<img src="assets/readme/tile-document.svg" width="72" alt="">

**NoSQL**

Databases built on other models, such as documents or key-value pairs.

</td>
</tr>
</table>

### Project status

| Item | Status |
| :--- | :--- |
| **Target platforms** | macOS, Windows, and Linux (not available yet) |
| **Target database types** | SQL and NoSQL |
| **Source code** | Project skeleton and first internal packages |
| **First release** | _To be determined_ |
| **Technologies used** | [Blood](https://blood-lang.org), an early pre-alpha language |
| **License** | [MIT](LICENSE) |

## Target databases

**150 future compatibility goals, in 12 categories. None of them is supported today.**

Which ones will be supported, in what order, when, and in which versions is _to be determined_. Names are listed alphabetically within each category, which does not indicate any priority. Entries that fit several categories appear only once.

<table>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-relational.svg" width="72" alt=""></td>
<td>

**Relational** · 54 goals

Altibase · Amazon Aurora DSQL · Apache Calcite Avatica · Apache Kylin · Babelfish · Cloudberry · CockroachDB · CrateDB · CUBRID · Dameng (DM8) · Denodo 8 · Dremio · DuckDB · EDB · Firebird · Fujitsu Enterprise Postgres · GaussDB · GBase 8s · GizmoSQL · Google Cloud Spanner · Greengage · H2GIS · HeavyDB (OmniSciDB) · HSQLDB · IBM DB2 (LUW, z/OS, iSeries / AS400) · Informix · Ingres · InterSystems Caché · InterSystems IRIS · Kafka (ksqlDB) · Kingbase · MariaDB · Materialize · Microsoft SQL Server · Mimer SQL · MonetDB · MySQL · OceanBase · OpenEdge · Oracle Database · Percona · Pervasive SQL · PolarDB-X · PostgreSQL · RisingWave · SAP ASE (Sybase) · SAP MaxDB · SQream DB · TiDB · Trino · Virtuoso · YashanDB · Yellowbrick · YugabyteDB

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-analytics.svg" width="72" alt=""></td>
<td>

**Analytics** · 16 goals

Apache Arrow · Apache Doris · Azure Databricks · ClickHouse · Exasol · Greenplum · Microsoft Fabric · Netezza · Ocient · PrestoDB · SAP HANA · StarRocks · Teradata · Timeplus · VeloDB · Vertica

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-document.svg" width="72" alt=""></td>
<td>

**Document-oriented** · 5 goals

Azure Cosmos DB · Couchbase · CouchDB · FerretDB · MongoDB

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-cloud.svg" width="72" alt=""></td>
<td>

**Cloud services** · 25 goals

AlloyDB · Amazon Athena · Amazon Aurora · Amazon DocumentDB · Amazon DynamoDB · Amazon Keyspaces · Amazon Neptune · Amazon Redshift · Amazon Timestream · Cloud SQL · Cloudflare D1 · Databend · Firestore · Google BigQuery · Google Bigtable · MotherDuck · NuoDB · Oracle Autonomous Data Warehouse · Oracle Autonomous JSON Database · Oracle Autonomous Transaction Processing · SingleStore · Snowflake · SQL Azure · Teiid · TiDB Cloud Lake

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-big-data.svg" width="72" alt=""></td>
<td>

**Big data and Hadoop** · 10 goals

Apache Drill · Apache Hive · Apache Ignite · Apache Impala · Apache Kyuubi · Apache Phoenix · Cloudera · Gemfire XD · SnappyData · Spark Hive

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-key-value.svg" width="72" alt=""></td>
<td>

**Key-value and wide-column** · 5 goals

Apache Cassandra · etcd · Redis · ScyllaDB · Valkey

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-time-series.svg" width="72" alt=""></td>
<td>

**Time series** · 7 goals

DolphinDB · GreptimeDB · InfluxDB (including InfluxDB 3) · Machbase · TDengine · TimechoDB · Timescale

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-graph.svg" width="72" alt=""></td>
<td>

**Graph** · 2 goals

Neo4j · OrientDB

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-search.svg" width="72" alt=""></td>
<td>

**Search engines** · 5 goals

Elasticsearch · Manticore Search · Open Distro Elasticsearch · OpenSearch · Solr

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-embedded.svg" width="72" alt=""></td>
<td>

**Embedded** · 7 goals

Apache Derby / Java DB · DBF · H2 · libSQL · Microsoft Access · Raima · SQLite

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-files.svg" width="72" alt=""></td>
<td>

**Files** · 7 goals

CSV · JSON · Multi-format file connections · Parquet · SQL / DDL files · XLSX · XML

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><img src="assets/readme/tile-other.svg" width="72" alt=""></td>
<td>

**Other data sources** · 7 goals

Google Sheets · Jennifer · LDAP · Oracle NetSuite · Salesforce · Salesforce Data Cloud · Windows Management Instrumentation

</td>
</tr>
</table>

## Roadmap

> [!NOTE]
> This roadmap is indicative. It gathers **ideas to be validated**, not commitments.
> None of the items below are available today, and no dates have been set.
> The order and schedule of macOS, Windows, and Linux releases are _to be determined_.

<table>
<tr>
<td width="104" align="center" valign="top"><br><img src="assets/readme/stage-1.svg" width="72" alt=""></td>
<td>

### Stage 1: Scoping

- [ ] Choose the first SQL and NoSQL engines to support
- [x] Choose the language: [Blood](docs/decisions/0001-use-blood.md)
- [ ] Validate an [architecture](docs/architecture.md) suited to macOS, Windows, and Linux
- [ ] Define the minimum requirements for each platform, including the Linux distributions to target
- [x] Choose the license: [MIT](LICENSE)

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><br><img src="assets/readme/stage-2.svg" width="72" alt=""></td>
<td>

### Stage 2: First connections

- [ ] Connect to a first SQL engine
- [ ] Connect to a first NoSQL engine
- [ ] Test a connection and display understandable errors
- [ ] Save, edit, and delete a connection
- [ ] Protect saved credentials

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><br><img src="assets/readme/stage-3.svg" width="72" alt=""></td>
<td>

### Stage 3: Data exploration

- [ ] Browse a database's structure: tables, collections, or equivalents
- [ ] Display data with pagination
- [ ] Filter and sort results

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><br><img src="assets/readme/stage-4.svg" width="72" alt=""></td>
<td>

### Stage 4: Queries and editing

- [ ] Write and run queries suited to each engine
- [ ] Find previous queries in a history
- [ ] Edit data with confirmation before writing
- [ ] Offer a read-only mode

</td>
</tr>
<tr>
<td width="104" align="center" valign="top"><br><img src="assets/readme/stage-5.svg" width="72" alt=""></td>
<td>

### Stage 5: Expansion and distribution

- [ ] Extend the list of supported engines
- [ ] Import and export data
- [ ] Support encrypted connections and SSH tunnels
- [ ] Decide the release order and schedule for macOS, Windows, and Linux
- [ ] Distribute a first stable release and its documentation (platforms _to be determined_)

</td>
</tr>
</table>

To suggest an idea or discuss a priority, open an [issue](https://github.com/New-Era-Applications/OpenDBTable/issues).

## Getting started

### Requirements

The app targets the three platforms below. Their exact requirements have not been finalized yet.

| Platform | Minimum version | Architectures |
| :--- | :--- | :--- |
| **macOS** | _To be determined_ | _To be determined_ |
| **Windows** | _To be determined_ | _To be determined_ |
| **Linux** | _To be determined_ (including distributions) | _To be determined_ |

### Installation

No release is available at the moment.

The distribution method and installation steps for macOS, Windows, and Linux are _to be determined_. They will be described here as soon as the first release is out.

### Usage

The user guide will be written alongside the first release. Topics to document:

- [ ] Creating a connection to a SQL database: _to be determined_
- [ ] Creating a connection to a NoSQL database: _to be determined_
- [ ] Managing saved connections: _to be determined_
- [ ] Screenshots: _to be determined_

## Development

Get the repository:

```bash
git clone https://github.com/New-Era-Applications/OpenDBTable.git
cd OpenDBTable
```

| Topic | Information |
| :--- | :--- |
| **Language and frameworks** | [Blood](https://blood-lang.org) 0.0.28 ([why, and what it costs](docs/decisions/0001-use-blood.md)) |
| **Required tools** | The Blood compiler, on [a platform it supports](https://github.com/anomalyco/blood/blob/v0.0.28/README.md#get-started) |
| **Building and running** | `blood check`, then `blood run opendbtable.main` |
| **Tests** | `blood test` |
| **Code architecture** | [Clean Architecture](docs/architecture.md) |

## Security

An app of this kind handles credentials and potentially sensitive data. The following decisions will need to be documented before the first release:

- Credential storage: _to be determined_
- Connection encryption: _to be determined_
- Any collection of usage data: _to be determined_
- Private channel for reporting vulnerabilities: _to be determined_

See the [security policy](SECURITY.md).

> [!WARNING]
> Blood's cryptography and TLS are unaudited, and its authors say not to use them in production. Do not use development builds with real credentials.
>
> Never post credentials, connection strings, or vulnerability details in a public issue.

## Contributing

Read the [contribution guide](CONTRIBUTING.md) to get started. Ideas and feedback are welcome in the [issues](https://github.com/New-Era-Applications/OpenDBTable/issues):

1. Check that a similar issue does not already exist.
2. Describe the need or the problem, not just the solution you have in mind.
3. Mention the database engine concerned, if applicable.

## Support

- **Questions, ideas, and problems**: [GitHub issues](https://github.com/New-Era-Applications/OpenDBTable/issues)
- **Other contact method**: _to be determined_

## FAQ

<details>
<summary><strong>Can I download the app yet?</strong></summary>

No, no release is available at the moment.

</details>

<details>
<summary><strong>Which databases will be supported?</strong></summary>

None is supported yet. The [target databases](#target-databases) are future compatibility goals; which ones will be supported, in what order, and when is to be determined.

</details>

<details>
<summary><strong>Which operating systems will be supported?</strong></summary>

The project targets macOS, Windows, and Linux. None of them is supported yet, and the minimum versions are to be determined.

</details>

<details>
<summary><strong>Will the app be free?</strong></summary>

This repository is available under the [MIT License](LICENSE), which allows free use, modification, and redistribution under its terms. The distribution model for the app is to be determined.

</details>

## License

OpenDBTable is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 OpenDBTable contributors

<br>

<img src="assets/readme/strip.svg" width="100%" alt="">
