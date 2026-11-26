# Tech Guides & Runbooks

Practical tech guides, self-hosting setups, and real-world troubleshooting runbooks | Figured out the hard way so you don't have to.

---

## Docker & Sandboxes

| Guide | Description |
| :--- | :--- |
| [Docker Sandboxes (`sbx`) + Antigravity IDE / VS Code](docker/docker-sandbox-guide.md) | Set up an isolated local Hyper-V Linux microVM sandbox on Windows with Remote-SSH and a repository-scoped GitHub token. |
| [Docker Compose `.yaml` Basics](docker/docker-compose-basics.md) | Plain-English beginner cheat sheet for writing `compose.yaml` files, named volumes vs. bind mounts, networking, and `.env` files. |
| [Docker Volume Backup & Automation](docker/docker-volume-backup-guide.md) | Free CLI backup, restore, database dumps, and OS-scheduled automation (Windows Task Scheduler & Linux/macOS cron). |
| [Changedetection.io + CommaFeed on Docker](docker/changedetection-commafeed-setup.md) | Complete self-hosted webpage-change monitor + RSS reader stack with `compose.yaml`, Playwright Chromium, and backups. |

## Note-Taking Apps

| Guide | Description |
| :--- | :--- |
| [Joplin Format & Reinstall Migration](note-apps/joplin-format-reinstall-migration-guide.md) | Migrate Joplin across Windows & Linux formats/reinstalls while preserving 100% of notes, plugins, plugin settings, and custom CSS. |
| [Joplin Batch Image Resize (PowerShell + Attaché)](note-apps/joplin-batch-image-resize-guide.md) | Safely downscale oversized Joplin images on Windows with EXIF orientation handling and non-destructive staging. |
| [Joplin Maintenance & Health Check](note-apps/joplin-maintenance-health-check.md) | Monthly 1-minute maintenance routine plus a Windows PowerShell script to audit broken links, missing attachments, and 0-byte resources. |
| [Joplin PDF Export Print Stylesheet](note-apps/joplin-pdf-export-print-stylesheet.md) | Clean `@media print` CSS (`userstyle.css`) for justified paragraphs, wrapped code blocks, and copy-paste-safe PDF exports. |
| [Obsidian PDF Export Print Stylesheet](note-apps/obsidian-pdf-export-print-stylesheet.md) | Clean `@media print` CSS snippet (`pdf-export.css`) for polished Obsidian PDF exports without changing your on-screen theme. |

## RSS & Web Monitoring

| Guide | Description |
| :--- | :--- |
| [RSS-Bridge & CommaFeed Quick-Reference](rss/rss-bridge-commafeed-guide.md) | Turn any static webpage without a native feed into a clean RSS/Atom feed using CSS selectors (no local setup required). |

## General & Workflow

| Guide | Description |
| :--- | :--- |
| [Practical Guide to Software Licenses](general/software-licenses-guide.md) | Plain-English breakdown of MIT, Apache 2.0, BSD, MPL/LGPL, GPLv3, AGPLv3, and No License with a comparison table and decision flowchart. |
| [Turning Personal Joplin Notes into Public GitHub Guides](general/turn-personal-notes-into-public-github-guides.md) | Reusable 2-stage workflow, stop-polishing filter, and privacy leak-check checklist for publishing personal notes cleanly. |
