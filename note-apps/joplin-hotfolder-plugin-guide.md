# Joplin Hotfolder Plugin Setup & Usage

**Last Reviewed:** 2026-12-06

How to set up the **Joplin Hotfolder** plugin ([`io.github.jackgruber.hotfolder`](https://github.com/JackGruber/joplin-plugin-hotfolder)) with a cloud-synced inbox folder so files dropped on your PC or phone automatically import into Joplin Desktop.

---

## 1. Prerequisites & First-Time Setup

- **Joplin Desktop** installed *(Hotfolder is a Desktop-only plugin; mobile apps do not run it)*.
- A dedicated **empty** local folder — ideally inside your cloud sync folder (e.g., `<cloud-sync-folder>/JoplinHotfolder`) so you can also drop files into it from your phone.

1. Create an empty folder for Joplin to watch (e.g., `<cloud-sync-folder>/JoplinHotfolder`).
   - **Important:** Never point Hotfolder at a folder that already contains files you want to keep — the plugin deletes files after importing them by default.
   - If using a cloud client with *Files On-Demand* (cloud-only placeholders), mark the watched folder as **Always keep on this device** so files download locally before Hotfolder reads them.
2. In Joplin Desktop, open **Tools → Options → Plugins**, search for **Hotfolder** (`io.github.jackgruber.hotfolder`), install it, and restart Joplin.
3. Open **Tools → Options → Hotfolder** and configure:
   - **Hotfolder Path:** Select your local `<cloud-sync-folder>/JoplinHotfolder` directory.
   - **Import Notebook:** Enter your target inbox notebook name *(use `Parent\Child` syntax for a sub-notebook, e.g., `Inbox`)*.
   - **Import Tags *(optional)*:** Add a comma-separated triage tag (e.g., `inbox` or `to-fix`) so newly ingested notes are easy to review later.
4. Drop a tiny test `.txt` file into the watched folder and verify that it appears as a new note in your target notebook and disappears from the watched folder.

---

## 2. How Daily Ingestion Works

1. Drop any supported file into `<cloud-sync-folder>/JoplinHotfolder`:
   - **Text/Markdown files (`.md`, `.txt`):** Imported directly as the **note body**.
   - **Other files (`.pdf`, images, etc.):** Imported as an **attachment inside a newly created note**.
2. While **Joplin Desktop** is running, Hotfolder detects the file, creates a new note titled after the filename in your target notebook (with any configured auto-tags), and **deletes the original file** from the watched folder.
3. **Mobile capture workflow:** Upload a file into `<cloud-sync-folder>/JoplinHotfolder` from your phone's cloud storage app — the next time your PC's cloud sync client and Joplin Desktop are running, it ingests into Joplin and syncs back to your phone automatically.

---

## 3. Important Caveats & Guardrails

- **Deletes source files after import (Cloud Recycle Bin privacy note):** Treat the watched folder strictly as a one-way **inbox** — never move your only copy of a file you still need in regular cloud storage into it. Also **avoid dropping sensitive documents into an unencrypted cloud-synced Hotfolder**: even though Hotfolder deletes files after import, cloud providers keep deleted files in their **Cloud Recycle Bin / Version History** for 30+ days, bypassing Joplin E2EE.
- **Both desktop clients must run for mobile drops:** Mobile Joplin cannot execute Hotfolder, and the plugin only watches a local disk path — both your cloud sync client and Joplin Desktop must be running and synced for mobile uploads to import.
- **No overwrites on duplicate names:** Each imported file creates a new note titled after its filename; it will not overwrite an existing note with the same title.
- **Avoid huge binaries:** Keep large videos, installers, and multi-hundred-MB archives in regular cloud storage rather than Joplin so your sync database stays fast and lean.
- **Clean reinstall tip:** Restoring your full `joplin-desktop` profile folder preserves Hotfolder settings automatically *(double-check **Hotfolder Path** if your local cloud folder path changed on the new PC)*.
