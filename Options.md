# Options

The **Options** dialog is reached from **File → Options** in the main menu. It is split into two groups — **Connection Options** and **Command Options** — and applies to every subsequent benchmark run.

![Options dialog](images/sqlquerystress_options_window_linux.png)

The original Windows application for comparison:

![Original SqlQueryStress options dialog](images/original_sqlquerystress_options_window_windows.png)

Press **OK** to apply, **Cancel** to discard.

---

## Connection Options

### Connection Timeout

| | |
| :-- | :-- |
| **Default** | `15` |
| **Range** | `0` – `3600` seconds |
| **Type** | Number |

How long the app waits for a connection to be established before giving up. This applies to the main workload connection, the parameter server connection, the database list lookup, and the **Test Connection** buttons.

- `0` means no timeout — wait indefinitely.
- Raise it if you are benchmarking over a slow or high-latency link.
- Lower it if you want failures to surface quickly while iterating on connection settings.

### Enable Connection Pooling

| | |
| :-- | :-- |
| **Default** | `On` |
| **Type** | Checkbox |

Controls the `Pooling` keyword on the connection string.

With pooling **on**, connections are returned to a pool between iterations and reused — this is what production applications do, and it is the realistic setting.

With pooling **off**, every iteration opens and closes a brand new physical connection. That adds TCP and TLS handshake cost to every iteration and inflates the client-side timing, but it does let you measure cold-connection behaviour.

> For the benchmark run itself, the pool size is pinned to your **Number of Threads** (`MinPoolSize = MaxPoolSize = threads`), so workers never contend for a pooled connection even when pooling is enabled.

---

## Command Options

### Command Timeout (0 = Unlimited)

| | |
| :-- | :-- |
| **Default** | `0` (unlimited) |
| **Range** | `0` and above, in seconds |
| **Type** | Number |

How long a single query execution may run before SQL Server cancels it.

- `0` disables the timeout — the query runs until it finishes, no matter how long.
- Set a value to protect yourself from a runaway query. A timed-out iteration is recorded as an **exception** and shows up in the telemetry panel's **Total Exceptions** counter.
- This is separate from the connection timeout, which only covers opening the connection.

> A timeout adds work to the server (SQL Server has to abort the request, roll back, and log the attention), so it distorts the measurement as well as ending the iteration. Use it as a safety net, not as part of a benchmark.

### Collect I/O Statistics

| | |
| :-- | :-- |
| **Default** | `On` |
| **Type** | Checkbox |

Turns on `SET STATISTICS IO ON` for the duration of each iteration, then parses the informational messages SQL Server returns.

This is what populates **Logical Reads/Iteration (Avg)** in the telemetry panel.

Costs:

- Two extra round trips per iteration (one to turn the option on, one to turn it off).
- A small amount of extra parsing work per iteration.
- A slightly different execution environment, because `SET STATISTICS IO` is itself a server-side setting that has to be applied to the session.

Leave it on unless the extra round trips materially affect your measurement.

### Collect Time Statistics

| | |
| :-- | :-- |
| **Default** | `On` |
| **Type** | Checkbox |

Turns on `SET STATISTICS TIME ON` for the duration of each iteration.

This is what populates **CPU Seconds/Iteration (Avg)** and **Actual Seconds/Iteration (Avg)**.

- **CPU time** is the server-side CPU consumed by the statement.
- **Elapsed time** is the server-side wall-clock duration, which includes time the statement spent waiting on locks, I/O, or the scheduler.

The gap between CPU time and elapsed time is often the most interesting signal in a benchmark: a large gap means the query is waiting rather than working.

> When this option is on, SQL Server's *"SQL Server parse and compile time"* text is stripped out of exception messages so that the exceptions list stays readable.

### Force Client Retrieval of Data

| | |
| :-- | :-- |
| **Default** | `Off` |
| **Type** | Checkbox |

By default SqlQueryStress executes your query with `ExecuteNonQuery`, which sends the command and reads only the acknowledgement — result rows are **not** transferred to your machine.

With this option on, the app opens a reader and pulls every row and every column of every result set across the network, then discards them.

Turn it on when you want to measure the **full client-observable cost** of the query, which is what your application actually pays. Leave it off when you want to measure pure server-side cost.

> This is the option most often misunderstood. A `SELECT *` over a large table looks nearly free without it, and expensive with it. Both numbers are useful — they answer different questions.

### Kill Queries on Cancel

| | |
| :-- | :-- |
| **Default** | `On` |
| **Type** | Checkbox |

When you press **Cancel** during a running benchmark, this option controls whether the commands still executing on the server are terminated as well.

Turning it off means in-flight queries are allowed to finish on the server while the app stops starting new ones.

The setting is stored with your session configuration and is written into saved settings files, so it survives a **Save Settings** / **Load Settings** round trip.

---

## Quick reference

| Option | Default | Affects |
| :-- | :-- | :-- |
| Connection Timeout | 15 s | Opening connections |
| Enable Connection Pooling | On | `Pooling` keyword in the connection string |
| Command Timeout | 0 (unlimited) | Single query execution |
| Collect I/O Statistics | On | Logical Reads metric |
| Collect Time Statistics | On | CPU and Actual Seconds metrics |
| Force Client Retrieval of Data | Off | Whether result rows cross the network |
| Kill Queries on Cancel | On | Behaviour of the Cancel button |

---

## Changing options during a run

The Options dialog is independent of a running benchmark. Changing the timeouts or the statistics flags affects the **next** run — the currently running workers keep the settings they started with.

---

## Next steps

- [Running a Benchmark](Running-A-Benchmark) — put the options to work.
- [Results and Telemetry](Results-And-Telemetry) — what each metric means.
- [Tips and Tricks](Tips-And-Tricks) — recommended option combinations.
