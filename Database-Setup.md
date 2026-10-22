# Database Setup

SqlQueryStress talks to Microsoft SQL Server through `Microsoft.Data.SqlClient`. This page covers the **Database Select** dialog, every field in it, and how to get a server to point it at.

- [Opening the dialog](#opening-the-dialog)
- [Main Load Settings](#main-load-settings)
- [Parameterization Settings](#parameterization-settings)
- [Connection options](#connection-options)
- [Running SQL Server with Docker](#running-sql-server-with-docker)
- [Azure SQL Database](#azure-sql-database)
- [Troubleshooting connections](#troubleshooting-connections)

---

## Opening the dialog

Click the **Database** button in the right-hand panel of the main window. The dialog is split into two columns: **Main Load Settings** on the left, **Parameterization Settings** on the right.

![Database Select dialog](images/sqlquerystress_database_window_linux_darkmode.png)

The original Windows application for comparison:

![Original SqlQueryStress database window](images/original_sqlquerystress_database_window_windows.png)

Use **Test Connection** on either side to validate a set of credentials without leaving the dialog. Press **OK** to apply and close, **Cancel** to discard.

---

## Main Load Settings

These are the credentials used for the query under test - the workload itself.

### Server

Type the instance you want to hit. All of these work:

| Value | Resolves to |
| :-- | :-- |
| `localhost` | The local machine, default instance, default port |
| `localhost,1433` | The local machine, explicit port - use this for Docker |
| `(local)` | The local machine, default instance |
| `SERVER01` | A named instance on the local machine or via DNS |
| `myserver.database.windows.net` | An Azure SQL Database logical server |
| `tcp:myserver.database.windows.net,1433` | Forced TCP, avoiding the UDP probe for a faster failover |

For a **Docker** container, map the port on the host and connect to `localhost,1433` - see [Running SQL Server with Docker](#running-sql-server-with-docker).

### Authentication

| Option | Notes |
| :-- | :-- |
| **Integrated Authentication** | Uses your current Windows account. Windows only - the option is hidden on Linux and macOS. Fastest and safest on a domain-joined workstation. |
| **SQL Server Authentication** | Username and password. Works everywhere. This is what a Docker `sa` login uses. |
| **Azure Active Directory - Universal with MFA** | Interactive Entra ID sign-in. Requires the `Login` field to hold your Entra ID username; a password prompt appears when the connection is made. |

### Login and Password

Used for **SQL Server Authentication** and as the username for **Azure AD**. Passwords are masked in the UI.

> **Heads up:** the password is held in memory for the life of the session and is written verbatim into a saved settings file if you use **File → Save Settings**. See [Tips and Tricks](Tips-And-Tricks#keeping-credentials-out-of-settings-files).

### Default Database

A dropdown listing every online database on the server:

```sql
SELECT databases.name
FROM sys.databases
WHERE databases.state = 0
ORDER BY databases.name ASC
```

The **auto-refresh** checkbox (ticked by default) reloads the list every time you open the dropdown. Untick it if you are on a slow link and the list is already correct.

Leave the database empty to connect to the server's default database. If the currently selected database has become unavailable, SqlQueryStress retries the list against the server itself rather than failing outright.

### Application Intent

Tick **Application Intent** and choose **ReadWrite** (default) or **ReadOnly**. This sets `ApplicationIntent` on the connection string, which Azure SQL Database and Always On availability groups use for routing.

### Encrypt

Choose one of:

| Option | Connection string effect |
| :-- | :-- |
| **Optional** | `Encrypt=Optional` - encrypt if the server supports it, otherwise fall back to plaintext |
| **False** | `Encrypt=False` - never encrypt |
| **True** | `Encrypt=Mandatory` - always encrypt, fail if the server cannot |
| **Strict** | `Encrypt=Strict` - TLS 1.2+ only |

### Trust Server Certificate

Tick this to skip server certificate validation. You will normally need it for self-signed certificates, including the default certificate baked into the SQL Server container image.

### Additional Parameters

Free-form text appended verbatim to the connection string. Use it for anything the dialog does not expose:

```text
MultiSubnetFailover=True;Connect Retry Count=3;Connect Retry Interval=5
```

### Test Connection

Opens a connection with the settings currently in the dialog, using the **Connection Timeout** from [Options](Options). On failure, check the application console output for the underlying provider error.

---

## Parameterization Settings

These are the credentials used to fetch the *parameter* rows for [Parameter Substitution](Parameter-Substitution). They are entirely separate from the main settings, so you can, for example, read a large reference table from a reporting replica while hammering production.

### Share Connection Settings

Tick this box and the parameter server uses the **Main Load Settings** verbatim. The entire right-hand column becomes read-only and its **Test Connection** button is disabled.

Leave it unticked to configure an independent connection - useful when the parameter data lives on a different server, in a different database, or under different credentials.

---

## Connection options

| Field | Notes |
| :-- | :-- |
| **Server** | Host name, instance name, or IP of the SQL Server. Use `localhost,1433` for a Docker container with the port mapped. |
| **Authentication** | `Integrated Authentication`, `SQL Server Authentication`, or `Azure Active Directory - Universal with MFA`. |
| **Login** | The SQL login name, or the Entra ID username for MFA sign-in. |
| **Password** | The password for the SQL login. Masked in the UI. |
| **Default Database** | The database the benchmark runs against. |
| **Application Intent** | `ReadWrite` or `ReadOnly`. Only meaningful for Azure SQL and Always On AGs. |
| **Encrypt** | `Optional`, `False`, `True`, or `Strict`. See [Encrypt](#encrypt) above. |
| **Trust Server Certificate** | Skips server certificate validation. Required for self-signed certificates. |
| **Additional Parameters** | Raw connection-string fragments appended to the generated string. |
| **`localhost,1433` (Docker)** | If running SQL Server in a Docker container, map the port to 1433 and use SQL Authentication. |

---

## Running SQL Server with Docker

If you don't have a local instance, you can spin one up quickly.

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

Then connect with Server: `localhost,1433`, Authentication: **SQL Server Authentication**, and the SA credentials that you provided. Make sure to use a strong password that meets SQL Server's requirements.

Notes:

- The image is roughly 1.5 GB, so the first pull takes a while.
- SQL Server needs about **2 GB of RAM**. If the container exits immediately, Docker probably ran out of memory - check `docker logs <container>`.
- The container's data lives in an anonymous volume. Add `-v sqldata:/var/opt/mssql` to keep it across restarts.
- Start it again later with `docker start <container>`.

---

## Azure SQL Database

1. Set **Server** to the logical server name, for example `myserver.database.windows.net`.
2. Choose **Azure Active Directory - Universal with MFA** and put your Entra ID username in **Login**.
3. Leave the password blank - the sign-in prompt appears when the connection opens.
4. Pick the database from **Default Database**.
5. Tick **Trust Server Certificate** if your organisation uses a proxy that terminates TLS with a certificate the machine does not trust.

If you prefer a service principal instead of an interactive sign-in, use **SQL Server Authentication** and put the client ID as the login and the client secret as the password, then add `Authentication=ActiveDirectoryServicePrincipal` to **Additional Parameters**.

---

## Troubleshooting connections

| Symptom | Likely cause | Fix |
| :-- | :-- | :-- |
| `Login failed for user` | Wrong credentials, or the login is disabled | Re-check **Login**/**Password**; verify the login is enabled with `SELECT name, is_disabled FROM sys.sql_logins` |
| `Cannot open database` | The database does not exist on that server, or you cannot see it | Clear **Default Database** and pick it again from the list |
| `A network-related or instance-specific error` | Wrong server name or port, or the instance is not listening | Try `localhost,1433`; confirm the container/instance is running |
| `certificate chain was issued by an authority that is not trusted` | Self-signed certificate | Tick **Trust Server Certificate**, or set **Encrypt** to `Optional` |
| `Login failed for user 'sa'` on Docker | The `MSSQL_SA_PASSWORD` used at first start does not match, or the container was created with an older password | Recreate the container with the password you intend to use - the SA password is fixed at container creation |
| The database dropdown is empty | Insufficient permissions, or the connection itself failed | Fix the connection first, then reopen the dropdown |
| Timeouts on a slow link | Default connection timeout is 15 seconds | Raise **Connection Timeout** in [Options](Options) |
| Azure AD prompt does not appear | Non-interactive session | Use a service principal, or run the app from a normal desktop session |

---

## Next steps

- [Quick Start](Quick-Start) - run your first benchmark.
- [Parameter Substitution](Parameter-Substitution) - use the second connection to feed real data into your query.
- [Options](Options) - tune pooling, timeouts, and statistics collection.
