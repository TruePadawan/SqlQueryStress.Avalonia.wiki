# Quick Start

This is the shortest path from "I just installed SqlQueryStress" to "I have numbers on screen". It should take about five minutes.

- [1. Connect to a database](#1-connect-to-a-database)
- [2. Write a query](#2-write-a-query)
- [3. Set the workload](#3-set-the-workload)
- [4. Run it](#4-run-it)
- [5. Read the result](#5-read-the-result)
- [6. Save the result](#6-save-the-result)

---

## 1. Connect to a database

Click **Database** in the right-hand panel.

![Database Select dialog](images/sqlquerystress_database_window_linux_darkmode.png)

Fill in the **Main Load Settings** section:

| Field | Value |
| :-- | :-- |
| **Server** | `localhost`, `localhost,1433`, `(local)`, or a full host name |
| **Authentication** | `SQL Server Authentication` (or `Integrated Authentication` on Windows) |
| **Login** | Your SQL login - for a local Docker instance this is `sa` |
| **Password** | Your SQL password |
| **Default Database** | Pick from the dropdown once the connection works |

Press **Test Connection**. If it succeeds, press **OK**. You can skip the test if you're confident, but it's the fastest way to catch a typo.

> Don't have a SQL Server handy? See [Running SQL Server with Docker](Database-Setup#running-sql-server-with-docker) - it takes about 30 seconds to spin one up.

Full details, including encryption and Azure AD options, are in [Database Setup](Database-Setup).

---

## 2. Write a query

Type your T-SQL into the editor on the left. It has full syntax highlighting and line numbers.

Start with something simple and safe:

```sql
SELECT TOP (1) 1 AS One;
```

A more realistic first query:

```sql
SELECT
    c.CustomerID,
    c.Name,
    c.TotalOrders
FROM dbo.Customers AS c
WHERE c.ModifiedDate >= DATEADD(day, -30, SYSUTCDATETIME());
```

Keep it read-only (`SELECT`). `INSERT`/`UPDATE`/`DELETE` will be executed once per iteration per thread - see [Writing Queries](Writing-Queries) before testing anything that writes.

---

## 3. Set the workload

In the right-hand panel, set three numbers:

| Setting | Start with | Meaning |
| :-- | :-- | :-- |
| **Number of Iterations** | `10` | Executions **per thread** |
| **Number of Threads** | `2` | Concurrent workers, each with its own connection |
| **Delay between queries (ms)** | `0` | Pause after each iteration on a worker |

So `10` iterations × `2` threads = **20 total query executions**.

---

## 4. Run it

Press the green **Go** button.

While it runs:

- The **Progress** bar fills as iterations complete.
- The **telemetry panel** updates live (elapsed time, iterations completed, averages, active threads).
- **Cancel** stops the run. Partial results are still saved and can be exported.

For a cleaner first measurement, press **Clean Buffers** and then **Free Cache** before pressing **Go**. See [Running a Benchmark](Running-A-Benchmark#preparing-the-server) for details.

---

## 5. Read the result

When the run finishes, the telemetry panel shows the final numbers:

| Field | What it means |
| :-- | :-- |
| **Elapsed Time** | Wall-clock seconds the whole run took |
| **Iterations Completed** | Executions finished, out of the expected total |
| **Client Seconds/Iteration (Avg)** | Average time measured on your machine |
| **CPU Seconds/Iteration (Avg)** | Average server CPU time (needs *Collect Time Statistics*) |
| **Actual Seconds/Iteration (Avg)** | Average server-side elapsed time (needs *Collect Time Statistics*) |
| **Logical Reads/Iteration (Avg)** | Average pages read per iteration (needs *Collect I/O Statistics*) |
| **Total Exceptions** | Failed executions - click the `...` button for details |
| **Active Threads** | Workers still running |

Throughput is `Iterations Completed ÷ Elapsed Time`.

---

## 6. Save the result

Use **File → Save Benchmark**:

- **To CSV**: one header row plus one row per run; ideal for a spreadsheet over many runs.
- **To Text**: a human-readable summary block.
- **To Clipboard**: the same text block, for pasting into a ticket or chat.

See [Exporting Results](Exporting-Results) for the exact field layout.

---

## Next steps

- [Running a Benchmark](Running-A-Benchmark) - how to pick thread and iteration counts that actually mean something.
- [Options](Options) - enable statistics collection, tune timeouts, control pooling.
- [Parameter Substitution](Parameter-Substitution) - test your query against a realistic, varied data set instead of a constant.
- [Tips and Tricks](Tips-And-Tricks) - practical recipes for repeatable measurements.
