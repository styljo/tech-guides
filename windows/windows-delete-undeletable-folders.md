# Windows - Delete Undeletable or Too-Long-Path Folders

**Last Reviewed:** 2026-12-05

How to remove stubborn Windows folders that refuse to delete in File Explorer — especially infinitely nested or `MAX_PATH` (>260-character) folders (such as corrupted `futuremark\3dmark\default\default\...` directories).

---

## Method 1 - Empty-Folder `robocopy /MIR` Trick (Best for Deeply Nested / `MAX_PATH` Folders)

`robocopy` bypasses the legacy 260-character Explorer limit and mirrors a guaranteed-empty temporary folder over the stubborn tree, wiping every nested subfolder cleanly:

```powershell
# 1. Set your target folder (NO trailing backslash!) and create a brand-new empty folder
$target = "D:\path\to\stuck_folder"
$empty  = Join-Path $env:TEMP "empty_$(Get-Random)"
New-Item -ItemType Directory -Path $empty -Force | Out-Null

# 2. Mirror empty folder onto target (/XJ skips junctions; /R:1 /W:1 prevents hanging on locked files)
robocopy $empty $target /MIR /XJ /R:1 /W:1 /NFL /NDL /NJH /NJS

# 3. Remove both now-empty folders
Remove-Item -LiteralPath $target, $empty -Force
```

> **Double-check `$target` before running `/MIR`!** `robocopy /MIR` permanently deletes everything inside the destination folder with no Recycle Bin recovery (never pass a drive root or a trailing backslash like `"D:\path\"`, which escapes the closing quote and breaks `robocopy` argument parsing). `/XJ` prevents accidentally traversing directory junctions/symlinks.

---

## Method 2 - Extended-Length Path `\\?\` (Trailing Spaces/Dots or Reserved Names)

If a folder has a trailing space, trailing dot, or reserved Windows name (`CON`, `NUL`, `AUX`) that Explorer rejects *(note: `\\?\` requires a **full absolute path with backslashes `\`** — relative paths and `/` will not work)*:

- **In PowerShell:**
  ```powershell
  cmd /c 'rd /s /q "\\?\D:\path\to\stuck_folder"'
  ```
- **In Command Prompt (`cmd`):**
  ```cmd
  rd /s /q "\\?\D:\path\to\stuck_folder"
  ```

---

## Method 3 - Permission / Access Denied (`takeown` & `icacls`)

If Windows says **Access is denied** rather than *Path too long*:
- Take ownership and grant full control from an **Admin Command Prompt (`cmd`)**:
  ```cmd
  takeown /F "D:\path\to\folder" /R /SKIPSL /D Y
  icacls "D:\path\to\folder" /grant "%USERNAME%":(OI)(CI)F /T /L /C
  ```
  *(Notes: `/D Y` assumes English Windows — on non-English Windows, omit `/D Y` or use your OS language's Yes letter. If running `icacls` in PowerShell instead of `cmd`, replace `"%USERNAME%"` with `"$env:USERNAME"`.)*
- If a background process holds a file lock, close the owning app (check via **Resource Monitor → CPU → Associated Handles**) or boot into **Safe Mode**.
