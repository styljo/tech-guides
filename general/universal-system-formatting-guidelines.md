# Universal System Formatting Guidelines (Text, Emojis, Filenames & Sync)

**Last Reviewed:** 2026-12-14

A cross-platform reference for safe text formatting, emoji usage, filename characters, Markdown hygiene, and sync-friendly naming across Windows, Linux, Android, Joplin, Cloud Storage, and automation pipelines.

---

## Quick Cheat Sheet (10-Second Rules)

- **Always space-shield emojis:** Put a space between any emoji and text (`🏥 Medical`, never `🏥Medical`) and never touch the dot before a file extension (`Draft 📄.docx`, never `Draft.docx📄`).
- **Keep cloud paths short & ASCII-clean:** Stay well under Windows' 260-character path ceiling (and ~140 bytes per filename inside encrypted vaults); avoid emojis in deep cloud folders.
- **Avoid the 9 forbidden characters + reserved names:** Never put `/ \ : * ? " < > |`, trailing spaces/dots, or `CON`/`NUL`/`COM1` in filenames — use `-` or `_` instead (`lowercase_with_underscores` for script folders, `kebab-case.md` for public repos).
- **Save everything in UTF-8 & watch Markdown traps:** Decode legacy ANSI/Windows-1253 text to UTF-8, use `→` instead of ASCII double-hyphen arrows in prose, and wrap placeholder labels in backticks (`` `<Draft>` ``) so renderers don't hide them as HTML.
- **Use timed events for critical calendar reminders:** Avoid All-Day timed reminders when syncing across web and mobile clients, and clear old alarms before archiving.

---

## 1. Emoji & Text Boundary Rules

### The "Space Shield" Rule
Never glue an emoji directly onto a word — especially non-Latin scripts (such as Greek, Cyrillic, or CJK). Gluing emojis to adjacent text breaks word-boundary tokenization in SQLite FTS search indexes, messes up alphabetical sorting, and can cause search misses or rendering glitches in contacts, calendars, and note apps.

- **Safe:** `🏥 Medical` | `🏥 Εξετάσεις` | `📅 予定` | `💡 Quick Ideas` | `Projects 💡`
- **Avoid:** `🏥Medical` | `🏥Εξετάσεις` | `📅予定` | `Projects💡`

### Emoji Stacking & Positioning
- **Cluster stacking:** Placing multiple emojis together (e.g., `⚽🎓`) is fine as long as a space separates the cluster from surrounding text (`⚽🎓 School`).
- **Position:** Emojis work cleanly at the start, middle, or end of a title as long as the space boundary is kept.
- **Risk tiers:** Keep formatting strictest in **system-synced databases** (Contacts, Calendar — synced across OS providers) where malformed strings are harder to diagnose than inside sandboxed note apps like Joplin.

---

## 2. Desktop File Systems, Cloud Sync & Path Limits

### The Unicode Size Multiplier
- Standard ASCII letters use **1 byte** in UTF-8 (1 UTF-16 code unit on Windows).
- Standard emojis use **4 bytes** in UTF-8 (**2 UTF-16 code units / a surrogate pair** on Windows), and compound ZWJ emojis (like `👨‍👩‍👧‍👦`) consume many more code units.

### Windows `MAX_PATH` (260 Chars), 255-Byte Filenames & Cloud Percent-Encoding
- **The 260-character Windows path ceiling:** Even with Windows 10/11 `LongPathsEnabled` turned on, **Windows Explorer, legacy Win32 apps, and many cloud sync tools still enforce the 260-character path limit** (drive letter + nested folders + filename + extension).
- **The 255-byte single-filename ceiling & encrypted vault overhead (Linux / macOS / Android / encrypted vaults):** Filesystems like ext4 and APFS limit any individual filename to **255 bytes** (not characters). Because non-Latin characters take 2–3 bytes and emojis take 4 bytes in UTF-8, a long non-ASCII filename can silently exceed 255 bytes and fail to sync across platforms. Encrypted sync layers (such as Cryptomator or `rclone crypt`) further expand filenames via encryption + base32/base64 encoding, shrinking the practical safe filename length to roughly **140–180 bytes** before encryption.
- **Case-insensitivity & Unicode normalization (NFC vs. NFD):** Windows (NTFS) and default macOS (APFS) are case-insensitive, whereas Linux (ext4) and Git are case-sensitive — never keep two files in the same folder differing only by letter case (`notes.md` vs. `Notes.md`). Likewise, legacy macOS HFS+ and some macOS workflows decompose accented letters to **NFD** (`ε` + combining accent) while Windows/Linux keep precomposed **NFC** (`έ`), which can trigger duplicate/conflicted copies or extra UTF-8 bytes during cross-OS sync.
- **URL percent-encoding inflation:** Web-based cloud storage engines (OneDrive, Dropbox, Google Drive) percent-encode non-ASCII characters in backend APIs and share URLs — for example, a single folder emoji `📂` (`U+1F4C2`) expands into a 12-character UTF-8 percent-encoded string (`%F0%9F%93%82`).
- **Practical rule:** Keep Cloud Storage paths compact and well under 260 characters. Restrict emojis to **note titles** or, at most, **top-level folders** — never put emojis inside deeply nested cloud-synced folders.

### The File Extension Shield
Never place an emoji touching the dot right before or after a file extension, as it can confuse file-type associations and shell scripts:

- **Safe:** `Thesis Draft 📄.docx` *(or better, plain ASCII: `thesis-draft.docx`)*
- **Avoid:** `Thesis Draft.docx📄` or `Thesis Draft📄.docx`

---

## 3. UTF-8 Encoding & Consistent Naming Rules

- **UTF-8 everywhere:** Always save text and Markdown files as **UTF-8**. When migrating legacy `.txt` files containing Greek or other non-ASCII scripts (commonly encoded in `Windows-1253` or local ANSI codepages), decode and re-save as UTF-8 to prevent mojibake.
- **Front-load shared topic, app, or device prefixes in titles:** When multiple notes belong to the same device, app, or topic, start their titles with the same consistent prefix (e.g., `Windows Registry - ...`, `Joplin ...`, `Docker ...`). Related notes automatically cluster together alphabetically inside folders and surface immediately in instant search — eliminating the need for redundant topic or device tags.

---

## 4. Forbidden & High-Risk Characters

### Windows & Cross-Platform Forbidden Filename Characters
Windows strictly forbids **9 characters** in file and folder names (avoid them on macOS and Linux too so cross-platform cloud sync never breaks):

| Character | Name | Why It's Forbidden |
| :---: | :--- | :--- |
| `/` | Forward Slash | Universal path separator (Linux/macOS/URLs) |
| `\` | Backslash | Windows path separator |
| `:` | Colon | Drive-letter & NTFS alternate data stream delimiter (`C:`) |
| `*` | Asterisk | Wildcard globbing |
| `?` | Question Mark | Single-character wildcard / URL query delimiter |
| `"` | Double Quote | Command-line path quoting delimiter |
| `<` `>` | Angle Brackets | Shell I/O redirection (`stdin`/`stdout`) |
| `|` | Pipe | Command pipeline redirection |

- Also avoid **trailing spaces or trailing periods** on Windows filenames, **leading periods** (`.filename`, which hides files/folders on Linux, macOS & Android), invisible copy-pasted whitespace (non-breaking space `U+00A0`, zero-width space `U+200B`), ASCII control characters, and reserved Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, including superscript variants `¹`–`³` — forbidden **even with a file extension**, such as `CON.txt` or `NUL.md`).
- **Joplin note titles vs. Markdown export:** Joplin stores notes internally by UUID, so `:` or `/` in a note title won't break Joplin sync — however, exporting to `.md` files automatically replaces forbidden filename characters with `_`.

### Double Quotes (`"`) in Automation & Scripts
While proper JSON libraries escape `"` automatically, unescaped double quotes inside free-text titles or descriptions frequently break **naive webhook templates, manual JSON payloads (e.g., n8n/Zapier expressions), CSV exports, and unquoted shell commands**. Prefer single quotes (`'`) or hyphens (`-`) in titles fed into automation pipelines.

### Markdown & HTML Parsing Traps
- **Fake HTML tags:** Never wrap plain text labels in raw angle brackets outside code spans (e.g., writing `<Draft>` or `<Category>` in plain prose). Markdown/HTML renderers treat it as an HTML tag and silently hide the word. Use backticks (`` `<Draft>` ``), brackets (`[Draft]`), or parentheses (`(Draft)`) instead.
- **Rogue arrows (`-->`):** Avoid typing ASCII `--` + `>` arrows in Markdown prose (it matches HTML comment-closing syntax `<!-- ... -->` and contains the forbidden filename character `>`). Use the clean Unicode arrow **`→`** instead.

---

## 5. Safe Punctuation & Context-Specific Rules

### Safe Separators (`_` and `-`)
- Hyphens (`-`) and underscores (`_`) are 1-byte ASCII, require zero URL percent-encoding, and work reliably across every OS, cloud sync engine, Git repo, and shell.
- **Scripts & CLI directories:** Use strict **`lowercase_with_underscores`** (zero spaces, zero parentheses `()`, ASCII-only) for any folder referenced by PowerShell, Batch, Bash, AutoHotkey, Docker, or Task Scheduler so scripts never break on path quoting.
- **Public Markdown/GitHub filenames:** Prefer clean `kebab-case.md`. *(Em-dashes `—` work cleanly in note prose and GUI folders, whereas plain ASCII `-` is safer for URLs, Git filenames, and CLI paths.)*

### Standard ASCII Symbols (`!`, `(`, `)`, `+`, `=`)
- Safe for **note titles, GUI folder names, and prose** (e.g., `!important`, `0) Archive`, `Backup (2026)`).
- Avoid spaces and parentheses `()` inside **scripted or CLI-referenced directories** where shell parsing is sensitive.

### The Colon Rule (`:`)
- **In filenames / folder names:** Strictly **forbidden** on Windows (`C:\`). Use `-` in filenames instead.
- **In note bodies, logs, and metadata labels:** **100% safe** (e.g., `Status: Done`, `OLD-Account: example.user`, `https://...`). Avoid gluing a colon directly to an emoji without a space.

---

## 6. Calendar & Notification Sync Hygiene

- **All-Day event reminders across web & mobile:** Creating an All-Day event with a timed reminder in desktop web UIs (like Google Calendar) generates mixed iCalendar duration strings (e.g., `TRIGGER:-P1DT15H0M0S`) that some mobile/third-party CalDAV sync adapters handle inconsistently. If a reminder must fire reliably at an exact hour, use a **timed event** (e.g., `11:00–12:00` with a `-PT15M` reminder) instead of an All-Day event.
- **Clean old alarms before archiving:** When keeping historical calendar entries purely as records, remove their notification reminders so synced mobile clients don't re-queue stale past alarms on fresh device logins.
