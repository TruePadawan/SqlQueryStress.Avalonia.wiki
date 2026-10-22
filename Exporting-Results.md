# Exporting Results

Once a benchmark finishes, you can save it in three ways from **File → Save Benchmark**:

| Menu item | Result |
| :-- | :-- |
| **To CSV** | A row per run, for spreadsheets and charts |
| **To Text** | A readable summary block, for reports and tickets |
| **To Clipboard** | The same text block, pasted wherever you like |

> You must run a benchmark first. Choosing an export before any run has completed shows the message *"Run a load test before exporting a benchmark."*

---

## To CSV

The **To CSV** export opens a save dialog defaulting to `SqlQueryStressBenchmark.csv`.

The first export to a new file writes a header row:

```csv
TestId,TestStartTime,ElapsedTime,Iterations,Threads,Delay,CompletedIterations,AvgCPUSeconds,AvgActualSeconds,AvgClientSeconds,AvgLogicalReads
```

Each subsequent run appends one row:

```csv
TestId,TestStartTime,ElapsedTime,Iterations,Threads,Delay,CompletedIterations,AvgCPUSeconds,AvgActualSeconds,AvgClientSeconds,AvgLogicalReads
3f2a...-...,10/22/2026 14:31:05,00:00:12.5000,100,10,0,1000,0.0123,0.0456,0.0521,318.4
```

### Field reference

| Column | Meaning |
| :-- | :-- |
| `TestId` | A GUID identifying the run |
| `TestStartTime` | When the run started, in your system's locale format |
| `ElapsedTime` | Wall-clock duration of the run, formatted as `hh:mm:ss.ffff` |
| `Iterations` | The **Number of Iterations** you configured (per thread) |
| `Threads` | The **Number of Threads** you configured |
| `Delay` | The **Delay between queries** in milliseconds |
| `CompletedIterations` | Executions that actually finished - lower than `Iterations × Threads` if you cancelled |
| `AvgCPUSeconds` | Average server CPU time per iteration |
| `AvgActualSeconds` | Average server-side elapsed time per iteration |
| `AvgClientSeconds` | Average client-side time per iteration |
| `AvgLogicalReads` | Average pages read per iteration |

### Missing values

Any metric that could not be collected is written as `---` - for example `AvgCPUSeconds` when *Collect Time Statistics* was off, or `AvgLogicalReads` when *Collect I/O Statistics* was off. This is deliberate: it distinguishes "not measured" from "measured as zero".

### Appending

CSV exports **append** to the target file. Export every run to the same file and you get one long table - ideal for charting throughput and latency over time.

The header is only written when the file is new. Delete the file (or choose a new one) if you want a fresh table.

> **Encoding:** UTF-8 without a byte-order mark, with a trailing newline after each row. Excel on Windows may need an import step (Data → From Text/CSV) to pick the columns up correctly, because the date column uses your locale rather than ISO 8601.

### Calculating throughput from the CSV

`CompletedIterations ÷ ElapsedTime` gives you executions per second.

---

## To Text

The **To Text** export opens a save dialog defaulting to `SqlQueryStressBenchmark.txt` and writes:

```text
Test ID: 3f2a7c1e-9d84-4f0b-9a2e-5c7b1d3f8a64
Test TimeStamp: 10/22/2026 14:31:05
Elapsed Time: 00:00:12.5000
Number of Iterations: 100
Number of Threads: 10
Delay Between Queries (ms): 0
CPU Seconds/Iteration (Avg): 0.0123
Actual Seconds/Iteration (Avg): 0.0456
Iterations Completed: 1000
Client Seconds/Iteration (Avg): 0.0521
Logical Reads/Iteration (Avg): 318.4000
```

Like the CSV export, text exports **append** to the target file, so exporting several runs produces several blocks in one file.

Values are formatted to four decimal places; unavailable metrics appear as `---`.

---

## To Clipboard

**To Clipboard** puts the same text block on your system clipboard. Nothing is written to disk.

This is the quickest way to paste a result into a pull request, a chat message, or a bug report.

> If the clipboard is not available in your environment, the app reports *"The clipboard is not available."* - use **To Text** instead.

---

## Saving your configuration

Benchmark results are one thing; the *setup* that produced them is another. Use the separate commands in the **File** menu:

| Menu item | What it does |
| :-- | :-- |
| **File → Save Settings** | Writes a JSON file (default name `SqlQueryStressSettings.json`) containing the query, iterations, threads, delay, both connection configurations, the parameter query and its mappings, and every option. |
| **File → Load Settings** | Reads such a file back and restores the whole configuration, so you can reproduce a run exactly. |

The JSON is human-readable and can be committed alongside your code, shared with a colleague, or checked into a repository as a reproducible benchmark definition.

> **Credentials are stored in plain text** in the settings file. See [Tips and Tricks](Tips-And-Tricks#keeping-credentials-out-of-settings-files) for how to handle that safely.

---

## Troubleshooting exports

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| *"Run a load test before exporting a benchmark."* | No run has completed yet | Press **Go** and let the benchmark finish (or cancel it - partial results are still exportable) |
| *"Error While Saving Benchmark: make sure you have write privileges to '…'"* | The target path is not writable | Pick a different folder, e.g. your Documents directory |
| The CSV has one row and no header | The file already existed when you exported | Delete the file and export again |
| Metrics show `---` | The corresponding option was off | Enable *Collect Time Statistics* / *Collect I/O Statistics* in [Options](Options) and re-run |
| The CSV looks wrong in Excel | Locale-formatted date, UTF-8 without BOM | Import via Data → From Text/CSV, or open with LibreOffice |
| The text export appended to an old file | Text exports append, like CSV | Delete the file first if you want a single run |

---

## Next steps

- [Results and Telemetry](Results-And-Telemetry) - what the numbers mean.
- [Tips and Tricks](Tips-And-Tricks) - recipes for comparing runs over time.
- [Troubleshooting](Troubleshooting) - general problems.
