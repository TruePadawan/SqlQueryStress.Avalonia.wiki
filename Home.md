# SqlQueryStress

**A cross-platform SQL Server benchmarking tool for stress-testing T-SQL queries.**

SqlQueryStress runs a single T-SQL query across many concurrent threads for a set number of iterations, while streaming live telemetry — elapsed time, iterations completed, CPU time, logical reads, and exceptions — back to you as the run progresses.

It is an [Avalonia 12](https://avaloniaui.net) port of the original Windows-only SqlQueryStress by Adam Machanic, built on .NET 10, and it runs natively on **Windows, Linux, and macOS**.

![SqlQueryStress main window](images/sqlquerystress_mainwindow_windows_darkmode.png)

---

## Start here

| If you want to... | Go to |
| :-- | :-- |
| Install the app for the first time | **[Installation](Installation)** |
| Get a benchmark running in under five minutes | **[Quick Start](Quick-Start)** |
| Point the app at a SQL Server instance | **[Database Setup](Database-Setup)** |
| Learn how to write the query under test | **[Writing Queries](Writing-Queries)** |
| Feed real data into query parameters | **[Parameter Substitution](Parameter-Substitution)** |
| Tune timeouts, pooling, and statistics collection | **[Options](Options)** |
| Run, cancel, and control a benchmark | **[Running a Benchmark](Running-A-Benchmark)** |
| Interpret the telemetry panel | **[Results and Telemetry](Results-And-Telemetry)** |
| Save or share your results | **[Exporting Results](Exporting-Results)** |
| Squeeze more out of the tool | **[Tips and Tricks](Tips-And-Tricks)** |
| Get unstuck when something breaks | **[Troubleshooting](Troubleshooting)** |

---

## What it does

- **Multi-threaded query execution** — run the same query across multiple threads with a configurable number of iterations per thread.
- **Real-time telemetry** — monitor elapsed time, iterations completed, average client/CPU/actual seconds per iteration, logical reads, active threads, and exception counts while the benchmark runs.
- **Parameter substitution** — bind query parameters to values fetched from a separate parameter query, enabling realistic data-driven load testing.
- **SQL Server statistics collection** — optionally capture `SET STATISTICS IO` and `SET STATISTICS TIME` output to measure logical reads, CPU time, and elapsed time per iteration.
- **Buffer and cache management** — run `CHECKPOINT`, `DBCC DROPCLEANBUFFERS`, and `DBCC FREEPROCCACHE` before a run for reproducible results.
- **Benchmark export** — save results to plain text or CSV, or copy them straight to the clipboard.
- **Settings persistence** — save and load your full configuration (connection info, query, iterations, threads, parameter mappings, options) as a JSON file.
- **Cancellation support** — cancel a running benchmark at any time and still keep the partial results.
- **Cross-platform** — one codebase, native builds for Windows, Linux, and macOS, with automatic light/dark theme syncing.

---

## At a glance

| Concept | What it means |
| :-- | :-- |
| **Iteration** | One execution of your query. Total executions = `Number of Threads` × `Number of Iterations`. |
| **Thread** | One dedicated worker with its own SQL connection. More threads = more concurrency and more server load. |
| **Delay between queries** | A pause, in milliseconds, inserted after each iteration on a worker. Useful for pacing a load test. |
| **Client Seconds/Iteration** | Wall-clock time measured on your machine around the query call. |
| **CPU Seconds/Iteration** | Server CPU time, parsed from `SET STATISTICS TIME`. Requires *Collect Time Statistics*. |
| **Actual Seconds/Iteration** | Server-side elapsed time, parsed from `SET STATISTICS TIME`. Requires *Collect Time Statistics*. |
| **Logical Reads/Iteration** | Pages read from disk/cache per iteration, parsed from `SET STATISTICS IO`. Requires *Collect I/O Statistics*. |

---

## Screenshots

The same application, three operating systems:

| Platform | |
| :-- | :-- |
| **Linux — light mode** | ![SqlQueryStress on Linux](images/sqlquerystress_mainwindow_linux.png) |
| **Linux — active benchmark** | ![SqlQueryStress running a benchmark on Linux](images/sqlquerystress_active_benchmark_linux.png) |
| **macOS — dark mode** | ![SqlQueryStress on macOS](images/sqlquerystress_mainwindow_mac_darkmode.png) |
| **Windows — dark mode** | ![SqlQueryStress on Windows](images/sqlquerystress_mainwindow_windows_darkmode.png) |

---

## Requirements

- A desktop OS: Windows, Linux, or macOS.
- Network access from the machine running SqlQueryStress to your SQL Server instance (default port `1433`).
- A SQL Server instance (on-premises, or Azure SQL Database) and credentials that can connect and run your query.
- Elevated permissions (typically) if you intend to use the *Clean Buffers* and *Free Cache* actions, since they run `CHECKPOINT`, `DBCC DROPCLEANBUFFERS`, and `DBCC FREEPROCCACHE`.

You do **not** need the .NET runtime to use the app — the published releases are self-contained.

---

## Project links

- **Source code:** [github.com/TruePadawan/SqlQueryStress.Avalonia](https://github.com/TruePadawan/SqlQueryStress.Avalonia)
- **Releases & downloads:** [github.com/TruePadawan/SqlQueryStress.Avalonia/releases](https://github.com/TruePadawan/SqlQueryStress.Avalonia/releases)
- **Report an issue:** [github.com/TruePadawan/SqlQueryStress.Avalonia/issues](https://github.com/TruePadawan/SqlQueryStress.Avalonia/issues)
- **Original project:** [github.com/ErikEJ/SqlQueryStress](https://github.com/ErikEJ/SqlQueryStress)

---

## License

MIT — the same license as the original SqlQueryStress project.
