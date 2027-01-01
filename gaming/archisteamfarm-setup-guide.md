# ArchiSteamFarm (ASF) Setup & Usage Guide (Windows & Linux Portable)

**Last Reviewed:** 2027-01-01

A simple, safe guide for running **ArchiSteamFarm (ASF)** natively on **Windows** or **Linux** (portable folder) to farm Steam trading cards automatically, manage bots through **ASF-ui** (`http://localhost:1242`), and claim free Steam licenses via commands.

> **Security & Cloud-Folder Warning:**
> - **Never save your plaintext `SteamPassword` inside `config/<BotName>.json`.** Leave it omitted so ASF prompts you interactively on first login and saves only a session refresh token in `config/<BotName>.db`.
> - **Treat `config/` as sensitive:** `config/<BotName>.db` stores a live Steam refresh token (protected only by ASF's publicly known built-in default key unless you supply a custom `ASF_CRYPTKEY` environment variable or `--cryptkey` flag on every launch), and any `.maFile` *(only present if you explicitly import a third-party authenticator)* holds 2FA secrets. Never commit `config/` to Git, share it, or leave it in a public folder.
> - **Where to keep the ASF folder:** Running ASF from a **local-only folder** (e.g., `C:\Tools\ArchiSteamFarm\` or `~/Tools/ArchiSteamFarm/`) or inside an **encrypted vault** (such as Cryptomator) is strongly recommended. **Avoid unencrypted cloud-synced folders** unless you set a strong custom `ASF_CRYPTKEY` (`$env:ASF_CRYPTKEY = "<strong-key>"` in PowerShell or `export ASF_CRYPTKEY="<strong-key>"` in Bash before launching ASF — keep the same key on every start). If running from an **encrypted cloud vault** (or synced folder) for portability across PCs:
>   1. Mark the ASF (or vault) folder as **Always keep on this device** (cloud *Files On-Demand* stubs break binary/database access).
>   2. **Never run ASF simultaneously on two PCs** sharing the same synced folder — concurrent writes corrupt `config/ASF.db` and `config/<BotName>.db` into sync conflict copies.
>   3. **Cryptomator mounts:** On **Windows**, set **Preferences → Virtual Drive → Volume Type** to **`WinFsp (Local Drive)`** (in addition to marking the vault folder **Always keep on this device** — standard network-drive/WebDAV mounts can trigger `.NET` `"The network path was not found"` errors when ASF loads plugins; both settings must be re-applied after a clean OS or Cryptomator reinstall). On **Linux**, Cryptomator uses native **FUSE** (just ensure your vault mount allows execute permissions, or keep the ASF binaries locally and copy only `config/`).

---

## 1. Download & Extract (Windows & Linux)

1. Download the self-contained build matching your OS and architecture from [ArchiSteamFarm Releases](https://github.com/JustArchiNET/ArchiSteamFarm/releases):
   - **Windows:** `ASF-win-x64.zip` *(or `ASF-win-arm64.zip` for Windows on ARM)*
   - **Linux:** `ASF-linux-x64.zip` *(or `ASF-linux-arm64.zip` for ARM64)*
   *(Self-contained builds bundle both the .NET runtime and **ASF-ui (`www/`)** out of the box.)*
2. Extract it into its own dedicated local folder (e.g., `C:\Tools\ArchiSteamFarm\` or `~/Tools/ArchiSteamFarm/`) or inside an **encrypted vault** (such as Cryptomator). *(Don't mix Windows and Linux binaries in the same folder — `config/` is portable across OSes.)*

---

## 2. Minimal Safe Configuration (`config/`)

You can generate valid configs via the official [ASF Web Config Generator](https://justarchinet.github.io/ASF-WebConfigGenerator/), or create two tiny JSON files inside the `config/` folder:

### A. Global Config (`config/ASF.json`)
Enables the local **ASF-ui** web panel (`http://localhost:1242`) and sets your 64-bit SteamID as owner so you can send commands from Steam chat or the web UI:

```json
{
  "IPC": true,
  "IPCPassword": "<strong-password>",
  "SteamOwnerID": 76561198000000000
}
```
*(Replace `76561198000000000` with your own 64-bit SteamID64 from [steamid.io](https://steamid.io/). Setting `"IPCPassword"` protects the local `127.0.0.1:1242` API from other local processes, malicious browser extensions, or DNS rebinding — ASF-ui prompts for it once and remembers it. To avoid storing the IPC password in plaintext inside `ASF.json`, generate a PBKDF2 hash via the [ASF Web Config Generator](https://justarchinet.github.io/ASF-WebConfigGenerator/) and set `"IPCPasswordFormat": 2`.)*

### B. Bot Config (`config/main.json`)
Name the file anything **except** `ASF.json` (e.g., `main.json` creates a bot named `main`):

```json
{
  "Enabled": true,
  "SteamLogin": "<your-steam-username>"
}
```
- **Why `SteamPassword` is omitted:** Leaving it out keeps your password off disk. On first launch, ASF asks for your password and Steam Guard approval in the console, then stores a refresh token in `config/main.db` so future starts sign in automatically.
- **Want to farm silently without spamming friends?** Add `"OnlineStatus": 7` (Invisible) or `"OnlineStatus": 0` (Offline) to `main.json` — both still drop cards normally without broadcasting *"In-Game"* status *(use `7` if you still want to send commands via Steam chat; `0` disables Steam chat while keeping ASF-ui working)*.

---

## 3. First Launch & ASF-ui Web Panel

1. *(Recommended before first launch)* Verify the downloaded zip's SHA-256 hash against the checksum on the official GitHub Releases page, then launch ASF:
   - **Windows (PowerShell):**
     ```powershell
     Get-FileHash .\ASF-win-x64.zip -Algorithm SHA256
     ```
     Run **`ArchiSteamFarm.exe`** *(if Windows SmartScreen warns about an unsigned GitHub binary after you've verified the hash, click **More info → Run anyway**)*.
   - **Linux (Bash):**
     ```bash
     sha256sum ASF-linux-x64.zip          # verify against the GitHub Releases checksum
     # Inside the extracted ASF folder:
     chmod 700 config                     # restrict config/ (tokens) to your user
     chmod +x ArchiSteamFarm
     ./ArchiSteamFarm
     ```
2. Enter your Steam password in the console window, then confirm the login via your Steam Mobile Authenticator app (tap **Approve** on your phone) or enter the Steam Guard email code when prompted.
3. Open **[http://localhost:1242](http://localhost:1242)** in your browser to open **ASF-ui** (view active card drops, remaining games, logs, and run commands).
4. **Stop cleanly:** Press **`Ctrl+C`** in the ASF console window (or click **Exit** in ASF-ui) rather than force-killing the window so `.db` files flush cleanly before cloud sync runs.

---

## 4. Essential ASF Commands

Run these inside **ASF-ui → Commands** (no `!` prefix needed in ASF-ui; prefix with `!` if sending via Steam chat from your `SteamOwnerID`):

| Goal | Command |
| :--- | :--- |
| Check bot & farming status | `status main` *(or `status asf` for all bots)* |
| Pause / resume farming | `pause main` / `resume main` |
| Claim a free Steam package (`SubID` from SteamDB) | `addlicense main s/<SubID>` |
| Claim a free-to-play app (`AppID`) | `addlicense main a/<AppID>` |
| Claim multiple packages at once | `addlicense main s/<SubID1>,s/<SubID2>` |
| Redeem a Steam key | `redeem main <STEAM-KEY>` |
| Send farmed cards to `SteamOwnerID` *(alt bots)* | `loot <alt-bot>` |
| Generate / confirm 2FA *(if 2FA is linked to ASF)* | `2fa main` / `2faok main` |
| Check / apply ASF update | `update` |

---

## 5. Practical Safety & Behavior Notes

- **Playing your own games:** ASF automatically detects when you launch a game in the Steam desktop client and **pauses card farming** until you finish (preventing "Logged in elsewhere" kicks).
- **VAC safety:** ASF uses Steam's client protocol to idle eligible games without touching game files or memory. Even so, let ASF auto-pause (or run `pause main`) before joining VAC-protected multiplayer servers.
- **Steam rate limits:** Free license claims (`addlicense`) share Steam's ~50 activations/hour limit — avoid spamming huge batches in a single hour.
- **Auto-updates:** On both Windows and Linux (self-contained zip builds), ASF checks for updates automatically and restarts itself when a new stable release is available.
- **Manual Refresh / Clean Upgrade (or Moving Machines):** Stop ASF (`Ctrl+C`), extract a fresh build matching your machine (`ASF-win-x64.zip`, `ASF-win-arm64.zip`, or the matching Linux/macOS zip) into a new folder, and copy **only** your personal files from the old `config/` folder (`ASF.json`, `ASF.db`, `<BotName>.json`, `<BotName>.db`, plus any `*.maFile` if used) — `config/` is portable across machines. Leave old binaries, `plugins/`, `www/`, and `logs/` behind.
