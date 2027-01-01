# Antigravity — Chat Deletion, Cleanup & Privacy Guide

**Last Updated:** 2027-01-01  
**Applies to:** `~/.gemini/<PROFILE_DIR>/` (`%USERPROFILE%\.gemini\<PROFILE_DIR>\` on Windows; `antigravity` by default — switch `PROFILE_DIR` to `antigravity-cli` or `antigravity-ide` at the top of any script).  
**Related:** [Antigravity Rules & Workspace Architecture Guide](antigravity-rules-workspace-architecture-guide.md) · [Antigravity IDE, Antigravity CLI (`agy`) & VS Code Guide](antigravity-ide-cli-vscode-guide.md)

> **Prerequisites:** **Windows 10/11** (PowerShell) or **Linux** (Bash), **Python 3.9+** (`python` / `python3` in `PATH`), and **Google Antigravity** installed. Replace `<placeholders>` (such as `<conversation-uuid>` or `<PROFILE_DIR>`) with your own values before running commands.

Unified reference for both **online chat deletion** (a reusable `/delete-chat` global skill while Antigravity is open) and **offline deep cleanup** (SQLite `VACUUM`, FTS5 compaction, and bulk orphan/log pruning after closing Antigravity).

---

## 1. Cleanup Coverage Matrix (Online vs. Offline)

> *Observed on current Antigravity Windows builds — internal storage paths, schemas, and log contents are version-dependent and may shift across updates.*

| Location | UI Delete | `/delete-chat` (Online) | Offline Runbook (Part B) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `conversations/<uuid>.db` (`-shm`, `-wal`, `-journal`) | Yes | **Yes** (`ConversationService`) | Read-only reference | Active conversation store is removed via Antigravity. |
| `brain/<uuid>/` & `brain/<uuid>/scratch/` | Yes | **Yes** (pre-cleaned + swept) | Flagged `[MANUAL REVIEW]` | Offline Step 3 never auto-deletes `brain/<uuid>/` folders. |
| `annotations/<uuid>.pbtxt` | Sometimes leftover | **Yes** (swept) | **Yes** (Step 3) | Often left orphaned by UI delete; swept automatically by `/delete-chat`. |
| `implicit/<uuid>.pb` | Sometimes leftover | **Yes** (swept) | **Yes** (Step 3) | Swept automatically by `/delete-chat` (and older orphans via `--clean-all-orphans`). |
| `conversation_summaries.db` (active rows) | Yes | **Yes** (via API) | Untouched | Active rows are removed from `conversation_summaries` and `conversations_fts`. |
| `conversation_summaries.db` (**free pages & FTS5 blocks**) | **No** | **No** (offline only) | **Yes** (Step 2) | Deleted titles, message snippets, and scratch paths remain readable on disk until WAL checkpoint + FTS5 `optimize` + `VACUUM` while Antigravity is closed. |
| `brain/tempmediaStorage/` | **No** | **No** | **Optional** (Step 3) | Opt-in via `CLEAN_TEMPMEDIA = True` (age-gated). |
| `log/cli-*.log*` | **No** | **No** | **Optional** (Step 3) | Mostly UUIDs, timestamps & latency (error traces or tool args may occasionally log paths/snippets); opt-in via `CLEAN_LOGS = True`. |

> **Scope & Privacy Caveat:**
> - `VACUUM` and `unlink()` are **logical/database-level cleanup only** — not cryptographic disk wiping. Deleted bytes can still persist in SQLite temp/WAL reuse, NTFS slack space, MFT records, VSS shadow copies, AV/EDR scan caches, backups, or cloud-sync version history. Rely on full-disk encryption (e.g., BitLocker) for disk-level protection.
> - Compacting `conversation_summaries.db` does **not** scrub unindexed plaintext files outside the DB (such as `antigravity-cli\history.jsonl`, workspace `.gemini\` files, or exported notes).

---

## 2. Part A — Online Chat Deletion (`/delete-chat` Skill)

Use this **while Antigravity is open** for everyday chat deletion plus automatic per-chat leftover sweeping.

### First-Time Setup (Install the Skill)

Create these two files under your global Antigravity skills directory:

- **Skill Instructions:** `~/.gemini/config/skills/delete-chat/SKILL.md` *(`%USERPROFILE%\.gemini\...` on Windows)*
- **Helper Script:** `~/.gemini/config/skills/delete-chat/scripts/delete_chat.py`

Because the skill lives in `~/.gemini/config/skills/` without `disable-slash-command: true`, Antigravity discovers it globally across all workspaces and exposes it as **`/delete-chat`**.

<details>
<summary><strong>Create <code>%USERPROFILE%\.gemini\config\skills\delete-chat\SKILL.md</code></strong> (click to expand)</summary>

````markdown
---
name: delete-chat
description: >-
  Delete an Antigravity conversation (the current chat or another chat by title
  or UUID) via ConversationService and sweep its filesystem leftovers (scratch
  files, orphaned implicit/*.pb, annotations/*.pbtxt, and lingering brain/<uuid>/
  files). Use when the user invokes /delete-chat or asks to delete a chat and
  clean up its leftovers.
---

# Delete Chat & Leftover Cleanup (`/delete-chat`)

Safely deletes a target Antigravity conversation through the local
`ConversationService` API and sweeps chat-specific filesystem leftovers inside
`~/.gemini/antigravity/`.

## Guardrails

1. **Finish all other requested work first when deleting the current chat:**
   If the user asks to perform other tasks *and* delete the current chat,
   complete and verify every other task **before** running `--execute` on
   `current`. Deleting the active conversation immediately removes it and may
   end the session.
2. **Never guess ambiguous targets:** If the user passes a partial title that
   matches multiple chats, run `--dry-run` first and ask which conversation they
   want deleted.
3. **Never touch `conversation_summaries.db` while Antigravity is running:**
   SQLite `VACUUM` / FTS5 compaction must only be run offline after closing
   Antigravity and all background daemons (see *Antigravity — Chat Deletion,
   Cleanup & Privacy Guide*, Part B — Step 2).
4. **Stay scoped:** Only delete files belonging to the target UUID unless the
   user explicitly asks to clean all orphaned `implicit/` and `annotations/`
   files (`--clean-all-orphans`).

---

## Workflow

### 1. Resolve Target & Dry-Run

Determine what the user wants to delete:
- **Current chat:** `--target current` (uses `ANTIGRAVITY_CONVERSATION_ID`).
- **Specific chat by title or UUID:** `--target "<title or uuid>"`.

Run a dry-run first when deleting another chat (or whenever unsure):

```powershell
python "$env:USERPROFILE\.gemini\config\skills\delete-chat\scripts\delete_chat.py" --target "<title-or-uuid-or-current>" --dry-run
```

### 2. Execute Deletion & Leftover Sweep

Once the target is unambiguous (and any other user requests are already done if
deleting `current`), run:

```powershell
python "$env:USERPROFILE\.gemini\config\skills\delete-chat\scripts\delete_chat.py" --target "<title-or-uuid-or-current>" --execute
```

Optional flags:
- `--clean-all-orphans`: Also remove orphaned `implicit/<uuid>.pb` and
  `annotations/<uuid>.pbtxt` files from previously deleted chats (never deletes
  orphaned `brain/<uuid>/` folders belonging to other chats).
- `--profile <dir>`: Target another profile under `~/.gemini/`
  (default: `antigravity`; also supports `antigravity-cli`, `antigravity-ide`).

> [!NOTE]
> If the terminal sandbox blocks `http://$ANTIGRAVITY_LS_ADDRESS` (connection
> refused or HTTP 403), rerun the command outside the sandbox.

### 3. Post-Delete Reminder

If the deleted chat contained sensitive info (tokens, secrets, private notes),
remind the user that `conversation_summaries.db` free pages and FTS5 segments
can only be compacted offline after closing Antigravity (Part B — Step 2 of
*Antigravity — Chat Deletion, Cleanup & Privacy Guide*).
````

</details>

<details>
<summary><strong>Create <code>%USERPROFILE%\.gemini\config\skills\delete-chat\scripts\delete_chat.py</code></strong> (click to expand)</summary>

```python
"""Delete an Antigravity conversation and sweep its filesystem leftovers.

Uses the running Antigravity language server's ConversationService HTTP+JSON API
to locate and delete a conversation, then sweeps leftover scratch, annotations,
implicit, and lingering brain/<uuid>/ artifacts for that UUID.

Never modifies conversation_summaries.db while Antigravity is running.
"""

import argparse
import json
import os
import re
import shutil
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
from pathlib import Path
from typing import Optional

UUID_RE = re.compile(
    r"^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
)
UUID_PREFIX_RE = re.compile(
    r"^([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})(?:$|[._-])",
    re.I,
)
PROFILE_RE = re.compile(r"^[A-Za-z0-9._-]+$")
LOOPBACK_HOSTS = {"127.0.0.1", "localhost", "::1"}


def call_service(method: str, payload: dict) -> dict:
    addr = os.environ.get("ANTIGRAVITY_LS_ADDRESS", "").strip()
    csrf = os.environ.get("ANTIGRAVITY_CSRF_TOKEN", "").strip()
    if not addr or not csrf:
        raise RuntimeError(
            "Missing ANTIGRAVITY_LS_ADDRESS or ANTIGRAVITY_CSRF_TOKEN in environment."
        )
    parsed = urllib.parse.urlsplit(f"http://{addr}")
    if (parsed.hostname or "").lower() not in LOOPBACK_HOSTS:
        raise RuntimeError(
            f"Refusing to send CSRF token to non-loopback address: {addr!r}"
        )
    url = f"http://{addr}/product.v1.ConversationService/{method}"
    req = urllib.request.Request(
        url,
        data=json.dumps(payload).encode("utf-8"),
        method="POST",
        headers={
            "Content-Type": "application/json",
            "Connect-Protocol-Version": "1",
            "x-antigravity-csrf-token": csrf,
        },
    )
    with urllib.request.urlopen(req, timeout=10) as resp:
        raw = resp.read().decode("utf-8").strip()
        return json.loads(raw) if raw else {}


def list_all_conversations() -> list[dict]:
    items: list[dict] = []
    page_token = ""
    while True:
        payload = {"pageSize": 100, "includeArchived": True}
        if page_token:
            payload["pageToken"] = page_token
        data = call_service("ListConversations", payload)
        items.extend(data.get("conversations", []))
        page_token = data.get("nextPageToken", "")
        if not page_token:
            break
    return items


def resolve_target(target: str) -> tuple[str, str]:
    t = target.strip()
    if t.lower() in ("current", "self", "this"):
        cid = os.environ.get("ANTIGRAVITY_CONVERSATION_ID", "").strip()
        if not cid or not UUID_RE.match(cid):
            raise RuntimeError(
                "ANTIGRAVITY_CONVERSATION_ID is missing or not a valid UUID."
            )
        try:
            conv = call_service("GetConversation", {"conversationId": cid})
            title = (
                (conv.get("annotations") or {}).get("title")
                or (conv.get("state") or {}).get("summary")
                or "(untitled)"
            )
        except Exception:
            title = "(current conversation)"
        return cid, title

    if UUID_RE.match(t):
        try:
            conv = call_service("GetConversation", {"conversationId": t})
            title = (
                (conv.get("annotations") or {}).get("title")
                or (conv.get("state") or {}).get("summary")
                or "(untitled)"
            )
            return t, title
        except urllib.error.HTTPError as e:
            raise RuntimeError(f"Conversation UUID {t} not found (HTTP {e.code}).")

    convs = list_all_conversations()
    lower_t = t.lower()

    exact = []
    partial = []
    for c in convs:
        cid = c.get("id", "")
        title = (c.get("annotations") or {}).get("title") or ""
        summary = (c.get("state") or {}).get("summary") or ""
        label = title or summary or "(untitled)"
        if title.lower() == lower_t or summary.lower() == lower_t:
            exact.append((cid, label))
        elif lower_t in title.lower() or lower_t in summary.lower():
            partial.append((cid, label))

    matches = exact if exact else partial
    if not matches:
        raise RuntimeError(f"No conversation matched target {target!r}.")
    if len(matches) > 1:
        lines = [f"Ambiguous target {target!r} matched {len(matches)} conversations:"]
        for cid, label in matches:
            lines.append(f"  - {cid} | {label}")
        raise RuntimeError("\n".join(lines))
    return matches[0]


def resolve_profile_base(profile: str) -> Path:
    if not PROFILE_RE.fullmatch(profile) or profile in (".", ".."):
        raise RuntimeError(f"Invalid profile directory: {profile!r}")
    gemini_root = (Path.home() / ".gemini").resolve()
    base = (gemini_root / profile).resolve()
    if base.parent != gemini_root or not base.is_dir():
        raise RuntimeError(f"Profile directory not found or invalid: {base}")
    return base


def find_chat_files(base: Path, cid: str) -> dict[str, list[Path]]:
    found: dict[str, list[Path]] = {
        "conversations": [],
        "brain": [],
        "scratch": [],
        "implicit": [],
        "annotations": [],
    }
    conv_dir = base / "conversations"
    if conv_dir.is_dir():
        for p in sorted(conv_dir.glob(f"{cid}*")):
            found["conversations"].append(p)

    brain_dir = base / "brain" / cid
    if brain_dir.exists():
        found["brain"].append(brain_dir)
        scratch_dir = brain_dir / "scratch"
        if scratch_dir.is_dir():
            for p in sorted(scratch_dir.rglob("*")):
                if p.is_file() and not p.is_symlink():
                    found["scratch"].append(p)

    for folder in ("implicit", "annotations"):
        sub = base / folder
        if sub.is_dir():
            for p in sorted(sub.glob(f"{cid}*")):
                if p.is_file() and not p.is_symlink():
                    found[folder].append(p)

    return found


def safe_unlink(path: Path) -> bool:
    if path.is_symlink() or not path.exists():
        return False
    try:
        path.unlink()
        return True
    except OSError as e:
        print(f"  [WARN] Could not remove {path}: {e}")
        return False


def safe_rmtree(path: Path, expected_parent: Path) -> bool:
    if not path.exists() or path.is_symlink():
        return False
    resolved = path.resolve()
    if resolved.parent != expected_parent.resolve():
        print(f"  [ABORT] Refusing to remove path outside {expected_parent}: {resolved}")
        return False
    try:
        shutil.rmtree(resolved)
        return True
    except OSError as e:
        print(f"  [WARN] Could not remove directory {resolved}: {e}")
        return False


def extract_uuid(name: str) -> Optional[str]:
    m = UUID_PREFIX_RE.match(name)
    return m.group(1).lower() if m else None


def sweep_other_orphans(base: Path, dry_run: bool) -> int:
    conv_dir = base / "conversations"
    if not conv_dir.is_dir():
        return 0
    active_ids = {u for f in conv_dir.iterdir() if (u := extract_uuid(f.name))}
    if not active_ids:
        print("  [SKIP] No active UUIDs found in conversations/; skipping bulk orphan sweep.")
        return 0
    removed = 0
    for folder in ("implicit", "annotations"):
        sub = base / folder
        if not sub.is_dir():
            continue
        for item in sorted(sub.iterdir()):
            if not item.is_file() or item.is_symlink():
                continue
            uid = extract_uuid(item.name)
            if uid and uid not in active_ids:
                if dry_run:
                    print(f"  [DRY RUN] Would remove orphan {folder}/{item.name}")
                    removed += 1
                else:
                    if safe_unlink(item):
                        print(f"  Removed orphan {folder}/{item.name}")
                        removed += 1
    return removed


def main() -> int:
    sys.stdout.reconfigure(encoding="utf-8")
    parser = argparse.ArgumentParser(
        description="Delete an Antigravity conversation and clean its leftovers."
    )
    parser.add_argument(
        "--target",
        required=True,
        help="Target conversation: 'current', exact UUID, or title substring.",
    )
    parser.add_argument(
        "--profile",
        default="antigravity",
        help="Profile directory under ~/.gemini/ (default: antigravity).",
    )
    mode = parser.add_mutually_exclusive_group(required=True)
    mode.add_argument(
        "--dry-run",
        action="store_true",
        help="Preview target conversation and files without deleting anything.",
    )
    mode.add_argument(
        "--execute",
        action="store_true",
        help="Delete the conversation via API and sweep its leftover files.",
    )
    parser.add_argument(
        "--clean-all-orphans",
        action="store_true",
        help="Also remove orphaned implicit/*.pb and annotations/*.pbtxt from older deleted chats.",
    )
    parser.add_argument(
        "--post-delay",
        type=float,
        default=0.75,
        help="Seconds to wait after DeleteConversation before sweeping leftovers (default: 0.75).",
    )
    args = parser.parse_args()

    try:
        base = resolve_profile_base(args.profile)
        cid, title = resolve_target(args.target)
    except Exception as e:
        print(f"ERROR: {e}", file=sys.stderr)
        return 1

    if not UUID_RE.match(cid):
        print(f"ERROR: Resolved conversation ID is not a valid UUID: {cid!r}", file=sys.stderr)
        return 1

    found = find_chat_files(base, cid)
    print(f"TARGET: {cid} | {title}")
    print(f"PROFILE: {base}")
    for key, paths in found.items():
        if paths:
            print(f"  {key} ({len(paths)}):")
            for p in paths:
                print(f"    - {p}")

    if args.dry_run:
        if args.clean_all_orphans:
            print("\nORPHAN SCAN (other deleted chats):")
            sweep_other_orphans(base, dry_run=True)
        print("\n[DRY RUN] No files or conversations were deleted.")
        return 0

    # 1. Pre-clean scratch files for the target chat
    for sf in found["scratch"]:
        if safe_unlink(sf):
            print(f"Pre-cleaned scratch file: {sf}")

    # 2. Delete conversation via ConversationService
    try:
        call_service("DeleteConversation", {"conversationId": cid})
        print(f"Deleted conversation via ConversationService: {cid}")
    except Exception as e:
        print(f"ERROR: DeleteConversation failed: {e}", file=sys.stderr)
        return 1

    # 3. Brief pause, then sweep any leftover files for this UUID
    if args.post_delay > 0:
        time.sleep(args.post_delay)

    leftovers_removed = 0
    for folder in ("implicit", "annotations"):
        sub = base / folder
        if sub.is_dir():
            for p in sorted(sub.glob(f"{cid}*")):
                if p.is_file() and not p.is_symlink() and safe_unlink(p):
                    print(f"Swept leftover {folder}/{p.name}")
                    leftovers_removed += 1

    brain_dir = base / "brain" / cid
    if brain_dir.exists() and not brain_dir.is_symlink():
        if safe_rmtree(brain_dir, base / "brain"):
            print(f"Swept leftover brain folder: {brain_dir}")
            leftovers_removed += 1

    if args.clean_all_orphans:
        print("\nCLEANING OTHER ORPHANS:")
        leftovers_removed += sweep_other_orphans(base, dry_run=False)

    print(f"\nDONE: Conversation {cid} deleted; {leftovers_removed} leftover item(s) swept.")
    print(
        "NOTE: Live conversation_summaries.db was not modified. For deep SQLite "
        "free-page/FTS5 scrubbing, close Antigravity and run Part B Step 2 from "
        "'Antigravity — Chat Deletion, Cleanup & Privacy Guide'."
    )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

</details>

### Usage in Chat

- **Delete the current chat and its leftovers:**
  - `/delete-chat current` *(or "delete this chat and its leftovers")*
- **Delete another chat by title or UUID:**
  - `/delete-chat "Exact or partial chat title"`
  - `/delete-chat <conversation-uuid>`
- **Also sweep older orphaned `implicit/` & `annotations/` files:**
  - `/delete-chat current --clean-all-orphans`

### Direct Script Usage

*(Requires running inside an Antigravity agent shell where `ANTIGRAVITY_LS_ADDRESS`, `ANTIGRAVITY_CSRF_TOKEN`, and `ANTIGRAVITY_CONVERSATION_ID` are populated.)*

**Windows (PowerShell):**
```powershell
# Preview target conversation & files without deleting anything
python "$env:USERPROFILE\.gemini\config\skills\delete-chat\scripts\delete_chat.py" --target "Chat Title" --dry-run

# Delete target conversation + sweep its leftovers
python "$env:USERPROFILE\.gemini\config\skills\delete-chat\scripts\delete_chat.py" --target "Chat Title" --execute

# Delete current chat + also sweep orphaned implicit/annotations from older deleted chats
python "$env:USERPROFILE\.gemini\config\skills\delete-chat\scripts\delete_chat.py" --target current --execute --clean-all-orphans
```

**Linux (Bash):**
```bash
python3 ~/.gemini/config/skills/delete-chat/scripts/delete_chat.py --target current --execute --clean-all-orphans
```

### Built-In Guardrails

- **Finish other work first on self-delete:** When targeting `current`, the agent completes every other requested task before calling `DeleteConversation`.
- **Ambiguity protection:** Refuses to delete if a partial title matches more than one conversation and lists all candidates instead.
- **Strict path & UUID validation:** Validates full UUID format and `PROFILE_DIR` (`antigravity`, `antigravity-cli`, `antigravity-ide`), rejects symlinks, and never touches paths outside `~/.gemini/<profile>/`.
- **Never modifies live `conversation_summaries.db`:** Preserves DB integrity while Antigravity is open (use **Part B — Step 2** offline when deep scrubbing is needed).
- **Partial-failure recovery:** If `/delete-chat` fails partway through after removing `conversations/<uuid>.db`, any remaining `brain/<uuid>/` folder is flagged as `[MANUAL REVIEW]` by **Part B — Step 3**.

---

## 3. Part B — Offline Deep Cleanup & Privacy Runbook

Use this **after closing Antigravity** when you want to wipe residual deleted chat text from `conversation_summaries.db` (after sensitive sessions) or run a periodic disk-hygiene pass.

### Before You Start

- **Close Antigravity & background daemons first:** Closing the UI doesn't always stop background CLI, Electron, or language-server processes immediately, and cloud-sync clients (OneDrive/Dropbox) can also hold locks during `VACUUM`. Check before Step 2:
  - **Windows (PowerShell):**
    ```powershell
    Get-Process | Where-Object { $_.ProcessName -match 'antigravity|agy|language_server' } | Select-Object ProcessName, Id
    ```
  - **Linux (Bash):**
    ```bash
    pgrep -af 'antigravity|agy|language_server'
    ```
- **Audit read-only first** (Step 1) and **never manually delete** active files in `conversations/`, `brain/<active-uuid>/`, `config/`, or `conversation_summaries.db`.
- **Running Part B scripts on Linux (Bash):** All three Python scripts below are cross-platform (`Path.home()`). On **Windows**, run the PowerShell `@' ... '@ | python -` blocks as-is; on **Linux**, paste the exact same Python body inside `python3 - <<'EOF'` … `EOF`.

---

### Step 1 — Read-Only Audit (Python)

Inspects orphaned UUID files, `brain/tempmediaStorage/`, rotated logs, and `conversation_summaries.db` stats without modifying anything:

```powershell
@'
import os, re, sqlite3
from pathlib import Path

PROFILE_DIR = "antigravity" # Allowed: "antigravity", "antigravity-cli", "antigravity-ide"
if PROFILE_DIR not in {"antigravity", "antigravity-cli", "antigravity-ide"}:
    raise SystemExit(f"ABORT: Unknown PROFILE_DIR: {PROFILE_DIR!r}")

base = Path.home() / ".gemini" / PROFILE_DIR
conv_dir = base / "conversations"
if not conv_dir.is_dir():
    raise SystemExit(f"ERROR: Missing conversations directory: {conv_dir}")

uuid_re = re.compile(r"^([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})(?:$|[._-])", re.I)
extract_uuid = lambda name: m.group(1).lower() if (m := uuid_re.match(name)) else None

# Match any file or subdir in conversations/ (.db, -shm, -wal, -journal, .pb, .tmp, subdirs)
active_ids = {u for p in conv_dir.iterdir() if (u := extract_uuid(p.name))}
print(f"Profile: {PROFILE_DIR} | Active conversations: {len(active_ids)}")

for folder in ("brain", "annotations", "implicit", "presence"):
    p = base / folder
    if not p.is_dir():
        continue
    orphans = sorted(item.name for item in p.iterdir() if (u := extract_uuid(item.name)) and u not in active_ids)
    print(f"  {folder}/ orphans: {len(orphans)}")
    for o in orphans:
        print(f"    - {o}")

tms = base / "brain" / "tempmediaStorage"
if tms.is_dir():
    tms_files = [f for f in tms.iterdir() if f.is_file()]
    print(f"  brain/tempmediaStorage/: {len(tms_files)} file(s) ({sum(f.stat().st_size for f in tms_files)/1024:.1f} KB)")

log_dir = base / "log"
if log_dir.is_dir():
    logs = [f for f in log_dir.iterdir() if f.is_file() and f.name.startswith("cli-") and (f.name.endswith(".log") or ".log." in f.name)]
    print(f"  log/cli-*.log*: {len(logs)} file(s)")

db_path = base / "conversation_summaries.db"
if db_path.is_file():
    try:
        conn = sqlite3.connect(db_path.resolve().as_uri() + "?mode=ro", uri=True)
        try:
            cur = conn.cursor()
            tables = {r[0] for r in cur.execute("SELECT name FROM sqlite_master WHERE type='table'")}
            jm = cur.execute("PRAGMA journal_mode").fetchone()[0]
            pc = cur.execute("PRAGMA page_count").fetchone()[0]
            fc = cur.execute("PRAGMA freelist_count").fetchone()[0]
            ps = cur.execute("PRAGMA page_size").fetchone()[0]
            cs = cur.execute("SELECT COUNT(*) FROM conversation_summaries").fetchone()[0] if "conversation_summaries" in tables else "n/a"
            fts = cur.execute("SELECT COUNT(*) FROM conversations_fts").fetchone()[0] if "conversations_fts" in tables else "n/a"
            fts_blocks = cur.execute("SELECT COUNT(*) FROM conversations_fts_data").fetchone()[0] if "conversations_fts_data" in tables else "n/a"
        finally:
            conn.close()
        sidecars = {
            ext: (f"{sp.stat().st_size/1024:.1f} KB" if (sp := db_path.with_name(db_path.name + ext)).is_file() else "absent")
            for ext in ("-wal", "-shm", "-journal")
        }
        print(
            f"\nconversation_summaries.db: {pc*ps/1048576:.2f} MB total, "
            f"{fc*ps/1048576:.2f} MB free pages ({fc}/{pc}), "
            f"journal_mode={jm}, wal={sidecars['-wal']}, shm={sidecars['-shm']}, journal={sidecars['-journal']}, "
            f"summaries={cs}, fts_rows={fts}, fts_data_blocks={fts_blocks}"
        )
    except sqlite3.OperationalError as e:
        print(f"\nWARNING: Read-only open failed ({e}). (A WAL DB without a writable -shm can fail ?mode=ro; close Antigravity and run Step 2.)")
'@ | python -
```

---

### Step 2 — Compact & Vacuum `conversation_summaries.db`

**Close Antigravity and pause any cloud-sync touching `.gemini` first** (`VACUUM` needs ~2× the DB size in free disk space, plus ~1× for the temporary backup).

Flow:
1. Checks running processes (`tasklist` on Windows, `ps -eo comm=` on Linux) for `antigravity` / `agy` / `language_server` and aborts if found *(best-effort; if another worker/AV/sync process holds a lock, Step 2's WAL checkpoint `busy != 0` aborts safely — use Sysinternals `handle.exe` on Windows or `lsof` on Linux if you need to identify an unknown locker)*.
2. Opens the DB in autocommit mode (`PRAGMA busy_timeout = 15000`) and runs `PRAGMA wal_checkpoint(TRUNCATE)` **first** (aborting if `busy != 0`, which catches any remaining locker).
3. Takes a verified snapshot backup via `conn.backup(dst)` into your OS temp directory (`%LOCALAPPDATA%\Temp` on Windows, `/tmp` on Linux) and checks `PRAGMA integrity_check == [("ok",)]` on the backup (unlinking partial backups on failure). *(Privacy tradeoff: this temporary backup is unencrypted in temp storage until deleted — remove it right after verifying integrity.)*
4. Runs FTS5 `optimize` (inside `try/except sqlite3.DatabaseError`), `VACUUM` (rewriting a fresh compacted DB file), final `wal_checkpoint(TRUNCATE)`, and full multi-row `PRAGMA integrity_check`.
5. On error, closes `conn`, preserves the full traceback via bare `raise`, and gates rollback advice on `db_mutated` so you never overwrite an untouched/valid DB.

```powershell
@'
import csv, datetime, os, re, shlex, sqlite3, subprocess, tempfile, traceback
from pathlib import Path

PROFILE_DIR = "antigravity"     # Allowed: "antigravity", "antigravity-cli", "antigravity-ide"
ALLOW_RUNNING_PROCESSES = False # Set True only if you intentionally bypass the process check

if PROFILE_DIR not in {"antigravity", "antigravity-cli", "antigravity-ide"}:
    raise SystemExit(f"ABORT: Unknown PROFILE_DIR: {PROFILE_DIR!r}")

db_path = Path.home() / ".gemini" / PROFILE_DIR / "conversation_summaries.db"
if not db_path.is_file():
    raise SystemExit(f"ERROR: DB not found: {db_path}")

# 1. Check for running Antigravity / CLI / language-server processes
if not ALLOW_RUNNING_PROCESSES:
    if os.name == "nt":
        tl = subprocess.run(["tasklist", "/FO", "CSV", "/NH"], capture_output=True, text=True, check=False)
        running = sorted({
            row[0] for row in csv.reader(tl.stdout.splitlines())
            if row and re.search(r"antigravity|agy|language_server", row[0], re.I)
        })
    else:
        ps = subprocess.run(["ps", "-eo", "comm="], capture_output=True, text=True, check=False)
        running = sorted({
            line.strip() for line in ps.stdout.splitlines()
            if line.strip() and re.search(r"antigravity|agy|language_server", line.strip(), re.I)
        })
    if running:
        raise SystemExit(f"ABORT: Matching processes still running: {running}. Close them first (or set ALLOW_RUNNING_PROCESSES = True).")

local_tmp = (Path(os.environ["LOCALAPPDATA"]) / "Temp") if (os.name == "nt" and os.environ.get("LOCALAPPDATA")) else Path(tempfile.gettempdir())
local_tmp.mkdir(parents=True, exist_ok=True)
bak_path = local_tmp / f"conversation_summaries_backup_{datetime.datetime.now().strftime('%Y%m%d_%H%M%S')}.db"

if os.name == "nt":
    ps_q = lambda p: "'" + str(p).replace("'", "''") + "'"
    restore_cmd = (
        f"Remove-Item -Force -ErrorAction SilentlyContinue {ps_q(str(db_path) + '-wal')},{ps_q(str(db_path) + '-shm')},{ps_q(str(db_path) + '-journal')}; "
        f"Copy-Item -Force {ps_q(bak_path)} {ps_q(db_path)}"
    )
    delete_bak_cmd = f"Remove-Item -Force {ps_q(bak_path)}"
else:
    q = lambda p: shlex.quote(str(p))
    restore_cmd = (
        f"rm -f {q(str(db_path) + '-wal')} {q(str(db_path) + '-shm')} {q(str(db_path) + '-journal')} && "
        f"cp -f {q(bak_path)} {q(db_path)}"
    )
    delete_bak_cmd = f"rm -f {q(bak_path)}"

before_mb = db_path.stat().st_size / 1048576
conn = sqlite3.connect(str(db_path), timeout=15.0, isolation_level=None)
ic_rows, ic_ok, bak_verified, db_mutated = [], False, False, False
try:
    conn.execute("PRAGMA busy_timeout = 15000")
    tables = {r[0] for r in conn.execute("SELECT name FROM sqlite_master WHERE type='table'")}
    jm = conn.execute("PRAGMA journal_mode").fetchone()[0]

    # 2. Checkpoint WAL BEFORE backup or mutation (catches active locks cleanly)
    if jm.lower() == "wal":
        busy, log_frames, ckpt_frames = conn.execute("PRAGMA wal_checkpoint(TRUNCATE)").fetchone()
        if busy != 0:
            raise RuntimeError(f"DB is still busy (busy={busy}, log={log_frames}, ckpt={ckpt_frames}); close all lockers/cloud-sync and retry.")

    # 3. Verified pre-VACUUM snapshot backup (unlinks partial file on failure)
    dst = sqlite3.connect(str(bak_path), timeout=15.0, isolation_level=None)
    try:
        conn.backup(dst)
        bak_ic = dst.execute("PRAGMA integrity_check").fetchall()
    except Exception:
        dst.close()
        bak_path.unlink(missing_ok=True)
        raise
    else:
        dst.close()

    if not bak_path.is_file() or bak_path.stat().st_size == 0 or bak_ic != [("ok",)]:
        bak_path.unlink(missing_ok=True)
        raise RuntimeError(f"Backup snapshot failed verification (integrity={bak_ic[:3]}); aborted before modifying live DB.")
    bak_verified = True
    print(f"Verified backup created: {bak_path} ({bak_path.stat().st_size / 1048576:.2f} MB)")

    # 4. Optimize FTS5 & VACUUM (rewrites a fresh compacted DB file)
    db_mutated = True
    if "conversations_fts" in tables:
        try:
            conn.execute("INSERT INTO conversations_fts(conversations_fts) VALUES('optimize')")
        except sqlite3.DatabaseError as fts_err:
            print(f"WARNING: FTS5 optimize skipped ({fts_err}); continuing with VACUUM (VACUUM alone won't clear unmerged FTS5 postings).")

    conn.execute("VACUUM")
    if jm.lower() == "wal":
        conn.execute("PRAGMA wal_checkpoint(TRUNCATE)")

    # 5. Full multi-row integrity check
    ic_rows = conn.execute("PRAGMA integrity_check").fetchall()
    ic_ok = (ic_rows == [("ok",)])
    fc = conn.execute("PRAGMA freelist_count").fetchone()[0]
    cs = conn.execute("SELECT COUNT(*) FROM conversation_summaries").fetchone()[0] if "conversation_summaries" in tables else "n/a"
    fts = conn.execute("SELECT COUNT(*) FROM conversations_fts").fetchone()[0] if "conversations_fts" in tables else "n/a"
except Exception:
    conn.close()
    print("\nERROR during DB cleanup:")
    traceback.print_exc()
    if not db_mutated:
        print("Live DB was NOT modified; no restore needed.")
        if bak_path.is_file():
            print(f"Remove unused backup:\n  {delete_bak_cmd}")
    else:
        print("Note: SQLite rolls back aborted VACUUM/transactions. Run Step 1 first — DO NOT overwrite a still-valid DB.")
        if bak_verified and bak_path.is_file() and bak_path.stat().st_size > 0:
            print(f"Only if the live DB is corrupted, confirm Antigravity is still closed and restore:\n  {restore_cmd}")
            print(f"Otherwise remove the unused backup:\n  {delete_bak_cmd}")
    raise
finally:
    conn.close()

after_mb = db_path.stat().st_size / 1048576
sidecars = {
    ext: (f"{sp.stat().st_size} B" if (sp := db_path.with_name(db_path.name + ext)).is_file() else "absent")
    for ext in ("-wal", "-shm", "-journal")
}
print(
    f"Done: {before_mb:.2f} MB -> {after_mb:.2f} MB | journal={jm} | "
    f"wal={sidecars['-wal']}, shm={sidecars['-shm']}, journal_file={sidecars['-journal']} | "
    f"freelist={fc} | integrity={'ok' if ic_ok else 'FAILED'} | summaries={cs} | fts_rows={fts}"
)

bak_valid = bak_verified and bak_path.is_file() and bak_path.stat().st_size > 0
if not ic_ok:
    print("\nWARNING: PRAGMA integrity_check FAILED:")
    for row in ic_rows[:20]:
        print(" ", row[0])
    if bak_valid:
        print(f"\nConfirm Antigravity is stopped and restore from backup:\n  {restore_cmd}")
    raise SystemExit(2)

if bak_valid:
    print(f"\nIntegrity is OK. Confirm DB size ({after_mb:.2f} MB) and row counts match Step 1, then delete the unencrypted backup immediately:\n  {delete_bak_cmd}")
    print(f"\nOnly if row counts dropped unexpectedly, confirm Antigravity is stopped and restore:\n  {restore_cmd}")
'@ | python -
```

---

### Step 3 — Clean Orphaned Files, `tempmediaStorage` & Old Logs (Optional)

**Run with Antigravity closed.** Defaults to **`DRY_RUN = True`**, **`CLEAN_TEMPMEDIA = False`**, and **`CLEAN_LOGS = False`** so flipping `DRY_RUN = False` only removes verified `implicit/` and `annotations/` orphans unless you explicitly opt into `tempmediaStorage` or log pruning. `conversations/` is treated as the source of truth for active UUIDs (if you manually delete a `.db` outside Antigravity, Step 3 treats its `implicit/`/`annotations/` files as orphans and flags `brain/<uuid>/` as `[MANUAL REVIEW]`). Orphaned `brain/<uuid>/` folders are never auto-deleted.

```powershell
@'
import os, re, time
from pathlib import Path

PROFILE_DIR = "antigravity"       # Allowed: "antigravity", "antigravity-cli", "antigravity-ide"
DRY_RUN = True                    # Flip to False to actually delete
ALLOW_EMPTY_CONVERSATIONS = False # Guard against missing/empty conversations/
CLEAN_TEMPMEDIA = False           # Flip to True to clear top-level brain/tempmediaStorage files older than TEMPMEDIA_MAX_AGE_DAYS
TEMPMEDIA_MAX_AGE_DAYS = 7
CLEAN_LOGS = False                # Flip to True to prune old cli-*.log* files (keeps newest KEEP_RECENT_LOGS)
KEEP_RECENT_LOGS = 5              # Preserves recent debug/crash logs (set to 1 to keep only the newest log)

if PROFILE_DIR not in {"antigravity", "antigravity-cli", "antigravity-ide"}:
    raise SystemExit(f"ABORT: Unknown PROFILE_DIR: {PROFILE_DIR!r}")

base = Path.home() / ".gemini" / PROFILE_DIR
conv_dir = base / "conversations"
if not conv_dir.is_dir():
    raise SystemExit(f"ABORT: conversations/ directory not found: {conv_dir}")

uuid_re = re.compile(r"^([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})(?:$|[._-])", re.I)
extract_uuid = lambda name: m.group(1).lower() if (m := uuid_re.match(name)) else None

active_ids = {u for p in conv_dir.iterdir() if (u := extract_uuid(p.name))}
if not active_ids and not ALLOW_EMPTY_CONVERSATIONS:
    raise SystemExit("ABORT: conversations/ has no recognizable active UUIDs (set ALLOW_EMPTY_CONVERSATIONS = True to override).")

categories = ["implicit orphan", "annotations orphan", "tempmediaStorage", "old log"]
stats_count = {c: 0 for c in categories}
stats_bytes = {c: 0 for c in categories}

def dir_size_and_count(root: Path):
    total_b, total_n = 0, 0
    for dp, _, fns in os.walk(root, followlinks=False):
        for fn in fns:
            fp = Path(dp) / fn
            if not fp.is_symlink():
                try:
                    total_b += fp.stat().st_size
                    total_n += 1
                except OSError:
                    pass
    return total_b, total_n

def remove_file(path: Path, label: str):
    if path.is_symlink():
        return
    sz = path.stat().st_size if path.exists() else 0
    if DRY_RUN:
        print(f"[DRY RUN] Would remove {label} ({sz/1024:.1f} KB): {path}")
        stats_count[label] += 1
        stats_bytes[label] += sz
        return
    try:
        path.unlink()
        print(f"Removed {label} ({sz/1024:.1f} KB): {path}")
        stats_count[label] += 1
        stats_bytes[label] += sz
    except OSError as e:
        print(f"Skipped {label} (in use / error): {path} -> {e}")

# 1. Flag orphaned brain/<uuid>/ folders for manual review (never auto-deleted)
brain_dir = base / "brain"
if brain_dir.is_dir():
    for item in sorted(brain_dir.iterdir()):
        if item.is_dir() and not item.is_symlink() and (u := extract_uuid(item.name)) and u not in active_ids:
            b_sz, b_cnt = dir_size_and_count(item)
            print(f"[MANUAL REVIEW] Orphaned brain folder ({b_sz/1048576:.2f} MB, {b_cnt} file(s)): {item}")

# 2. Orphaned implicit/ and annotations/ files
for folder in ("implicit", "annotations"):
    p = base / folder
    if p.is_dir():
        for item in sorted(p.iterdir()):
            if item.is_file() and not item.is_symlink() and (u := extract_uuid(item.name)) and u not in active_ids:
                remove_file(item, f"{folder} orphan")

# 3. Optional: stale top-level files in brain/tempmediaStorage/ (nested dirs skipped)
if CLEAN_TEMPMEDIA:
    tms = base / "brain" / "tempmediaStorage"
    if tms.is_dir():
        cutoff = time.time() - (TEMPMEDIA_MAX_AGE_DAYS * 86400)
        for item in sorted(tms.iterdir()):
            if item.is_dir():
                print(f"[MANUAL REVIEW] Skipped tempmediaStorage subdir: {item}")
            elif item.is_file() and item.stat().st_mtime < cutoff:
                remove_file(item, "tempmediaStorage")

# 4. Optional: rotated daemon logs (sorted by mtime; keeps newest KEEP_RECENT_LOGS)
kept_logs = 0
if CLEAN_LOGS:
    log_dir = base / "log"
    if log_dir.is_dir():
        logs = sorted(
            (f for f in log_dir.iterdir() if f.is_file() and f.name.startswith("cli-") and (f.name.endswith(".log") or ".log." in f.name)),
            key=lambda f: (f.stat().st_mtime, f.name),
        )
        keep = max(1, KEEP_RECENT_LOGS)
        kept_logs = min(len(logs), keep)
        for old_log in logs[:-keep]:
            remove_file(old_log, "old log")

mode = "DRY RUN SUMMARY" if DRY_RUN else "CLEANUP SUMMARY"
total_files = sum(stats_count.values())
total_bytes = sum(stats_bytes.values())
print(f"\n=== {mode} (profile={PROFILE_DIR}) ===")
for label in categories:
    if label == "tempmediaStorage" and not CLEAN_TEMPMEDIA:
        extra = " (disabled)"
    elif label == "old log":
        extra = f" (keeping newest {kept_logs})" if CLEAN_LOGS else " (disabled)"
    else:
        extra = ""
    print(f"  {label}: {stats_count[label]} file(s), {stats_bytes[label]/1024:.1f} KB{extra}")
print(f"  TOTAL: {total_files} file(s), {total_bytes/1048576:.2f} MB ({total_bytes/1024:.1f} KB)")
'@ | python -
```

---

## 4. Extra Places to Remember

- **Temp backups (`conversation_summaries_backup_*.db` in `%LOCALAPPDATA%\Temp` on Windows / `/tmp` on Linux):** Check occasionally that no leftover Step 2 backups remain after verifying DB integrity.
- **Workspace `.gemini/` folder:** Check if your project root has a local `.gemini/` directory with temporary artifacts or rules.
- **Antigravity CLI (`~/.gemini/antigravity-cli/`):** Set `PROFILE_DIR = "antigravity-cli"` in Part B Steps 1–3, and separately review its unindexed plaintext `history.jsonl`.
- **Legacy IDE folder (`~/.gemini/antigravity-ide/`):** Set `PROFILE_DIR = "antigravity-ide"` in Part B Steps 1 and 3 if you still use older IDE sessions.
- **Meta-reminder:** If you ask an AI chat to inspect or list your deleted chats, that inspection chat's own transcript will mention the IDs/titles you looked up until that chat is also deleted and vacuumed.
