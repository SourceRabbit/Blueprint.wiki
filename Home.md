# Blueprint User Manual

Blueprint is a backend application framework for .NET, **designed to provide a stable, consistent API across different underlying technologies**. Applications interact with Blueprint’s contracts and services, allowing infrastructure choices to evolve independently of business logic.

This manual describes the consumer API available in this repository. Examples target **.NET 10 and C# 14**. Start with [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started) to add Blueprint to your project, then follow [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database-Tutorial-EShop-Checkout) for a complete application example.

## Getting Started

- [Getting Started](https://github.com/SourceRabbit/Blueprint/wiki/Getting-Started): add Blueprint to your project using a project or DLL reference and configure its dependencies.

## Blueprint Database

- [BlueprintDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database-BlueprintDatabase): understand the abstract base class, shared configuration, entity registration, and application lifetime.
  - [SqlDatabase](https://github.com/SourceRabbit/Blueprint/wiki/Database-SqlServer): database provider for Microsoft SQL Server.
  - [MySQL](https://github.com/SourceRabbit/Blueprint/wiki/Database-MySqlServer): Coming Soon.
- Entities
  - [BlueprintEntity](https://github.com/SourceRabbit/Blueprint/wiki/Database-Entities-BlueprintEntity)
  - [Data Annotations](https://github.com/SourceRabbit/Blueprint/wiki/Database-Entities-Annotations): configure fields, indexes, generated values, and concurrency tokens.
  - [Relationships](https://github.com/SourceRabbit/Blueprint/wiki/Data-Entities-Relationships): define foreign keys, reference properties, inverse collections, and automatic loading.
  - [Schema Synchronization](https://github.com/SourceRabbit/Blueprint/wiki/Database-Entities-Schema-Synchronization): understand which database changes registration applies automatically.
- Reading and Writing Data
  - [Queries and CRUD](https://github.com/SourceRabbit/Blueprint/wiki/Database-Queries-and-CRUD): filter, sort, page, insert, update, and delete.
  - [Transactions](https://github.com/SourceRabbit/Blueprint/wiki/Database-Transactions): group writes, prepare operations, validate before commit, and handle rollback or cancellation.
- Localization
  - [Multilingual Entities](https://github.com/SourceRabbit/Blueprint/wiki/Database-Multilingual-Entities): configure languages and read or update translations.
- Caching
  - [RAM Caching](https://github.com/SourceRabbit/Blueprint/wiki/Database-RAM-Caching): cache selected tables and synchronize committed SQL changes.
- Tutorials
  - [EShop - Checkout Tutorial](https://github.com/SourceRabbit/Blueprint/wiki/Database-Tutorial-EShop-Checkout): create a website user, add an iPhone to the basket, and complete checkout with a transaction that saves the order, reduces stock, and clears the basket.

## Background Tasks

- [Background Tasks](https://github.com/SourceRabbit/Blueprint/wiki/Background-Tasks): register work, use interval or daily schedules, and control execution.

## Log

- [BlueprintLog](https://github.com/SourceRabbit/Blueprint/wiki/BlueprintLog): understand the abstract `BlueprintLog` API, log levels, results, and available or planned implementations.
  - [SqlLog](https://github.com/SourceRabbit/Blueprint/wiki/SqlLog): log provider for Microsoft SQL Server.
  - [MySqlLog (Coming Soon)](https://github.com/SourceRabbit/Blueprint/wiki/MySqlLog)

## Help

- [Troubleshooting](https://github.com/SourceRabbit/Blueprint/wiki/Troubleshooting): identify common configuration, mapping, query, and transaction problems.
- [Contributing](https://github.com/SourceRabbit/Blueprint/wiki/Contributing): coding style, naming rules, documentation comments, and contribution guidelines.

## Reading the examples

Use `using Blueprint.Database.Entities;` for the static Entity API. Most examples use the [Product contract](https://github.com/SourceRabbit/Blueprint/wiki/Database-Tutorial-EShop-Checkout#define-a-contract) from the EShop checkout tutorial and assume its registration and an active `BlueprintDatabase`. A page that requires another contract shows that contract explicitly.

Code blocks are independent examples unless stated otherwise. Replace sample connection strings and IDs with values for your application. All database writes should be explicit: editing a loaded object's properties does not save it automatically.

[Repository overview](https://github.com/SourceRabbit/Blueprint/blob/main/Readme.md)
