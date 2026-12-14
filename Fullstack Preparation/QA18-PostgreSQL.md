# PostgreSQL — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative SQL or application snippets. Examples assume relevant tables, columns, roles, imports and supported PostgreSQL features; they are independent demonstrations, not a sequential migration script. Test operational commands in a safe environment before production use. No output-prediction exercises.

## Fundamentals and relational SQL (Q1–25)

### Q1. What is PostgreSQL?

**Answer:** PostgreSQL is an open-source object-relational database management system. It combines SQL, transactional consistency, extensible types and indexes, and is suitable for many transactional and analytical workloads.

**Practical example:** Store device inventory and user preferences in a relational database.

**Simple code example:**

```sql
SELECT version();
```

**Memory keywords:** RDBMS, SQL, extensibility

### Q2. What is a database versus a schema?

**Answer:** A database is a separate connection target within a PostgreSQL cluster; a schema is a namespace inside a database. Schemas organize objects and permissions without requiring separate connections.

**Practical example:** Separate inventory and reporting tables within one database.

**Simple code example:**

```sql
CREATE SCHEMA inventory;
```

**Memory keywords:** Database, namespace, schema

### Q3. What is a table?

**Answer:** A table stores rows according to defined columns and constraints. PostgreSQL manages physical storage separately from the logical structure exposed by SQL.

**Practical example:** Store a catalog of network devices.

**Simple code example:**

```sql
CREATE TABLE devices (id bigint PRIMARY KEY, name text NOT NULL);
```

**Memory keywords:** Rows, columns, relation

### Q4. What is a primary key?

**Answer:** A primary key uniquely identifies each row and requires non-null values. PostgreSQL normally creates a unique B-tree index to enforce it.

**Practical example:** Identify devices independently of their names.

**Simple code example:**

```sql
CREATE TABLE devices (id bigint PRIMARY KEY, name text);
```

**Memory keywords:** Identity, unique, non-null

### Q5. What is a foreign key?

**Answer:** A foreign key enforces a relationship to a referenced unique or primary key. It prevents invalid references but does not automatically create an index on the referencing columns.

**Practical example:** Ensure every interface belongs to an existing device.

**Simple code example:**

```sql
CREATE TABLE interfaces (id bigint PRIMARY KEY, device_id bigint REFERENCES devices(id));
```

**Memory keywords:** Referential integrity, relationship, constraint

### Q6. What is a UNIQUE constraint?

**Answer:** It prevents duplicate values according to the constraint's equality and null-handling rules. By default multiple null values are allowed; modern PostgreSQL also supports NULLS NOT DISTINCT.

**Practical example:** Prevent duplicate device names within a tenant.

**Simple code example:**

```sql
ALTER TABLE devices ADD UNIQUE (tenant_id, name);
```

**Memory keywords:** Uniqueness, composite key, null

### Q7. What is a CHECK constraint?

**Answer:** It requires a row expression not to evaluate to false; null results normally pass. Combine it with NOT NULL when the value is required.

**Practical example:** Prevent negative traffic counts.

**Simple code example:**

```sql
ALTER TABLE metrics ADD CHECK (bytes >= 0);
```

**Memory keywords:** Validation, constraint, null

### Q8. What is a NOT NULL constraint?

**Answer:** It prohibits null values in a column. This is stronger than relying on application validation alone because every database writer must respect it.

**Practical example:** Require a device name.

**Simple code example:**

```sql
ALTER TABLE devices ALTER COLUMN name SET NOT NULL;
```

**Memory keywords:** Required, integrity, null

### Q9. What is a DEFAULT expression?

**Answer:** It supplies a value when a column is omitted or DEFAULT is explicitly requested. An explicit null is not generally replaced by the default.

**Practical example:** Set the creation timestamp automatically.

**Simple code example:**

```sql
CREATE TABLE notes (id bigint PRIMARY KEY, created_at timestamptz DEFAULT now());
```

**Memory keywords:** Default, omission, timestamp

### Q10. How do identity columns and serial differ?

**Answer:** Identity columns use SQL-standard generated identity syntax backed by a sequence. serial is a PostgreSQL shorthand for an integer column, sequence and default; neither guarantees gapless numbering.

**Practical example:** Generate IDs for new records.

**Simple code example:**

```sql
CREATE TABLE jobs (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY);
```

**Memory keywords:** Identity, sequence, generated

### Q11. What are common PostgreSQL data types?

**Answer:** PostgreSQL supports numeric, text, Boolean, temporal, UUID, JSON and many other types. Choose types according to range, semantics and query behavior rather than storing everything as text.

**Practical example:** Represent an identifier, label and creation timestamp.

**Simple code example:**

```sql
CREATE TABLE assets (id uuid PRIMARY KEY, name text, created_at timestamptz);
```

**Memory keywords:** Data type, semantics, domain

### Q12. How do numeric and double precision differ?

**Answer:** numeric supports exact decimal arithmetic, while double precision uses approximate floating-point arithmetic. Exact decimal values are useful for money; floating point can be efficient for approximate measurements.

**Practical example:** Store an exact invoice amount separately from an estimated traffic rate.

**Simple code example:**

```sql
SELECT 0.1::numeric + 0.2::numeric;
```

**Memory keywords:** Exact decimal, floating point, precision

### Q13. How do text and varchar differ?

**Answer:** text and unconstrained varchar have broadly similar storage and performance characteristics in PostgreSQL. varchar(n) adds a length restriction, which should reflect a real business rule.

**Practical example:** Use text for a description without an arbitrary length cap.

**Simple code example:**

```sql
CREATE TABLE descriptions (body text, code varchar(12));
```

**Memory keywords:** Text, varchar, length

### Q14. How do timestamp and timestamptz differ?

**Answer:** timestamp represents date and time without a time-zone interpretation. timestamptz represents an instant and displays it in the session time zone; it does not preserve the original input zone name.

**Practical example:** Store events from multiple regions as instants.

**Simple code example:**

```sql
SELECT now(), now() AT TIME ZONE 'UTC';
```

**Memory keywords:** Timestamp, instant, time zone

### Q15. What is NULL in SQL?

**Answer:** NULL represents an unknown or absent value and participates in three-valued logic. Equality with NULL is not a reliable test; use IS NULL or appropriate null-safe operators.

**Practical example:** Find devices whose description is missing.

**Simple code example:**

```sql
SELECT id FROM devices WHERE description IS NULL;
```

**Memory keywords:** Null, unknown, three-valued logic

### Q16. What is COALESCE?

**Answer:** COALESCE returns the first non-null argument. It is useful for display defaults but should not hide missing-data semantics in business calculations.

**Practical example:** Display a fallback for an absent region.

**Simple code example:**

```sql
SELECT COALESCE(region, 'Unknown') FROM devices;
```

**Memory keywords:** Fallback, null, expression

### Q17. What is an INNER JOIN?

**Answer:** It returns combinations of rows satisfying the join condition. Unmatched rows are excluded, and non-unique matches can multiply the result.

**Practical example:** List interfaces with their associated device names.

**Simple code example:**

```sql
SELECT d.name, i.id FROM devices d JOIN interfaces i ON i.device_id = d.id;
```

**Memory keywords:** Join, matching, cardinality

### Q18. What is a LEFT JOIN?

**Answer:** It preserves every row on the left and supplies null values for unmatched right-side columns. Conditions placed in WHERE can unintentionally eliminate unmatched rows.

**Practical example:** List devices even when they have no interfaces.

**Simple code example:**

```sql
SELECT d.id, i.id FROM devices d LEFT JOIN interfaces i ON i.device_id = d.id;
```

**Memory keywords:** Outer join, unmatched, null

### Q19. What is GROUP BY?

**Answer:** GROUP BY groups input rows so aggregate functions produce values for each group. Non-aggregated selected columns must satisfy grouping rules.

**Practical example:** Calculate traffic volume per device.

**Simple code example:**

```sql
SELECT device_id, SUM(bytes) FROM metrics GROUP BY device_id;
```

**Memory keywords:** Grouping, aggregate, SQL

### Q20. How do WHERE and HAVING differ?

**Answer:** WHERE filters rows before grouping, while HAVING filters groups after aggregation. Put ordinary row filters in WHERE when that matches the intended semantics.

**Practical example:** Find devices with more than ten recent events.

**Simple code example:**

```sql
SELECT device_id, COUNT(*) FROM events WHERE created_at >= now() - interval '1 day' GROUP BY device_id HAVING COUNT(*) > 10;
```

**Memory keywords:** Row filter, group filter, aggregation

### Q21. What is DISTINCT?

**Answer:** DISTINCT removes duplicate result rows based on the selected expressions. It can require sorting or hashing and should not be used merely to conceal an incorrect join.

**Practical example:** List unique device regions.

**Simple code example:**

```sql
SELECT DISTINCT region FROM devices;
```

**Memory keywords:** Deduplication, result, cardinality

### Q22. How do UNION and UNION ALL differ?

**Answer:** UNION combines compatible result sets and removes duplicates; UNION ALL retains all rows. UNION ALL avoids duplicate-elimination work when duplicates are acceptable.

**Practical example:** Combine events from two historical tables.

**Simple code example:**

```sql
SELECT id FROM events_a UNION ALL SELECT id FROM events_b;
```

**Memory keywords:** Set operation, duplicates, cost

### Q23. What is ORDER BY?

**Answer:** ORDER BY explicitly defines result ordering. Without it, PostgreSQL does not guarantee row order even if an index or previous execution appeared to produce sorted output.

**Practical example:** Sort events consistently by timestamp and ID.

**Simple code example:**

```sql
SELECT * FROM events ORDER BY created_at DESC, id DESC;
```

**Memory keywords:** Ordering, tie-breaker, determinism

### Q24. How do LIMIT and OFFSET work?

**Answer:** LIMIT restricts returned rows and OFFSET skips rows from an ordered result. Large offsets may still require substantial scanning, and stable pagination requires deterministic ordering.

**Practical example:** Return the second page of device records.

**Simple code example:**

```sql
SELECT id, name FROM devices ORDER BY id LIMIT 20 OFFSET 20;
```

**Memory keywords:** Pagination, offset, ordering

### Q25. What is database normalization?

**Answer:** Normalization organizes data to reduce redundancy and update anomalies through well-defined relationships. Select the appropriate degree of normalization based on consistency requirements and measured access patterns.

**Practical example:** Store tenant information separately instead of repeating its name in every device row.

**Memory keywords:** Normalization, redundancy, integrity

## Intermediate transactions, indexing and advanced SQL (Q26–50)

### Q26. What is a transaction?

**Answer:** A transaction groups operations into a logical unit that commits or rolls back. PostgreSQL also executes individual statements inside transactions when no explicit transaction block is used.

**Practical example:** Create a report job and its metadata atomically.

**Simple code example:**

```sql
BEGIN; INSERT INTO jobs (name) VALUES ('report'); COMMIT;
```

**Memory keywords:** Transaction, commit, rollback

### Q27. What are ACID properties?

**Answer:** Atomicity groups changes, consistency preserves defined rules, isolation controls concurrent visibility and durability protects committed changes according to configuration. ACID does not guarantee that incorrect business logic becomes correct.

**Practical example:** Transfer a balance with both updates in one transaction.

**Memory keywords:** Atomicity, consistency, isolation, durability

### Q28. What is MVCC?

**Answer:** Multi-Version Concurrency Control lets transactions observe appropriate row versions rather than requiring ordinary reads to block all writes. Old versions remain until no relevant snapshot needs them and cleanup is possible.

**Practical example:** Read device settings while another transaction updates them.

**Simple code example:**

```sql
SELECT * FROM devices WHERE id = 1;
```

**Memory keywords:** MVCC, snapshot, row version

### Q29. What is Read Committed isolation?

**Answer:** It is PostgreSQL's default isolation level and normally gives each statement a snapshot of committed data at its start. Successive statements can therefore observe different committed versions.

**Practical example:** Read a report twice while another session updates it.

**Simple code example:**

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
```

**Memory keywords:** Statement snapshot, isolation, visibility

### Q30. What is Repeatable Read isolation?

**Answer:** PostgreSQL Repeatable Read provides a stable transaction snapshot for ordinary reads after the snapshot is established. It prevents many read anomalies but can still permit certain serialization anomalies.

**Practical example:** Generate a consistent multi-query report.

**Simple code example:**

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
```

**Memory keywords:** Transaction snapshot, consistency, retry

### Q31. What is Serializable isolation?

**Answer:** Serializable aims to make successful concurrent transactions equivalent to some serial execution order. PostgreSQL can abort conflicting transactions with serialization failures, so applications must retry the entire transaction when appropriate.

**Practical example:** Enforce a cross-row scheduling invariant under concurrent writes.

**Simple code example:**

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
```

**Memory keywords:** SSI, serial order, retry

### Q32. What is a row-level lock?

**Answer:** A row-level lock coordinates conflicting changes or locking reads on specific rows. Ordinary MVCC reads generally do not wait for these locks, but competing writes may block.

**Practical example:** Reserve a job row before updating its status.

**Simple code example:**

```sql
SELECT * FROM jobs WHERE id = 1 FOR UPDATE;
```

**Memory keywords:** Row lock, concurrency, FOR UPDATE

### Q33. What is a deadlock?

**Answer:** A deadlock occurs when transactions wait in a cycle for resources held by one another. PostgreSQL detects deadlocks and aborts a participant; applications should use consistent lock ordering and handle retries.

**Practical example:** Two transactions update the same pair of rows in opposite order.

**Memory keywords:** Deadlock, lock order, retry

### Q34. What are savepoints?

**Answer:** Savepoints let a transaction roll back part of its work without abandoning the entire transaction. They are useful for recovering from certain expected statement failures.

**Practical example:** Undo an optional processing step while keeping earlier changes.

**Simple code example:**

```sql
BEGIN; SAVEPOINT step; ROLLBACK TO SAVEPOINT step; COMMIT;
```

**Memory keywords:** Savepoint, partial rollback, transaction

### Q35. What is INSERT ON CONFLICT?

**Answer:** It implements conflict-aware insertion using suitable unique or exclusion constraints, with restrictions depending on the action. DO UPDATE supports an atomic insert-or-update outcome against a suitable unique conflict target.

**Practical example:** Update a device record if its ID already exists.

**Simple code example:**

```sql
INSERT INTO devices(id,name) VALUES (1,'Edge') ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;
```

**Memory keywords:** Upsert, conflict, uniqueness

### Q36. What is RETURNING?

**Answer:** RETURNING exposes values from affected rows without requiring a separate select. It is useful for generated identifiers and confirmed update results.

**Practical example:** Return an inserted job's generated ID.

**Simple code example:**

```sql
INSERT INTO jobs(name) VALUES ('report') RETURNING id;
```

**Memory keywords:** DML, affected rows, generated ID

### Q37. What is a sequence?

**Answer:** A sequence generates numeric values through operations such as nextval. Sequence advancement is not rolled back with ordinary transaction rollback, so gaps are expected.

**Practical example:** Generate unique identifiers without promising consecutive numbers.

**Simple code example:**

```sql
SELECT nextval('jobs_id_seq');
```

**Memory keywords:** Sequence, concurrency, gaps

### Q38. What is a B-tree index?

**Answer:** B-tree is the default general-purpose PostgreSQL index method and supports common equality, range and ordering operations. Its usefulness depends on query predicates and selectivity.

**Practical example:** Speed lookup of a device by serial number.

**Simple code example:**

```sql
CREATE INDEX devices_serial_idx ON devices(serial_number);
```

**Memory keywords:** B-tree, equality, range

### Q39. What is a composite index?

**Answer:** A composite index contains multiple indexed keys. Key order affects which predicates and ordering patterns can be served efficiently; assess the actual query plan.

**Practical example:** Filter events by device and order them by time.

**Simple code example:**

```sql
CREATE INDEX events_device_time_idx ON events(device_id, created_at DESC);
```

**Memory keywords:** Multicolumn, key order, access path

### Q40. What is a partial index?

**Answer:** It indexes only rows satisfying a predicate. The planner must be able to establish that the query condition implies the index predicate for the index to be usable.

**Practical example:** Index only unfinished jobs.

**Simple code example:**

```sql
CREATE INDEX pending_jobs_idx ON jobs(created_at) WHERE status = 'pending';
```

**Memory keywords:** Predicate, subset, selectivity

### Q41. What is an expression index?

**Answer:** It indexes the result of an expression rather than only a raw column. Queries using a matching expression can benefit, with additional write-maintenance cost.

**Practical example:** Support case-insensitive name lookup.

**Simple code example:**

```sql
CREATE INDEX devices_lower_name_idx ON devices(lower(name));
```

**Memory keywords:** Expression, matching, index

### Q42. What is an INCLUDE covering index?

**Answer:** INCLUDE adds non-key columns as index payloads that can make index-only scans possible. Heap visibility checks may still be required, and included columns increase index size.

**Practical example:** Retrieve device names by tenant and ID without storing name as a search key.

**Simple code example:**

```sql
CREATE INDEX devices_tenant_id_idx ON devices(tenant_id,id) INCLUDE (name);
```

**Memory keywords:** Covering, INCLUDE, index-only

### Q43. What is a GIN index?

**Answer:** A generalized inverted index is useful for values containing multiple searchable components, such as arrays, jsonb and full-text vectors. It can have substantial maintenance cost for write-heavy workloads.

**Practical example:** Search devices by indexed JSON metadata.

**Simple code example:**

```sql
CREATE INDEX devices_meta_gin ON devices USING gin(metadata);
```

**Memory keywords:** GIN, inverted index, JSONB

### Q44. What is a GiST index?

**Answer:** GiST is an extensible index framework supporting operator classes for data such as ranges and spatial values. Its behavior depends on the chosen operator class.

**Practical example:** Find reservations that overlap a time range.

**Simple code example:**

```sql
CREATE INDEX reservations_period_idx ON reservations USING gist(period);
```

**Memory keywords:** GiST, range, operator class

### Q45. What is a BRIN index?

**Answer:** BRIN stores summaries of physical block ranges and works well when values correlate with table storage order. It is compact but lossy and can require rechecking matching heap rows.

**Practical example:** Index a very large append-oriented event table by timestamp.

**Simple code example:**

```sql
CREATE INDEX events_time_brin ON events USING brin(created_at);
```

**Memory keywords:** BRIN, correlation, block range

### Q46. What is a common table expression?

**Answer:** A CTE names a query expression within a statement, improving readability and supporting recursion. Modern PostgreSQL can inline eligible CTEs; materialization behavior depends on usage and options.

**Practical example:** Separate recent events from a later aggregation.

**Simple code example:**

```sql
WITH recent AS (SELECT * FROM events WHERE created_at >= now() - interval '1 day') SELECT COUNT(*) FROM recent;
```

**Memory keywords:** CTE, WITH, materialization

### Q47. What is a recursive CTE?

**Answer:** It repeatedly evaluates a recursive term using results from a working table until termination. Design explicit termination or cycle handling when traversing graphs.

**Practical example:** Traverse a device hierarchy.

**Simple code example:**

```sql
WITH RECURSIVE tree AS (SELECT id, parent_id FROM devices WHERE id = 1 UNION ALL SELECT d.id,d.parent_id FROM devices d JOIN tree t ON d.parent_id = t.id) SELECT * FROM tree;
```

**Memory keywords:** Recursion, hierarchy, termination

### Q48. What are window functions?

**Answer:** Window functions calculate values across related rows without collapsing them into one result per group. PARTITION BY, ordering and frame definitions control their behavior.

**Practical example:** Calculate a running byte total for each device.

**Simple code example:**

```sql
SELECT device_id, created_at, SUM(bytes) OVER (PARTITION BY device_id ORDER BY created_at,id ROWS UNBOUNDED PRECEDING) FROM metrics;
```

**Memory keywords:** Window, partition, frame

### Q49. What is the difference between a view and a materialized view?

**Answer:** A normal view stores a query definition and reads underlying data when queried. A materialized view stores query results and must be refreshed, trading freshness for potential read efficiency.

**Practical example:** Store a periodically refreshed daily traffic summary.

**Simple code example:**

```sql
CREATE MATERIALIZED VIEW daily_counts AS SELECT created_at::date AS day, COUNT(*) FROM events GROUP BY 1;
```

**Memory keywords:** View, materialized, refresh

### Q50. How do JSON and JSONB differ?

**Answer:** json retains the input text representation, whereas jsonb stores a decomposed binary representation optimized for many operations and indexing. jsonb normalizes certain input details such as object-key order and duplicate keys.

**Practical example:** Store flexible device metadata and query selected attributes.

**Simple code example:**

```sql
SELECT metadata->>'region' FROM devices;
```

**Memory keywords:** JSONB, binary representation, indexing

## Senior internals, performance and troubleshooting (Q51–75)

### Q51. What is the PostgreSQL query planner?

**Answer:** It evaluates candidate execution strategies using estimated costs, statistics and available access paths. The cheapest estimated plan is not always the fastest actual plan, particularly when estimates are inaccurate.

**Practical example:** Compare an index scan with a sequential scan for a selective filter.

**Simple code example:**

```sql
EXPLAIN SELECT * FROM devices WHERE id = 1;
```

**Memory keywords:** Planner, cost, access path

### Q52. How do EXPLAIN and EXPLAIN ANALYZE differ?

**Answer:** EXPLAIN displays the estimated plan; EXPLAIN ANALYZE actually executes the statement and reports runtime statistics. Be cautious with writes and expensive queries because execution has real effects and overhead.

**Practical example:** Measure an analytical SELECT with actual row counts.

**Simple code example:**

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT COUNT(*) FROM events;
```

**Memory keywords:** Execution plan, actual rows, buffers

### Q53. What is a sequential scan?

**Answer:** It reads table pages sequentially rather than navigating an index for individual rows. It can be optimal when a query needs a large proportion of a table.

**Practical example:** Calculate a total across nearly all events.

**Simple code example:**

```sql
EXPLAIN SELECT SUM(bytes) FROM metrics;
```

**Memory keywords:** Seq scan, selectivity, pages

### Q54. What is an index-only scan?

**Answer:** It can obtain required values from an index without visiting every heap tuple when the index supports the requested columns and visibility information permits it. Inspect heap fetches to understand actual behavior.

**Practical example:** Read IDs and included names from a suitable index.

**Simple code example:**

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT id,name FROM devices WHERE tenant_id = 7;
```

**Memory keywords:** Visibility map, covering, heap fetch

### Q55. What is a bitmap heap scan?

**Answer:** PostgreSQL can build a bitmap of matching tuple locations from indexes and then visit heap pages efficiently. It may be useful for intermediate selectivity or combining index conditions.

**Practical example:** Retrieve records matching moderately selective filters.

**Simple code example:**

```sql
EXPLAIN SELECT * FROM devices WHERE region = 'EU' AND online = true;
```

**Memory keywords:** Bitmap, heap, index combination

### Q56. How do nested-loop, hash and merge joins differ?

**Answer:** Nested loops repeatedly probe an inner input; hash joins build a hash structure for compatible equality joins; merge joins process ordered inputs. The planner selects based on estimates, available ordering and resource costs.

**Practical example:** Compare join strategies for a small device list against a large event table.

**Memory keywords:** Join algorithm, cardinality, cost

### Q57. What is ANALYZE?

**Answer:** ANALYZE collects statistics about table contents for planning. It does not reclaim dead tuples or rebuild indexes, so distinguish statistics maintenance from storage cleanup.

**Practical example:** Refresh planner estimates after a substantial data load.

**Simple code example:**

```sql
ANALYZE events;
```

**Memory keywords:** Statistics, selectivity, planner

### Q58. What are extended statistics?

**Answer:** Extended statistics capture relationships such as dependencies, distinct counts or common combinations across selected expressions or columns. They can improve eligible estimates when independent-column assumptions are inaccurate.

**Practical example:** Improve estimates for correlated tenant and region filters.

**Simple code example:**

```sql
CREATE STATISTICS devices_tenant_region (dependencies, mcv) ON tenant_id,region FROM devices; ANALYZE devices;
```

**Memory keywords:** Correlation, estimates, statistics

### Q59. What is VACUUM?

**Answer:** Ordinary VACUUM removes or makes reclaimable dead tuple storage where visibility permits, maintains visibility information and helps prevent transaction-ID wraparound. It generally makes space reusable within the table rather than shrinking the physical file.

**Practical example:** Maintain a frequently updated jobs table.

**Simple code example:**

```sql
VACUUM (ANALYZE) jobs;
```

**Memory keywords:** Dead tuples, visibility, reuse

### Q60. What is autovacuum?

**Answer:** Autovacuum automatically performs maintenance such as vacuuming and analyzing based on thresholds and anti-wraparound needs. Tune it for table churn rather than disabling it to avoid occasional overhead.

**Practical example:** Increase maintenance attention for a rapidly updated status table.

**Memory keywords:** Autovacuum, thresholds, maintenance

### Q61. How does VACUUM FULL differ from ordinary VACUUM?

**Answer:** VACUUM FULL rewrites a table to compact its physical storage and requires a strong exclusive lock. Ordinary VACUUM is generally less disruptive and reuses freed space internally.

**Practical example:** Schedule a controlled rewrite after a large deletion only when justified.

**Simple code example:**

```sql
VACUUM FULL jobs; -- requires a maintenance window
```

**Memory keywords:** Rewrite, lock, disk reclamation

### Q62. What is table and index bloat?

**Answer:** Bloat is excess allocated storage relative to useful live contents, often influenced by updates, deletes and maintenance behavior. Assess its operational impact before selecting a rewrite or index rebuild.

**Practical example:** Investigate increasing disk usage in a heavily updated table.

**Simple code example:**

```sql
SELECT pg_size_pretty(pg_total_relation_size('jobs'));
```

**Memory keywords:** Bloat, storage, maintenance

### Q63. What is a HOT update?

**Answer:** A heap-only tuple update can avoid adding new index entries when relevant indexed columns are unchanged and sufficient same-page space exists, subject to version-specific rules. It reduces index maintenance for eligible updates.

**Practical example:** Update a frequently changing unindexed status field.

**Simple code example:**

```sql
SELECT n_tup_upd,n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 'jobs';
```

**Memory keywords:** HOT, heap page, index maintenance

### Q64. What is fillfactor?

**Answer:** For heap tables, fillfactor controls how much page space is initially reserved for future updates; index fillfactor has method-specific behavior. Lower values may improve update patterns but use more storage.

**Practical example:** Reserve page space for a frequently updated entity table.

**Simple code example:**

```sql
ALTER TABLE devices SET (fillfactor = 80);
```

**Memory keywords:** Page space, HOT, trade-off

### Q65. What is TOAST?

**Answer:** TOAST manages oversized values by compression and/or out-of-line storage where supported. Large JSON or text values can still increase I/O and processing costs when frequently accessed.

**Practical example:** Store a large report description without making every heap tuple equally large.

**Memory keywords:** Large value, compression, out-of-line

### Q66. What is WAL?

**Answer:** Write-Ahead Logging records changes needed for crash recovery and replication. Relevant WAL must be persisted before corresponding dirty data pages, with commit durability affected by configuration.

**Practical example:** Recover committed changes after a server crash.

**Memory keywords:** WAL, recovery, durability

### Q67. What are checkpoints?

**Answer:** Checkpoints establish recovery positions and coordinate writing dirty buffers to storage. Their frequency and volume influence recovery time and I/O behavior.

**Practical example:** Investigate write-latency spikes associated with checkpoint activity.

**Memory keywords:** Checkpoint, dirty buffers, recovery

### Q68. What is shared_buffers?

**Answer:** It configures PostgreSQL's shared buffer cache for database pages. PostgreSQL also uses operating-system caching, so tune it with workload and memory constraints rather than assuming larger is always better.

**Practical example:** Evaluate cache behavior on a dedicated database server.

**Simple code example:**

```sql
SHOW shared_buffers;
```

**Memory keywords:** Shared cache, memory, I/O

### Q69. What is work_mem?

**Answer:** It is a base memory budget for individual eligible sort or hash operations before spilling or other limits apply; hash operations have additional configuration. Multiple plan nodes and parallel workers can multiply memory consumption.

**Practical example:** Increase memory for one controlled report transaction rather than every connection.

**Simple code example:**

```sql
BEGIN; SET LOCAL work_mem = '32MB'; SELECT * FROM events ORDER BY created_at; COMMIT;
```

**Memory keywords:** Sort, hash, per-operation memory

### Q70. What is effective_cache_size?

**Answer:** It is a planner estimate of cache available to queries, including relevant PostgreSQL and OS caching. It does not allocate memory directly.

**Practical example:** Adjust planner assumptions for a database with substantial filesystem cache.

**Simple code example:**

```sql
SHOW effective_cache_size;
```

**Memory keywords:** Planner estimate, cache, cost

### Q71. How do you diagnose slow queries with pg_stat_statements?

**Answer:** The extension aggregates normalized statement statistics, helping identify expensive or frequent queries. It requires appropriate configuration, and historical totals should be interpreted over comparable intervals.

**Practical example:** Find the statements consuming the most total execution time.

**Simple code example:**

```sql
SELECT query,calls,total_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
```

**Memory keywords:** Statement statistics, workload, latency

### Q72. How do you investigate lock contention?

**Answer:** Inspect active sessions, wait events and blocking relationships, then identify the transaction holding the relevant lock. Avoid terminating sessions indiscriminately because rollback can have operational costs.

**Practical example:** Find which sessions block a schema change.

**Simple code example:**

```sql
SELECT pid,wait_event_type,pg_blocking_pids(pid) FROM pg_stat_activity WHERE wait_event_type = 'Lock';
```

**Memory keywords:** Blocking, wait event, transaction

### Q73. Why are idle-in-transaction sessions problematic?

**Answer:** They can retain locks and old snapshots, delaying cleanup and interfering with other operations. Keep transactions short and configure appropriate timeouts.

**Practical example:** Detect abandoned application transactions after a request failure.

**Simple code example:**

```sql
SELECT pid,xact_start FROM pg_stat_activity WHERE state = 'idle in transaction';
```

**Memory keywords:** Snapshot, locks, transaction lifetime

### Q74. What is connection pooling?

**Answer:** A pool reuses database connections and limits the number of concurrent sessions. Pool sizes must be coordinated across application replicas and actual database capacity.

**Practical example:** Avoid creating a new PostgreSQL connection for every HTTP request.

**Simple code example:**

```javascript
const pool = new Pool({ max: 10 }); // node-postgres
```

**Memory keywords:** Pooling, connection budget, concurrency

### Q75. How should statement and lock timeouts be used?

**Answer:** statement_timeout limits statement duration, while lock_timeout limits waiting for locks. Configure appropriate scopes and values, and handle resulting errors without blindly retrying every operation.

**Practical example:** Bound a reporting query and prevent indefinite lock waits.

**Simple code example:**

```sql
BEGIN; SET LOCAL statement_timeout = '5s'; SET LOCAL lock_timeout = '1s'; COMMIT;
```

**Memory keywords:** Deadline, lock wait, resource protection

## Architect-level scaling, reliability and integration (Q76–100)

### Q76. What is declarative table partitioning?

**Answer:** Partitioning divides one logical table into child partitions based on range, list or hash keys. It can improve management and selected query patterns, but does not automatically accelerate all queries.

**Practical example:** Partition a historical events table by month.

**Simple code example:**

```sql
CREATE TABLE telemetry (id bigint, created_at timestamptz NOT NULL) PARTITION BY RANGE(created_at);
```

**Memory keywords:** Partition, range, lifecycle

### Q77. What is partition pruning?

**Answer:** The planner or executor can eliminate partitions that cannot satisfy compatible query predicates. Queries must expose relevant partition-key conditions for pruning to be effective.

**Practical example:** Scan only the month matching a report's date range.

**Simple code example:**

```sql
EXPLAIN SELECT * FROM telemetry WHERE created_at >= '2026-01-01' AND created_at < '2026-02-01';
```

**Memory keywords:** Pruning, predicate, partition key

### Q78. How should partition retention be designed?

**Answer:** Create future partitions in advance and remove expired partitions through controlled maintenance. Dropping or detaching a partition can be cheaper than deleting individual rows, but locking and dependencies must be considered.

**Practical example:** Expire old telemetry by removing a monthly partition after verifying retention policy.

**Memory keywords:** Retention, detach, maintenance

### Q79. How does partitioning differ from sharding?

**Answer:** Partitioning organizes rows into partitions within a database system, while sharding distributes data across independently managed database nodes or instances. Sharding introduces routing, rebalancing and distributed consistency complexity.

**Practical example:** Partition events by time locally before considering cross-node distribution.

**Memory keywords:** Partition, shard, distribution

### Q80. What is physical streaming replication?

**Answer:** It transfers WAL records to a standby that replays physical database changes. Replication can support failover and read scaling, but asynchronous standbys may lag behind the primary.

**Practical example:** Serve suitable historical reads from a standby.

**Memory keywords:** WAL, standby, replication lag

### Q81. What is logical replication?

**Answer:** It publishes logical data changes for selected tables to subscribers using replication identities and publication/subscription configuration. Schema changes and some other objects require separate handling.

**Practical example:** Replicate selected inventory tables to a downstream service.

**Simple code example:**

```sql
CREATE PUBLICATION inventory_pub FOR TABLE devices;
```

**Memory keywords:** Publication, subscription, change stream

### Q82. How do synchronous and asynchronous replication differ?

**Answer:** Asynchronous replication allows commits without waiting for standby confirmation; synchronous configurations can require selected standby acknowledgments. Stronger durability can increase write latency and affect availability.

**Practical example:** Choose replication guarantees based on acceptable data loss and write latency.

**Memory keywords:** Durability, acknowledgment, RPO

### Q83. What is replication lag?

**Answer:** It is the delay between changes on the primary and relevant receipt, flush or replay progress on a standby. Byte differences and time-based indicators answer different operational questions.

**Practical example:** Avoid serving read-after-write requests from a lagging replica.

**Simple code example:**

```sql
SELECT application_name,state,write_lag,flush_lag,replay_lag FROM pg_stat_replication;
```

**Memory keywords:** Lag, replay, freshness

### Q84. What is a replication slot?

**Answer:** A slot retains WAL or other replication resources needed by its consumer according to its type. An inactive or slow consumer can cause substantial storage retention, so monitor and manage slot lifecycle.

**Practical example:** Detect an abandoned logical consumer retaining WAL.

**Simple code example:**

```sql
SELECT slot_name,active,restart_lsn FROM pg_replication_slots;
```

**Memory keywords:** Slot, WAL retention, consumer

### Q85. How should PostgreSQL failover be designed?

**Answer:** Use a supported orchestration strategy, reliable leader selection and fencing to prevent conflicting primaries. Validate client reconnection, data-loss expectations and restoration of redundancy.

**Practical example:** Promote a healthy standby and redirect application connections during a failure.

**Memory keywords:** Failover, fencing, RPO

### Q86. What are RPO and RTO?

**Answer:** Recovery point objective defines acceptable data loss in time or equivalent progress; recovery time objective defines acceptable restoration duration. Backup and failover designs should be tested against both.

**Practical example:** Define how much inventory data may be lost and how quickly service must resume.

**Memory keywords:** RPO, RTO, recovery

### Q87. How do pg_dump and physical backups differ?

**Answer:** pg_dump exports logical database objects and data, while physical backups capture database-cluster storage in a coordinated way. Their restore scope, compatibility and recovery capabilities differ.

**Practical example:** Export one database for migration and retain physical backups for disaster recovery.

**Simple code example:**

```bash
pg_dump -Fc appdb > appdb.dump
```

**Memory keywords:** Logical backup, physical backup, restore

### Q88. What is point-in-time recovery?

**Answer:** PITR restores a suitable base backup and replays archived WAL to a selected recovery target. It requires a complete usable backup and WAL chain, along with practiced recovery procedures.

**Practical example:** Recover data to a point before an accidental deletion.

**Memory keywords:** PITR, base backup, WAL archive

### Q89. Why must backups be restore-tested?

**Answer:** A successful backup command does not prove the data can be restored correctly within recovery objectives. Test restoration, integrity, access and application behavior in an isolated environment.

**Practical example:** Restore a backup to a separate instance and validate critical tables.

**Memory keywords:** Restore drill, integrity, recovery objectives

### Q90. How should PostgreSQL roles and privileges be designed?

**Answer:** Use least privilege, separate application, migration and administrative identities, and grant only required object access. Review default privileges and schema usage as part of deployment.

**Practical example:** Grant read-only access to an approved reporting table.

**Simple code example:**

```sql
GRANT SELECT ON TABLE devices TO reporting_role;
```

**Memory keywords:** Least privilege, role, GRANT

### Q91. What is row-level security?

**Answer:** RLS applies row access policies to table operations when enabled and applicable. Table owners, superusers and BYPASSRLS roles can have exceptions, so test using the actual application role.

**Practical example:** Restrict visible device rows to an authorized tenant context.

**Simple code example:**

```sql
ALTER TABLE devices ENABLE ROW LEVEL SECURITY; -- add and test explicit policies
```

**Memory keywords:** RLS, policy, tenant

### Q92. How should multi-tenant PostgreSQL architecture be designed?

**Answer:** Choose shared tables, separate schemas or separate databases according to isolation, scale and operational requirements. Enforce tenant-aware keys, constraints and authorization, and ensure pooled connections cannot leak session context.

**Practical example:** Use a composite unique key for tenant-scoped device names.

**Simple code example:**

```sql
CREATE UNIQUE INDEX devices_tenant_name_idx ON devices(tenant_id,name);
```

**Memory keywords:** Tenant, isolation, composite key

### Q93. How should parameterized SQL be used in Node.js?

**Answer:** Pass untrusted values separately from SQL text through the driver. Parameters protect values, not arbitrary table names or SQL syntax; dynamic identifiers require trusted mapping or safe identifier handling.

**Practical example:** Look up a device without interpolating user input.

**Simple code example:**

```javascript
const result = await pool.query('SELECT name FROM devices WHERE id = $1', [id]);
```

**Memory keywords:** Parameters, injection prevention, driver

### Q94. How should transactions be implemented with a Node.js connection pool?

**Answer:** Acquire one client for the entire transaction, commit or roll back explicitly, and release it in finally. Issuing transaction statements through unrelated pool.query calls may use different connections.

**Practical example:** Create a job and its outbox event atomically.

**Simple code example:**

```javascript
const c = await pool.connect(); try { await c.query('BEGIN'); await c.query(sql, values); await c.query('COMMIT'); } catch (e) { await c.query('ROLLBACK'); throw e; } finally { c.release(); }
```

**Memory keywords:** Connection affinity, rollback, release

### Q95. How should schema migrations minimize downtime?

**Answer:** Use expand-and-contract changes, compatible application versions and controlled backfills. Assess locks and table rewrites before applying migrations to large production tables.

**Practical example:** Introduce a nullable column, backfill in batches and enforce constraints after validation.

**Simple code example:**

```sql
ALTER TABLE devices ADD COLUMN description text;
```

**Memory keywords:** Migration, compatibility, locking

### Q96. What is CREATE INDEX CONCURRENTLY?

**Answer:** It builds an index while allowing ordinary writes to continue, although it performs additional work and can wait on transactions. It cannot run inside a normal transaction block, and failed builds may leave invalid indexes.

**Practical example:** Add an index to a busy event table with reduced write disruption.

**Simple code example:**

```sql
CREATE INDEX CONCURRENTLY events_device_idx ON events(device_id);
```

**Memory keywords:** Concurrent index, DDL, invalid index

### Q97. What is the transactional outbox pattern?

**Answer:** Write a business change and a corresponding outbox record in the same database transaction. An asynchronous publisher delivers the event later, and downstream consumers must account for possible duplicate delivery.

**Practical example:** Publish a device-created event without a database/message-broker dual-write gap.

**Simple code example:**

```sql
BEGIN; INSERT INTO devices(id,name) VALUES (1,'Edge'); INSERT INTO outbox(event_type) VALUES ('device.created'); COMMIT;
```

**Memory keywords:** Outbox, atomicity, delivery

### Q98. How can SKIP LOCKED support job queues?

**Answer:** A locking query can skip rows currently locked by other transactions, allowing workers to claim different available jobs. It intentionally provides an inconsistent view and should not be treated as a general reporting or fairness guarantee.

**Practical example:** Claim an available pending job in a short transaction.

**Simple code example:**

```sql
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 1;
```

**Memory keywords:** Queue, row lock, concurrency

### Q99. When should PostgreSQL and a columnar analytical database be combined?

**Answer:** PostgreSQL is well suited to relational integrity and transactional metadata, while a columnar analytical store can be advantageous for large scan-heavy aggregation workloads. Evaluate data volume, latency, consistency and operational cost before introducing a second database.

**Practical example:** Store users and dashboard definitions in PostgreSQL and high-volume telemetry in an analytical store.

**Memory keywords:** OLTP, OLAP, workload separation

### Q100. How would you architect PostgreSQL for an enterprise analytics platform?

**Answer:** I would use normalized transactional models, tenant-aware constraints, bounded connection pools and measured indexing. I would design migrations, backup recovery, replication and observability around service objectives, while directing very large analytical scans to an appropriate workload-specific store when justified.

**Practical example:** Maintain reliable device inventory and user configuration while supporting efficient dashboard metadata queries.

**Memory keywords:** Architecture, reliability, performance

