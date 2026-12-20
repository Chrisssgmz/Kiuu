# kiuu — Keep It Updated Ubuntu

A safe, modular, fault-tolerant Bash CLI tool to update **Ubuntu**. Compatible with **Bash** and **Zsh**.

`kiuu` sequentially updates **APT** (`apt-get`), **Flatpak**, and **Snap**, automatically detecting which package managers are installed, active, and have packages before running them. An error in one manager never blocks the rest.

## Features

- **Smart Detection:**
  - **APT:** Runs `apt-get update` followed by `apt-get upgrade --with-new-pkgs` (using `DEBIAN_FRONTEND=noninteractive` and safe `--force-confdef`/`--force-confold` dpkg options in `-y` mode), requests `sudo -v` once at the start only when needed, and checks if a reboot is required (`/run/reboot-required` / `/var/run/reboot-required`). In `--check` mode, it simulates pending upgrades against the local APT cache without requiring root.
  - **Flatpak:** Verifies configured remotes and installed apps (`flatpak remotes` / `flatpak list`) and runs without `sudo` to respect both `--user` and `--system` installations.
  - **Snap:** Verifies `snap` is installed, `snapd` is active (`systemctl is-active`), and snap packages exist before running `sudo snap refresh`.
- **Fault-Tolerant:** Classifies each manager as `OK`, `SKIPPED`, or `ERROR` (with its exit code) and exits `0` when all available managers succeed.
- **Formatted Logs & Automatic Rotation:** Saves clean, ANSI-free, structured per-run logs (`Header`, `Quick Summary`, per-manager details, and `Footer`) following the XDG specification, automatically rotating old logs.
- **Clean Terminal UX:** Automatic ANSI colors (disabled when `NO_COLOR` is set or output is not a TTY), clean `Ctrl+C` (`INT`/`TERM`) handling, and a final summary table with total elapsed time.

## Installation

### Option 1: Install Script

```bash
./install.sh
```

### Option 2: Quick Command

```bash
install -Dm755 ./kiuu ~/.local/bin/kiuu
```

If `~/.local/bin` is not in your `PATH`, add this to `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Uninstallation

To remove `kiuu` from your system, delete the installed executable from `~/.local/bin`:

```bash
rm -f ~/.local/bin/kiuu
```

Optionally, remove stored logs:

```bash
rm -rf "${XDG_STATE_HOME:-$HOME/.local/state}/kiuu"
```

If you also want to remove the project directory, you can delete it manually.

## Usage

```bash
kiuu [OPTIONS]
```

| Option | Description |
| --- | --- |
| `-y, --yes` | Non-interactive mode (automatic confirmation) |
| `-c, --clean` | Post-update cleanup (`apt-get autoremove`, `apt-get autoclean`, and `flatpak uninstall --unused`) |
| `--check` | Read-only mode: check pending updates without installing (uses local APT cache; no root or log created) |
| `--skip <manager>` | Skip specific managers (`apt`, `flatpak`, `snap`). Repeatable or comma-separated |
| `--no-log` | Run normally without creating or saving a log file |
| `--last-log` | Display the most recent log file (via `$PAGER` or `cat`) and exit |
| `-v, --version` | Show version |
| `-h, --help` | Show help and examples |

## Logging & Rotation

Every update run automatically writes a clean log file named `kiuu_YYYY-MM-DD_HH-MM-SS.log` containing:

1. **Header:** date/time, hostname, kernel version, and CLI flags used.
2. **Quick Summary:** final status (`OK`, `SKIPPED`, `ERROR`) and change count per manager.
3. **Per-Manager Details:** `=== APT ===`, `=== FLATPAK ===`, and `=== SNAP ===` with ANSI codes and progress-bar noise stripped.
4. **Footer:** total duration, reboot recommendation, and final exit code.

No log file is created when running `--help`, `--version`, `--last-log`, `--check`, or `--no-log`.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `KIUU_LOG_DIR` | `${XDG_STATE_HOME:-$HOME/.local/state}/kiuu/logs` | Directory where log files are stored |
| `KIUU_MAX_LOGS` | `15` | Maximum number of log files retained (older logs are removed automatically) |
| `NO_COLOR` | *(unset)* | Disables ANSI colors when set to a non-empty value |

## Examples

```bash
# Full interactive update (saves a formatted log automatically)
kiuu

# Automatic update with unused package/runtime and obsolete cache cleanup
kiuu -y -c

# Check pending updates without installing anything (uses local APT cache)
kiuu --check

# Skip Snap
kiuu --skip snap

# Run without saving a log file
kiuu --no-log -y

# View the most recent update log
kiuu --last-log

# Override log directory and retention limit
KIUU_LOG_DIR=/tmp/kiuu-logs KIUU_MAX_LOGS=5 kiuu -y

# Run without ANSI colors
NO_COLOR=1 kiuu --check
```
