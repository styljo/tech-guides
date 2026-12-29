# Joplin Format & Reinstall Migration Guide — Windows & Linux (100% Settings + Plugins)

**Last Reviewed:** 2026-12-06

How to move or restore Joplin after an **OS format**, **reinstall**, or **migrating to a new PC (including Windows ↔ Linux)** while keeping **every installed plugin, every plugin configuration, custom CSS, shortcuts, and notes** intact.

---

## Quick Reference: What Survives?

| Scenario                                                                         | Notes & Attachments | Core Settings & CSS | Installed Plugins  | Individual Plugin Settings |
| -------------------------------------------------------------------------------- | :-----------------: | :-----------------: | :----------------: | :------------------------: |
| **Simple Joplin reinstall** _(no OS format — leaves `joplin-desktop` untouched)_ |         Yes         |         Yes         |        Yes         |            Yes             |
| **OS format + Cloud Sync only**                                                  |         Yes         |    No _(resets)_    |   No _(resets)_    |       No _(resets)_        |
| **OS format + Built-in Backup plugin (`profile/`)**                              |         Yes         |         Yes         | Yes (`.jpl` files) |    No _(stored in DB)_     |
| **OS format + Full `joplin-desktop` folder copy**                                |       **Yes**       |       **Yes**       |      **Yes**       |       **Yes (100%)**       |

> **Why copying the full folder matters:** Individual plugin settings are stored inside Joplin's SQLite database (`database.sqlite`, in the `settings` table), not in `settings.json`. Copying the entire `joplin-desktop` folder preserves everything in one shot.

> **Important (Replacing a PC vs. running two PCs):** Do **not** clone `database.sqlite` onto a second PC if you plan to keep running and syncing Joplin on the old PC too—cloning the database duplicates the sync client ID and can cause sync locks/conflicts. Only clone `joplin-desktop` when **replacing/formatting** a PC (stop syncing or uninstall Joplin on the old PC first). For a second simultaneous PC, use Cloud Sync instead.

---

## Profile Folder Locations

| OS / Install Method                     | `joplin-desktop` Profile Path                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Windows**                             | `%USERPROFILE%\.config\joplin-desktop` _(e.g. `C:\Users\<YourUsername>\.config\joplin-desktop`)_ |
| **Linux (AppImage — official default)** | `~/.config/joplin-desktop`                                                                       |
| **Linux (Flatpak)**                     | `~/.var/app/net.cozic.joplin_desktop/config/joplin-desktop`                                      |
| **Linux (Snap)**                        | `~/snap/joplin-desktop/current/.config/joplin-desktop`                                           |

### What's inside `joplin-desktop`

- `database.sqlite` — all notes, tags, sync state/config, core settings, and **all individual plugin settings**
- `plugins/` — all installed `.jpl` plugins
- `resources/` — all local attachments
- `settings.json`, `keymap-desktop.json`, `userchrome.css`, `userstyle.css`, `templates/`
- `profile-*` _(if you use Joplin's multi-profile feature — copying the full `joplin-desktop` folder preserves all profiles at once, whereas the Backup plugin only backs up the active profile)_

---

## Before Formatting (Backup)

1. **Sync one last time** in Joplin so your cloud and mobile are up to date.
2. **Quit Joplin completely** _(critical!)_:
   - Do **not** just close the window (that only minimizes Joplin to the tray).
   - **Windows:** Right-click the Joplin icon in the bottom-right **system tray → Quit** (confirm `Joplin` is gone in Task Manager).
   - **Linux:** Quit via system tray or `Ctrl+Q`, then confirm no process remains:
     ```bash
     pgrep -i joplin   # should return nothing
     ```
   - **Instant visual check (both OSes):** Open your `joplin-desktop` folder and confirm temporary SQLite lock files (`database.sqlite-wal` and `database.sqlite-shm`) are **gone**. This guarantees the database is cleanly closed and unlocked.
3. **Archive or copy the entire `joplin-desktop` folder** to an encrypted or offline backup location:
   > **Security warning:** Even when Joplin E2EE sync is enabled, your local `database.sqlite`, `resources/`, and `settings.json` (which includes sync/API tokens) are stored **unencrypted** inside `joplin-desktop/`. Never upload this `.tar.gz` to plaintext cloud storage without encrypting it first (e.g., inside a Cryptomator/VeraCrypt vault or with `age`/`gpg`), and delete any temporary unencrypted transfer copies after restoring.
   - **Windows (PowerShell — uses built-in `tar.exe`, works consistently across Windows & Linux):**
     ```powershell
     tar -czf "D:\Backups\joplin-desktop-backup-$(Get-Date -Format 'yyyy-MM-dd').tar.gz" -C "$env:USERPROFILE\.config" joplin-desktop
     ```
   - **Linux (AppImage — adjust `-C` parent path for Flatpak/Snap):**
     ```bash
     tar -czf "/path/to/backups/joplin-desktop-backup-$(date +%F).tar.gz" -C ~/.config joplin-desktop
     ```

---

## After Formatting / On the New PC (Restore)

1. **Install the same or a newer version of Joplin Desktop** from [joplinapp.org](https://joplinapp.org/) _(avoid installing an older version than the backup, as `database.sqlite` schema downgrades are not supported)_.
2. If Joplin launches automatically, **do NOT configure sync on the fresh profile**—**Quit it completely** from the system tray (and verify `pgrep -i joplin` is empty on Linux).
3. **Replace the target `joplin-desktop` folder** with your backup _(make sure the result is `.../joplin-desktop/database.sqlite`, NOT double-nested `joplin-desktop/joplin-desktop/`)_.
   - **Windows (PowerShell):**

     ```powershell
     Remove-Item "$env:USERPROFILE\.config\joplin-desktop" -Recurse -Force -ErrorAction SilentlyContinue
     New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config" | Out-Null
     tar -xzf "D:\Backups\joplin-desktop-backup-YYYY-MM-DD.tar.gz" -C "$env:USERPROFILE\.config"
     ```

     _(Works identically whether the `.tar.gz` was created on Windows or Linux!)_

   - **Linux (AppImage — adjust target directory for Flatpak/Snap):**
     ```bash
     rm -rf ~/.config/joplin-desktop
     mkdir -p ~/.config
     tar -xzf "/path/to/backups/joplin-desktop-backup-YYYY-MM-DD.tar.gz" -C ~/.config
     ```
     _(Works identically whether the `.tar.gz` was created on Linux or Windows!)_

4. **Open Joplin** — all your plugins, plugin settings, themes, custom CSS, keyboard shortcuts, and notes should appear immediately.

---

## 1-Minute Post-Restore Checklist

- [ ] **Sync:** Click **Synchronise** — if your cloud provider (OneDrive, Dropbox, Nextcloud, Joplin Cloud) or E2EE asks you to re-authorize or enter your Master Password once on the new OS install, complete that prompt.
- [ ] **OS / Username Paths (especially Windows ↔ Linux):** Open **Tools > Options > Backup** and update the **Backup Path**, plus any **external editor** or **plugin CLI/binary paths** (e.g., Pandoc, LaTeX, OCR tools, or local folders referencing `C:\...\.exe` vs `/usr/bin/...` or `/home/...`).
- [ ] **Core Settings Spot-Check:** Verify your preferred settings are active _(example targets)_:
  - **Tools > Options > Note** → **Resize large images** _(e.g., `Always resize`)_
  - **Trash** & **Note History** retention _(e.g., `14 days`)_
  - **Backup** schedule _(e.g., `24h / Keep 7 / Only on change`)_
- [ ] **Plugins:** Open **Tools > Options > Plugins** and confirm all your plugins are enabled and configured as before.

---

## Fallback (If You Only Have Cloud Sync + Built-in Backup Plugin)

If you ever format without copying `joplin-desktop`:

1. Install Joplin and reconnect your **Cloud Sync** (restores all notes, tags, and attachments).
2. Quit Joplin completely, then copy `settings.json`, `keymap-desktop.json`, `userchrome.css`, `userstyle.css`, `templates/`, and `plugins/` from your Backup plugin's **`profile/`** subfolder into your OS's `joplin-desktop/` folder.
3. Reopen Joplin and re-check individual plugin settings and the **Backup Path**.
