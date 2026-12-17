<a name="blueprint-user-manual"></a>

<img src="https://raw.githubusercontent.com/SourceRabbit/Blueprint/main/Assets/BlueprintLogo.png" alt="Blueprint logo" width="120" align="left">

Blueprint is a backend application framework for .NET, **designed to provide a stable, consistent API across different underlying technologies**. Applications interact with Blueprint’s contracts and services, allowing infrastructure choices to evolve independently of business logic.

This manual describes the consumer API available in this repository. Examples target **.NET 10 and C# 14**. Start with [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started) to add Blueprint to your project, then follow [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/EShop---Checkout-Tutorial) for a complete application example.

<br clear="left">

## Getting Started

- [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started): install Blueprint from NuGet or use the DLL and PDB from the latest GitHub release.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started-Index)</sub>

## Blueprint Entities

- [BlueprintEntity](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEntity) describes the entity contract, inherited properties, and shared Entity API.
  - [BlueprintEntityDB](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEntityDB) reads from and writes to SQL.
  - [BlueprintEntityRAM](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEntityRAM) serves eligible queries from RAM and uses SQL Server Change Tracking to synchronize the cache.
- [Data Annotations](https://github.com/SourceRabbit/Blueprint/wiki/Data-Annotations): configure fields, indexes, generated values, and concurrency tokens.
  - [Relationships](https://github.com/SourceRabbit/Blueprint/wiki/Relationships): define foreign keys, reference properties, inverse collections, and automatic loading.
  - [Multilingual Properties](https://github.com/SourceRabbit/Blueprint/wiki/Multilingual-Properties): configure languages and read or update translations.
- [Entity Triggers](https://github.com/SourceRabbit/Blueprint/wiki/Entity-Triggers) shows how to declare and install prepared triggers, including [default foreign keys](https://github.com/SourceRabbit/Blueprint/wiki/PreparedTrigger_MaintainDefaultForeignKey).

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Entities)</sub>

## Blueprint Database

- [BlueprintDatabase](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintDatabase): understand the abstract base class, shared configuration, entity registration, and application lifetime.
  - [SqlDatabase](https://github.com/SourceRabbit/Blueprint/wiki/SqlDatabase-%28Microsoft-SQL-Server%29): database provider for Microsoft SQL Server.
  - [MySQL](https://github.com/SourceRabbit/Blueprint/wiki/MySQLDatabase-%28MySQL-Server%29): Coming Soon.
- Entity Mapping
  - [Schema Synchronization](https://github.com/SourceRabbit/Blueprint/wiki/Schema-Synchronization): understand which database changes registration applies automatically.
- Reading and Writing Data
  - [Query Executors](https://github.com/SourceRabbit/Blueprint/wiki/Query-Executors): the shared LINQ API and per-entity DB/RAM execution, including mixed AutoInclude graphs.
  - [Transactions](https://github.com/SourceRabbit/Blueprint/wiki/Transactions): group writes, prepare operations, validate before commit, and handle rollback or cancellation.
- [Lock Factory](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintDatabase#lockfactory) coordinates work across servers that share a SQL Server database.
- Caching
  - [RAM Caching](https://github.com/SourceRabbit/Blueprint/wiki/RAM-Caching): cache selected tables and synchronize committed SQL changes.
- Tutorials
  - [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/EShop---Checkout-Tutorial): create a website user, add an iPhone to the basket, and complete checkout with a transaction that saves the order, reduces stock, and clears the basket.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Database)</sub>

## Blueprint File System

- [BlueprintFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintFileSystem) defines the shared file and directory operations and resolves public URLs.
  - [LocalFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/LocalFileSystem) stores files on disk under a configured directory.
  - [FtpFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/FtpFileSystem) stores files on an FTP server and uses one session per batch.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-File-System)</sub>

## Blueprint File Storage

- [FileStorage](https://github.com/SourceRabbit/Blueprint/wiki/FileStorage) defines how to save file bytes with a size limit and optional extension restrictions.
  - [LocalFileStorage](https://github.com/SourceRabbit/Blueprint/wiki/LocalFileStorage) saves files on disk under names derived from their SHA-256 hash and original extension, and returns their public URLs.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-File-Storage)</sub>

## Blueprint Sessions

- [BlueprintSessionManager](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintSessionManager) explains how to open, edit, commit and destroy sessions.
  - [SqlSessionManager](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintSessionManager#sql-server) shares sessions across application instances using SQL Server. Configure [connection pooling](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintSessionManager#connection-pooling) in the connection string.
  - [Implement a provider](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintSessionManager#implement-a-provider) covers the storage operations and version checks.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Sessions)</sub>

## Blueprint Pipelines

- [Run a pipeline](https://github.com/SourceRabbit/Blueprint/wiki/Run-a-pipeline) explains how to register synchronous steps, pass a shared context and handle failures.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Pipelines)</sub>

## Blueprint Background Tasks

- [Background Tasks](https://github.com/SourceRabbit/Blueprint/wiki/Background-Tasks): register work, use interval or daily schedules, and control execution.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Background-Tasks)</sub>

## Blueprint Email

- **Messages**
  - [BlueprintEmail](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEmail) describes the sender address, recipients, subject, and body of a message.
  - [BlueprintEmailAttachment](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEmail#blueprintemailattachment) describes an attached file, its contents, and its MIME type.
- **Senders**
  - [BlueprintEmailSender](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintEmailSender) defines the shared methods for synchronous and asynchronous email submission.
  - [SMTPEmailSender](https://github.com/SourceRabbit/Blueprint/wiki/SMTPEmailSender) covers SMTP connection settings, authentication, and sending an invoice by email.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Email)</sub>

## Blueprint Log

- [BlueprintLog](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintLog): understand the abstract `BlueprintLog` API, log levels, results, and available or planned implementations.
  - [SqlLog](https://github.com/SourceRabbit/Blueprint/wiki/SqlLog): log provider for Microsoft SQL Server.
  - [MySqlLog (Coming Soon)](https://github.com/SourceRabbit/Blueprint/wiki/MySqlLog-%28Coming-Soon%29)

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Log)</sub>

## Blueprint System Metrics

- [BlueprintSystemMetricsReporter](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintSystemMetricsReporter) defines the shared API for system metrics reports.
  - [SqlSystemMetricsReporter](https://github.com/SourceRabbit/Blueprint/wiki/SqlSystemMetricsReporter) stores system metrics reports in SQL Server.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-System-Metrics)</sub>

## Blueprint Tests

- [Blueprint Tests](https://github.com/SourceRabbit/Blueprint/wiki/Blueprint-Tests) explains how to run tests, how they manage temporary databases, and how to register a new test.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Tests-Index)</sub>

## Help

- [Troubleshooting](https://github.com/SourceRabbit/Blueprint/wiki/Troubleshooting): identify common configuration, mapping, query, and transaction problems.
- [Contributing](https://github.com/SourceRabbit/Blueprint/wiki/Contributing): coding style, naming rules, documentation comments, and contribution guidelines.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Help)</sub>

## Reading the examples

Use `using Blueprint.Entities;` for the static Entity API. Most examples use the [Product contract](https://github.com/SourceRabbit/Blueprint/wiki/EShop---Checkout-Tutorial#define-a-contract) from the EShop checkout tutorial and assume its registration and an active `BlueprintDatabase`. A page that requires another contract shows that contract explicitly.

Code blocks are independent examples unless stated otherwise. Replace sample connection strings and IDs with values for your application. All database writes should be explicit: editing a loaded object's properties does not save it automatically.

<sub>[Getting Started index](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started-Index)</sub>

[Repository overview](https://github.com/SourceRabbit/Blueprint/blob/main/Readme.md)
