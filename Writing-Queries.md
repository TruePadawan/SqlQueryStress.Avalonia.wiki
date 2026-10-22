# Writing Queries

The editor on the left of the main window is a full T-SQL editor with syntax highlighting and line numbers. This page covers what SqlQueryStress expects from the query you write, and how to write it so the results actually mean something.

- [The editor](#the-editor)
- [What the app does with your query](#what-the-app-does-with-your-query)
- [Writing queries for a benchmark](#writing-queries-for-a-benchmark)
- [Parameters in your query](#parameters-in-your-query)
- [Using the parameter server](#using-the-parameter-server)
- [Good practices](#good-practices)

---

## The editor

![SqlQueryStress main window](images/sqlquerystress_mainwindow_linux.png)

- **Syntax highlighting** for T-SQL, including keywords, functions, strings, and comments.
- **Line numbers** on the left gutter.
- **Font** falls back through Fira Code → Cascadia Code → Consolas → Menlo → Monospace, whichever is available on your system.
- Everything in the editor is sent to the server **verbatim** as one batch. There is no templating, no variable substitution, and no macro expansion.

---

## What the app does with your query

When you press **Go**, SqlQueryStress:

1. Builds a connection string from your **Database** settings.
2. Sets the connection pool size to exactly the number of **threads** you configured, so no worker ever waits on pool allocation.
3. Opens one connection per thread and clears the pool first, so every run starts from the same state.
4. Creates one `SqlCommand` per thread containing your query.
5. If [parameter substitution](Parameter-Substitution) is configured, attaches the generated parameters to the command and binds a fresh row of values before every execution.
6. Executes the command `iterations` times per thread.
7. Measures the wall-clock duration of each execution and publishes it to the telemetry panel.

Your query text is **not** modified in any way - it is sent as-is. That means a multi-statement batch works:

```sql
SELECT TOP (1) * FROM dbo.Customers;
SELECT TOP (1) * FROM dbo.Orders;
```

---

## Writing queries for a benchmark

### Prefer `SELECT`

A benchmark that writes is a benchmark that changes your data. `INSERT`, `UPDATE`, `DELETE`, `MERGE`, and DDL will be executed `threads × iterations` times. If you need to exercise writes, use a disposable copy of the database.

### Avoid non-determinism where it matters

Two runs of the same query should ideally do the same amount of work. Watch out for:

- `SELECT GETDATE()` - the value changes every iteration, which is fine, but do not compare raw elapsed times across runs.
- `TOP (N) ORDER BY <non-unique column>` - SQL Server may return a different plan or a different row set each time.
- `NEWID()` - forces a random sort.

### Keep result sets small

The default execution path uses `ExecuteNonQuery`, which does **not** transfer rows to the client. That means a `SELECT * FROM HugeTable` costs the server the read but costs your machine almost nothing, and the client-side timing will look unrealistically good.

If you want to measure the *full* round trip, meaning server work **plus** network transfer **plus** client processing, tick **Force Client Retrieval of Data** in [Options](Options). The app then uses a reader and pulls every row and every column across the wire.

> This is the single biggest difference between what SqlQueryStress measures and what your application will experience.

### Make the query realistic

The goal of a benchmark is to answer a question about production behaviour. A good benchmark query:

- uses the same indexes as production,
- hits the same volume of rows,
- and returns a comparable result set.

### Measure the plan, not just the query

Use `SET STATISTICS IO ON` and `SET STATISTICS TIME ON` manually in the editor to see the raw numbers once, then let SqlQueryStress collect them automatically for the run. See [Options](Options#collect-io-statistics).

---

## Parameters in your query

SqlQueryStress detects parameters in your query using a simple pattern: an `@` followed by a word character, preceded by `=`, `,`, whitespace, or `(` and followed by `=`, `,`, whitespace, or `)`.

So these are recognised:

```sql
SELECT * FROM dbo.Orders WHERE CustomerId = @CustomerId;
SELECT * FROM dbo.Orders WHERE CustomerId IN (@CustomerId1, @CustomerId2);
EXEC dbo.GetOrders @CustomerId = @CustomerId, @Since = @Since;
```

And these are not:

```sql
-- no match: @ is not preceded by = , whitespace or (
SELECT * FROM dbo.Users WHERE Email = 'user@example.com';   -- a string, not a parameter
DECLARE @x INT;                                                -- a declaration
SELECT @@VERSION;                                              -- a system variable
```

Detected parameter names are matched **case-insensitively** and shown in lowercase in the [Parameter Substitution](Parameter-Substitution) window.

> **Only parameters that you explicitly map to a column are substituted.** Anything else remains unbound, and the server will reject the command with *"must be declared"* or *"expects a parameter"*.

---

## Using the parameter server

If your query has parameters, open **Parameter Substitution** and map each one to a column returned by your parameter query. At run time, SqlQueryStress:

1. Executes your parameter query once, before the workers start.
2. Reads the entire result set into memory.
3. Creates one `SqlParameter` per mapped column, with the SQL type detected from the parameter query's schema (`int`, `nvarchar(50)`, `decimal(18,2)`, `uniqueidentifier`, and so on).
4. Rotates through the rows **round-robin across all workers**, so thread 1 gets row 1, thread 2 gets row 2, thread 3 gets row 3, thread 4 gets row 1 again, and so on.

This means each iteration sees a different value, which is far more realistic than executing the same literal a thousand times.

Full details: [Parameter Substitution](Parameter-Substitution).

---

## Good practices

- **Keep one statement per logical operation.** A large batch makes it impossible to tell which statement is slow.
- **Use `OPTION (RECOMPILE)` sparingly.** It removes plan-cache pollution but adds compile cost to every iteration, inflating the measured CPU time.
- **Avoid `WAITFOR`.** A `WAITFOR DELAY` just burns iterations; it does not load the server.
- **Remember `Number of Iterations` is per thread.** `100` iterations × `10` threads = 1000 executions, not 100.
- **Do not include a trailing `GO`.** `GO` is an SSMS batch separator, not T-SQL - the server will reject it. Separate statements with a semicolon instead.

---

## Next steps

- [Parameter Substitution](Parameter-Substitution) - bind real data to your parameters.
- [Options](Options) - turn on I/O and time statistics for the run.
- [Running a Benchmark](Running-A-Benchmark) - choose sensible thread and iteration counts.
