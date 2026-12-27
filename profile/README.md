![ZoneTree: open-source data infrastructure for .NET. The engine beneath serious .NET data systems: storage engine, embedded SQL, SQL server, EF Core, object storage, full-text search and analytics.](images/banner.png)

ZoneTree began as a storage engine for ordered, persistent data. The same engine now powers an embedded SQL database, a SQL server, an Entity Framework Core provider, object storage, full-text search and embedded analytics. Every project is written in C#, runs on .NET and is MIT licensed.

[zonetree.dev](https://zonetree.dev) · [Documentation](https://zonetree.dev/docs/) · [Discord](https://discord.gg/d9aDtzVNNv) · [Official support](https://zonetree.dev/support) · [Sponsor](https://zonetree.dev/sponsor)

[![ZoneTree downloads](https://img.shields.io/nuget/dt/ZoneTree?label=ZoneTree%20downloads)](https://www.nuget.org/packages/ZoneTree/)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
[![Join Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white)](https://discord.gg/d9aDtzVNNv)

---

## The ecosystem

![The ZoneTree ecosystem. The ZoneTree storage engine is the foundation. ZoneTree.Sql, ZoneTree.BlobStorage, ZoneTree.FullTextSearch and ZoneTree.Analytics are built on it. ZoneTree.Sql.Server and ZoneTree.Sql.EFCore are built on ZoneTree.Sql, and the EF Core provider can also connect to the server over TCP.](images/ecosystem.png)

| If you want to | Start with |
| --- | --- |
| Store ordered keys and values, or build your own database, index or queue | [ZoneTree](#zonetree-the-storage-engine) |
| Run SQL inside your application | [ZoneTree.Sql](#zonetreesql-embedded-sql-database) |
| Share a SQL database across processes and machines | [ZoneTree.Sql.Server](#zonetreesqlserver-database-server) |
| Keep your Entity Framework Core code | [ZoneTree.Sql.EFCore](#zonetreesqlefcore-entity-framework-core) |
| Store files and media with resumable uploads and version history | [ZoneTree.BlobStorage](#zonetreeblobstorage-object-storage) |
| Add full-text search to your application | [ZoneTree.FullTextSearch](#zonetreefulltextsearch-full-text-search) |
| Measure traffic, product events and service telemetry | [ZoneTree.Analytics](#zonetreeanalytics-embedded-analytics) |

---

## ZoneTree: the storage engine

[ZoneTree](https://github.com/ZoneTree/ZoneTree) is a persistent, transactional ordered key-value database and LSM-tree storage engine. Use it directly as a database, or as the foundation for indexes, search engines, queues, event stores, time series and data systems of your own.

- Ordered keys with forward and reverse iterators and seekable range scans.
- Serializable and snapshot transactions, including consistent range reads.
- Atomic read-modify-write operations for counters and compare-and-set without a transaction.
- Write-ahead log modes that trade throughput against durability, plus live backup and restore.
- Custom serializers, comparers and deletion rules, with background compaction.
- Datasets larger than memory, on disk or entirely in memory.

[![Profile store benchmark with 2 million profiles. ZoneTree completed the workload in 12.3 seconds, 8.6 times faster than RocksDB at 106.1 seconds and 59.3 times faster than SQLite at 730.4 seconds. ZoneTree also led on inserts, updates, point reads, secondary index lookups, index scans and indexed queries.](images/engine-benchmark.png)](https://github.com/ZoneTree/ZoneTree/blob/main/benchmarks/profile-store/reference/win/profiles-2000000-p16/latest.md)

In a Windows benchmark with 2 million profiles and 16 parallel workers, ZoneTree completed the measured workload in 12.3 seconds. RocksDB took 106.1 seconds and SQLite 730.4 seconds, and all three engines returned the same checksum.

```bash
dotnet add package ZoneTree
```

```csharp
using ZoneTree;

using var zoneTree = new ZoneTreeFactory<int, string>()
    .SetDataDirectory("data/my-zone-tree")
    .OpenOrCreate();
using var maintainer = zoneTree.CreateMaintainer();

zoneTree.Upsert(1, "Hello ZoneTree");
if (zoneTree.TryGet(1, out var value))
    Console.WriteLine(value);
```

[Getting started](https://zonetree.dev/docs/getting-started/) · [Reads and writes](https://zonetree.dev/docs/usage/reads-and-writes/) · [WAL modes](https://zonetree.dev/docs/durability/wal-modes/) · [Benchmark guide](https://zonetree.dev/docs/benchmark/) · [Full report](https://github.com/ZoneTree/ZoneTree/blob/main/benchmarks/profile-store/reference/win/profiles-2000000-p16/latest.md)

---

## ZoneTree.Sql: embedded SQL database

[![ZoneTree.Sql: high-performance SQL engine for ZoneTree](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Sql/main/docs/images/banner.png)](https://github.com/ZoneTree/ZoneTree.Sql)

[ZoneTree.Sql](https://github.com/ZoneTree/ZoneTree.Sql) runs inside your application, speaks SQLite's SQL dialect and enforces strict column types. Independent writers commit in parallel while readers see consistent snapshots, and transactions are serializable by default.

- Passes all but 82 of SQLite's 5.9 million sqllogictest records.
- Foreign keys, `CHECK` constraints, generated columns, views, triggers, partial and covering indexes, JSON, window functions and recursive CTEs.
- A vectorized engine that splits joins, aggregates, sorts and window functions across cores.
- A native C# API, ADO.NET, Dapper and source-generated mapping with [ZoneTree.Sql.Mapper](https://github.com/ZoneTree/ZoneTree.Sql/blob/main/docs/mapper.md).
- The `ztsql` shell for queries, CSV export, SQL dumps and imports from SQLite.
- Native AOT and trimming, with ZoneTree as its only package dependency.

![ZoneTree.Sql compared with SQLite in every speed comparison of its benchmark reports: reads, writes, transactions, sample databases, analytics and TPC-H-derived queries, each with its average and largest speedup and the comparisons won.](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Sql/main/docs/images/readme-overview.svg)

On a 20-core machine, ZoneTree.Sql led SQLite in all 33 read and write comparisons and on all 22 TPC-H-derived queries. With 20 readers, it served 18.3 million primary key lookups per second.

```bash
dotnet add package ZoneTree.Sql
```

[SQL documentation](https://zonetree.dev/docs/sql/) · [Benchmarks](https://github.com/ZoneTree/ZoneTree.Sql/blob/main/docs/perf.md) · [Differences from SQLite](https://github.com/ZoneTree/ZoneTree.Sql/blob/main/docs/differences.md) · [Engine design](https://github.com/ZoneTree/ZoneTree.Sql/blob/main/docs/design.md)

---

## ZoneTree.Sql.Server: database server

[![ZoneTree.Sql.Server: high-performance SQL database server with multiple sessions over one connection](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Sql.Server/main/docs/images/banner.png)](https://github.com/ZoneTree/ZoneTree.Sql.Server)

[ZoneTree.Sql.Server](https://github.com/ZoneTree/ZoneTree.Sql.Server) runs the ZoneTree.Sql engine as a standalone server, `ztsqld`, or inside your own process. Many SQL sessions, each with its own transaction, share one TCP connection or Unix domain socket.

- Run `ztsqld` as a service with systemd, Windows Services or launchd, including several named instances on one machine.
- SCRAM-SHA-256 logins, TLS, mutual TLS and `Read`, `Write` or `Owner` grants per database.
- Online backups, session monitoring and `KILL SESSION` from SQL, plus metrics for statements, errors and connections.
- Connect with the `ztsql` shell or the .NET client through its native API, ADO.NET or Dapper. The wire protocol is documented and language-independent.

![On one 20-core machine, ZoneTree.Sql.Server led PostgreSQL and MySQL in 52 of 52 median query latency comparisons, 18 of 18 reader throughput tests and 3 of 3 SQL dump imports.](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Sql.Server/main/docs/images/readme-overview.svg)

Across the Sakila, Northwind and Employees databases, ZoneTree.Sql.Server had lower median latency than PostgreSQL and MySQL in all 52 query comparisons. It loaded the 3.9 million-row Employees dump in 2.72 seconds.

```sh
dotnet tool install --global ZoneTree.Sql.Server.Daemon
dotnet tool install --global ZoneTree.Sql.Cli
ztsqld init --data ./data --admin admin
ztsqld run --data ./data
```

[Server documentation](https://zonetree.dev/docs/server/) · [Daemon guide](https://github.com/ZoneTree/ZoneTree.Sql.Server/blob/main/docs/ztsqld.md) · [Benchmarks](https://github.com/ZoneTree/ZoneTree.Sql.Server/blob/main/docs/perf-query.md) · [Wire protocol](https://github.com/ZoneTree/ZoneTree.Sql.Server/blob/main/docs/protocol.md)

---

## ZoneTree.Sql.EFCore: Entity Framework Core

[![ZoneTree.Sql.EFCore: one DbContext for embedded and server databases](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Sql.EFCore/main/docs/images/banner.svg)](https://github.com/ZoneTree/ZoneTree.Sql.EFCore)

[ZoneTree.Sql.EFCore](https://github.com/ZoneTree/ZoneTree.Sql.EFCore) lets one `DbContext` use an embedded database or a server. Keep your entities, LINQ queries and migrations, and switch by changing how you configure the context.

```bash
dotnet add package ZoneTree.Sql.EFCore --version "11.*"
```

```csharp
options.UseZoneTreeSql("Data Source=data/shop");   // ZoneTree.Sql.EFCore
options.UseZoneTreeSqlServer(connectionString);    // ZoneTree.Sql.EFCore.Server
```

- Providers for EF Core 10 and 11. The package's major version matches your EF Core major.
- LINQ translation for joins, grouping, subqueries, JSON documents and primitive collections, plus `ExecuteUpdate` and `ExecuteDelete`.
- Migrations with transactional table rebuilds, reverse engineering and migration scripts.
- Eligible queries run through ZoneTree's native sessions. A compiled primary key lookup takes 547 ns at the median, compared with 1,025 ns through ADO.NET.
- Experimental Native AOT support with precompiled queries.

[Quick start](https://github.com/ZoneTree/ZoneTree.Sql.EFCore#quick-start) · [LINQ and type mappings](https://github.com/ZoneTree/ZoneTree.Sql.EFCore/blob/main/docs/compatibility.md) · [Migrations](https://github.com/ZoneTree/ZoneTree.Sql.EFCore/blob/main/docs/migrations.md) · [Performance](https://github.com/ZoneTree/ZoneTree.Sql.EFCore/blob/main/docs/perf.md)

---

## ZoneTree.BlobStorage: object storage

[![ZoneTree.BlobStorage — High-performance object storage for .NET](https://raw.githubusercontent.com/ZoneTree/ZoneTree.BlobStorage/main/docs/images/banner.png)](https://github.com/ZoneTree/ZoneTree.BlobStorage)

[ZoneTree.BlobStorage](https://github.com/ZoneTree/ZoneTree.BlobStorage) stores files, media and backups on your server or computer. Run the Native AOT daemon `ztblobd` or host the server inside your .NET 11 application. The CLI and .NET client connect over TCP or a Unix domain socket.

- Stream files, read byte ranges and resume multipart uploads after a restart.
- Replace a file while readers finish downloading the version they opened. Enable versioning to restore earlier copies.
- Encrypt contents, metadata and optionally names on the client. The keys stay with your application.
- Schedule incremental backups to another disk or server, or pull them from a separate machine.

[![Blob transfer rates for batch calls with 1 and 4 KiB blobs and individual calls with 1 and 4 MiB blobs.](https://raw.githubusercontent.com/ZoneTree/ZoneTree.BlobStorage/main/docs/images/readme-overview.svg)](https://github.com/ZoneTree/ZoneTree.BlobStorage/blob/main/docs/benchmarks.md)

In a test with 500,000 blobs of 1 KiB each, `DownloadManyAsync` read **2.23 million blobs per second**. Sixteen workers shared one loopback TCP connection without TLS on a Linux host. The chart shows medians of three rounds with warm download caches and a separately timed final disk sync.

```sh
dotnet tool install --global ZoneTree.BlobStorage.Server.Daemon
ztblobd init --data "$HOME/ztblob" --admin admin
ztblobd run --data "$HOME/ztblob"
```

[Quick start](https://github.com/ZoneTree/ZoneTree.BlobStorage#quick-start) · [.NET client](https://github.com/ZoneTree/ZoneTree.BlobStorage/blob/main/docs/client.md) · [Command line](https://github.com/ZoneTree/ZoneTree.BlobStorage/blob/main/docs/command-line.md) · [Feature matrix](https://github.com/ZoneTree/ZoneTree.BlobStorage/blob/main/docs/feature-matrix.md) · [Benchmarks](https://github.com/ZoneTree/ZoneTree.BlobStorage/blob/main/docs/benchmarks.md)

---

## ZoneTree.FullTextSearch: full-text search

[![ZoneTree.FullTextSearch: embedded full-text search for .NET with Boolean queries, facets, custom tokenizers, stemming and pagination](images/fulltextsearch.png)](https://github.com/ZoneTree/ZoneTree.FullTextSearch)

[ZoneTree.FullTextSearch](https://github.com/ZoneTree/ZoneTree.FullTextSearch) is an embedded full-text search engine built on ZoneTree, for applications that need fast search without an external service.

- Boolean queries, facets, pagination and search cancellation.
- Custom tokenizers, stemmers, normalizers and comparers, including diacritic normalization.
- `RecordTable` for fast lookups by record and by value.
- Indexed 27.8 million tokens across 103,499 records in under 55 seconds. A query matching 11 records took 16 ms, including the reads from disk.

```bash
dotnet add package ZoneTree.FullTextSearch
```

[Usage guide](https://github.com/ZoneTree/ZoneTree.FullTextSearch#usage) · [Customization](https://github.com/ZoneTree/ZoneTree.FullTextSearch#customization)

---

## ZoneTree.Analytics: embedded analytics

[![ZoneTree.Analytics: millions of events, one clear picture. Embedded analytics for .NET.](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Analytics/main/docs-site/content/assets/readme-banner.svg)](https://github.com/ZoneTree/ZoneTree.Analytics)

[ZoneTree.Analytics](https://github.com/ZoneTree/ZoneTree.Analytics) records page views, sessions, custom events and telemetry inside your .NET application and answers dashboard queries from C#, with no analytics server or external database.

- Web analytics, product analytics with funnels and segments, service telemetry and multi-site reporting.
- ASP.NET Core integration for request tracking, browser collection and a reporting API.
- A dashboard you can host, with a query explorer and report export.
- Cookie-free collection by default. Raw IP addresses and user-agent strings are never stored.
- In the project's benchmark of 5 million events over a year, the complete overview of six reports loaded in 33.3 ms at the median.
- Targets .NET 8, 9, 10 and 11.

![ZoneTree Analytics dashboard showing visitor trends, page views, sessions, and acquisition reports](https://raw.githubusercontent.com/ZoneTree/ZoneTree.Analytics/main/docs-site/content/docs/getting-started/dashboard/dashboard-overview.png)

```bash
dotnet add package ZoneTree.Analytics
```

[Documentation](https://analytics.zonetree.dev/docs/) · [Quick start](https://github.com/ZoneTree/ZoneTree.Analytics#quick-start) · [Benchmarks](https://github.com/ZoneTree/ZoneTree.Analytics#measured-performance) · [Example app](https://github.com/ZoneTree/ZoneTree.Analytics/tree/main/examples/MinimalHost)

---

## All packages

| Package | Version | Description |
| --- | --- | --- |
| [ZoneTree](https://www.nuget.org/packages/ZoneTree/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.svg)](https://www.nuget.org/packages/ZoneTree/) | Storage engine and ordered key-value database |
| [ZoneTree.Sql](https://www.nuget.org/packages/ZoneTree.Sql/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.svg)](https://www.nuget.org/packages/ZoneTree.Sql/) | Embedded SQL database |
| [ZoneTree.Sql.Mapper](https://www.nuget.org/packages/ZoneTree.Sql.Mapper/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.Mapper.svg)](https://www.nuget.org/packages/ZoneTree.Sql.Mapper/) | Source-generated parameter binding and result mapping |
| [ZoneTree.Sql.Cli](https://www.nuget.org/packages/ZoneTree.Sql.Cli/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.Cli.svg)](https://www.nuget.org/packages/ZoneTree.Sql.Cli/) | `ztsql` shell |
| [ZoneTree.Sql.Server](https://www.nuget.org/packages/ZoneTree.Sql.Server/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.Server.svg)](https://www.nuget.org/packages/ZoneTree.Sql.Server/) | Database server to host in your process |
| [ZoneTree.Sql.Server.Daemon](https://www.nuget.org/packages/ZoneTree.Sql.Server.Daemon/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.Server.Daemon.svg)](https://www.nuget.org/packages/ZoneTree.Sql.Server.Daemon/) | `ztsqld` server daemon |
| [ZoneTree.Sql.Client](https://www.nuget.org/packages/ZoneTree.Sql.Client/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.Client.svg)](https://www.nuget.org/packages/ZoneTree.Sql.Client/) | .NET client with native API and ADO.NET |
| [ZoneTree.Sql.EFCore](https://www.nuget.org/packages/ZoneTree.Sql.EFCore/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.EFCore.svg)](https://www.nuget.org/packages/ZoneTree.Sql.EFCore/) | EF Core provider for embedded databases |
| [ZoneTree.Sql.EFCore.Server](https://www.nuget.org/packages/ZoneTree.Sql.EFCore.Server/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Sql.EFCore.Server.svg)](https://www.nuget.org/packages/ZoneTree.Sql.EFCore.Server/) | EF Core provider for servers |
| [ZoneTree.BlobStorage](https://www.nuget.org/packages/ZoneTree.BlobStorage/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.BlobStorage.svg)](https://www.nuget.org/packages/ZoneTree.BlobStorage/) | Shared interfaces and types for object storage |
| [ZoneTree.BlobStorage.Server](https://www.nuget.org/packages/ZoneTree.BlobStorage.Server/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.BlobStorage.Server.svg)](https://www.nuget.org/packages/ZoneTree.BlobStorage.Server/) | Object storage server to host in your process |
| [ZoneTree.BlobStorage.Server.Daemon](https://www.nuget.org/packages/ZoneTree.BlobStorage.Server.Daemon/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.BlobStorage.Server.Daemon.svg)](https://www.nuget.org/packages/ZoneTree.BlobStorage.Server.Daemon/) | `ztblobd` native object storage daemon and CLI |
| [ZoneTree.BlobStorage.Client](https://www.nuget.org/packages/ZoneTree.BlobStorage.Client/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.BlobStorage.Client.svg)](https://www.nuget.org/packages/ZoneTree.BlobStorage.Client/) | .NET client with streaming, batch transfers and encryption |
| [ZoneTree.FullTextSearch](https://www.nuget.org/packages/ZoneTree.FullTextSearch/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.FullTextSearch.svg)](https://www.nuget.org/packages/ZoneTree.FullTextSearch/) | Full-text search engine |
| [ZoneTree.Analytics](https://www.nuget.org/packages/ZoneTree.Analytics/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Analytics.svg)](https://www.nuget.org/packages/ZoneTree.Analytics/) | Embedded analytics engine |
| [ZoneTree.Analytics.AspNetCore](https://www.nuget.org/packages/ZoneTree.Analytics.AspNetCore/) | [![NuGet](https://img.shields.io/nuget/v/ZoneTree.Analytics.AspNetCore.svg)](https://www.nuget.org/packages/ZoneTree.Analytics.AspNetCore/) | ASP.NET Core integration for analytics |

---

## Official support

Building production systems on ZoneTree? Official support gives organizations direct guidance on architecture, performance, reliability, storage design, troubleshooting and production readiness.

Engagements can include prioritized issue handling, prioritized fixes for confirmed defects, private technical communication, upgrade guidance and scheduled advisory sessions. Start at [zonetree.dev/support](https://zonetree.dev/support).

## Sponsorship

ZoneTree is open-source infrastructure for the .NET ecosystem. Sponsorship sustains the engineering behind it: performance, testing, documentation, benchmarks, integrations and long-term stability. Sponsor at [zonetree.dev/sponsor](https://zonetree.dev/sponsor).

## Contributing

Contributions are welcome in every repository: reproducible bug reports, focused pull requests, tests for edge cases, benchmark and performance work, and documentation fixes. Open an issue or a discussion before large changes, and join us on [Discord](https://discord.gg/d9aDtzVNNv) for questions.

## License

All ZoneTree projects are licensed under the [MIT License](https://github.com/ZoneTree/ZoneTree?tab=MIT-1-ov-file#readme).
