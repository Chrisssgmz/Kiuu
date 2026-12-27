# kiuu — Keep It Updated Ubuntu

A safe, modular, fault-tolerant Bash CLI tool to update **Ubuntu**. Compatible with **Bash** and **Zsh**.

`kiuu` sequentially updates **APT** (`apt-get`), **Flatpak**, and **Snap**, automatically detecting which package managers are installed, active, and have packages before running them. An error in one manager never blocks the rest.

## Features

- **Smart Detection:**
  - **APT:** Runs `apt-get update` followed by `apt-get upgrade --with-new-pkgs` with `-o DPkg::Lock::Timeout=60` (waits cleanly if `unattended-upgrades`/`apt-daily` holds the dpkg lock), uses `DEBIAN_FRONTEND=noninteractive` and safe `--force-confdef`/`--force-confold` dpkg options in `-y` mode, preserves POSIX message locale across `sudo`, checks for passwordless/cached `sudo` (`sudo -n true`) before falling back to a single `sudo -v` prompt (supporting Distrobox/Podman containers cleanly), and checks if a reboot is required (`/run/reboot-required` / `/var/run/reboot-required`, recording `/run/reboot-required.pkgs` in the log when present). In `--check` mode, it simulates pending upgrades against the local APT cache without requiring root and reports held-back / phased updates.
  - **Flatpak:** Verifies configured remotes and installed apps (`flatpak remotes` / `flatpak list`) and runs without `sudo` to respect both `--user` and `--system` installations.
  - **Snap:** Verifies `snap` is installed, `snapd` is active (`snapd.service` or socket-activated `snapd.socket`), and snap packages exist before running `sudo snap refresh`.
  - **Optional Managers (disabled by default):**
    - **Firmware (`fwupdmgr`, alias `firmware`):** Refreshes LVFS metadata and updates device firmware (`fwupdmgr update --no-reboot-check`), detecting when a reboot is needed without false positives.
    - **Containers (`distrobox`, `toolbox`):** Updates each Distrobox container individually (`distrobox upgrade <container>`, safely filtering container listings) or APT-based Toolbox containers (`apt-get update` and `apt-get upgrade --with-new-pkgs`, skipping non-APT containers cleanly).
    - **User Managers (`pipx`, `cargo`, `npm`, `rustup`, `brew`):** Enabled individually with `--with <manager>` or all together via `--with all`.
- **Configuration File:** Optional `~/.config/kiuu/config` (`$XDG_CONFIG_HOME/kiuu/config`) to store default options safely without executing shell code (precedence: defaults < config file < environment variables < CLI flags).
- **Preflight Safety Checks & Locking:**
  - **Single-instance lockfile:** Uses `flock` to prevent concurrent `kiuu` update runs.
  - **Disk space check:** Verifies sufficient free space on `/` (default `2048 MB`) and separate `/boot` (default `150 MB`).
  - **Battery check:** Prevents updates on laptops running on battery below `20%` (ignored when plugged in or charging).
  - **Internet stability check:** Performs lightweight connectivity/stability checks against `https://ubuntu.com` (with `GET --range 0-0` fallback on HTTP errors; can be bypassed with `--force`).
- **Desktop Notifications & Interactive Reboot:** Optional desktop summary via `notify-send` (`--notify` or `KIUU_NOTIFY=1`) and optional interactive reboot prompt (`--reboot`) when a reboot is required.
- **Fault-Tolerant:** Classifies each manager as `OK`, `SKIPPED`, or `ERROR` (with its exit code) and exits `0` when all available managers succeed.
- **Formatted Logs & Automatic Rotation:** Saves clean, ANSI-free, structured per-run logs (`Header`, `Quick Summary`, per-manager details, and `Footer`) following the XDG specification, automatically rotating old logs.
- **Clean Terminal UX:** Automatic ANSI colors (disabled when `NO_COLOR` is set or output is not a TTY), clean signal handling (`HUP`/`INT`/`TERM`), and a final summary table showing status, per-manager & total change counts (`CHANGES`), and total elapsed time.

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

Optionally, remove stored logs and configuration:

```bash
rm -rf "${XDG_STATE_HOME:-$HOME/.local/state}/kiuu" "${XDG_CONFIG_HOME:-$HOME/.config}/kiuu"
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
| `--check` | Read-only mode: check pending updates without installing (uses local APT cache; no root, lock, or log created) |
| `--only <manager>` | Run only the specified manager(s): `apt`, `flatpak`, `snap`, `fwupdmgr` (or `firmware`), `distrobox`, `toolbox`, `pipx`, `cargo`, `npm`, `rustup`, `brew`. Repeatable or comma-separated |
| `--skip <manager>` | Skip specific manager(s). Repeatable or comma-separated |
| `--with <manager>` | Enable optional managers (`fwupdmgr`/`firmware`, `distrobox`, `toolbox`, `pipx`, `cargo`, `npm`, `rustup`, `brew`, or `all`). Disabled by default; repeatable or comma-separated |
| `--config <path>` | Load configuration from a custom file path |
| `--no-config` | Ignore the configuration file |
| `--notify` | Send a desktop notification via `notify-send` when finished |
| `--reboot` | Prompt interactively to reboot if a reboot is required (auto-reboots when combined with `-y`) |
| `--force` | Bypass preflight checks (disk space, battery level, and internet stability) |
| `--no-log` | Run normally without creating or saving a log file |
| `--last-log` | Display the most recent log file (via `$PAGER` or `cat`) and exit |
| `-v, --version` | Show version |
| `-h, --help` | Show help and examples |

## Configuration File

You can store default settings in `${XDG_CONFIG_HOME:-$HOME/.config}/kiuu/config` using simple `KEY=VALUE` lines (parsed safely without executing shell code). Precedence is: **defaults < config file < environment variables < CLI flags**.

Example `~/.config/kiuu/config`:

```ini
# Default behavior
CLEAN=true
NOTIFY=true
MAX_LOGS=30

# Managers
SKIP=snap
WITH=fwupdmgr,distrobox

# Preflight thresholds
MIN_DISK_MB=2048
MIN_BOOT_MB=150
MIN_BATTERY=20
```

Supported keys: `YES`/`ASSUME_YES`, `CLEAN`, `NO_LOG`, `NOTIFY`, `REBOOT`, `FORCE`, `SKIP`, `WITH`, `ONLY`, `LOG_DIR`, `MAX_LOGS`, `LOCK_FILE`, `MIN_DISK_MB`, `MIN_BOOT_MB`, `MIN_BATTERY`, `NET_URL`. Use `--no-config` to ignore the file or `--config <path>` to load an alternate one.

## Logging & Rotation

Every update run automatically writes a clean log file named `kiuu_YYYY-MM-DD_HH-MM-SS.log` containing:

1. **Header:** date/time, hostname, kernel version, and CLI flags used.
2. **Quick Summary:** final status (`OK`, `SKIPPED`, `ERROR`) and change count per manager.
3. **Per-Manager Details:** `=== APT ===`, `=== FLATPAK ===`, `=== SNAP ===`, and any enabled optional managers with ANSI codes and progress-bar noise stripped.
4. **Footer:** total duration, reboot recommendation (plus `/run/reboot-required.pkgs` when available), and final exit code.

No log file is created when running `--help`, `--version`, `--last-log`, `--check`, or `--no-log`.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `KIUU_CONFIG_FILE` | `${XDG_CONFIG_HOME:-$HOME/.config}/kiuu/config` | Path to the optional configuration file |
| `KIUU_LOG_DIR` | `${XDG_STATE_HOME:-$HOME/.local/state}/kiuu/logs` | Directory where log files are stored |
| `KIUU_MAX_LOGS` | `15` | Maximum number of log files retained (older logs are removed automatically) |
| `KIUU_LOCK_FILE` | `${XDG_RUNTIME_DIR:-/tmp}/kiuu.lock` | Lock file used to prevent concurrent update runs |
| `KIUU_MIN_DISK_MB` | `2048` | Minimum free space required on `/` (in MB) |
| `KIUU_MIN_BOOT_MB` | `150` | Minimum free space required on separate `/boot` (in MB) |
| `KIUU_MIN_BATTERY` | `20` | Minimum battery percentage required when unplugged |
| `KIUU_NET_URL` | `https://ubuntu.com` | URL used for the internet stability check |
| `KIUU_NOTIFY` | `false` | Enables desktop notifications when set to `1` or `true` |
| `NO_COLOR` | *(unset)* | Disables ANSI colors when set to a non-empty value |

## Examples

```bash
# Full interactive update (saves a formatted log automatically)
kiuu

# Automatic update with unused package/runtime and obsolete cache cleanup
kiuu -y -c

# Update only APT, or only APT and Flatpak
kiuu --only apt
kiuu --only apt,flatpak

# Update firmware and containers alongside core managers
kiuu --with fwupdmgr,distrobox,toolbox

# Alias "firmware" works anywhere fwupdmgr is accepted
kiuu --only firmware --check

# Update with all optional managers and send a desktop notification
kiuu --with all --notify

# Check pending updates without installing anything (uses local APT cache)
kiuu --check

# Skip Snap
kiuu --skip snap

# Ignore ~/.config/kiuu/config for a single run
kiuu --no-config -y

# Offer interactive reboot if required after updating
kiuu --reboot

# Bypass preflight checks (disk space, battery, and internet stability)
kiuu --force

# Run without saving a log file
kiuu --no-log -y

# View the most recent update log
kiuu --last-log

# Override log directory and retention limit
KIUU_LOG_DIR=/tmp/kiuu-logs KIUU_MAX_LOGS=5 kiuu -y

# Run without ANSI colors
NO_COLOR=1 kiuu --check
```
