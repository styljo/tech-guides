# Joplin Maintenance & Health Check

**Last Reviewed:** 2027-01-01

A practical maintenance toolkit for keeping Joplin lean, sync-healthy, and free of broken attachments, hidden orphaned notes, or Desktop-vs-Mobile count mismatches.

---

## 1. Preventive Settings (Set Once)

- Keep **Tools → Options → Note → Resize large images** on **Always resize** *(handles oversized images automatically)*.
- Keep **Trash** & **Note History** at **14 days** and **Backup** at **24h / Keep 7 / Only on change**.
- Paste web pages with `Ctrl+Shift+V` (plain text) or **Clip simplified page**.
- **Occasional non-image check (optional):** Because `Always resize` only affects images, check **Tools → Note attachments** (sort by **Size**) every few months if you attach PDFs, videos, or archives *(note: deleted attachments remain listed until your Note History retention window expires)*.

---

## 2. Full Broken-Link & 0-Byte Resource Check (Windows PowerShell)

1. Run **File → Export all → MD - Markdown** into a **non-cloud-synced, user-private local temp folder** (e.g., `%LOCALAPPDATA%\Temp\joplin_export_check` — avoids Windows 11 OneDrive Desktop sync uploading your plaintext notes).
2. Close `broken_links_full.csv` in Excel if it is open from a previous run (Excel locks open CSV files on Windows), then open **PowerShell**, update `$folder` if needed, and run:

```powershell
$workDir = Join-Path $env:LOCALAPPDATA 'Temp\joplin_export_check'
$folder  = $workDir.TrimEnd('\')   # Change if you exported elsewhere
$root    = "\\?\$folder"
$resDir  = "$root\_resources"
$csvOut  = Join-Path $env:LOCALAPPDATA 'Temp\broken_links_full.csv'

# Explicit case-insensitive dictionary (matches Windows NTFS) + supports nested _resources
$resSizes = New-Object 'System.Collections.Generic.Dictionary[string,long]' ([System.StringComparer]::OrdinalIgnoreCase)
if ([System.IO.Directory]::Exists($resDir)) {
  [System.IO.Directory]::EnumerateFiles($resDir, '*', 'AllDirectories') | ForEach-Object {
    $relRes = $_.Substring($resDir.Length + 1).Replace('\', '/')
    $resSizes[$relRes] = (New-Object System.IO.FileInfo $_).Length
  }
}

# Separate patterns so spaces and parentheses inside HTML quotes or Markdown links don't truncate
$htmlResRx = '(?:src|href)=["''][^"'']*_resources/([^"'']+)["'']'
$mdResRx   = '\]\([^)\r\n]*_resources/((?:[^()\r\n]|\([^()\r\n]*\))+)\)'

$results = [System.IO.Directory]::EnumerateFiles($root, '*.md', 'AllDirectories') | ForEach-Object {
  $relNote = $_.Substring($root.Length + 1)
  $i = 0
  foreach ($line in [System.IO.File]::ReadAllLines($_)) {
    $i++

    # 1. Unresolved Joplin internal IDs (broken/unmapped note or resource links Joplin couldn't rewrite on export)
    foreach ($m in [regex]::Matches($line, ':/[0-9a-f]{32}')) {
      [PSCustomObject]@{ Type = 'UnresolvedID'; Note = $relNote; Line = $i; Target = $m.Value }
    }

    # 2. Local _resources links (missing files or 0-byte files)
    $targets = New-Object System.Collections.Generic.List[string]
    foreach ($m in [regex]::Matches($line, $htmlResRx)) { $targets.Add($m.Groups[1].Value) }
    foreach ($m in [regex]::Matches($line, $mdResRx))   { $targets.Add($m.Groups[1].Value) }
    foreach ($raw in $targets) {
      $clean = (($raw -replace '\s+["''].*$', '') -split '[#?]', 2)[0]
      try { $fn = [System.Net.WebUtility]::HtmlDecode([uri]::UnescapeDataString($clean)) }
      catch { $fn = [System.Net.WebUtility]::HtmlDecode($clean) }
      if (-not $resSizes.ContainsKey($fn)) {
        [PSCustomObject]@{ Type = 'MissingResourceFile'; Note = $relNote; Line = $i; Target = $fn }
      } elseif ($resSizes[$fn] -eq 0) {
        [PSCustomObject]@{ Type = 'Empty0ByteFile'; Note = $relNote; Line = $i; Target = $fn }
      }
    }

    # 3. External Web Images
    foreach ($m in [regex]::Matches($line, '(!\[[^\]]*\]\(https?://[^)]+\)|<img[^>]+src=["'']https?://[^"'']+["''])')) {
      [PSCustomObject]@{ Type = 'ExternalWebImage'; Note = $relNote; Line = $i; Target = $m.Value }
    }
  }
}

$results = @($results)
$csvEnc  = if ($PSVersionTable.PSVersion.Major -ge 7) { 'utf8BOM' } else { 'UTF8' }   # UTF-8 with BOM so Excel displays non-ASCII filenames cleanly
if ($results.Count -gt 0) {
  # Neutralize leading formula characters (=, +, -, @) so Excel never executes untrusted strings from clipped pages
  $safeResults = $results | ForEach-Object {
    [PSCustomObject]@{
      Type   = $_.Type
      Note   = if ($_.Note -match '^\s*[=+\-@]')   { "'" + $_.Note }   else { $_.Note }
      Line   = $_.Line
      Target = if ($_.Target -match '^\s*[=+\-@]') { "'" + $_.Target } else { $_.Target }
    }
  }
  $safeResults | Export-Csv $csvOut -NoTypeInformation -Encoding $csvEnc
} else {
  'Type,Note,Line,Target' | Set-Content $csvOut -Encoding $csvEnc
}
Write-Output "Done: $($results.Count) items written to $csvOut"
```

3. Open **`%LOCALAPPDATA%\Temp\broken_links_full.csv`** (opens cleanly in Excel with non-ASCII filenames intact and filterable by `Type`), then delete both the temporary export folder and CSV when done.

### CSV `Type` Legend

| `Type` | What It Means |
| :--- | :--- |
| `UnresolvedID` | Broken/unmapped Joplin internal link (`:/<32-hex-id>`) that couldn't be rewritten on export |
| `MissingResourceFile` | Note links to a file in `_resources/` that doesn't exist in the export |
| `Empty0ByteFile` | Referenced attachment exists in `_resources/` but is `0 bytes` (corrupted/empty) |
| `ExternalWebImage` | Image loaded from an external `http(s)://` URL instead of saved locally in Joplin |

---

## 3. Orphaned Note, Hidden-Trash & Sync-Parity Forensics (SQLite + Web Clipper API)

Run this check whenever **Desktop and Mobile note counts disagree after a full sync**, or if you suspect a deleted nested notebook left invisible "ghost" subfolders or notes behind in Joplin's database.

### 3.1 Locate `database.sqlite` Safely

1. In Joplin Desktop, open **Help → Open Profile Directory** *(default path on Windows: `%USERPROFILE%\.config\joplin-desktop\`; on Linux/macOS: `~/.config/joplin-desktop/`)*.
2. Locate **`database.sqlite`** inside that folder.
3. **Critical Safety Rule:** **Never edit or delete rows directly inside `database.sqlite`.** Raw SQL edits bypass Joplin's sync state (`sync_items` and remote timestamps), causing deleted items to resurrect or desync mobile clients. Always inspect a **read-only copy** (or quit Joplin completely via **File → Quit** first), and perform any actual fix through Joplin's UI or local Web Clipper API below.

### 3.2 The `WITH RECURSIVE` Orphan & Hidden-Trash X-Ray Query

This read-only SQLite query checks two things at once:
1. Your exact **Active vs. Trashed** note totals (to verify 1-to-1 sync parity with Mobile).
2. Every active folder or note (`deleted_time = 0`) whose `parent_id` points to a missing notebook, a trashed notebook, or a subfolder trapped under a trashed/orphaned ancestor.

A 100% healthy database returns **`0` rows** for Query 2.

```sql
-- 1. Active vs. trashed note counts (compare active_notes with Mobile / Sync Status)
SELECT
  COALESCE(SUM(CASE WHEN deleted_time = 0 THEN 1 ELSE 0 END), 0) AS active_notes,
  COALESCE(SUM(CASE WHEN deleted_time > 0 THEN 1 ELSE 0 END), 0) AS trashed_notes,
  COUNT(*) AS total_notes
FROM notes;

-- 2. X-Ray: find orphaned folders & notes (missing parent OR trapped under a trashed/broken ancestor)
WITH RECURSIVE folder_chain(id, title, parent_id, deleted_time, is_broken, depth) AS (
  -- Anchor: top-level notebooks
  SELECT
    id, title, parent_id, deleted_time,
    CASE WHEN deleted_time > 0 THEN 1 ELSE 0 END AS is_broken,
    0 AS depth
  FROM folders
  WHERE COALESCE(parent_id, '') = ''

  UNION ALL

  -- Walk down child notebooks while propagating any trashed ancestor flag
  SELECT
    f.id, f.title, f.parent_id, f.deleted_time,
    CASE WHEN fc.is_broken = 1 OR f.deleted_time > 0 THEN 1 ELSE 0 END AS is_broken,
    fc.depth + 1
  FROM folders f
  JOIN folder_chain fc ON f.parent_id = fc.id
  WHERE fc.depth < 30
)
-- A. Active folders unreachable from root OR sitting inside a trashed/broken ancestor
SELECT 'OrphanedFolder' AS issue_type, f.id, f.title, f.parent_id
FROM folders f
LEFT JOIN folder_chain fc ON f.id = fc.id
WHERE f.deleted_time = 0
  AND (fc.id IS NULL OR fc.is_broken = 1)

UNION ALL

-- B. Active notes whose parent folder is missing, trashed, or under a broken ancestor
SELECT 'OrphanedNote' AS issue_type, n.id, n.title, n.parent_id
FROM notes n
LEFT JOIN folder_chain fc ON n.parent_id = fc.id
WHERE n.deleted_time = 0
  AND (fc.id IS NULL OR fc.is_broken = 1);
```

### 3.3 Two Ways to Run the X-Ray Query

#### Option A — DB Browser for SQLite (GUI / Offline Portable)

1. Quit Joplin (**File → Quit**) — or copy `database.sqlite` *(along with `database.sqlite-wal` and `database.sqlite-shm` if present)* — to a non-cloud-synced local temp folder (e.g., `%LOCALAPPDATA%\Temp\db_check\`, not `Desktop` if OneDrive Desktop sync is enabled).
2. Launch **DB Browser for SQLite** → **Open Database (Read Only)** → select the copied file.
3. Open the **Execute SQL** tab, paste the SQL block from Section 3.2, and press **`F5`**.
4. Delete the temporary `db_check` copy when finished.

#### Option B — Zero-Download Python Check (Windows & Linux)

If Python 3 is installed, run this pure cross-platform Python check *(best run when Joplin is idle and not actively syncing, or after **File → Quit**)* — it copies `database.sqlite` *(plus any `-wal`/`-shm` sidecars if Joplin is open)* into an auto-deleted temporary directory, opens the copy strictly read-only via `sqlite3`, and prints your counts + any orphans. On **Windows**, run the PowerShell block below as-is; on **Linux/macOS (Bash)**, paste the exact same Python body inside `python3 - <<'EOF'` … `EOF`:

```powershell
@'
import pathlib, shutil, sqlite3, tempfile

src = pathlib.Path.home() / ".config" / "joplin-desktop" / "database.sqlite"
with tempfile.TemporaryDirectory(prefix="joplin_xray_") as td:
    tmp = pathlib.Path(td) / "database.sqlite"
    shutil.copy2(src, tmp)
    for ext in ("-wal", "-shm"):
        sidecar = src.with_name(src.name + ext)
        if sidecar.is_file():
            shutil.copy2(sidecar, tmp.with_name(tmp.name + ext))

    con = sqlite3.connect(tmp.resolve().as_uri() + "?mode=ro", uri=True)
    try:
        cur = con.cursor()
        counts = cur.execute("""
        SELECT
          COALESCE(SUM(CASE WHEN deleted_time = 0 THEN 1 ELSE 0 END), 0),
          COALESCE(SUM(CASE WHEN deleted_time > 0 THEN 1 ELSE 0 END), 0),
          COUNT(*)
        FROM notes
        """).fetchone()
        print(f"Active notes: {counts[0]} | Trashed notes: {counts[1]} | Total rows: {counts[2]}")

        orphans = cur.execute("""
        WITH RECURSIVE folder_chain(id, title, parent_id, deleted_time, is_broken, depth) AS (
          SELECT id, title, parent_id, deleted_time,
                 CASE WHEN deleted_time > 0 THEN 1 ELSE 0 END, 0
          FROM folders WHERE COALESCE(parent_id, '') = ''
          UNION ALL
          SELECT f.id, f.title, f.parent_id, f.deleted_time,
                 CASE WHEN fc.is_broken = 1 OR f.deleted_time > 0 THEN 1 ELSE 0 END, fc.depth + 1
          FROM folders f JOIN folder_chain fc ON f.parent_id = fc.id
          WHERE fc.depth < 30
        )
        SELECT 'OrphanedFolder', f.id, f.title, f.parent_id
        FROM folders f LEFT JOIN folder_chain fc ON f.id = fc.id
        WHERE f.deleted_time = 0 AND (fc.id IS NULL OR fc.is_broken = 1)
        UNION ALL
        SELECT 'OrphanedNote', n.id, n.title, n.parent_id
        FROM notes n LEFT JOIN folder_chain fc ON n.parent_id = fc.id
        WHERE n.deleted_time = 0 AND (fc.id IS NULL OR fc.is_broken = 1)
        """).fetchall()
        print(f"Orphans found: {len(orphans)}")
        for row in orphans:
            print("  -", row)
    finally:
        con.close()
'@ | python -
```

### 3.4 Safely Un-Orphaning & Deleting Hidden Items (Local Web Clipper API)

If the X-ray query reports an `OrphanedFolder` or `OrphanedNote`, **re-attach it through Joplin's local Web Clipper API** so Joplin records a normal, sync-safe update and makes the item visible again in the sidebar:

1. In Joplin Desktop, open **Tools → Options → Web Clipper** and click **Enable Web Clipper Service**.
2. Note the **Port** (usually `41184`) and copy the **Authorization token**.
3. Load your token securely into the current PowerShell session **without saving it to PowerShell's persistent command history** (`PSReadLine\ConsoleHost_history.txt`), then run the matching command *(tip: **always fix `OrphanedFolder` rows before `OrphanedNote` rows** and re-run the X-ray — moving an orphaned parent folder to top level automatically restores any active notes and subfolders nested inside it)*:

```powershell
$port = 41184
$sec  = Read-Host "Paste Web Clipper token" -AsSecureString
$bstr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec)
$token = [Runtime.InteropServices.Marshal]::PtrToStringAuto($bstr)
[Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr)
```

- **Unhide an `OrphanedFolder` by moving it to top level (`parent_id = ""`):**

```powershell
$folderId = "<orphaned-folder-id>"

Invoke-RestMethod -Method Put `
  -Uri "http://127.0.0.1:$port/folders/${folderId}?token=$token" `
  -ContentType "application/json" `
  -Body '{"parent_id":""}'
```

- **Unhide an `OrphanedNote` by moving it into a visible notebook** *(create a temporary `Rescue` notebook first and grab its ID via `(Invoke-RestMethod "http://127.0.0.1:$port/search?query=Rescue&type=folder&token=$token").items | Select-Object id, title`)*:

```powershell
$noteId   = "<orphaned-note-id>"
$targetNb = "<visible-notebook-id>"

Invoke-RestMethod -Method Put `
  -Uri "http://127.0.0.1:$port/notes/${noteId}?token=$token" `
  -ContentType "application/json" `
  -Body (@{ parent_id = $targetNb } | ConvertTo-Json)
```

*(When finished, run `$token = $null` to clear the variable from memory.)*

**Linux / macOS *(Bash + `curl`)*:**
```bash
PORT=41184
read -rsp "Paste Web Clipper token: " TOKEN; echo

# Unhide an OrphanedFolder (move to top level):
curl -sS -X PUT "http://127.0.0.1:${PORT}/folders/<orphaned-folder-id>?token=${TOKEN}" \
  -H "Content-Type: application/json" -d '{"parent_id":""}'

# Find your Rescue notebook ID, then unhide an OrphanedNote:
curl -sS "http://127.0.0.1:${PORT}/search?query=Rescue&type=folder&token=${TOKEN}"
curl -sS -X PUT "http://127.0.0.1:${PORT}/notes/<orphaned-note-id>?token=${TOKEN}" \
  -H "Content-Type: application/json" -d '{"parent_id":"<visible-notebook-id>"}'

unset TOKEN
```

4. The previously hidden folder or note immediately appears in Joplin Desktop. Inspect it, either rescue it or **delete it normally through the Joplin UI** (and empty Trash if desired).
5. Click **Synchronise** on Desktop, then sync Mobile — confirm exact note-count parity and re-run Section 3.3 to confirm **`Orphans found: 0`**.
6. Disable **Web Clipper Service** again if you don't normally use it *(note: toggling the service off/on stops the local server without rotating the token — to force a new token if ever exposed, regenerate it in **Web Clipper** options if your Joplin version offers that button, or **File → Quit** Joplin, remove the `"api.token"` line from `settings.json` in your profile folder, and relaunch Joplin)*.

### 3.5 Prevention Rule — Nested-Folder Deletion Hygiene

The #1 cause of orphaned subfolders and hidden notes is deleting a parent notebook that still contains child sub-notebooks (especially when syncing across Desktop and Mobile).

- **Always delete from the bottom up:** Move or delete notes and **innermost child sub-notebooks first**, let Joplin sync, and only then delete the empty parent notebook.
- **Let sync finish before closing:** Avoid quitting Joplin mid-sync right after bulk folder moves or deletions.
