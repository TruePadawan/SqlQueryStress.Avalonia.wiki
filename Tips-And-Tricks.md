# Tips and Tricks

Practical recipes for getting trustworthy numbers out of SqlQueryStress.

- [Before you measure](#before-you-measure)
- [Choosing threads and iterations](#choosing-threads-and-iterations)
- [Reading the results](#reading-the-results)
- [Common scenarios](#common-scenarios)
- [Keeping credentials out of settings files](#keeping-credentials-out-of-settings-files)
- [Workflow shortcuts](#workflow-shortcuts)

---

## Before you measure

### Always take a baseline

Run the query with **1 thread** first. That single-threaded number is your reference; every concurrency number is meaningless without it.

### Decide cold or warm, and stay consistent

| Goal | Setup |
| :-- | :-- |
| Worst-case / capacity planning | **Clean Buffers** then **Free Cache** before every run |
| Steady-state production behaviour | Leave the cache alone |
| Plan compile cost | **Free Cache** only |
| Pure data-read cost | **Clean Buffers** only |

Never compare a cold run against a warm one.

### Isolate the machine

Run SqlQueryStress on a different machine than the server if you can, so the client is not competing with the server for CPU, disk, or network. If you must co-locate them, watch the load generator's CPU usage — a saturated client produces client-side timings that describe your client, not your database.

### Watch the console

SqlQueryStress writes provider errors and diagnostics to standard output. When something fails but the UI looks fine, the console has the detail.

---

## Choosing threads and iterations

### The formula

```text
Total executions = Number of Threads × Number of Iterations
```

### Ramp up until it breaks

Threads are cheap to add and the server will absorb them without complaint until it doesn't. A good progression:

```text
1  →  5  →  10  →  25  →  50  →  100  →  200
```

Watch two numbers as you ramp:

- **Throughput** (executions per second) should keep climbing.
- **Client Seconds/Iteration** should stay roughly flat.

When throughput flattens *and* client latency starts climbing, you have found the saturation point. That number is the answer to "how many concurrent users can this server take?"

### Scale iterations, not threads, for stability

To get a tighter average without adding load, increase **Number of Iterations** instead of **Number of Threads**. More iterations on fewer threads reduces variance and keeps the server's concurrency profile unchanged.

### Keep the run long enough to matter

A run that finishes in under two seconds is dominated by connection setup and statistics round trips. Aim for runs that take at least 10–30 seconds. The best way to do that is to increase iterations, not to slow the query down artificially with `WAITFOR`.

### Use delay to pace, threads to pressure

- **Delay = 0, high thread count** → saturation testing. "How hard can I push it?"
- **Delay > 0, fixed thread count** → load testing at a known rate. "Can it sustain 500 requests per second?"

A delay of `1000 / target_rps` seconds per thread with `T` threads gives roughly `target_rps` executions per second.

### Set a command timeout as a safety net

Set **Command Timeout** to something generous but finite (say 300 seconds). A benchmark that hangs is worse than one that fails loudly — and a timeout shows up in the exceptions list where you will notice it.

---

## Reading the results

### The two ratios that matter

**CPU vs Actual** — is the server working or waiting?

```text
CPU ≈ Actual   →  CPU-bound. Optimise the query.
Actual ≫ CPU   →  Waiting on I/O, locks, or the scheduler. Look at storage and concurrency.
```

**Client vs Actual** — is the network or client the problem?

```text
Client ≈ Actual   →  The server is the bottleneck.
Client ≫ Actual   →  Network or client overhead. Check latency and result-set size.
```

### Logical reads are your indexing scoreboard

**Logical Reads/Iteration** is the number to watch when tuning. A query doing 500 reads per execution against a 20-row result is reading far more than it needs. Reducing logical reads usually improves everything else too.

### Compare like with like

Use **File → Save Settings** to capture the exact configuration of a run, and **File → Load Settings** to restore it before the next one. This eliminates the most common source of bad comparisons: a forgotten setting.

### Keep a results log

Export every run to the same CSV file and chart the columns over time. A regression shows up as a trend long before it shows up in a single run.

---

## Common scenarios

### "Is my new index helping?"

1. **Clean Buffers** + **Free Cache**.
2. Run the query with the index **disabled** (`SET STATISTICS IO ON` first, to record the baseline). Export to CSV.
3. Re-enable the index, **Clean Buffers** + **Free Cache** again, re-run, export to the same CSV.
4. Compare **AvgLogicalReads** and **AvgActualSeconds**.

The logical-reads column is the most reliable signal here — an index that is not used changes nothing, while one that is used changes the read count dramatically.

### "How many concurrent users can this handle?"

1. Establish the single-threaded baseline.
2. Ramp the thread count, keeping the run long enough to be meaningful at each step.
3. Find the point where throughput stops increasing.
4. That thread count, at the observed per-execution duration, is roughly your answer. Do the arithmetic against your application's real request rate.

### "Is the query regressing between releases?"

1. Point both versions at the same restored snapshot of the data.
2. Run the same settings file against each.
3. Export both to the same CSV and compare the averages.

### "Why is my query slow under load but fast on its own?"

Run it with 1 thread, then with 10. If latency explodes with concurrency, look at:
- blocking locks and lock escalation,
- memory grants and `MAXDOP` (a `MAXDOP 1` plan behaves very differently under concurrency),
- parameter sniffing — the plan chosen for the first value may be wrong for the rest,
- tempdb contention.

This is exactly the kind of problem [parameter substitution](Parameter-Substitution) exposes, because varying the parameter values forces the plan to be re-evaluated.

### "Is my result set too big to transfer?"

Run once with **Force Client Retrieval of Data** off and once with it on. A large gap between **Client Seconds** and **Actual Seconds** in the "on" case means the network transfer dominates — and that is a very common finding in production.

---

## Keeping credentials out of settings files

**File → Save Settings** writes the password in plain text. If you need to share or commit a settings file:

- Save the settings, then open the JSON in an editor and delete the password fields before committing.
- Or use **Integrated Authentication** on Windows and leave the password empty.
- Or use a dedicated, low-privilege benchmark login rather than a domain admin account.
- Keep settings files out of version control, or use `.gitignore` for `*Settings.json`.

---

## Workflow shortcuts

- **Save Settings / Load Settings** for repeatable configurations.
- **Copy the query into the editor, not a file** — the editor is the only place the app reads the query from.
- **Use the console output** for errors the UI swallows.
- **Cancel early** if a run is obviously misconfigured — the partial result still exports, and it saves time.
- **Export to Clipboard** for a quick paste into an issue or a chat with your team.
- **Reopen the Database dialog and press Test Connection** whenever the server moves or the network changes.
- **Keep the app open between runs.** The connection pool is primed on startup, so the first run of a session carries a little extra cost.

---

## Next steps

- [Troubleshooting](Troubleshooting) — when something does not work.
- [Options](Options) — the full list of switches.
- [Running a Benchmark](Running-A-Benchmark) — the full run workflow.
