---
name: Database Design
description: >
  Use when designing schemas, writing migrations, optimizing queries, choosing indexes,
  or deciding between normalization and denormalization.
---

# Database Design

Normalize by default, denormalize with intent. Every index speeds up reads and slows down writes -- choose deliberately.

## When to Use

- Designing a new schema or adding tables
- Optimizing slow queries
- Planning migrations for a production database

## Normalization Quick Guide

| Normal Form | Rule | Violation Example |
|-------------|------|------------------|
| 1NF | Atomic values, no repeating groups | `tags: "a,b,c"` in a single column |
| 2NF | No partial dependencies on composite keys | Column depends on only part of the key |
| 3NF | No transitive dependencies | `order.customer_name` when you have `customer_id` |

**Start at 3NF.** Denormalize only when measured query performance justifies it.

## When to Denormalize

| Situation | Approach |
|-----------|----------|
| Expensive joins on read-heavy paths | Materialized view or summary table |
| Frequently accessed computed value | Store it, update on write |
| Cross-service data (can't join) | Duplicate what you need, sync via events |

Always document *why* you denormalized and *how* consistency is maintained.

## Index Selection

| Query Pattern | Index Type |
|--------------|------------|
| Exact match (`WHERE status = ?`) | B-tree on that column |
| Range query (`WHERE created_at > ?`) | B-tree on that column |
| Multi-column filter | Composite index: equality columns first, range last |
| Full-text search | Full-text index or search engine |

**Composite index order**: `(tenant_id, status, created_at)` -- equality columns first, range column last.

## Migration Safety

While a new version goes live, the old one is still running, and you may have to go back to it. So **the version before must keep working on the new schema**.

`NOT VALID` and `CONCURRENTLY` are PostgreSQL's; other databases have their own ways.

| Operation | Safe Approach |
|-----------|--------------|
| Add column | Nullable, or with a fixed default. A default that differs per row (a random id) rewrites the whole table |
| Fill old rows | In a separate step after the schema change, in small batches, each saved on its own |
| Make a column required | First every version that runs, or that you may go back to, must always fill it. A default doesn't help code that writes `NULL` itself. Then fill old rows, add `CHECK (col IS NOT NULL) NOT VALID`, and `VALIDATE CONSTRAINT` in another step. `NOT VALID` already refuses new `NULL`s. Blank text needs its own rule |
| Remove column | First release: stop reading it. Second: if it's required, let it be empty (`DROP NOT NULL`) or give it a default, and stop writing it. If its values can't repeat, a fixed default fails on the second row, so let it be empty. Third, once you won't go back to the older ones: drop it |
| Rename column | Add new, write both, copy old rows, move readers, then retire the old one as in "Remove column": free it if it's required, stop writing it, and drop it once you won't go back to a version that uses it |
| Add index | `CREATE INDEX CONCURRENTLY`, in a migration without a transaction. If it fails, drop the invalid index it leaves and try again |

**Limit how long a schema change may wait and run.** One that waits for a busy table makes everybody behind it wait too, and the site stops. PostgreSQL, invented example:

```sql
BEGIN;
SET LOCAL lock_timeout = '5s';       -- give up instead of blocking the site
SET LOCAL statement_timeout = '20s'; -- longest time for each statement
ALTER TABLE orders ADD COLUMN gift_note text;
COMMIT;
```

If it gives up, nothing has changed: try again at a quieter time. Building an index concurrently takes longer, so don't give it this short `statement_timeout`.

Going back means the old code on the new schema. Undoing a migration can delete what people saved since, so write down beforehand what would be lost.

## Query Optimization

| Check | Action |
|-------|--------|
| Missing index | EXPLAIN; look for sequential scans |
| N+1 queries | Batch or join in one query |
| SELECT * | Select only needed columns |
| Unbounded queries | Always LIMIT; paginate results |
| Unused indexes | Drop them -- they cost write performance |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| No indexes on foreign keys | Index every FK column |
| Storing money as floating point | Use integer cents or decimal type |
| DDL without a migration tool | Use versioned, reviewable migration files |

## Attribution
**Original** -- Datatide, MIT licensed.
