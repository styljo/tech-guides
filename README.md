# Tech Guides & Runbooks

Practical tech guides, self-hosting setups, and real-world troubleshooting runbooks | Figured out the hard way so you don't have to.

---

## Docker & Sandboxes

| Guide | Description |
| :--- | :--- |
| [Docker Sandboxes (`sbx`) + Antigravity IDE / VS Code](docker/docker-sandbox-guide.md) | Set up an isolated local Hyper-V Linux microVM sandbox on Windows with Remote-SSH and a repository-scoped GitHub token. |
| [Docker Compose `.yaml` Basics](docker/docker-compose-basics.md) | Plain-English beginner cheat sheet for writing `compose.yaml` files, named volumes vs. bind mounts, networking, and `.env` files. |
| [Docker Volume Backup & Automation](docker/docker-volume-backup-guide.md) | Free CLI backup, restore, database dumps, and OS-scheduled automation (Windows Task Scheduler & Linux/macOS cron). |
| [RSS — Changedetection.io + CommaFeed on Docker](docker/rss-changedetection-commafeed-setup.md) | Complete self-hosted webpage-change monitor + RSS reader stack with `compose.yaml`, Playwright Chromium, and named-volume backups. |

## Dev, Git & AI Tools

| Guide | Description |
| :--- | :--- |
| [Git & GitHub Daily Workflow & Reference](dev/git-github-basics-guide.md) | Modern daily Git workflow (`switch`, `restore`, `init -b main`), merge-conflict recovery, `.gitignore` safety, and cheat sheet. |
| [Git SSH Commit Signing (Windows, Linux & GitHub)](dev/git-ssh-commit-signing-guide.md) | Zero-GPG OpenSSH commit signing setup for Windows 11 and Linux (`ssh-agent`, GitHub Signing Key, passphrase rotation, and post-format recovery) for green `Verified` badges. |
| [Antigravity IDE, Antigravity CLI (`agy`) & VS Code](dev/antigravity-ide-cli-vscode-guide.md) | Windows reference for Antigravity IDE, `agy` CLI flags/commands, VS Code, Joplin `Ctrl+E` Markdown editing, and extension mirroring. |
| [Antigravity Rules & Workspace Architecture](dev/antigravity-rules-workspace-architecture-guide.md) | Configure `AGENTS.md` / `GEMINI.md` and `.agents/rules/`, understand discovery boundaries & size limits, and manage Windows NTFS junctions safely. |
| [Antigravity — Chat Deletion, Cleanup & Privacy Guide](dev/antigravity-chat-deletion-cleanup-privacy-guide.md) | Reusable cross-platform `/delete-chat` global skill (`ConversationService` API + leftover sweep) and offline Windows/Linux Python runbook for `conversation_summaries.db` FTS5/VACUUM compaction and orphan pruning. |

## Network & Security

| Guide | Description |
| :--- | :--- |
| [DNS Privacy Architecture (Android, Windows 11 & Router)](network-security/dns-privacy-architecture-guide.md) | Multi-tier encrypted DNS setup (Router fallback, Android AdGuard DoT, Windows 11 Quad9/Cloudflare DoH PowerShell scripts, and Brave filters). |
| [Bitwarden KDF & Encryption Key Settings](network-security/bitwarden-kdf-settings-guide.md) | Practical comparison of Argon2id (`32 MiB / 6` vs. `64 MiB / 3`) and PBKDF2 with iOS AutoFill limits, safe backup rules, and key-rotation guardrails. |
| [Bitwarden — Gaming TOTP & Passkey Setup (Steam, Battle.net, PlayStation)](network-security/bitwarden-gaming-totp-passkey-setup.md) | Non-standard TOTP URI formats (`steam://`, 8-digit Battle.net), offline `getpass` seed conversion, trade-hold & push-approval caveats, and Sony Passkey vs. 2SV gotchas. |
| [Filen 50 GB Secondary Backup Pipeline (OneDrive, Cryptomator & Joplin)](network-security/filen-onedrive-cryptomator-joplin-backup-pipeline.md) | Automated zero-knowledge off-site backup mirror using scheduled `@filen/cli` + a cross-platform Python runner, separating OneDrive two-way sync from AES-256 encrypted Joplin snapshots, with guarded `localToCloud` pruning and bare-metal restore steps. |
| [Android — Disable 2G, Network Modes & VoLTE Configuration](network-security/android-disable-2g-volte-guide.md) | Harden Android cellular connectivity against 2G IMSI catchers using native Android 12–16 toggles or `*#*#4636#*#*` fallbacks, with VoLTE, roaming, emergency-call, and Xiaomi MIUI/HyperOS dialer-code caveats. |
| [Android — App Stores, F-Droid Repos & 2027 Developer Verification Policy](network-security/android-app-stores-fdroid-2027-policy-guide.md) | Comparison of Android app stores/installers (F-Droid clients, Obtainium, Aurora Store), repo hygiene & SHA-256 verification, and workarounds for Google's 2026–2027 developer verification rollout. |
| [Remote Access — RustDesk & NetBird Hardening Stack (Windows 11 + Android)](network-security/rustdesk-netbird-hardening-stack-guide.md) | Defense-in-depth remote access combining NetBird WireGuard mesh (local 32-byte PSK + MFA + DNS/IPv6 isolation), RustDesk Dark Mode (`127.0.0.1` + Direct IP `21118` + 2FA), Windows Defender Firewall lockdown, and clean format recovery. |

## Windows

| Guide | Description |
| :--- | :--- |
| [Format Windows with M.2 SSD + Multiple Drives](windows/windows-clean-install-m2-multiple-drives.md) | Prevent EFI bootloader hijacking, BitLocker lockouts, and Intel VMD traps when clean-installing Windows on multi-drive PCs. |
| [Delete Undeletable or Too-Long-Path Folders](windows/windows-delete-undeletable-folders.md) | Three native Windows rescues (`robocopy /MIR /XJ`, `\\?\` extended-length `rd`, and symlink-safe `takeown`/`icacls`) for stubborn folders. |
| [Windows 10/11 Registry UI Colors Guide](windows/windows-registry-ui-colors-guide.md) | Non-admin `HKCU` PowerShell & `regedit` tweaks for classic Win32 backgrounds (`Control Panel\Colors`) and inactive DWM title bars (`BBGGRR`). |
| [Windows Event Viewer Custom XML Query (Track USB PnP Events)](windows/windows-event-viewer-usb-pnp-xml-query.md) | Custom Event Viewer `<QueryList>` XML and PowerShell `Get-WinEvent -FilterXml` filter targeting `Kernel-PnP/Configuration` and `UserPnp` by Device Instance Path, with `&amp;` escaping and Event ID caveats. |
| [Fix Random Browser & Video Black Screens (Windows MPO & Hybrid GPU)](windows/windows-mpo-browser-black-screen-fix.md) | Fix intermittent 1–3s Chromium browser/video blackouts and `Kernel_141` TDR resets on Windows 10/11 hybrid or mixed refresh-rate setups via `OverlayTestMode = 5`, with modern `#use-angle` notes and Intel PSR / GPU-pinning fallbacks. |
| [Fix Realtek Startup Noise & Laptop Speaker Rattle (HD Audio & FxSound)](windows/windows-realtek-startup-noise-speaker-rattle-fix.md) | Eliminate legacy OEM Realtek HDA boot/headset static by switching to Microsoft's inbox `High Definition Audio Device` and stopping orphaned Realtek services, plus a 10-band FxSound (Windows) / EasyEffects (Linux) anti-rattle EQ workflow for worn laptop speakers. |

## Note-Taking Apps

| Guide | Description |
| :--- | :--- |
| [Joplin Format & Reinstall Migration](note-apps/joplin-format-reinstall-migration-guide.md) | Migrate Joplin across Windows & Linux formats/reinstalls while preserving 100% of notes, plugins, plugin settings, and custom CSS. |
| [Joplin Batch Image Resize (PowerShell + Attaché)](note-apps/joplin-batch-image-resize-guide.md) | Safely downscale oversized Joplin images on Windows with EXIF orientation handling and non-destructive staging. |
| [Joplin Maintenance & Health Check](note-apps/joplin-maintenance-health-check.md) | Preventive settings, Windows PowerShell broken-link/0-byte resource audit, and cross-platform Python SQLite + Web Clipper API (`PowerShell`/`curl`) orphan/sync-parity forensics. |
| [Joplin Hotfolder Plugin Setup & Usage](note-apps/joplin-hotfolder-plugin-guide.md) | Auto-ingest files dropped on PC or phone into Joplin Desktop via a cloud-synced watched folder, with Files On-Demand and source-deletion guardrails. |
| [Joplin Print & Screen Spacing Stylesheet](note-apps/joplin-pdf-export-print-stylesheet.md) | Clean `@media screen` spacing and `@media print` CSS (`userstyle.css`) for readable Desktop notes, justified paragraphs, wrapped code blocks, and copy-paste-safe PDF exports. |
| [Obsidian PDF Export Print Stylesheet](note-apps/obsidian-pdf-export-print-stylesheet.md) | Clean `@media print` CSS snippet (`pdf-export.css`) for polished Obsidian PDF exports without changing your on-screen theme. |

## RSS & Web Monitoring

| Guide | Description |
| :--- | :--- |
| [RSS-Bridge & CommaFeed Quick-Reference](rss/rss-bridge-commafeed-guide.md) | Turn any static webpage without a native feed into a clean RSS/Atom feed using CSS selectors (no local setup required). |
| [Reddit Private RSS Feeds in CommaFeed](rss/reddit-private-rss-commafeed-guide.md) | Fix Reddit `HTTP 429` rate limits in self-hosted RSS readers using private feed tokens, custom `User-Agent` headers, and OPML OPSEC rules. |

## Gaming

| Guide | Description |
| :--- | :--- |
| [ArchiSteamFarm (ASF) Setup & Usage (Windows & Linux Portable)](gaming/archisteamfarm-setup-guide.md) | Security-first Windows & Linux portable setup for Steam trading-card farming, `ASF-ui`, refresh-token login without plaintext passwords, and essential commands. |
| [Claim Free Steam Games & Licenses from Mobile Browser](gaming/steam-claim-free-licenses-mobile.md) | Claim free Steam packages (`SubID`) directly from Android Chrome/Brave using `AddFreeLicense()` or a one-tap bookmarklet. |

## General & Workflow

| Guide | Description |
| :--- | :--- |
| [Practical Guide to Software Licenses](general/software-licenses-guide.md) | Plain-English breakdown of MIT, Apache 2.0, BSD, MPL/LGPL, GPLv3, AGPLv3, and No License with a comparison table and decision flowchart. |
| [Turning Personal Joplin Notes into Public GitHub Guides](general/turn-personal-notes-into-public-github-guides.md) | Reusable 2-stage workflow, stop-polishing filter, AI grading prompts, and PowerShell leak-check checklist for publishing personal notes cleanly. |
| [Universal System Formatting Guidelines](general/universal-system-formatting-guidelines.md) | Cross-platform rules for emoji spacing, UTF-8/UTF-16 byte limits, Windows `MAX_PATH` vs. 255-byte filenames, NFC/NFD sync traps, and Markdown hygiene. |
