# RobRun‑SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-65a30d?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-9333ea?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-e11d48?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

## Overview

RobRun‑SaveManager is a lightweight, cross‑platform utility designed to simplify the handling of save files for the **RobRun** series of simulation games. Whether you are a casual player who wants to keep a clean backup of your progress, a modder who frequently swaps configuration sets, or a streamer who needs to switch between multiple profiles on the fly, this tool provides a reliable, scriptable, and user‑friendly way to manage your save data.

The project follows modern C#/.NET conventions, ships as a single executable, and requires no external dependencies beyond the .NET runtime (which is already present on most Windows, macOS, and Linux installations). All operations are performed locally; no network communication is involved, guaranteeing that your personal game data never leaves your machine.

RobRun‑SaveManager was created to address common pain points such as:

* **Manual copying** of large, nested save directories, which is error‑prone and time‑consuming.
* **Accidental overwrites** when testing new mods or tweaking game settings.
* **Inconsistent naming** of backup folders, making it hard to locate the correct version later.

By providing a consistent command‑line interface (CLI) and an optional graphical front‑end, the tool enables you to automate backup, restore, and cleanup tasks, integrate them into batch scripts or CI pipelines, and keep a tidy history of your progress.

---

## Key Features

- **Cross‑platform support** – Works on Windows (x64), macOS (ARM64 & x86_64), and Linux (x64).
- **Zero‑configuration mode** – Detects the default RobRun save location automatically on all supported OSes.
- **Custom profile management** – Define multiple named profiles (e.g., “Main”, “ModTest”, “Streamer”) each pointing to a distinct save folder.
- **Atomic backup & restore** – Uses file‑system transactions where available to prevent partial writes and guarantee data integrity.
- **Versioned snapshots** – Each backup can be timestamped or given a custom label, enabling you to roll back to any point in time.
- **Retention policies** – Configure automatic pruning based on age, count, or total disk usage.
- **Command‑line interface** – Full set of sub‑commands (`backup`, `restore`, `list`, `clean`, `profile`) with rich help output and tab‑completion scripts for Bash, Zsh, and PowerShell.
- **Optional GUI** – A minimal Electron‑based front‑end for users who prefer point‑and‑click interactions.
- **Extensible plugin system** – Write your own C# plugins to add custom pre‑ or post‑processing steps (e.g., encrypting backups, uploading to cloud storage).
- **Comprehensive logging** – Structured JSON logs for easy parsing, plus a human‑readable text log for quick debugging.
- **Internationalization ready** – All user‑visible strings are stored in resource files, making translation straightforward.
- **Unit‑tested core** – Over 200 automated tests covering file handling, error scenarios, and platform‑specific quirks.

---

## Configuration

RobRun‑SaveManager stores its configuration in a JSON file located at:

* **Windows:** `%APPDATA%\RobRunSaveManager\config.json`
* **macOS:** `$HOME/Library/Application Support/RobRunSaveManager/config.json`
* **Linux:** `$XDG_CONFIG_HOME/RobRunSaveManager/config.json` (or `$HOME/.config/RobRunSaveManager/config.json`)

A minimal configuration looks like this:

```json
{
 "defaultSavePath": "",
 "profiles": {
    "Main": {
      "savePath": "",
      "backupDirectory": "C:/RobRun/Backups/Main"
    },
    "ModTest": {
      "savePath": "",
      "backupDirectory": "C:/RobRun/Backups/ModTest"
    }
 },
 "retention": {
    "maxCount": 30,
    "maxAgeDays": 90,
    "maxTotalSizeMB": 2048
 },
 "logging": {
    "level": "Info",
    "logFile": "C:/RobRun/Logs/RobRunSaveManager.log"
 }
}
```

### Important fields

| Field | Description | Default |
|-------|-------------|---------|
| `defaultSavePath` | Absolute path to the base save folder. If left empty, the tool attempts auto‑detection based on OS conventions. | *auto‑detect* |
| `profiles` | A dictionary of named profiles. Each profile can override the global `defaultSavePath` and specify its own backup location. | – |
| `retention.maxCount` | Maximum number of snapshots to retain per profile. Older snapshots are deleted first. | `30` |
| `retention.maxAgeDays` | Maximum age (in days) of a snapshot before it becomes eligible for removal. | `90` |
| `retention.maxTotalSizeMB` | Upper bound for total disk space used by snapshots of a profile. When exceeded, the oldest snapshots are pruned. | `2048` |
| `logging.level` | Verbosity of logs (`Trace`, `Debug`, `Info`, `Warn`, `Error`). | `Info` |
| `logging.logFile` | Path to the persistent log file. | OS‑specific location in the user data folder |

The configuration file can be edited manually or via the built‑in `config` command (see the **Usage** section). When you run the tool for the first time, a default configuration file will be generated automatically.

---

## Usage

RobRun‑SaveManager is primarily driven through the command line. Below are the most common workflows, each explained step‑by‑step. All commands accept a global `--verbose` flag to increase console output, and `--help` to display detailed usage information for a specific sub‑command.

### 1. Initial Setup

```bash
# Show the version and confirm the executable runs
RobRunSaveManager --version

# Generate a default configuration file (if it does not already exist)
RobRunSaveManager config init

# List detected save locations
RobRunSaveManager config detect
```

If auto‑detection fails, you can set the path manually:

```bash
RobRunSaveManager config set-default-save "C:/Users/YourName/Documents/RobRun/SaveData"
```

### 2. Creating a Profile

Profiles let you keep separate backup sets for different play styles.

```bash
# Create a new profile named "Streamer"
RobRunSaveManager profile add Streamer \
    --save-path "D:/Games/RobRun/StreamerSave" \
    --backup-dir "D:/Games/RobRun/Backups/Streamer"
```

You can view all defined profiles:

```bash
RobRunSaveManager profile list
```

### 3. Backing Up a Profile

```bash
# Perform a backup of the "Main" profile with an automatic timestamp
RobRunSaveManager backup Main

# Or give the snapshot a custom label
RobRunSaveManager backup Main --label "Pre‑Mod-Update"
```

The command creates a sub‑folder inside the profile’s `backupDirectory`:

```
Backups/
└─ Main/
 ├─ 2024-11-12_14-30-02/
 └─ Pre‑Mod-Update/
```

### 4. Restoring a Snapshot

```bash
# List available snapshots for the "Main" profile
RobRunSaveManager list Main

# Restore the most recent snapshot
RobRunSaveManager restore Main --latest

# Restore a specific snapshot by label
RobRunSaveManager restore Main --label "Pre‑Mod-Update"
```

Restoration overwrites the current save folder **after** creating a safety copy of the existing data, ensuring you can always roll back if something goes wrong.

### 5. Cleaning Up Old Snapshots

```bash
# Run the automatic retention policy for all profiles
RobRunSaveManager clean

# Or target a specific profile
RobRunSaveManager clean ModTest
```

The tool will evaluate `maxCount`, `maxAgeDays`, and `maxTotalSizeMB` in that order, deleting the oldest eligible snapshots until all constraints are satisfied.

### 6. Advanced: Using the GUI

If you prefer a visual interface, launch the optional front‑end:

```bash
RobRunSaveManager gui
```

The GUI mirrors the CLI functionality with drag‑and‑drop support, progress bars, and a snapshot preview pane. Settings edited in the GUI are persisted to the same JSON configuration file used by the CLI.

### 7. Scripting Example (Bash)

```bash
#!/usr/bin/env bash
# Automated daily backup script for the "Main" profile

PROFILE="Main"
LABEL=$(date +"%Y-%m-%d_daily")

RobRunSaveManager backup "$PROFILE" --label "$LABEL" --verbose
RobRunSaveManager clean "$PROFILE"
```

Place this script in your crontab (`crontab -e`) to run it every night at 02:00 AM:

```
0 2 * * * /home/youruser/robrun-backup.sh >> /home/youruser/robrun-backup.log 2>&1
```

---
