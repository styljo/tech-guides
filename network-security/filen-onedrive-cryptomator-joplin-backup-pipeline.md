# Filen 50 GB Secondary Backup Pipeline (OneDrive, Cryptomator & Joplin)

**Last Reviewed:** 2026-12-31 *(Tested with `@filen/cli v0.0.39` on Node.js, Filen Desktop `v3.0.55`, Windows 11)*

> **Prerequisites:** A free or paid **Filen** account, **OneDrive** (or a local Linux OneDrive client like `abraunegg/onedrive`), **Joplin Desktop** with the built-in Simple Backup plugin, **Node.js** + **Python 3.10+** (for the scheduled `@filen/cli` runner), and **7-Zip**. Replace all `<placeholders>` (such as `<YourUser>` and `<YourScriptsDir>`) with your own paths.

This guide turns a **Filen 50 GB** zero-knowledge cloud account into an automated off-site backup mirror for a **OneDrive** folder (including **Cryptomator** encrypted vaults) and **Joplin** notes — giving you **3 copies across 2 independent off-site cloud providers** (`Local PC + Primary Cloud + Zero-Knowledge Off-Site Mirror`, plus optional air-gapped **3-2-1-1-0** with the external HDD in Section 6) with zero friction in your daily workflow.

*(Every layer is modular — if you don't use OneDrive, Cryptomator, or Joplin, simply point Sync Pair 1 at any local folder such as Google Drive, Dropbox, or `Documents`, omit Sync Pair 2 from `syncPairs.json`, and reuse the scheduled `@filen/cli` + `run_filen_backup.py` runner as-is.)*

---

## Why Sync Is Not a Backup

Two-way cloud sync clients like OneDrive mirror changes immediately in both directions. If ransomware encrypts your local disk or you accidentally delete a folder, OneDrive propagates the damage to the cloud within seconds.

This pipeline fixes that by separating three concerns:
1. **Primary Sync (OneDrive):** Fast day-to-day two-way sync across devices.
2. **Deletion-Protected Off-Site Mirror (Filen `localBackup`):** One-way upload that **ignores local deletions** day-to-day, paired with a controlled periodic `localToCloud` cleanup pass. *(Note: `localBackup` is **mitigation, not immutability** — in-place file corruption/encryption still uploads new versions, and `localToCloud` mirrors deletions. Always verify **Filen File Versioning** is enabled on your account for true rollback protection, and keep an air-gapped copy in Section 6 for immutable recovery.)*
3. **Isolated Point-in-Time Joplin Snapshots (Simple Backup → `.7z`):** Excludes Joplin's constantly-churning live sync directory (`Apps/Joplin`) and mirrors clean, AES-256 encrypted `.jex` archives instead.

> **Why Filen Gives True Provider Independence:** According to Filen's published infrastructure docs, Filen operates its own servers in ISO 27001-certified German colocation data centers under EU/GDPR law rather than reselling Microsoft Azure, AWS, or Google Cloud. A Microsoft/OneDrive outage or account lock therefore shares no underlying cloud infrastructure with your Filen mirror.

---

## 1. Unlocking & Keeping the 50 GB Permanent Free Tier

Filen's referral program scales a free zero-knowledge account up to **50 GB** permanently with no recurring fees *(verify current limits on Filen's site before relying on them)*:
- **10 GB Base Storage:** Granted automatically on standard signup.
- **+10 GB Signup Bonus:** Granted at registration *only* if you register via an existing user's referral link (**20 GB** total immediately).
- **+30 GB Outgoing Referrals:** Share your referral link to earn **+10 GB per friend** for up to **3 referrals** (**50 GB** total).

### Rules to Keep the Free Tier Active
*(Verify current referral caps and free-tier terms in Filen's official docs before relying on them.)*
- **Clean IP / Anti-Abuse at Signup:** Register and verify without a VPN, proxy, or Tor; free-tier referral bonuses require genuine, distinct signups under Filen's anti-abuse rules.
- **~90-Day Inactivity Rule:** Free Filen accounts are subject to deletion after ~3 months of inactivity (Filen typically sends reminder emails beforehand). Automated `@filen/cli` sync runs (and/or Filen Desktop) satisfy activity automatically; also log into **Filen Web** once per quarter (<90 days) as an extra safeguard against silent token expirations.

---

## 2. Storage Allocation Plan (50 GB Pool)

| Local Source | Local Prerequisite | Filen Cloud Target | Daily Mode | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Full OneDrive Folder** *(including encrypted Cryptomator vaults)* | Right-click `OneDrive` root in Explorer → **Always keep on this device** | `/Auto-Backups/OneDrive-Mirror` | `localBackup` | Mirrors raw encrypted vault ciphertext (`d/`, `masterkey.cryptomator`, `vault.cryptomator`). Excludes `Apps/Joplin`, `Personal Vault`, OneDrive's hidden lock file, OS temp junk, and dev dependency folders. |
| **Joplin Automated Backups** *(Simple Backup plugin → `<Home>/JoplinBackups/JoplinBackup`)* | Dedicated local folder **outside** OneDrive | `/Auto-Backups/Joplin-Backup` | `localBackup` | Mirrors AES-256 `.7z` archives (`all_notebooks.jex.7z` + `profile.7z`). Completely isolated from OneDrive. |
| **Cold / Overflow Storage** *(remaining headroom)* | Manual upload via Drive tab | `/General` | Manual | Optional non-synced overflow storage. *(Never store a sole copy of irreplaceable data only on a free-tier account subject to inactivity rules.)* |

> **Note on Encryption & Vault Renames:** Filen encrypts all uploaded files end-to-end automatically. Mirroring closed Cryptomator vault folders to Filen means vaults are double-encrypted (Cryptomator + Filen), which is completely safe and intended. Never sync an unlocked Cryptomator virtual drive (e.g., `V:`). Note that renaming or moving a vault locally while in `localBackup` mode creates a duplicate folder in Filen until your next `localToCloud` cleanup pass, and hourly backups taken while a vault is unlocked and actively changing may copy transient `.c9r` chunks — keeping Filen File Versioning on and locking vaults before periodic `localToCloud` cleanup keeps the mirror clean.

---

## 3. One-Time Setup Checklist

### Step 1: Pin OneDrive Locally
1. Open Windows File Explorer and locate your `OneDrive` root folder.
2. Right-click `OneDrive` → select **Always keep on this device** and wait until all folders display the **solid green checkmark**.
   - *Why:* Prevents OneDrive's "Files On-Demand" cloud-only placeholders from stalling or throwing errors when Filen hashes files for upload.
   - *Watch out for partial hydration:* If your drive runs low on free disk space or OneDrive pauses mid-download, subdirectories can silently stay cloud-only — verify the OneDrive tray icon says **Your files are synced** and spot-check total local folder size before your first backup pass. Also disable automatic OneDrive file eviction in **Windows Settings → System → Storage → Storage Sense** (*Locally available cloud content → Never*) so Windows does not silently turn pinned files back into placeholders.

### Step 2: Configure Joplin Simple Backup (Outside OneDrive)
Open Joplin Desktop → **Tools → Options → Backup** and configure:
- **Backup path:** `C:\path\to\JoplinBackups` *(Linux: `~/JoplinBackups` — outside OneDrive to save primary cloud quota and isolate backups from OneDrive sync issues)*
- **Single JEX:** `ON` *(recommended — packs all notebooks, tags, attachments, and internal links into one self-contained `all_notebooks.jex`)*
- **Create Subfolder:** `ON` *(isolates plugin output cleanly into `...\JoplinBackups\JoplinBackup`)*
- **Create subfolder for Joplin profile:** `ON`
- **Backup plugins:** `ON` *(optional — includes `.jpl` files inside `profile.7z`; disable if you prefer ~20 KB settings-only profile archives)*
- **Only on change:** `ON`
- **Keep x backups:** `7`
- **Temporary export path:** *leave blank* *(stages uncompressed exports in OS temp first and only moves the completed encrypted `.7z` into the watched folder, so Filen never sees partial or unencrypted temp files)*
- **Backup interval in hours:** `168` *(weekly — recommended; triggers only when notes changed, and you can always click **Tools → Create backup** manually after major edits)*

| Interval | Rollback Window (`Keep 7`) | Monthly Filen Uploads (`~200 MB` / snap) | Best For |
| :--- | :--- | :--- | :--- |
| **`24h` (Daily)** | ~7–14 days | ~`1.5 – 4 GB` / mo | Heavy daily note-taking where losing 1–2 days of edits hurts |
| **`72h` (Every 3 days)** | ~3–4 weeks | ~`1.0 – 1.8 GB` / mo | Balanced cadence — absorbs bursts of minor edits into one snapshot |
| **`168h` (Weekly — Recommended)** | **~7–10 weeks (~2 months)** | **~`0.7 – 0.8 GB` / mo** | Leanest uploads + longest rollback history (short-term mistakes are already covered by Joplin's Trash, Note History, and live sync) |

- **Password protected backups:** `ON` *(wraps each run into AES-256 encrypted `all_notebooks.jex.7z` + `profile.7z`)*
  - Generate a dedicated strong password (separate from your Joplin E2EE master password) and save it in your password manager immediately.
  - Stick to letters, numbers, and basic punctuation (`-`, `_`, `!`, `#`) — avoid rare shell characters like `"`, `%`, or `&` that can trip up 7-Zip extraction.
- Click **Apply / OK**, run **Tools → Create backup** once, and test-extract the resulting `.7z` with **7-Zip** to verify your password works cleanly.

> **Why exclude `Apps/Joplin` from Sync Pair 1?** Filen is read-only on your local disk in `localBackup` / `localToCloud` modes, so syncing `Apps/Joplin` will not harm your local Joplin app — *however*, `Apps/Joplin` holds thousands of constantly-rewritten live sync chunks that can produce a torn mid-sync copy and generate constant upload churn. Sync Pair 2 (`Simple Backup`) gives you guaranteed-clean, point-in-time restorable archives instead.

---

### Step 3A (Recommended): Scheduled `@filen/cli` + Cross-Platform Python Runner

> **Why use scheduled `@filen/cli` instead of Filen Desktop's built-in sync on large folders?**  
> On folders with ~10,000–15,000+ files (such as a full OneDrive tree with Cryptomator vaults), **Filen Desktop (`v3.0.55`)** re-scans every ~60 seconds and rewrites ~20+ MB of sync state files (`sync/state/v2`) on every poll — measured at **~33 GB/day of SSD writes (~12 TB/year)** and **~10–16% continuous CPU** (even while paused, the watcher stays active).  
> Running both backup pairs on a schedule via **`@filen/cli`** completes a full pass in **~20–25 seconds** and exits completely (**0% idle CPU**, **~90–130 MB/day SSD writes** on an hourly schedule for typical 4–6h PC sessions — >99.5% less SSD wear). **Filen Desktop does not need to stay open or launch on startup** — open it only when you want to browse or upload via the Drive tab.

#### 1. Install Node-Based `@filen/cli` (Avoid the Bun Binary on Windows OneDrive)
> **Important Windows Caveat:** Avoid the standalone `winget` `FilenCloud.Filen-cli v0.0.36` executable when targeting a Windows OneDrive folder — it bundles **Bun v1.2.19**, which throws `EEXIST: mkdir ...\OneDrive` on Windows OneDrive Cloud Filter reparse points (`0x9000701a`). Install the newer **Node.js** package via `npm` instead:

```powershell
# Windows (PowerShell) or Linux (bash)
npm install -g @filen/cli
```

- **One-time login:** Open a new terminal, run `filen`, enter your Filen email, password, and 2FA code, choose **Yes** to save credentials, then type `exit`.

#### 2. Create `syncPairs.json`
Save `syncPairs.json` in a backed-up scripts folder (`<YourScriptsDir>/filen_backup/syncPairs.json`) and copy it to the CLI default directory so bare `filen sync` works from any terminal:
- **Windows CLI default:** `%APPDATA%\filen-cli\syncPairs.json`
- **Linux CLI default:** `~/.config/filen-cli/syncPairs.json` *(replace `"local"` paths with Linux paths such as `"/home/<YourUser>/OneDrive"`)*

```json
[
  {
    "alias": "onedrive-backup",
    "local": "C:\\path\\to\\OneDrive",
    "remote": "/Auto-Backups/OneDrive-Mirror",
    "syncMode": "localBackup",
    "ignore": [
      "Apps/Joplin",
      "Personal Vault",
      "Personal Vault.lnk",
      ".849C9593-D756-4E56-8D6E-42412F2A707B",
      "desktop.ini",
      "Thumbs.db",
      "*.tmp",
      "~$*",
      "node_modules",
      ".venv",
      "venv",
      "__pycache__",
      ".pytest_cache",
      "*.pyc",
      ".git"
    ]
  },
  {
    "alias": "joplin-backup",
    "local": "C:\\path\\to\\JoplinBackups\\JoplinBackup",
    "remote": "/Auto-Backups/Joplin-Backup",
    "syncMode": "localBackup",
    "ignore": [
      "*.tmp",
      "~$*",
      "desktop.ini",
      "Thumbs.db"
    ]
  }
]
```

- *Why `.849C9593-D756-4E56-8D6E-42412F2A707B`?* That is Microsoft OneDrive's universal hardcoded hidden lock-file GUID present in every Windows OneDrive root; ignoring it prevents harmless `EBUSY` errors during sync.
- *Why `Personal Vault.lnk`?* When locked on Windows, OneDrive creates a shortcut/reparse stub alongside `Personal Vault`.
- **Always verify ignore rules live:** Filen's ignore parser has had version-specific quirks (path anchoring and hardcoded defaults). After your first `filen sync`, run `filen ls /Auto-Backups/OneDrive-Mirror/Apps` to confirm `Joplin` was actually skipped rather than trusting glob syntax blindly.

#### 3. Cross-Platform Runner (`run_filen_backup.py`) & Scheduler
Save `run_filen_backup.py` next to `syncPairs.json` in `<YourScriptsDir>/filen_backup/`. It works identically on **Windows and Linux** with zero code changes:
- Reads `syncPairs.json` beside the script (falling back to `%APPDATA%\filen-cli` / `~/.config/filen-cli`).
- Keeps `logs/` (`sync.log`, `filen.log`, `stderr.log`, each auto-rotated at 2 MB) and `sync.lock` **outside OneDrive** in the CLI data directory to avoid self-triggering sync churn.
- Uses a non-blocking OS single-instance lock (`msvcrt` on Windows, `fcntl` on Linux) + 55-minute timeout with graceful termination.
- Includes a guarded **`--local-to-cloud`** flag that programmatically verifies every local folder exists and is non-empty, prompts for explicit `YES` confirmation, and runs against a temporary JSON file so `syncPairs.json` is never hand-edited or accidentally left in `localToCloud`.
- **Initial multi-GB upload tip:** Run your very first upload manually via `filen sync` *(no timeout)* before relying on the 55-minute scheduled timeout so a huge first-time transfer is never cut off mid-upload.

<details>
<summary><strong>Click to expand <code>run_filen_backup.py</code> (Windows &amp; Linux, Python 3.10+, stdlib only)</strong></summary>

```python
#!/usr/bin/env python3
"""Cross-platform Filen CLI one-shot backup runner (Windows & Linux).

Scheduling:
  - Windows: Task Scheduler -> `pythonw.exe run_filen_backup.py` (zero console flash)
  - Linux:   systemd --user timer or cron -> `python3 run_filen_backup.py`
"""
import argparse
import contextlib
import datetime as dt
import json
import os
import shutil
import signal
import subprocess
import sys
import tempfile
from collections.abc import Iterator
from pathlib import Path

MAX_LOG_BYTES = 2 * 1024 * 1024  # 2 MB
SYNC_TIMEOUT_SECONDS = 3300      # 55 min (run initial multi-GB sync via `filen sync` first)


def now_str() -> str:
    return dt.datetime.now().strftime("%Y-%m-%d %H:%M:%S")


def get_data_dir() -> Path:
    env_dir = os.environ.get("FILEN_CLI_DATA_DIR")
    if env_dir:
        return Path(env_dir)
    home_dot = Path.home() / ".filen-cli"
    if home_dot.is_dir():
        return home_dot
    if os.name == "nt":
        appdata = os.environ.get("APPDATA")
        base = Path(appdata) if appdata else Path.home() / "AppData" / "Roaming"
        return base / "filen-cli"
    xdg = os.environ.get("XDG_CONFIG_HOME")
    return (Path(xdg) if xdg else Path.home() / ".config") / "filen-cli"


def get_pairs_path(data_dir: Path) -> Path:
    """Prefer syncPairs.json beside this script (if present), else filen-cli's default data_dir."""
    local_pairs = Path(__file__).resolve().with_name("syncPairs.json")
    if local_pairs.is_file():
        return local_pairs
    return data_dir / "syncPairs.json"


def find_filen() -> str:
    found = shutil.which("filen")
    if found:
        return found
    if os.name == "nt":
        appdata_env = os.environ.get("APPDATA")
        if appdata_env:
            npm_cmd = Path(appdata_env) / "npm" / "filen.cmd"
            if npm_cmd.is_file():
                return str(npm_cmd)
    else:
        for c in (Path("/usr/local/bin/filen"), Path.home() / ".local" / "bin" / "filen"):
            if c.is_file():
                return str(c)
    raise FileNotFoundError(
        "Could not locate `filen` CLI (on Windows, install Node-based CLI via: npm install -g @filen/cli)."
    )


@contextlib.contextmanager
def single_instance_lock(lock_path: Path) -> Iterator[bool]:
    """Acquire a non-blocking OS file lock on a 1-byte sentinel (auto-released on exit/crash)."""
    fd = os.open(str(lock_path), os.O_CREAT | os.O_RDWR, 0o600)
    acquired = False
    try:
        if os.fstat(fd).st_size == 0:
            os.write(fd, b" ")
        if os.name == "nt":
            import msvcrt
            os.lseek(fd, 0, os.SEEK_SET)
            try:
                msvcrt.locking(fd, msvcrt.LK_NBLCK, 1)
                acquired = True
            except OSError:
                acquired = False
        else:
            import fcntl
            try:
                fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
                acquired = True
            except OSError:
                acquired = False
        yield acquired
    finally:
        if acquired:
            try:
                if os.name == "nt":
                    import msvcrt
                    os.lseek(fd, 0, os.SEEK_SET)
                    msvcrt.locking(fd, msvcrt.LK_UNLCK, 1)
                else:
                    import fcntl
                    fcntl.flock(fd, fcntl.LOCK_UN)
            except OSError:
                pass
        os.close(fd)


def append_log(log_file: Path, line: str) -> None:
    with log_file.open("a", encoding="utf-8") as f:
        f.write(line + "\n")


def rotate_log_if_needed(log_file: Path, prev_file: Path) -> str | None:
    if not log_file.exists():
        return None
    try:
        if log_file.stat().st_size > MAX_LOG_BYTES:
            log_file.replace(prev_file)
    except OSError as exc:
        return f"[WARN] Log rotation skipped for {log_file.name} ({exc}); continuing."
    return None


def validate_pairs_non_empty(pairs_path: Path) -> list[tuple[dict, int]]:
    """Verify every sync pair's local folder exists and is non-empty, returning (pair, top_level_count)."""
    pairs = json.loads(pairs_path.read_text(encoding="utf-8"))
    if not isinstance(pairs, list) or not pairs:
        raise ValueError(f"{pairs_path} contains no sync pairs.")
    validated: list[tuple[dict, int]] = []
    for pair in pairs:
        if not isinstance(pair, dict) or not pair.get("local") or not pair.get("remote"):
            raise ValueError(f"Malformed sync pair entry in {pairs_path}: {pair!r}")
        local_dir = Path(pair["local"])
        if not local_dir.is_dir():
            raise RuntimeError(f"Local folder missing (unmounted drive?): {local_dir}")
        count = sum(1 for _ in local_dir.iterdir())
        if count == 0:
            raise RuntimeError(f"Local folder is EMPTY (aborting to protect cloud backup): {local_dir}")
        validated.append((pair, count))
    return validated


@contextlib.contextmanager
def temp_local_to_cloud_pairs(pairs: list[dict], tmp_dir: Path) -> Iterator[Path]:
    """Create a temporary syncPairs JSON in data_dir (outside OneDrive) with syncMode='localToCloud'."""
    ltc_pairs = [dict(p, syncMode="localToCloud") for p in pairs]
    fd, tmp_name = tempfile.mkstemp(prefix="filen-ltc-", suffix=".json", dir=str(tmp_dir))
    tmp_path = Path(tmp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8", newline="\n") as f:
            json.dump(ltc_pairs, f, indent=2)
        yield tmp_path
    finally:
        try:
            tmp_path.unlink(missing_ok=True)
        except OSError:
            pass


def terminate_proc(proc: subprocess.Popen) -> None:
    """Terminate the full process tree (handles Windows filen.cmd -> node.exe and POSIX process groups)."""
    if os.name == "nt":
        subprocess.run(
            ["taskkill", "/T", "/F", "/PID", str(proc.pid)],
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
        )
        proc.wait()
        return
    try:
        os.killpg(proc.pid, signal.SIGTERM)
    except ProcessLookupError:
        return
    try:
        proc.wait(timeout=5)
    except subprocess.TimeoutExpired:
        try:
            os.killpg(proc.pid, signal.SIGKILL)
        except ProcessLookupError:
            pass
        proc.wait()


def parse_args(argv: list[str]) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Run Filen CLI one-shot backups (default: silent scheduled localBackup)."
    )
    parser.add_argument(
        "--local-to-cloud",
        action="store_true",
        help="Run a guarded one-shot manual cleanup (localToCloud) without editing syncPairs.json.",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(sys.argv[1:] if argv is None else argv)
    data_dir = get_data_dir()
    log_dir = data_dir / "logs"
    log_dir.mkdir(parents=True, exist_ok=True)
    runner_log = log_dir / "sync.log"
    filen_log = log_dir / "filen.log"
    stderr_log = log_dir / "stderr.log"
    mode_label = "MANUAL CLEANUP (localToCloud)" if args.local_to_cloud else "Auto-Backup (localBackup)"

    with single_instance_lock(data_dir / "sync.lock") as acquired:
        if not acquired:
            msg = f"[{now_str()}] [SKIP] Another filen sync instance is already running."
            append_log(runner_log, msg)
            if args.local_to_cloud:
                print(msg)
            return 0

        warns = [
            rotate_log_if_needed(runner_log, log_dir / "sync.prev.log"),
            rotate_log_if_needed(filen_log, log_dir / "filen.prev.log"),
            rotate_log_if_needed(stderr_log, log_dir / "stderr.prev.log"),
        ]
        append_log(runner_log, f"\n=== [{now_str()}] Starting Filen CLI {mode_label} ===")
        for w in warns:
            if w:
                append_log(runner_log, w)

        try:
            filen_bin = find_filen()
        except FileNotFoundError as exc:
            append_log(runner_log, f"[ERROR] {exc}")
            if args.local_to_cloud:
                print(f"[ERROR] {exc}", file=sys.stderr)
            return 1

        pairs_path = get_pairs_path(data_dir)
        if not pairs_path.is_file():
            err = f"Missing syncPairs.json at {pairs_path}"
            append_log(runner_log, f"[ERROR] {err}")
            if args.local_to_cloud:
                print(f"[ERROR] {err}", file=sys.stderr)
            return 1

        append_log(runner_log, f"[INFO] Binary: {filen_bin} | Pairs: {pairs_path}")

        # Interactive guarded one-shot localToCloud cleanup (never edits real syncPairs.json)
        if args.local_to_cloud:
            try:
                validated = validate_pairs_non_empty(pairs_path)
            except (OSError, ValueError, RuntimeError) as exc:
                append_log(runner_log, f"[ABORT] Pre-flight check failed: {exc}")
                print(f"[ABORT] Pre-flight check failed: {exc}", file=sys.stderr)
                return 1

            print("Pre-flight OK (verify item counts look normal before pruning):")
            for p, count in validated:
                print(f"  - {p['local']} ({count} top-level items)  ->  {p['remote']} (localToCloud)")
            print("Confirm OneDrive is idle and all Cryptomator vaults are LOCKED.")
            if input("Type YES to prune remote deletions: ").strip() != "YES":
                append_log(runner_log, f"=== [{now_str()}] Aborted by user before localToCloud ===")
                print("Aborted.")
                return 0

            pairs = [p for p, _ in validated]
            with temp_local_to_cloud_pairs(pairs, data_dir) as tmp_pairs:
                cmd = [filen_bin, "--log-file", str(filen_log), "sync", str(tmp_pairs)]
                ltc_kwargs: dict = {} if os.name == "nt" else {"start_new_session": True}
                try:
                    proc = subprocess.Popen(cmd, **ltc_kwargs)
                except OSError as exc:
                    append_log(runner_log, f"=== [{now_str()}] [ERROR] Failed to execute filen: {exc} ===")
                    print(f"[ERROR] Failed to execute filen: {exc}", file=sys.stderr)
                    return 1
                try:
                    proc.wait(timeout=SYNC_TIMEOUT_SECONDS)
                except KeyboardInterrupt:
                    terminate_proc(proc)
                    append_log(runner_log, f"=== [{now_str()}] [ABORT] Interrupted by user (Ctrl+C) ===")
                    return 130
                except subprocess.TimeoutExpired:
                    terminate_proc(proc)
                    append_log(runner_log, f"=== [{now_str()}] [ERROR] Timed out after {SYNC_TIMEOUT_SECONDS}s ===")
                    return 124

            append_log(runner_log, f"=== [{now_str()}] Finished {mode_label} with exit code {proc.returncode} ===")
            print(f"Finished localToCloud cleanup with exit code {proc.returncode}.")
            return proc.returncode

        # Default silent scheduled localBackup run
        cmd = [filen_bin, "--quiet", "--log-file", str(filen_log), "sync", str(pairs_path)]
        popen_kwargs: dict = {"stdout": subprocess.DEVNULL}
        if os.name == "nt":
            popen_kwargs["creationflags"] = getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
        else:
            popen_kwargs["start_new_session"] = True

        with stderr_log.open("a", encoding="utf-8", errors="replace") as err_f:
            try:
                proc = subprocess.Popen(cmd, stderr=err_f, **popen_kwargs)
            except OSError as exc:
                append_log(runner_log, f"=== [{now_str()}] [ERROR] Failed to execute filen: {exc} ===")
                return 1

            try:
                proc.wait(timeout=SYNC_TIMEOUT_SECONDS)
            except KeyboardInterrupt:
                terminate_proc(proc)
                append_log(runner_log, f"=== [{now_str()}] [ABORT] Interrupted by user ===")
                return 130
            except subprocess.TimeoutExpired:
                terminate_proc(proc)
                append_log(runner_log, f"=== [{now_str()}] [ERROR] Timed out after {SYNC_TIMEOUT_SECONDS}s (terminated) ===")
                return 124

        append_log(runner_log, f"=== [{now_str()}] Finished {mode_label} with exit code {proc.returncode} ===")
        return proc.returncode


if __name__ == "__main__":
    sys.exit(main())
```

</details>

#### 4. Schedule Automatically (Windows & Linux)

**Windows (PowerShell — Task Scheduler, silent via `pythonw.exe`):**
```powershell
$pyw    = (Get-Command pythonw).Source
$script = "C:\path\to\scripts\filen_backup\run_filen_backup.py"

$action  = New-ScheduledTaskAction -Execute $pyw -Argument "`"$script`""
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$trigger.Delay = "PT3M"
$trigger.Repetition = (New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Hours 1)).Repetition

$settings = New-ScheduledTaskSettingsSet `
  -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
  -StartWhenAvailable -RunOnlyIfNetworkAvailable `
  -MultipleInstances IgnoreNew -ExecutionTimeLimit (New-TimeSpan -Hours 1)

$principal = New-ScheduledTaskPrincipal -UserId $env:USERNAME -LogonType Interactive -RunLevel Limited

Register-ScheduledTask -TaskName "Filen-Auto-Backup-1h" -Action $action -Trigger $trigger -Settings $settings -Principal $principal -Force
```

**Linux (`cron` or `systemd --user` timer):**
```cron
# Run every hour (or use a systemd --user timer with Persistent=true for laptops)
0 * * * * python3 "$HOME/path/to/scripts/filen_backup/run_filen_backup.py"
```

#### OS Compatibility Summary

| Component | Windows | Linux |
| :--- | :--- | :--- |
| **`@filen/cli` Install** | `npm install -g @filen/cli` *(Node.js — avoids Bun `EEXIST` on OneDrive)* | Native Linux binary or `npm install -g @filen/cli` |
| **Sync Config (`syncPairs.json`)** | Same schema (`C:\\path\\to\\...`) | Same schema (`/home/<YourUser>/...`) |
| **Logs & Lockfile** | `%APPDATA%\filen-cli\` (`msvcrt` lock) | `~/.config/filen-cli/` (`fcntl` lock) |
| **Scheduler** | Task Scheduler (`pythonw.exe`, zero flash) | `systemd --user` timer (`Persistent=true`) or `cron` |
| **Primary OneDrive Client** | Official OneDrive Desktop (`Always keep on this device`) | `abraunegg/onedrive` (or `rclone`) syncing local `~/OneDrive` |
| **Filen Desktop Required?** | **No** — independent; open only for Drive tab | **No** — independent; open only for Drive tab |

#### Quick Manual & Verification Commands
- **Run a manual backup right now (`localBackup`):**
  ```powershell
  filen sync
  ```
- **Check automatic run logs & remote folders (read-only):**
  ```powershell
  # Windows (PowerShell)
  Get-Content "$env:APPDATA\filen-cli\logs\sync.log" -Tail 10; filen ls /Auto-Backups
  ```
  ```bash
  # Linux (bash)
  tail -n 10 ~/.config/filen-cli/logs/sync.log && filen ls /Auto-Backups
  ```

---

### Step 3B (Alternative / Fallback): Filen Desktop GUI Sync Pairs

If you only sync small folders (or if a future **Filen Desktop** release adds a configurable sync interval / ships its low-CPU Rust sync engine), you can configure both pairs directly in **Filen Desktop** instead of `@filen/cli` *(never run the same pair simultaneously in both Desktop and CLI)*:

1. Open **Filen Desktop → Settings** → enable **Launch on startup** (minimized to tray) and keep **Disable local trash** set to **`OFF`**.
2. Go to **Syncs → Create** and add **Sync Pair 1 (`OneDrive Full Mirror`)**:
   - **Local Path:** `C:\path\to\OneDrive`
   - **Cloud Path:** `/Auto-Backups/OneDrive-Mirror`
   - **Sync Mode:** **`Local Backup`**
   - **`.filenignore` rules:**
     ```gitignore
     Apps/Joplin/
     Personal Vault/
     Personal Vault*
     .849C9593-D756-4E56-8D6E-42412F2A707B
     desktop.ini
     Thumbs.db
     *.tmp
     ~$*
     node_modules/
     .venv/
     venv/
     __pycache__/
     ```
3. Go to **Syncs → Create** and add **Sync Pair 2 (`Joplin Auto-Backups`)**:
   - **Local Path:** `C:\path\to\JoplinBackups\JoplinBackup`
   - **Cloud Path:** `/Auto-Backups/Joplin-Backup`
   - **Sync Mode:** **`Local Backup`**

---

## 4. Maintenance & Reconciling Deletions

- **Day-to-Day (`localBackup` mode):** Scheduled runs upload only new or changed files while **ignoring local deletions** in the cloud. Confirm **File Versioning** is enabled in your Filen account settings so overwritten/corrupted files can still be rolled back, and treat `localBackup` as deletion-mitigation rather than immutable WORM storage.
- **Quarterly Cleanup ("Evening Out" Both Sides — ~2 Minutes):**
  1. **Pre-flight safety check:**
     - Confirm the OneDrive tray icon says **Your files are synced** (idle), local `OneDrive` shows expected size and solid green checkmarks (**Always keep on this device** still active), and `JoplinBackups\JoplinBackup` contains recent `.7z` snapshots — so a silent OneDrive disconnect can never trigger accidental cloud wipes.
     - Close any portable apps running inside mounted vaults, **lock all Cryptomator vaults**, and verify `vault.cryptomator` & `masterkey.cryptomator` are intact inside each vault root so no `.c9r` chunks are open or metadata accidentally pruned.
  2. **Option 1 — One-command CLI cleanup (recommended):**
     ```powershell
     # Windows (PowerShell)
     python "C:\path\to\scripts\filen_backup\run_filen_backup.py" --local-to-cloud
     ```
     ```bash
     # Linux (bash)
     python3 "$HOME/path/to/scripts/filen_backup/run_filen_backup.py" --local-to-cloud
     ```
     *(Uses a temporary `localToCloud` config copy with all your `ignore` rules and deletes it automatically on exit — impossible to forget to switch `syncPairs.json` back to `localBackup`.)*
  3. **Option 2 — Via Filen Desktop (if using GUI pairs):** Pause both pairs → switch `Local Backup` → **`Local to Cloud`** → unpause until idle → pause and switch right back to **`Local Backup`** → unpause.
  4. **Updating `@filen/cli` & Filen Desktop:** Pure CLI tools do not alert you on updates — check quarterly via `npm outdated -g` *(or **UniGetUI**'s Npm tab on Windows)* and update with `npm install -g @filen/cli@latest` *(avoid WinGet's Bun binary on OneDrive)*, then run one manual `filen sync` to verify `exit code 0` before relying on the scheduled task. *(Check Filen Desktop releases periodically too in case a future version adds native sync intervals or a low-CPU Rust sync engine.)*
  5. **Quarterly Web Check & Restore Drill:** Log into **Filen Web** (resets the 90-day inactivity clock) and *(1–2× per year)* download the latest `all_notebooks.jex.7z` and run `7z t all_notebooks.jex.7z` (integrity check) + a test extraction to prove both the archive and password work.

---

## 5. Disaster Recovery Checklist

> **Bare-Metal Prerequisite (Root Keys):** On a fresh or wiped PC, your **Emergency Sheet / Password Manager master password + 2FA** (holding your Filen login + 2FA, Cryptomator passwords / 24-word recovery keys, Joplin `.7z` Backup Password, and Joplin E2EE password if using live sync) unlocks the entire chain. Install **Filen Desktop** (or `@filen/cli`), **Cryptomator** (+ WinFsp on Windows / FUSE on Linux), **7-Zip**, and **Joplin Desktop** first.

### Restoring Individual Files
- Download directly from Filen Desktop's **Drive** tab or **Filen Web** into a temporary folder, verify integrity, then move back into place.

### Full Bare-Metal Restore (All OneDrive Data & Cryptomator Vaults)
Avoid browser `.zip` downloads for multi-GB folders or Cryptomator vaults — use one-way **`Cloud Backup`** mode (hash-verified and resumable):
1. Create a clean local staging directory: **`C:\Restore\OneDrive`** *(Linux: `/tmp/restore-onedrive` — never download directly into a live syncing OneDrive folder)*.
2. Use **either**:
   - **Filen Desktop → Syncs → Create** (`Local Path: C:\Restore\OneDrive`, `Cloud Path: /Auto-Backups/OneDrive-Mirror`, `Sync Mode: Cloud Backup`), **or**
   - **`@filen/cli` via a temporary `restore.json`** *(works identically on Windows and Linux without drive-letter `:` delimiter conflicts)*:
     ```json
     [
       {
         "local": "C:\\Restore\\OneDrive",
         "remote": "/Auto-Backups/OneDrive-Mirror",
         "syncMode": "cloudBackup"
       }
     ]
     ```
     *(On Linux, swap `"local"` to `"/tmp/restore-onedrive"`.)* Then run `filen sync restore.json` and delete `restore.json` afterward.
3. Wait until the download completes and goes **idle** *(if using Filen Desktop, immediately delete the temporary `Cloud Backup` sync pair afterward — deleting a sync pair never deletes downloaded files)*.
4. Verify your restored files, then move them into your fresh OneDrive / cloud root and restore your normal `localBackup` setup.
5. **Unlock Cryptomator Vaults:** Open **Cryptomator → Add Vault → Open Existing Vault** → select `vault.cryptomator` inside each restored vault folder and unlock with your vault password (or reconstruct `masterkey.cryptomator` with your **24-word recovery key**).

### Restoring Joplin Notes
1. Download the latest `all_notebooks.jex.7z` + `profile.7z` from Filen `/Auto-Backups/Joplin-Backup`.
2. Extract both `.7z` archives with **7-Zip** using your Joplin Backup Password.
3. Launch **Joplin Desktop** once to initialize its profile directory (`%USERPROFILE%\.config\joplin-desktop\` on Windows — confirm your active profile path under **Help → Open Profile Directory**; `~/.config/joplin-desktop/` on Linux), then **quit Joplin completely** (`File → Quit`, including the system tray icon) so it does not overwrite restored settings on exit.
4. Copy **only** the extracted config/plugin files (`plugins\`, `settings.json`, `userchrome.css`, `userstyle.css`, `keymap-desktop.json`) into the profile directory — **never copy an old `database.sqlite` across major Joplin versions** (let Joplin build a clean database via Step 5 so sync state and E2EE keys stay intact) — then reopen Joplin.
5. **Restore notes via ONE route only (never both, or every note will duplicate):**
   - **If primary OneDrive sync is gone/corrupted:** Click **File → Import → JEX - Joplin Export File** and import `all_notebooks.jex`.
   - **If primary OneDrive sync is still intact:** Re-authorize OneDrive sync (`Tools → Options → Synchronisation`) and enter your E2EE master password when prompted.
6. Re-enter your Simple Backup preferences under **Tools → Options → Backup** (~30 seconds, since plugin paths live in `database.sqlite` rather than `settings.json`).

---

## 6. Optional Bonus: Air-Gapped Cold Storage HDD (3-2-1-1-0)

`Local PC + OneDrive + Filen` already provides 3 copies across local disk and 2 independent off-site cloud providers. For a true air-gapped fourth copy on separate physical media (e.g., once a year onto an off-site external HDD):

1. Lock all Cryptomator vaults and trigger one fresh Joplin Simple Backup.
2. *(Optional)* Save a fresh **password-protected encrypted export** of your password manager vault inside an encrypted Cryptomator vault before locking it.
3. On the external HDD, create a dated folder (e.g., `Cold_Backup_YYYY-MM\`) and copy:
   - Your local `OneDrive` folder *(skip `Apps\Joplin\`)*.
   - Your latest **password-encrypted `.7z`** Joplin backup *(never place unencrypted `.jex` archives onto an unencrypted external drive)*.
4. Test-open 1–2 copied files and safely eject — annual check-ins verify drive health before silent hardware failure or bit-rot can occur.
