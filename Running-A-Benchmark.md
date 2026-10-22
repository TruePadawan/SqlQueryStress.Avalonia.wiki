# Running a Benchmark

This page walks through a full benchmark run: preparing the server, choosing a workload, starting, watching, and stopping.

- [Preparing the server](#preparing-the-server)
- [Choosing the workload](#choosing-the-workload)
- [Starting the run](#starting-the-run)
- [Watching the run](#watching-the-run)
- [Cancelling a run](#cancelling-a-run)
- [Reading the outcome](#reading-the-outcome)
- [Repeatability](#repeatability)

---

## Preparing the server

Before measuring anything, make sure you are not measuring a warm cache by accident.

### Clean Buffers

Press the **Clean Buffers** button. It runs:

```sql
CHECKPOINT;
DBCC DROPCLEANBUFFERS;
```

`CHECKPOINT` flushes dirty pages to disk; `DBCC DROPCLEANBUFFERS` then removes all clean buffers from the buffer pool. The next query has to read from disk, which is the cold-cache scenario.

### Free Cache

Press the **Free Cache** button. It runs:

```sql
DBCC FREEPROCCACHE;
```

This empties the plan cache, so the next query is recompiled. It is what you want when you are measuring compile time or want to see the behaviour of a cold plan.

> **Permissions.** Both actions require elevated rights on the server. If they fail, the app reports *"Errors encountered"* and writes the provider error to the console. In Azure SQL Database, `DBCC DROPCLEANBUFFERS` is not available at all.
>
> **Both buttons are disabled while a benchmark is running.**

### Both, or neither

Decide up front which world you are measuring:

| Setup | What you learn |
| :-- | :-- |
| Cold (buffers cleaned, cache freed) | Worst case: disk I/O and compilation included |
| Warm (nothing touched) | Steady-state production behaviour |
| Both, and compare | How much the cache was helping you |

---

## Choosing the workload

Three numbers in the right-hand panel control the shape of the run.

### Number of Threads

Concurrent workers. Each thread has its own dedicated SQL connection and its own background thread, and they execute simultaneously.

- `1` thread = serial execution. This is your **baseline** — run it first.
- Increasing threads increases server concurrency and, past a point, contention.
- The connection pool is sized to exactly the thread count, so the pool is never the bottleneck.

### Number of Iterations

Executions **per thread**.

> Total executions = `Number of Threads` × `Number of Iterations`.
> `100` iterations × `10` threads = **1000** executions.

Pick a total execution count that is large enough to be meaningful (a few hundred at minimum for a stable average) and small enough to finish. Very fast queries at very high iteration counts produce a lot of client-side overhead.

### Delay between queries (ms)

A pause inserted after each iteration on a worker.

- `0` means the worker starts the next iteration immediately — maximum pressure.
- A delay paces the load: `100` ms delay with `10` threads caps you at roughly 100 executions per second.

> The delay is applied *after* the iteration completes, and is skipped before the final iteration of a worker.

### A practical starting recipe

1. **1 thread, 100 iterations** — baseline, single-connection cost.
2. **10 threads, 100 iterations** — 1000 executions under light concurrency.
3. **50 threads, 100 iterations** — 5000 executions under heavy concurrency.

Compare the three. If throughput does not improve from step 2 to step 3, the server is saturated; if latency rises sharply, you have found the knee.

---

## Starting the run

Press the green **Go** button.

Before the first query executes, SqlQueryStress:

1. Verifies that the connection details are valid, showing *"Set valid database connection information before starting a load test."* if they are not.
2. Builds the connection string with the pool pinned to the thread count.
3. Clears the connection pool and opens one connection to prime it, so the workers do not stall on allocation.
4. If [parameter substitution](Parameter-Substitution) is configured, opens the parameter connection and loads the parameter rows.
5. Resets the telemetry panel and the progress bar.
6. Starts one dedicated thread per worker and returns to the UI immediately.

The **Cancel** button becomes enabled and the **Clean Buffers** and **Free Cache** buttons become disabled while the run is in progress.

---

## Watching the run

The telemetry panel on the right updates live:

- **Progress** bar fills from 0 to `threads × iterations`.
- **Elapsed Time** counts up in seconds.
- **Iterations Completed** shows `done / total`.
- The four average metrics update as data accumulates.
- **Active Threads** shows how many workers are still running.

The panel refreshes roughly ten times per second. Updates are throttled and batched on the UI thread so that a fast, highly concurrent benchmark cannot starve the interface — the final numbers are always flushed when the run ends.

> **You can keep working while a benchmark runs.** The editor stays usable, and opening child windows (such as **Database**) does not stall the run.

---

## Cancelling a run

Press **Cancel**.

- Workers stop starting new iterations as soon as they observe the cancellation.
- The results collected so far are kept: the telemetry panel keeps the partial averages, and the run is still exportable.
- **Iterations Completed** will be lower than the total, which is normal.
- **Kill Queries on Cancel** in [Options](Options) controls whether the commands still executing on the server are terminated too.

Because the client-side timer stops at the last completed iteration, a cancelled run's averages describe the iterations that actually finished.

---

## Reading the outcome

When the run ends, `IsRunning` goes back to false, the **Cancel** button is disabled again, and the telemetry panel holds the final numbers.

Compare the **CPU Seconds/Iteration** and **Actual Seconds/Iteration** values:

| Observation | Usual meaning |
| :-- | :-- |
| CPU ≈ Actual | The query is CPU-bound — it is doing work, not waiting. |
| CPU ≪ Actual | The query is waiting on I/O, locks, or the scheduler. |
| Logical Reads high | The query is reading a lot of pages — look at index coverage. |
| Exceptions > 0 | Something failed; click the `...` button next to **Total Exceptions**. |

Full explanations: [Results and Telemetry](Results-And-Telemetry).

---

## Repeatability

A benchmark you cannot repeat is an anecdote.

- **Fix the data.** If your query reads a table that other processes are modifying, the numbers move. Use a snapshot or a quiet window.
- **Fix the cache state.** Use the same **Clean Buffers** / **Free Cache** sequence for every run.
- **Fix the thread count and iteration count.** Compare like with like.
- **Run it more than once.** Three runs minimum. Look at the spread, not just the mean.
- **Export every run.** Append them to one CSV and chart the trend — see [Exporting Results](Exporting-Results).
- **Save your configuration.** **File → Save Settings** writes a JSON file with the connection details, query, iterations, threads, delay, parameter mappings, and every option. Load it back with **File → Load Settings** to reproduce a run exactly.

---

## Next steps

- [Results and Telemetry](Results-And-Telemetry) — what every number means.
- [Exporting Results](Exporting-Results) — save and compare runs.
- [Tips and Tricks](Tips-And-Tricks) — recipes for common scenarios.
