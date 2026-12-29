# Filen 50 GB Secondary Backup Pipeline (OneDrive, Cryptomator & Joplin)

**Last Reviewed:** 2026-12-18

This guide turns a **Filen 50 GB** zero-knowledge cloud account into an automated off-site backup mirror for a **OneDrive** folder (including **Cryptomator** encrypted vaults) and **Joplin** notes — completing a true **3-2-1 backup system** (`Local PC + Primary Cloud + Zero-Knowledge Off-Site Mirror`) with zero friction in your daily workflow.

---

## Why Sync Is Not a Backup

Two-way cloud sync clients like OneDrive mirror changes immediately in both directions. If ransomware encrypts your local disk or you accidentally delete a folder, OneDrive propagates the damage to the cloud within seconds.

This pipeline fixes that by separating three concerns:
1. **Primary Sync (OneDrive):** Fast day-to-day two-way sync across devices.
2. **Ransomware-Safe Off-Site Mirror (Filen `Local Backup`):** One-way upload that **ignores local deletions** day-to-day, paired with a controlled periodic `Local to Cloud` cleanup pass.
3. **Isolated Point-in-Time Joplin Snapshots (Simple Backup → `.7z`):** Excludes Joplin's constantly-churning live sync directory (`Apps/Joplin/`) and mirrors clean, AES-256 encrypted `.jex` archives instead.

> **Why Filen Gives True Provider Independence:** Filen owns 100% of its physical server hardware, housed in ISO 27001-certified (Tier III–IV) colocation data centers exclusively in Germany under EU/GDPR law — with **zero reliance on Microsoft Azure, AWS, or Google Cloud**. A OneDrive/Microsoft outage or account lock shares no underlying cloud infrastructure with your Filen mirror.

---

## 1. Unlocking & Keeping the 50 GB Permanent Free Tier

Filen's referral program scales a free zero-knowledge account up to **50 GB** permanently with no recurring fees:
- **10 GB Base Storage:** Granted automatically on standard signup.
- **+10 GB Signup Bonus:** Granted at registration *only* if you register via an existing user's referral link (**20 GB** total immediately).
- **+30 GB Outgoing Referrals:** Share your referral link to earn **+10 GB per friend** for up to **3 referrals** (**50 GB** total).

### Rules to Keep the Free Tier Active
- **Clean IP at Signup:** Register and verify without a VPN, proxy, or Tor; each referred user must also register from a unique residential IP.
- **90-Day Inactivity Rule:** Free Filen accounts are purged after **90 days of inactivity**. Keeping **Filen Desktop** set to launch on startup satisfies this automatically; also log into **Filen Web** once per quarter (<90 days) as an extra safeguard against silent desktop token expirations.

---

## 2. Storage Allocation Plan (50 GB Pool)

| Local Source | Local Prerequisite | Filen Cloud Target | Daily Mode | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Full OneDrive Folder** *(including encrypted Cryptomator vaults)* | Right-click `OneDrive` root in Explorer → **Always keep on this device** | `/Auto-Backups/OneDrive-Mirror` | `Local Backup` | Mirrors raw encrypted vault ciphertext (`d/`, `masterkey.cryptomator`, `vault.cryptomator`). Excludes `Apps/Joplin/`, `Personal Vault/`, OS temp junk, and dev dependency folders via `.filenignore`. |
| **Joplin Automated Backups** *(Simple Backup plugin → `C:\Users\<YourUser>\JoplinBackups`)* | Dedicated local folder **outside** OneDrive | `/Auto-Backups/Joplin-Backup` | `Local Backup` | Mirrors `...\JoplinBackups\JoplinBackup` containing AES-256 `.7z` archives (`all_notebooks.jex.7z` + `profile.7z`). Completely isolated from OneDrive. |
| **Cold / Overflow Storage** *(remaining headroom)* | Manual upload | `/General` | Manual | Optional non-synced overflow storage. *(Never store a sole copy of irreplaceable data only on a free-tier account subject to inactivity rules.)* |

> **Note on Encryption:** Filen encrypts all uploaded files end-to-end automatically. Mirroring closed Cryptomator vault folders to Filen means vaults are double-encrypted (Cryptomator + Filen), which is completely safe and intended. Never sync an unlocked Cryptomator virtual drive (e.g., `V:`).

---

## 3. One-Time Setup Checklist

### Step 1: Pin OneDrive Locally
1. Open Windows File Explorer and locate your `OneDrive` root folder.
2. Right-click `OneDrive` → select **Always keep on this device** and wait until all folders display the **solid green checkmark**.
   - *Why:* Prevents OneDrive's "Files On-Demand" cloud-only placeholders from stalling or throwing errors when Filen hashes files for upload.

### Step 2: Configure Joplin Simple Backup (Outside OneDrive)
Open Joplin Desktop → **Tools → Options → Backup** and configure:
- **Backup path:** `C:\Users\<YourUser>\JoplinBackups` *(outside OneDrive — saves primary cloud quota and isolates Joplin backups from OneDrive sync issues)*
- **Single JEX:** `ON` *(recommended — packs all notebooks, tags, attachments, and internal links into one self-contained `all_notebooks.jex`)*
- **Create Subfolder:** `ON` *(isolates plugin output cleanly into `...\JoplinBackups\JoplinBackup`)*
- **Create subfolder for Joplin profile:** `ON`
- **Backup plugins:** `ON` *(optional — includes `.jpl` files inside `profile.7z`; disable if you prefer ~20 KB settings-only profile archives)*
- **Only on change:** `ON`
- **Keep x backups:** `7`
- **Temporary export path:** *leave blank* *(stages uncompressed exports in Windows `%TEMP%` first and only moves the completed encrypted `.7z` into the watched folder, so Filen never sees partial or unencrypted temp files)*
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

> **Why exclude `Apps/Joplin/` from Sync Pair 1?** Filen is read-only on your local disk in `Local Backup` / `Local to Cloud` modes, so syncing `Apps/Joplin/` will not harm your local Joplin app — *however*, `Apps/Joplin/` holds thousands of constantly-rewritten live sync chunks that can produce a torn mid-sync copy and generate constant upload churn. Sync Pair 2 (`Simple Backup`) gives you guaranteed-clean, point-in-time restorable archives instead.

### Step 3: Configure Filen Desktop (2 Sync Pairs)
1. Open **Filen Desktop** → **Settings** → enable **Launch on startup** (minimized to tray).
2. Leave **Disable local trash** set to **`OFF`** (extra safety net).
3. Go to **Syncs → Create** and add **Sync Pair 1 (`OneDrive Full Mirror`)**:
   - **Local Path:** `C:\Users\<YourUser>\OneDrive`
   - **Cloud Path:** `/Auto-Backups/OneDrive-Mirror`
   - **Sync Mode:** **`Local Backup`** *(uploads new/changed files automatically; never modifies local files; ignores local deletions in the cloud)*
   - **`.filenignore` rules** *(inside Sync Pair 1 settings)*:
     ```gitignore
     Apps/Joplin/
     Personal Vault/
     Personal Vault*
     desktop.ini
     Thumbs.db
     *.tmp
     ~$*
     node_modules/
     .venv/
     venv/
     __pycache__/
     ```
   - **Initial-run verification:** Watch Filen's sync queue/logs (or check `/Auto-Backups/OneDrive-Mirror/Apps` in Filen Drive) on the first run to confirm `Apps/Joplin` is actually skipped and `Personal Vault` throws no reparse/permission errors *(Windows OneDrive Personal Vault is a BitLocker VHDX reparse point that throws access-denied errors when locked)*. Depending on Filen Desktop version, if `Apps/Joplin` begins uploading, pause the pair and switch that line to `/Apps/Joplin` or `Apps/Joplin/*`, then resume.
4. Go to **Syncs → Create** and add **Sync Pair 2 (`Joplin Auto-Backups`)**:
   - **Local Path:** `C:\Users\<YourUser>\JoplinBackups\JoplinBackup`
   - **Cloud Path:** `/Auto-Backups/Joplin-Backup`
   - **Sync Mode:** **`Local Backup`**
5. *(Tip)* Whenever you edit `.filenignore` later, pause and resume the sync pair so Filen reloads the updated rules immediately.

---

## 4. Maintenance & Reconciling Deletions

- **Day-to-Day (`Local Backup` mode):** Filen watches both folders passively (~0% idle CPU) and uploads only new or changed files within seconds, while **ignoring local deletions** in the cloud to guard against accidental deletes or ransomware.
- **Quarterly Cleanup ("Evening Out" Both Sides — ~2 Minutes):**
  1. **Pre-flight safety check:**
     - Confirm the OneDrive tray icon says **Your files are synced** (idle), local `OneDrive` shows expected size and solid green checkmarks (**Always keep on this device** still active), and `JoplinBackups\JoplinBackup` contains recent `.7z` snapshots — so a silent OneDrive disconnect can never trigger accidental cloud wipes.
     - Close any portable apps running inside mounted vaults, **lock all Cryptomator vaults**, and verify `vault.cryptomator` & `masterkey.cryptomator` are intact inside each vault root so no `.c9r` chunks are open or metadata accidentally pruned.
  2. In **Filen Desktop → Syncs**, pause both sync pairs.
  3. Switch **Sync Mode** from `Local Backup` → **`Local to Cloud`**.
  4. Unpause both pairs. Filen compares file hashes and prunes deleted cloud files (including orphaned `.c9r` vault chunks and expired Joplin backups beyond your 7-snapshot retention) without re-uploading unchanged files.
  5. Once both pairs show idle/complete, pause and switch **Sync Mode** right back to **`Local Backup`**, then unpause.
  6. **Quarterly Web Check & Restore Drill:** Log into **Filen Web** (resets the 90-day inactivity clock) and *(1–2× per year)* download and test-extract the latest `all_notebooks.jex.7z` with 7-Zip to prove the backup and password work.

---

## 5. Disaster Recovery Checklist

> **Bare-Metal Prerequisite (Root Keys):** On a fresh or wiped PC, your **Emergency Sheet / Password Manager master password + 2FA** (holding your Filen login + 2FA, Cryptomator passwords / 24-word recovery keys, Joplin `.7z` Backup Password, and Joplin E2EE password if using live sync) unlocks the entire chain. Install **Filen Desktop**, **Cryptomator** (+ WinFsp), **7-Zip**, and **Joplin Desktop** first.

### Restoring Individual Files
- Download directly from Filen Desktop's **Drive** tab or **Filen Web** into a temporary folder, verify integrity, then move back into place.

### Full Bare-Metal Restore (All OneDrive Data & Cryptomator Vaults)
Avoid browser `.zip` downloads for multi-GB folders or Cryptomator vaults — use Filen Desktop's one-way **`Cloud Backup`** mode (hash-verified and resumable):
1. Create a clean local staging directory: **`C:\Restore\OneDrive`** *(never download directly into a live syncing OneDrive folder)*.
2. In **Filen Desktop → Syncs → Create**:
   - **Local Path:** `C:\Restore\OneDrive`
   - **Cloud Path:** `/Auto-Backups/OneDrive-Mirror`
   - **Sync Mode:** **`Cloud Backup`** *(downloads everything safely from Filen → PC without touching or deleting anything in Filen)*
3. Wait until the download completes and goes **idle**, then **immediately delete that temporary `Cloud Backup` sync pair** *(deleting a sync pair never deletes your downloaded files)*.
4. Verify your restored files, then move them into your fresh OneDrive / cloud root and recreate your normal `Local Backup` sync pair.
5. **Unlock Cryptomator Vaults:** Open **Cryptomator → Add Vault → Open Existing Vault** → select `vault.cryptomator` inside each restored vault folder and unlock with your vault password (or reconstruct `masterkey.cryptomator` with your **24-word recovery key**).

### Restoring Joplin Notes
1. Download the latest `all_notebooks.jex.7z` + `profile.7z` from Filen `/Auto-Backups/Joplin-Backup`.
2. Extract both `.7z` archives with **7-Zip** using your Joplin Backup Password.
3. Launch **Joplin Desktop** once to initialize `%USERPROFILE%\.config\joplin-desktop\`, then **quit Joplin completely** (`File → Quit`, including the system tray icon) so it does not overwrite restored settings on exit.
4. Copy the extracted profile files (`plugins\`, `settings.json`, `userchrome.css`, `userstyle.css`, `keymap-desktop.json`) into `%USERPROFILE%\.config\joplin-desktop\`, then reopen Joplin.
5. **Restore notes via ONE route only (never both, or every note will duplicate):**
   - **If primary OneDrive sync is gone/corrupted:** Click **File → Import → JEX - Joplin Export File** and import `all_notebooks.jex`.
   - **If primary OneDrive sync is still intact:** Re-authorize OneDrive sync (`Tools → Options → Synchronisation`) and enter your E2EE master password when prompted.
6. Re-enter your Simple Backup preferences under **Tools → Options → Backup** (~30 seconds, since plugin paths live in `database.sqlite` rather than `settings.json`).

---

## 6. Optional Bonus: Air-Gapped Cold Storage HDD (3-2-1-1)

`Local PC + OneDrive + Filen` already delivers a complete **3-2-1** backup system. For an optional air-gapped fourth copy (e.g., once a year onto an off-site external HDD):

1. Lock all Cryptomator vaults and trigger one fresh Joplin Simple Backup.
2. *(Optional)* Save a fresh **password-protected encrypted export** of your password manager vault inside an encrypted Cryptomator vault before locking it.
3. On the external HDD, create a dated folder (e.g., `Cold_Backup_YYYY-MM\`) and copy:
   - Your local `OneDrive` folder *(skip `Apps\Joplin\`)*.
   - Your latest **password-encrypted `.7z`** Joplin backup *(never place unencrypted `.jex` archives onto an unencrypted external drive)*.
4. Test-open 1–2 copied files and safely eject — annual check-ins verify drive health before silent hardware failure or bit-rot can occur.
