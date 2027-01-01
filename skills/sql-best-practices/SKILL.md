---
name: SQL Best Practices
description: "Use when writing or reviewing SQL queries. Covers query optimization, indexing strategies, JOINs, CTEs, window functions, and EXPLAIN analysis across PostgreSQL, MySQL, and SQLite."
---

# SQL Best Practices

Every slow query has a missing index or an unnecessary scan. Tell the database *what* you want and give it the indexes to find it fast.

## Query Optimization

- **Select only needed columns.** Never `SELECT *` in production -- it prevents covering indexes and wastes bandwidth.
- **Filter early.** Push `WHERE` clauses as close to base tables as possible; filter before joining.
- **Avoid functions on indexed columns** in WHERE clauses: `WHERE created_at >= '2024-01-01'` not `WHERE YEAR(created_at) = 2024`.

## Indexing

- **Index columns in WHERE, JOIN, and ORDER BY clauses.** Check query plans to verify index usage.
- **Composite indexes:** columns compared with `=` first, the range or sort column last. The index helps most when the query uses its first columns.
- **Don't over-index.** Each index slows writes. Remove unused indexes periodically.

## JOINs & CTEs

- **Prefer explicit JOIN syntax** over comma-separated tables. Always specify `INNER`, `LEFT`, etc.
- **CTEs for readability.** Use `WITH` clauses to name intermediate result sets.
- **Recursive CTEs** for tree/graph traversal: `WITH RECURSIVE` (PostgreSQL, MySQL 8+, SQLite 3.8.3+).

## Window Functions

- **Ranking:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()` over `PARTITION BY ... ORDER BY ...`.
- **Deduplication:** `ROW_NUMBER() OVER (PARTITION BY key ORDER BY updated_at DESC)` then filter to `rn = 1`.

## Rules Over a Stretch of Time

Invented example: "five orders with one card within ten minutes are suspicious", checked every few minutes over the last two days. Done carelessly, an order marked today is unmarked in two days, only because its neighbours fell out of the stretch.

- **Measure from each row's own time,** never from `now()`.
- **Read wider than you decide.** To judge the last two days, also read the ten minutes before and after them.
- **Save the decision, its reason and the rule's version.** New facts may change it. Time passing may not.
- **Test it** by running it twice, and again with a later clock. The answers must be the same.
- **Try it on real data before it counts.** Run it as a `SELECT` that can't change anything and has a time limit (PostgreSQL: `BEGIN READ ONLY` and `SET LOCAL statement_timeout`), and look at the rows it picks. Are they what you meant?

## EXPLAIN Analysis

- **PostgreSQL:** `EXPLAIN (ANALYZE, BUFFERS)` -- look for `Seq Scan` on large tables.
- **MySQL:** `EXPLAIN ANALYZE` (8.0.18+) -- watch for `Full Table Scan`.
- **SQLite:** `EXPLAIN QUERY PLAN` -- check for `SCAN TABLE` vs `SEARCH TABLE USING INDEX`.

## Common Pitfalls

| Pitfall | Fix |
|---|---|
| N+1: one query per row, in a loop | `WHERE id IN (...)`, a JOIN, or the ORM's eager loading |
| Missing index on foreign key columns | Always index FK columns -- JOINs and cascading deletes need them |
| Implicit type casting in WHERE | Match column types exactly to avoid index bypass |
| Unbounded queries (no LIMIT) | Always paginate user-facing queries with LIMIT/OFFSET or cursor |

## Attribution
**Original** -- Datatide, MIT licensed.
