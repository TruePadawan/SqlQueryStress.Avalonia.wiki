# Installation

SqlQueryStress ships as self-contained builds, so you do **not** need to install the .NET runtime. Grab the package for your platform from the [Releases page](https://github.com/TruePadawan/SqlQueryStress.Avalonia/releases) and run it.

- [Windows](#windows)
- [Linux](#linux)
- [macOS](#macos)
- [Building from source](#building-from-source)

---

## Windows

1. Go to the [Releases page](https://github.com/TruePadawan/SqlQueryStress.Avalonia/releases) and download the `SqlQueryStress-<version>.zip` asset (`win-x64`).
2. Extract the zip to a folder of your choice — for example `C:\Tools\SqlQueryStress`.
3. Double-click `SqlQueryStress.Desktop.exe`.

> **SmartScreen / antivirus.** Because the project is open source and not code-signed, Windows may show a "Windows protected your PC" warning. Choose **More info → Run anyway**.

There is no installer and nothing is written to the registry — the app is entirely portable. Delete the folder to uninstall.

---

## Linux

The release workflow publishes three Linux packages, all built for `x86_64`:

| Package | Install command |
| :-- | :-- |
| `sqlquerystress_<version>_amd64.deb` (Debian/Ubuntu) | `sudo apt install ./sqlquerystress_<version>_amd64.deb` |
| `sqlquerystress-<version>.x86_64.rpm` (Fedora/RHEL/openSUSE) | `sudo dnf install ./sqlquerystress-<version>.x86_64.rpm` |
| `sqlquerystress-<version>.pkg.tar.zst` (Arch) | `sudo pacman -U ./sqlquerystress-<version>.pkg.tar.zst` |

Install from a downloaded file:

```bash
# Debian / Ubuntu
sudo apt install ./sqlquerystress_0.1.0_amd64.deb

# Fedora / RHEL
sudo dnf install ./sqlquerystress-0.1.0.x86_64.rpm

# Arch
sudo pacman -U ./sqlquerystress-0.1.0.pkg.tar.zst
```

The packages install a `sqlquerystress` launcher into `/usr/bin`, plus a desktop entry and icon, so the app shows up in your application menu. You can also run the binary directly:

```bash
/usr/lib/sqlquerystress/SqlQueryStress.Desktop
```

If your distribution has an older glibc than the build machine, run it from the extracted archive instead of the native package.

---

## macOS

> **Important:** do not download the `.zip` from the Releases page in a browser. Because the app is not notarized with a paid Apple Developer ID, macOS Gatekeeper flags browser downloads with an *"App is damaged and can't be opened"* error. Use one of the two options below and the app will launch cleanly.

### Option 1 — One-line terminal installer (recommended)

The script detects your Mac architecture (Apple Silicon, Intel, or MacBook Neo), downloads the right build, installs `SqlQueryStress.app` into `/Applications`, clears the Gatekeeper quarantine flag, and launches the app.

```bash
curl -fsSL https://raw.githubusercontent.com/TruePadawan/SqlQueryStress.Avalonia/master/scripts/install_mac.sh | bash
```

### Option 2 — Homebrew Cask

```bash
# 1. Tap this repository
brew tap truepadawan/sqlquerystress https://github.com/TruePadawan/SqlQueryStress.Avalonia

# 2. Trust the third-party tap (if prompted by your Homebrew version)
brew trust truepadawan/sqlquerystress.avalonia

# 3. Install SqlQueryStress
brew install --cask sqlquerystress
```

The cask is kept up to date automatically by the release workflow — every tagged release rewrites `Casks/sqlquerystress.rb` with the new version and checksums.

### Already downloaded the zip manually?

Move `SqlQueryStress.app` into `/Applications`, then clear the quarantine attribute:

```bash
xattr -cr /Applications/SqlQueryStress.app
open /Applications/SqlQueryStress.app
```

---

## Building from source

You only need this if you want to modify the app or build an unreleased version.

### Prerequisites

- [.NET SDK 10.0](https://dotnet.microsoft.com/download) or later (the projects target `net10.0`).
- Git.
- A C# IDE if you want a graphical experience (Rider, Visual Studio, VS Code).

### Build and run

```bash
# Clone the repository
git clone https://github.com/TruePadawan/SqlQueryStress.Avalonia.git
cd SqlQueryStress.Avalonia

# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run the desktop application
dotnet run --project SqlQueryStress.Desktop
```

### Run the tests

The test suite uses **xUnit** and **FluentAssertions**. The unit tests exercise the load engine, workers, parameter server, and export formatting with mocks — they do **not** require a live SQL Server instance.

```bash
dotnet test
```

### Publish a self-contained build

```bash
# Windows
dotnet publish ./SqlQueryStress.Desktop/SqlQueryStress.Desktop.csproj \
  -c Release --self-contained true -r win-x64 \
  -o ./out/win-x64 /p:PublishSingleFile=true

# Linux
dotnet publish ./SqlQueryStress.Desktop/SqlQueryStress.Desktop.csproj \
  -c Release --self-contained true -r linux-x64 \
  -o ./out/linux-x64 /p:PublishSingleFile=true

# macOS (Apple Silicon)
dotnet publish ./SqlQueryStress.Desktop/SqlQueryStress.Desktop.csproj \
  -c Release --self-contained true -r osx-arm64 \
  -o ./out/osx-arm64 /p:PublishTrimmed=false
```

For macOS, publish into `SqlQueryStress.app/Contents/MacOS` and rename the apphost to `SqlQueryStress` so it matches `CFBundleExecutable` in `Info.plist` — the repository's `scripts/deploy_mac.sh` does this for you.

---

## Verify the installation

1. Launch SqlQueryStress. The main window shows a syntax-highlighted SQL editor on the left and the control/telemetry panel on the right.
2. Open **Help → About**. You should see the application icon, the version, and links to the repository and issue tracker.
3. Click **Database** and press **Test Connection** against a local instance — see [Database Setup](Database-Setup).

![SqlQueryStress About dialog](images/sqlquerystress_about_window_linux.png)

---

## Next steps

- [Quick Start](Quick-Start) — run your first benchmark.
- [Database Setup](Database-Setup) — configure the connection, including Docker.
- [Troubleshooting](Troubleshooting) — if the app won't launch.

---

## Uninstall

| Platform | How |
| :-- | :-- |
| Windows | Delete the extracted folder. |
| Linux | `sudo apt remove sqlquerystress` (or `dnf`/`pacman` equivalent). |
| macOS | `brew uninstall --cask sqlquerystress`, or delete `/Applications/SqlQueryStress.app`. |
