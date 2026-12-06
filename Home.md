# Blueprint User Manual

<img src="https://raw.githubusercontent.com/SourceRabbit/Blueprint/main/Assets/BlueprintLogo.png" alt="Blueprint logo" width="120" align="left">

Blueprint is a backend application framework for .NET, **designed to provide a stable, consistent API across different underlying technologies**. Applications interact with Blueprint’s contracts and services, allowing infrastructure choices to evolve independently of business logic.

This manual describes the consumer API available in this repository. Examples target **.NET 10 and C# 14**. Start with [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted) to add Blueprint to your project, then follow [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-EShopCheckoutTutorial) for a complete application example.

<br clear="left">

## Getting Started

- [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted): install Blueprint from NuGet or use the DLL and PDB from the latest GitHub release.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted/GettingStarted-Index)</sub>

## Blueprint Entities

- [BlueprintEntity](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-BlueprintEntity) describes the entity contract, inherited properties, and shared Entity API.
  - [BlueprintEntityDB](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-BlueprintEntityDB) reads from and writes to SQL.
  - [BlueprintEntityRAM](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-BlueprintEntityRAM) serves eligible queries from RAM and uses SQL Server Change Tracking to synchronize the cache.
- [Data Annotations](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-DataAnnotations): configure fields, indexes, generated values, and concurrency tokens.
  - [Relationships](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-Relationships): define foreign keys, reference properties, inverse collections, and automatic loading.
  - [Multilingual Entities](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entitites-MultilingualEntities): configure languages and read or update translations.
- [Entity Triggers](https://github.com/SourceRabbit/Blueprint/wiki/Entities/EntityTriggers/Entitites-EntityTriggers) shows how to declare and install prepared triggers.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Entities/Entities)</sub>

## Blueprint Database

- [BlueprintDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-BlueprintDatabase): understand the abstract base class, shared configuration, entity registration, and application lifetime.
  - [SqlDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-SqlDatabase): database provider for Microsoft SQL Server.
  - [MySQL](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-MySqlServer): Coming Soon.
- Entity Mapping
  - [Schema Synchronization](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-SchemaSynchronization): understand which database changes registration applies automatically.
- Reading and Writing Data
  - [Query Executors](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-QueryExecutors): the shared LINQ API and per-entity DB/RAM execution, including mixed AutoInclude graphs.
  - [Transactions](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-Transactions): group writes, prepare operations, validate before commit, and handle rollback or cancellation.
- [Lock Factory](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-BlueprintDatabase#lockfactory) coordinates work across servers that share a SQL Server database.
- Caching
  - [RAM Caching](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-RAMCaching): cache selected tables and synchronize committed SQL changes.
- Tutorials
  - [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-EShopCheckoutTutorial): create a website user, add an iPhone to the basket, and complete checkout with a transaction that saves the order, reduces stock, and clears the basket.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database)</sub>

## Blueprint File System

- [BlueprintFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/FileSystem/FileSystem-BlueprintFileSystem) defines the shared file and directory operations and resolves public URLs.
  - [LocalFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/FileSystem/FileSystem-LocalFileSystem) stores files on disk under a configured directory.
  - [FtpFileSystem](https://github.com/SourceRabbit/Blueprint/wiki/FileSystem/FileSystem-FtpFileSystem) stores files on an FTP server and uses one session per batch.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/FileSystem/FileSystem)</sub>

## Blueprint File Storage

- [FileStorage](https://github.com/SourceRabbit/Blueprint/wiki/Storage/Storage-FileStorage) defines how to save file bytes with a size limit and optional extension restrictions.
  - [LocalFileStorage](https://github.com/SourceRabbit/Blueprint/wiki/Storage/Storage-LocalFileStorage) saves files on disk under names derived from their SHA-256 hash and original extension, and returns their public URLs.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Storage/Storage)</sub>

## Blueprint Background Tasks

- [Background Tasks](https://github.com/SourceRabbit/Blueprint/wiki/BackgroundTasks): register work, use interval or daily schedules, and control execution.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/BackgroundTasks/BackgroundTasks-Index)</sub>

## Blueprint Email

- **Messages**
  - [BlueprintEmail](https://github.com/SourceRabbit/Blueprint/wiki/Email/Email-BlueprintEmail) describes the sender address, recipients, subject, and body of a message.
  - [BlueprintEmailAttachment](https://github.com/SourceRabbit/Blueprint/wiki/Email/Email-BlueprintEmail#blueprintemailattachment) describes an attached file, its contents, and its MIME type.
- **Senders**
  - [BlueprintEmailSender](https://github.com/SourceRabbit/Blueprint/wiki/Email/Email-BlueprintEmailSender) defines the shared methods for synchronous and asynchronous email submission.
  - [SMTPEmailSender](https://github.com/SourceRabbit/Blueprint/wiki/Email/Email-SMTPEmailSender) covers SMTP connection settings, authentication, and sending an invoice by email.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Email/Email)</sub>

## Blueprint Log

- [BlueprintLog](https://github.com/SourceRabbit/Blueprint/wiki/Log/Log-BlueprintLog): understand the abstract `BlueprintLog` API, log levels, results, and available or planned implementations.
  - [SqlLog](https://github.com/SourceRabbit/Blueprint/wiki/Log/Log-SqlLog): log provider for Microsoft SQL Server.
  - [MySqlLog (Coming Soon)](https://github.com/SourceRabbit/Blueprint/wiki/Log/Log-MySqlLog)

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Log/Log)</sub>

## Blueprint System Metrics

- [BlueprintSystemMetricsReporter](https://github.com/SourceRabbit/Blueprint/wiki/SystemMetricsReporter/BlueprintSystemMetricsReporter) defines the shared API for system metrics reports.
  - [SqlSystemMetricsReporter](https://github.com/SourceRabbit/Blueprint/wiki/SystemMetricsReporter/SqlSystemMetricsReporter) stores system metrics reports in SQL Server.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/SystemMetricsReporter/SystemMetricsReporter)</sub>

## Help

- [Troubleshooting](https://github.com/SourceRabbit/Blueprint/wiki/Troubleshooting): identify common configuration, mapping, query, and transaction problems.
- [Contributing](https://github.com/SourceRabbit/Blueprint/wiki/Contributing/Contributing): coding style, naming rules, documentation comments, and contribution guidelines.

<sub>[Full index](https://github.com/SourceRabbit/Blueprint/wiki/Help/Help)</sub>

## Reading the examples

Use `using Blueprint.Entities;` for the static Entity API. Most examples use the [Product contract](https://github.com/SourceRabbit/Blueprint/wiki/Database/Database-EShopCheckoutTutorial#define-a-contract) from the EShop checkout tutorial and assume its registration and an active `BlueprintDatabase`. A page that requires another contract shows that contract explicitly.

Code blocks are independent examples unless stated otherwise. Replace sample connection strings and IDs with values for your application. All database writes should be explicit: editing a loaded object's properties does not save it automatically.

<sub>[Getting Started index](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted/GettingStarted-Index)</sub>

[Repository overview](https://github.com/SourceRabbit/Blueprint/blob/main/Readme.md)
