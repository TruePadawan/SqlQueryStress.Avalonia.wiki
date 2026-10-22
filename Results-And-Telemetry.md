# Results and Telemetry

The telemetry panel on the right of the main window is the live output of a benchmark. This page explains every field, where the number comes from, and how to interpret it.

![Active benchmark on Linux](images/sqlquerystress_active_benchmark_linux.png)

---

## The panel

The panel is divided into two halves.

### Run controls and settings (top)

**Clean Buffers** and **Free Cache** buttons, the **Go** and **Cancel** buttons, the **Database** and **Parameter Substitution** buttons, the three workload settings (**Number of Iterations**, **Number of Threads**, **Delay between queries**), and the **Progress** bar.

See [Running a Benchmark](Running-A-Benchmark) for what each of these does.

### Metrics (bottom)

| Metric | Source | Requires |
| :-- | :-- | :-- |
| **Elapsed Time** | Stopwatch around the whole run | n/a |
| **Iterations Completed** | Counter of published worker outputs | n/a |
| **Client Seconds/Iteration (Avg)** | Stopwatch around each execution, on your machine | n/a |
| **Total Exceptions** | Count of failed executions | n/a |
| **CPU Seconds/Iteration (Avg)** | Parsed from `SET STATISTICS TIME` | *Collect Time Statistics* |
| **Logical Reads/Iteration (Avg)** | Parsed from `SET STATISTICS IO` | *Collect I/O Statistics* |
| **Actual Seconds/Iteration (Avg)** | Parsed from `SET STATISTICS TIME` | *Collect Time Statistics* |
| **Active Threads** | Workers still running | n/a |

---

## What each metric means

### Elapsed Time

Total wall-clock seconds from the moment the workers start until the last one finishes, shown with two decimal places.

This is your denominator for throughput:

```text
Throughput (executions/second) = Iterations Completed ÷ Elapsed Time
```

It includes connection setup, parameter rotation, and the statistics round trips - it is the honest wall-clock cost of the run, not just of the queries.

### Iterations Completed

Shown as `completed / expected`, where `expected = Number of Threads × Number of Iterations`.

If the run was cancelled, this will be short of the total. If the run finished normally, it should equal the total.

### Client Seconds/Iteration (Avg)

Average wall-clock time **measured on the machine running SqlQueryStress**, around the query execution itself.

Deliberately **excludes** connection opening and parameter rotation, so it isolates the cost of the command round trip: network, server execution, and result transfer.

- Includes time spent waiting for a lock or for I/O on the server.
- Includes network transfer, but only if **Force Client Retrieval of Data** is on - otherwise no rows cross the wire.
- This is the number closest to what your application would experience.

### CPU Seconds/Iteration (Avg)

Average **server CPU time** per iteration, parsed from the `SET STATISTICS TIME` output.

CPU time is pure processing: parsing, optimisation, execution, and plan compilation. It never includes waiting.

- Low CPU with a high client time means the server is mostly waiting.
- `0.000` here with *Collect Time Statistics* off means the option was disabled, not that the query used no CPU.

### Actual Seconds/Iteration (Avg)

Average **server-side elapsed time** per iteration, also from `SET STATISTICS TIME`.

This is wall-clock time measured *inside* SQL Server, so it excludes network time. The difference between **Client Seconds** and **Actual Seconds** is essentially your network latency and client overhead.

- **Actual > CPU** means the server spent time waiting - on I/O, on locks, or on the scheduler.
- **Actual ≈ CPU** means the query was genuinely CPU-bound.
- **Client ≫ Actual** means the network or the client is the bottleneck, not the server.

### Logical Reads/Iteration (Avg)

Average number of **pages read** per iteration, parsed from `SET STATISTICS IO`.

This is the most actionable metric for query tuning:

- A high value with a low client time means the query is doing a lot of I/O that the server handles efficiently.
- A high value with a high client time means the server is thrashing on I/O.
- Logical reads include reads served from the buffer pool, so this is a *work* metric, not a *physical disk* metric.

> The average is computed only over the iterations that actually reported statistics, so iterations that failed before producing output are excluded from this particular figure.

### Total Exceptions

The number of iterations that ended in an error. Next to it is a **`...`** button that opens the **Exceptions** window, listing each distinct error message with the number of times it occurred.

Click **Total Exceptions**'s `...` button whenever this is above zero - a benchmark where 5% of the executions failed is not a benchmark result, it is a partial failure.

### Active Threads

How many worker threads are still running. It starts at your thread count and drops as workers finish, reaching `0` when the run ends.

If it does not drop, a worker is stuck on a long-running query - check **Command Timeout** in [Options](Options).

### Progress bar

Fills from `0` to `threads × iterations`. It is driven by completed iterations, so it advances in discrete steps.

---

## The Exceptions window

Opened by the **`...`** button next to **Total Exceptions**.

Two columns:

| Column | Meaning |
| :-- | :-- |
| **Count** | How many iterations produced this exact error message |
| **Exception** | The error message itself |

Identical messages are grouped, so a run with 500 identical timeouts shows one row with a count of 500 rather than 500 rows.

When *Collect Time Statistics* is enabled, SQL Server's *"SQL Server parse and compile time:"* prefix is stripped from the message so the interesting part stays visible.

Common exceptions and what they mean are listed in [Troubleshooting](Troubleshooting).

---

## How the numbers are collected

- **Client time** comes from a `Stopwatch` around the command execution on each worker thread.
- **Server time and logical reads** come from SQL Server's informational messages. SqlQueryStress attaches a handler to `SqlConnection.InfoMessage` for the duration of each iteration and parses two patterns:

```text
logical reads  <number>
CPU time = <number> ms, elapsed time = <number> ms
```

The first comes from `SET STATISTICS IO`, the second from `SET STATISTICS TIME` (both the *"SQL Server Execution Times"* and *"SQL Server parse and compile time"* forms).

- **Exceptions** are captured per iteration and aggregated by message.

---

## Interpreting a result

A short checklist after every run:

1. **Did every iteration complete?** `Iterations Completed` should equal `threads × iterations`.
2. **Were there errors?** `Total Exceptions` should be `0`.
3. **Is the server or the network the bottleneck?** Compare **Client Seconds** and **Actual Seconds**.
4. **Is the query CPU-bound or waiting?** Compare **CPU Seconds** and **Actual Seconds**.
5. **How much data is it touching?** **Logical Reads/Iteration**.
6. **Is throughput sane?** `Iterations Completed ÷ Elapsed Time`, compared against your production numbers.

---

## Next steps

- [Exporting Results](Exporting-Results) - save the numbers and compare runs.
- [Options](Options) - turn on the statistics collection you need.
- [Tips and Tricks](Tips-And-Tricks) - interpreting common scenarios.
