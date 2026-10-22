# Troubleshooting

Symptoms, likely causes, and fixes.

- [The app will not start](#the-app-will-not-start)
- [Connection problems](#connection-problems)
- [The benchmark will not start](#the-benchmark-will-not-start)
- [Every iteration fails](#every-iteration-fails)
- [The benchmark hangs](#the-benchmark-hangs)
- [Results look wrong](#results-look-wrong)
- [Performance and UI issues](#performance-and-ui-issues)
- [Getting more detail](#getting-more-detail)

---

## The app will not start

### macOS: "App is damaged and can't be opened"

macOS Gatekeeper rejects browser downloads of unsigned applications. Do **not** download the zip in a browser — use the [one-line installer](Installation#option-1--one-line-terminal-installer-recommended) or the [Homebrew cask](Installation#option-2--homebrew-cask).

If you already have the app on disk, clear the quarantine flag:

```bash
xattr -cr /Applications/SqlQueryStress.app
open /Applications/SqlQueryStress.app
```

### Windows: "Windows protected your PC"

The build is not code-signed. Choose **More info → Run anyway**.

### Linux: "Permission denied"

The downloaded file is not executable:

```bash
chmod +x SqlQueryStress.Desktop
```

### Linux: the binary will not start

Usually a glibc mismatch. Use the `.deb`, `.rpm`, or `.pkg.tar.zst` package for your distribution, or build from source — see [Installation](Installation).

### The window opens but is blank or renders oddly

The app uses Skia for rendering. On a minimal Linux installation you may need the graphics dependencies:

```bash
sudo apt install libfontconfig1 libice6 libsm6 libx11-6 libxext6
```

---

## Connection problems

| Message | Cause | Fix |
| :-- | :-- | :-- |
| *"Set valid database connection information before starting a load test."* | The connection details are missing or incomplete | Open **Database** and press **Test Connection** |
| *"Set valid database connection information before running this operation."* | Same, for **Clean Buffers** / **Free Cache** | As above |
| `Login failed for user '…'` | Wrong credentials, or the login is disabled | Re-check **Login** and **Password**; query `sys.sql_logins` to confirm the login is enabled |
| `Cannot open database '…'` | The database does not exist, is offline, or is not visible to your login | Clear **Default Database** and pick it again |
| `A network-related or instance-specific error occurred` | Wrong server or port, instance down, or firewall | Try `localhost,1433`; confirm the instance is running and reachable |
| `certificate chain was issued by an authority that is not trusted` | Self-signed or proxy certificate | Tick **Trust Server Certificate**, or set **Encrypt** to `Optional` |
| `The certificate chain was built using a trust root that is not available` | Strict encryption with an untrusted root | Use **Encrypt** = `Optional` or `True` |
| `Login failed for user 'sa'` on a Docker container | The SA password used at container creation differs from the one you are typing | Recreate the container with the password you intend to use — SA's password is fixed at creation |
| The **Default Database** dropdown is empty | The connection failed, or the login cannot see any databases | Fix the connection first; the list is populated from `sys.databases` |
| The MFA prompt never appears | Non-interactive session, or the session is not Entra ID | Use a service principal, or run the app from a normal desktop session |
| The connection times out | Slow link or unreachable host | Raise **Connection Timeout** in [Options](Options); check connectivity with `Test-NetConnection <host> -Port 1433` |

### Integrated Authentication is missing from the dropdown

That is expected. Integrated authentication is only available on **Windows**, and the option is hidden on Linux and macOS.

---

## The benchmark will not start

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| Nothing happens when you press **Go** | The query editor is empty | Type a query. The editor must contain at least one non-whitespace character |
| *"Run a load test before exporting a benchmark."* | You have not run anything yet | Press **Go** first |
| The **Go** button does nothing | A run is already in progress | Press **Cancel** and wait for the panel to settle |
| The connection is valid but the run aborts immediately | The parameter query failed | See [Parameter Substitution troubleshooting](Parameter-Substitution#troubleshooting) |

---

## Every iteration fails

Open the **Exceptions** window with the **`...`** button next to **Total Exceptions**.

| Exception | Cause | Fix |
| :-- | :-- | :-- |
| `Must declare the scalar variable '@X'` | A parameter was detected but never mapped | Map it in [Parameter Substitution](Parameter-Substitution), or remove it from the query |
| `The parameter query did not return the mapped column 'X'` | The mapping is stale | Press **Get Columns** again and re-select the column |
| `The parameter query returned no rows` | The parameter query matched nothing | Loosen the predicate so it returns at least one row |
| `Timeout expired` | The query exceeded the **Command Timeout** | Raise it, or optimise the query |
| `Login failed for user` | Credentials changed mid-session | Re-enter them in the **Database** dialog |
| `Invalid object name 'dbo.Something'` | The query references a table that does not exist in the selected database | Check the **Default Database** selection |
| `The type initializer for '…' threw an exception` | A data type mismatch in the parameter mapping | Re-run **Get Columns** so the datatype is re-detected |

### Exceptions are grouped

The exceptions list groups identical messages and shows a **Count**. One row with a count of 500 means the same error happened 500 times — fix the cause once.

---

## The benchmark hangs

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| **Active Threads** never reaches 0 | A query is stuck on the server | Press **Cancel**; the partial results are still exportable. Set a **Command Timeout** to prevent this |
| **Active Threads** drops but the progress bar stalls | Workers are sleeping in the delay | Reduce **Delay between queries** or wait for the run to finish |
| The run never starts | The parameter query is taking a very long time | Simplify the parameter query — it runs once, before the workers start, but it runs to completion |

---

## Results look wrong

### Metrics show `0.000` or `---`

The corresponding option was off. Enable **Collect I/O Statistics** for logical reads and **Collect Time Statistics** for CPU and actual seconds in [Options](Options), then re-run.

### Logical reads are zero but the query reads data

*Collect I/O Statistics* was off for that run. Note that the option applies per run, not per session — turning it on in the dialog does not change a benchmark that is already running.

### Client seconds are suspiciously low

**Force Client Retrieval of Data** is off, so result rows are never transferred to your machine. Turn it on if you want to measure the full round trip.

### The numbers change every run

Almost always the cache state or the data changed between runs. Use **Clean Buffers** and **Free Cache** consistently, and benchmark against a quiet or restored copy of the data.

### The elapsed time looks too short

Statistics collection adds two round trips per iteration. With very fast queries and very high iteration counts, that overhead becomes a meaningful fraction of the run. Turn off the statistics options you do not need, or accept the overhead and compare consistently.

### Progress bar and iterations completed disagree

The progress bar is driven by completed iterations and is clamped to `threads × iterations`. If you cancelled the run, both will simply stop short of the total — this is expected.

---

## Performance and UI issues

### The UI stutters during a heavy run

Telemetry updates are throttled to roughly ten per second and dispatched at background priority, so the interface stays responsive even at 20+ threads and 10,000+ iterations. If you still see stutter:

- Turn off one or both statistics options — each one adds two round trips per iteration.
- Reduce the iteration count.
- Make sure the machine running SqlQueryStress is not CPU-saturated.

### The app uses a lot of memory during a run

Every iteration's output is retained so that the averages can be recomputed and the result exported. A run with a very large total execution count therefore holds a large number of output records. Reduce **Number of Iterations** if memory is constrained.

### The parameter query result is huge

The entire parameter result set is loaded into memory before the run starts. Restrict the parameter query with `TOP (n)` or a `WHERE` clause.

---

## Getting more detail

### Console output

SqlQueryStress writes diagnostics to standard output — connection failures, provider exceptions, and export errors. Run the app from a terminal to see them:

```bash
# Linux / macOS
./SqlQueryStress.Desktop

# Windows
.\SqlQueryStress.Desktop.exe
```

### The About dialog

**Help → About** shows the application version, which is worth including in a bug report.

### Reporting a bug

Open an issue at [github.com/TruePadawan/SqlQueryStress.Avalonia/issues](https://github.com/TruePadawan/SqlQueryStress.Avalonia/issues) and include:

- the version from **Help → About**,
- your operating system,
- the SQL Server version and edition,
- the query, thread count, iteration count, and delay you used,
- which options were enabled,
- the exact error text from the console output,
- and, if relevant, the exported CSV or text result.

> **Redact your password.** The exported results do not contain credentials, but a screenshot of the **Database** dialog will.

---

## Next steps

- [Options](Options) — the switches most likely to affect the behaviour you are seeing.
- [Running a Benchmark](Running-A-Benchmark) — the full workflow.
- [Tips and Tricks](Tips-And-Tricks) — how to avoid the problems above.
