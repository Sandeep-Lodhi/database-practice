# Database Practice: SQL Server and MongoDB

A level-by-level practice course for two databases, written as runnable scripts. Each track has 20 levels, from the basics to performance tuning and production topics.

Every level has a short `README.md`, practice scripts with comments, and an `Exercises` file.

## Tracks

### [MS SQL Server](MS%20SQL%20Server)

| Levels | Topics |
|---|---|
| 01–04 | Database basics, data types, constraints, CRUD |
| 05–07 | SELECT, built-in functions, aggregation |
| 08–10 | Joins, subqueries, set operations |
| 11–12 | CTEs, window functions, temporary objects |
| 13–15 | Views, stored procedures, user-defined functions |
| 16–17 | Transactions, indexes |
| 18–20 | Execution plans, performance tuning, advanced and admin topics |

### [MongoDB](MongoDB)

| Levels | Topics |
|---|---|
| 01–04 | Basics, insert and data types, queries, projection, sort, limit, skip |
| 05–07 | Updates, arrays and nested documents, delete and bulk write |
| 08–10 | Aggregation basics and advanced, dates, strings, conditionals |
| 11–12 | Indexes, query performance |
| 13–16 | Schema design and validation, transactions, users and security, backup and restore |
| 17–18 | Replication, change streams, sharding |
| 19–20 | Node.js driver, Mongoose and an Express API; Docker and production |

## How to use it

1. Open the `00_Setup` folder of a track and run its scripts in order. They create the practice database and load sample data.
2. Work through the levels in order: read the level `README.md`, run the practice scripts, then solve `Exercises`.
3. Use the `Interview_Prep` folder for revision: common questions, top query patterns, and a SQL-to-MongoDB cheat sheet.

## What you need

- **SQL Server track:** SQL Server (Developer or Express edition) with SSMS or Azure Data Studio.
- **MongoDB track:** MongoDB 6 or newer with `mongosh`. Level 19 also needs Node.js 18 or newer.
