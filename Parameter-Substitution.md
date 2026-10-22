# Parameter Substitution

Parameter substitution lets a benchmark execute your query against **varied real data** instead of the same constant a thousand times. You supply a second query that returns a data set; SqlQueryStress maps its columns onto the parameters of your query under test and rotates through the rows.

- [The concept](#the-concept)
- [The Parameter Substitution window](#the-parameter-substitution-window)
- [Step-by-step](#step-by-step)
- [How the values are bound](#how-the-values-are-bound)
- [Supported data types](#supported-data-types)
- [Tips](#tips)
- [Troubleshooting](#troubleshooting)

---

## The concept

Suppose your query under test is:

```sql
SELECT
    o.OrderID,
    o.TotalAmount,
    c.Name
FROM dbo.Orders AS o
JOIN dbo.Customers AS c ON c.CustomerID = o.CustomerID
WHERE o.CustomerID = @CustomerID;
```

Without parameter substitution, every one of your iterations runs with the same `@CustomerID` — the plan cache stays hot, the same index seek is repeated, and the result tells you little about real workloads.

With parameter substitution, you write a second query:

```sql
SELECT CustomerID FROM dbo.HeavyCustomers ORDER BY NEWID();
```

SqlQueryStress fetches that result set, binds `@CustomerID` to the `CustomerID` column, and cycles through the rows across all workers. Now each iteration hits a different customer, which exercises different index paths and different data distributions.

![Parameter Substitution window](images/sqlquerystress_param_substituion_window_linux_darkmode.png)

The original Windows application for comparison:

![Original SqlQueryStress parameter substitution window](images/original_sqlquerystress_parameter_sub_window_windows.png)

---

## The Parameter Substitution window

Open it from the **Parameter Substitution** button in the main window's right-hand panel.

It has three parts:

| Part | What it is |
| :-- | :-- |
| **Parameter Query** | A T-SQL editor for the query that produces your data set. |
| **Get Columns** / **Database** | Buttons to fetch the schema of the parameter query, and to open the connection dialog for the parameter server. |
| **Parameter Mappings** | A table with one row per detected parameter: **Parameter**, **Datatype**, and a **Column** dropdown. |

---

## Step-by-step

### 1. Write your query under test first

Parameter names are read from the **main** query in the editor, not from the parameter query. Set up the main query before opening this window.

### 2. Open Parameter Substitution and write the parameter query

```sql
SELECT
    CustomerID,
    OrderDate
FROM dbo.HeavyCustomers;
```

The parameter query can return any number of rows and any number of columns. You only need the columns you intend to map.

### 3. Choose which connection to use

Click **Database** to open the Database Select dialog and configure the **Parameterization Settings** column.

- Tick **Share Connection Settings** to reuse your main workload connection — usually what you want.
- Untick it to use a separate server, database, or set of credentials. The whole right-hand column becomes editable.

### 4. Press **Get Columns**

SqlQueryStress executes your parameter query with `CommandBehavior.SchemaOnly`, so it reads the schema **without** fetching any rows, and lists every column it returns in the **Column** dropdowns.

> **Get Columns is cheap.** It only reads metadata. The rows themselves are not downloaded until you press **Go**.

### 5. Map each parameter to a column

For every row in the **Parameter Mappings** table, pick the source column in the **Column** dropdown.

- The **Parameter** column is read-only and shows the detected parameter name.
- The **Datatype** column fills in automatically with the SQL type of the column you selected, for example `int` or `nvarchar(50)`.
- Selecting the blank entry at the top of the list clears the mapping and the datatype.

The dropdown includes an empty entry specifically so you can clear a mapping you no longer want. **A parameter with no mapped column is not substituted** — it stays unbound and the server will reject the command.

### 6. Press **OK**

Your mappings are stored with the rest of your session configuration and can be saved to a settings file (see [Exporting Results](Exporting-Results) for the sibling save/load commands, or the **File → Save Settings** entry in the main menu).

---

## How the values are bound

At the start of each run:

1. SqlQueryStress opens a connection to the parameter server and executes the parameter query **once**.
2. The full result set is read into memory as an array of rows.
3. One `SqlParameter` is created per mapped column, with the detected `SqlDbType`, size, precision, and scale applied.
4. Each worker gets its own **clone** of those parameters, so concurrent workers never share state.
5. Before each execution, a worker atomically claims the next row:

```text
row 0 → thread 1
row 1 → thread 2
row 2 → thread 3
row 3 → thread 4   (wraps when there are fewer rows than threads)
row 0 → thread 1   (next iteration)
```

Rows are distributed **round-robin across all workers**, not per worker. With 4 threads and 10 rows, thread 1 sees rows 0, 4, 8; thread 2 sees rows 1, 5, 9; and so on.

If the parameter query returns **no rows**, the run is aborted with *"The parameter query returned no rows"*.

### NULL handling

`NULL` values in the source columns are bound as `DBNull.Value`, which SQL Server treats as a genuine `NULL` — not as the string `"NULL"`.

---

## Supported data types

The datatype detected by **Get Columns** is mapped onto a `SqlParameter.SqlDbType`:

| Detected type | Bound as |
| :-- | :-- |
| `int`, `bigint`, `smallint`, `tinyint`, `bit` | `Int`, `BigInt`, `SmallInt`, `TinyInt`, `Bit` |
| `decimal(p,s)`, `numeric(p,s)` | `Decimal` with the detected precision and scale |
| `float`, `real` | `Float`, `Real` |
| `money`, `smallmoney` | `Money`, `SmallMoney` |
| `varchar(n)`, `char(n)`, `varbinary(n)`, `binary(n)` | The matching type with the detected size |
| `nvarchar(n)`, `nchar(n)` | `NVarChar`, `NChar` with the detected size (`max` becomes `-1`) |
| `datetime`, `datetime2`, `date`, `time` | `DateTime`, `DateTime2`, `Date`, `Time` |
| `uniqueidentifier` | `UniqueIdentifier` |
| `xml` | `Xml` |

A type that is not in this list is still bound — it simply falls back to letting the provider infer the type from the value.

---

## Tips

- **Keep the parameter query cheap.** It runs once per benchmark, but a `ORDER BY NEWID()` over a large table is slow and unnecessary. `SELECT TOP (1000) ... FROM dbo.Customers` is usually plenty.
- **Return only the columns you need.** Every extra column is read into memory for every row.
- **Make the data set larger than the thread count.** With fewer rows than threads, several workers execute the same value simultaneously, which is the opposite of what you want.
- **Include the data volume you care about.** Parameter substitution varies the *values*, not the *shape* of the query. If you want to test an index, make sure the mapped column is the one your index is on.
- **Use a different connection for big reference data.** Untick **Share Connection Settings** and point the parameter server at a replica, so the load generator is not reading from the server under test.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| **Parameter Mappings table is empty** | The main query contains no detectable parameters, or the parameter query is blank | Write the query under test first; confirm parameters are prefixed with `@` and preceded by `=`, `,`, whitespace, or `(` |
| **Get Columns returns nothing** | The parameter query failed, or the connection is wrong | Check the console output; press **Test Connection** in the Database dialog |
| *"The parameter query did not return the mapped column 'X' for parameter '@Y'"* | The mapping refers to a column the query no longer returns | Press **Get Columns** again and re-select the column |
| *"The parameter query returned no rows"* | The query succeeded but matched nothing | Make sure the query returns at least one row, or loosen the predicate |
| *"The parameter collection does not match the configured mappings"* | The mappings changed between runs | Reopen **Parameter Substitution**, press **Get Columns**, and re-save the mappings |
| The server reports *"Must declare the scalar variable '@X'"* | A parameter was detected but never mapped | Map it in the **Column** dropdown, or remove it from the query |
| Every iteration uses the same value | The parameter query returns a single row | Return more rows |
| Results are slower than production | The parameter query is causing plan churn or blocking | Simplify the parameter query and confirm it uses an index |

---

## Next steps

- [Writing Queries](Writing-Queries) — how parameters are detected in your query.
- [Running a Benchmark](Running-A-Benchmark) — running with substitution enabled.
- [Troubleshooting](Troubleshooting) — general problems.
