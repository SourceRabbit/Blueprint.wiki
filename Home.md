# Blueprint User Manual

Blueprint is a backend application framework for .NET, **designed to provide a stable, consistent API across different underlying technologies**. Applications interact with Blueprint’s contracts and services, allowing infrastructure choices to evolve independently of business logic.

This manual describes the consumer API available in this repository. Examples target **.NET 10 and C# 14**. Start with [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted) to add Blueprint to your project, then follow [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database-EShopCheckoutTutorial) for a complete application example.

## Getting Started

- [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/GettingStarted): add Blueprint to your project using a project or DLL reference and configure its dependencies.

## Entities

- [BlueprintEntity](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-BlueprintEntity): the shared entity base class, inherited properties, and common Entity API.
  - [BlueprintEntityDB](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-BlueprintEntity#blueprintentitydb): entities that read from and persist to SQL.
  - [BlueprintEntityRAM](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-BlueprintEntity#blueprintentityram): SQL-persisted entities with RAM reads and Change Tracking synchronization.
- [Data Annotations](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-DataAnnotations): configure fields, indexes, generated values, and concurrency tokens.
  - [Relationships](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-Relationships): define foreign keys, reference properties, inverse collections, and automatic loading.
  - [Multilingual Entities](https://github.com/SourceRabbit/Blueprint/wiki/Entitites-MultilingualEntities): configure languages and read or update translations.

## Blueprint Database

- [BlueprintDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database-BlueprintDatabase): understand the abstract base class, shared configuration, entity registration, and application lifetime.
  - [SqlDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database-SqlDatabase): database provider for Microsoft SQL Server.
  - [MySQL](https://github.com/SourceRabbit/Blueprint/wiki/Database-MySqlServer): Coming Soon.
- Entity Mapping
  - [Schema Synchronization](https://github.com/SourceRabbit/Blueprint/wiki/Database-SchemaSynchronization): understand which database changes registration applies automatically.
- Reading and Writing Data
  - [Query Executors](https://github.com/SourceRabbit/Blueprint/wiki/Database-QueryExecutors): the shared LINQ API and per-entity DB/RAM execution, including mixed AutoInclude graphs.
  - [Queries and CRUD](https://github.com/SourceRabbit/Blueprint/wiki/Database-QueriesAndCRUD): filter, sort, page, insert, update, and delete.
  - [Transactions](https://github.com/SourceRabbit/Blueprint/wiki/Database-Transactions): group writes, prepare operations, validate before commit, and handle rollback or cancellation.
- Caching
  - [RAM Caching](https://github.com/SourceRabbit/Blueprint/wiki/Database-RAMCaching): cache selected tables and synchronize committed SQL changes.
- Tutorials
  - [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database-EShopCheckoutTutorial): create a website user, add an iPhone to the basket, and complete checkout with a transaction that saves the order, reduces stock, and clears the basket.

## Background Tasks

- [Background Tasks](https://github.com/SourceRabbit/Blueprint/wiki/BackgroundTasks): register work, use interval or daily schedules, and control execution.

## Log

- [BlueprintLog](https://github.com/SourceRabbit/Blueprint/wiki/Log-BlueprintLog): understand the abstract `BlueprintLog` API, log levels, results, and available or planned implementations.
  - [SqlLog](https://github.com/SourceRabbit/Blueprint/wiki/Log-SqlLog): log provider for Microsoft SQL Server.
  - [MySqlLog (Coming Soon)](https://github.com/SourceRabbit/Blueprint/wiki/Log-MySqlLog)

## Help

- [Troubleshooting](https://github.com/SourceRabbit/Blueprint/wiki/Troubleshooting): identify common configuration, mapping, query, and transaction problems.
- [Contributing](https://github.com/SourceRabbit/Blueprint/wiki/Contributing): coding style, naming rules, documentation comments, and contribution guidelines.

## Reading the examples

Use `using Blueprint.Entities;` for the static Entity API. Most examples use the [Product contract](https://github.com/SourceRabbit/Blueprint/wiki/Database-EShopCheckoutTutorial#define-a-contract) from the EShop checkout tutorial and assume its registration and an active `BlueprintDatabase`. A page that requires another contract shows that contract explicitly.

Code blocks are independent examples unless stated otherwise. Replace sample connection strings and IDs with values for your application. All database writes should be explicit: editing a loaded object's properties does not save it automatically.

[Repository overview](https://github.com/SourceRabbit/Blueprint/blob/main/Readme.md)
