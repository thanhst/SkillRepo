---
name: sql-server-query-tuning
description: Diagnose SQL Server and Azure SQL query regressions using T-SQL execution plans, Query Store, and I/O metrics. Use for slow queries, unstable plans, index design, or parameter-sensitive behavior.
---

# SQL Server query tuning

Capture the affected statement or procedure, engine version, database compatibility level, relevant schema and indexes, and representative parameter values. Ask for or inspect an existing plan when reproducing execution would be expensive or would write data.

## Localize the cost

- Compare duration, CPU, logical reads, row counts, and plan variants over a relevant time window. Use Query Store when it is available. Correlate plan changes with version, schema, statistics, parameter, and workload changes. Check waits and blocking if elapsed time diverges from CPU and reads.
- Use an actual plan from suitable executions to compare estimated and actual rows. Examine the first large cardinality divergence, implicit conversions, residual predicates, expensive repeated lookups, spills, and memory grants. An actual plan executes the statement. Collect (or use existing) evidence appropriate to the environment, especially for write queries and large workloads. `SET STATISTICS IO ON` and `SET STATISTICS TIME ON` is useful for a controlled comparison.
- Check several representative parameters. For a query that alternates between small and large results, confirm whether plan reuse explains the regression. Verify the SQL Server version, compatibility level, and plan evidence before proposing version-specific options.
- Consider SARGable predicates and correctly typed parameters before adding an index. For an index change, compare existing prefixes, uniqueness, coverage, maintenance cost and supporting queries. A scan can be appropriate for low selectivity or small inputs.

## Verify changes

Compare representative workloads before and after with the same correctness expectations. Include rows, duplicates, nulls, ordering contracts, and concurrency behavior where relevant. Compare reads, CPU, elapsed time, and effects on writes. Record the affected plan and deployment or rollback approach for index changes, query hints, or plan forcing.

## References

- [Display an actual execution plan](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-an-actual-execution-plan)
- [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- [SET STATISTICS IO](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-io-transact-sql)
- [SQL Server index architecture and design](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
