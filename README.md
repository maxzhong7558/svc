# svc

[English](README.md) | [简体中文](README.zh-CN.md)

## What it is

`svc` is a **friendly wrapper around `launchctl`** — the command-line tool for managing macOS services (launchd jobs). It's a bash script (507 lines) that makes creating, starting, stopping, and editing launchd services easier than remembering launchctl's verbose syntax.

## Core purpose

It manages launchd "plist" files — the XML configuration files that define background services/daemons on macOS. Instead of typing long `launchctl bootstrap`, `bootout`, `enable`, etc. commands with full domain paths, you just run short commands like `svc on myapp`.

## What each subcommand does

| Command | Action |
|---|---|
| `svc list` | Lists loaded services in the current user domain (sorted) |
| `svc status <name>` | Shows state / PID / exit code for a service |
| `svc on <name>` | Enable + start (sets to auto-start at login) |
| `svc stop <name>` | Stop & unload, but **keeps** the auto-start setting |
| `svc off <name>` | Stop, unload, **and disable** auto-start |
| `svc restart <name>` | Restart (auto-bootstraps if not loaded) |
| `svc log <name> [lines]` | Tail the service's log file (default 30 lines) |
| `svc create <label> ...` | Generate a new plist from command-line flags |
| `svc edit <name> ...` | Edit an existing plist (with validation/backup) |

## Key behaviors and design details

1. **Service lookup by fuzzy match** — `<name>` can be a full label (`com.example.foo`), a full plist path, or a substring; if a substring uniquely matches one plist it resolves it (multiple matches → error listing candidates).

2. **Domain auto-detection** — plists in `/Library/LaunchDaemons` run in the **system** domain (uses `sudo`), everything else runs in the **user GUI domain** (`gui/$(id -u)`). The script automatically adds `sudo` when needed via `run_lc` / `run_tail`.

3. **`create` builds plists programmatically** — rather than hand-writing XML, it assembles each key with `plutil -insert` (which safely escapes strings). Supported options include:
   - `--exec` (required), `--arg` (repeatable), `--env KEY=VALUE`
   - `--run-at-load` / `--keep-alive` (crash restart)
   - `--working-dir`, `--stdout`, `--stderr` (stderr merges with stdout if only stdout given)
   - `--start-interval <sec>` or `--calendar "Hour=4 Minute=30"` (scheduling)
   - `--system` (write to `/Library/LaunchDaemons` with `sudo`), `--force`, `--auto-on`

4. **`edit` is safe** — it backs up the plist first, applies `--set KEY=VALUE` (auto-detects bool/integer/string) and `--unset KEY`, opens `$EDITOR` (or `vi`), then validates with `plutil -lint` and **restores the backup automatically if validation fails**. Uses `sudoedit` for system plists.

5. **Idempotent bootout** — `bootout_service()` gracefully handles the "not loaded" case so it doesn't error out.

6. **Atomic writes** — `create` writes to a temp file, validates it, then `mv`s into place (with correct ownership/permissions for system daemons: `root:wheel`, mode `644`).

## In short

It's essentially a **"launchd service manager" CLI** — a human-friendly front-end to `launchctl` for defining, installing, controlling, and editing background services/daemons on macOS. The helpful `stop` vs `off` distinction (stop keeps auto-start, off disables it) and the `create`/`edit` with automatic validation/backup are the standout features.

If you'd like, I can point out any bugs/edge cases I noticed, or show concrete usage examples for common scenarios.
