# Remote Access — RustDesk & NetBird Hardening Stack (Windows 11 + Android)

**Last Updated:** 2026-12-29

> **Prerequisites:**
> - **Host:** Windows 11 PC running native **NetBird** and **RustDesk** (`.msi` Windows service — not Docker).
> - **Client:** Android phone running **NetBird P2P VPN** (Google Play) and **RustDesk** (F-Droid or official GitHub Releases APK).
> - **Secrets & Recovery:** A hardened password manager (e.g., Bitwarden) for NetBird MFA, the WireGuard Pre-Shared Key (PSK), RustDesk permanent password + 2FA TOTP, and recovery codes.
> - **Placeholders:** Replace `<NETBIRD_SUBNET>` (your account's assigned `/16` from `app.netbird.io → Settings → Networks`), `<HOST_NETBIRD_IP>`, `<PHONE_NETBIRD_IP>`, and `<HOST_PC>` with your own values before running any commands.

A defense-in-depth remote-access architecture combining **NetBird** (WireGuard mesh VPN with local Pre-Shared Key + MFA) and **RustDesk** in **Dark Mode** (`127.0.0.1` + Direct IP over port `21118` + permanent password + 2FA + Windows Defender Firewall locked strictly to your NetBird subnet).

*(Companion guide for keeping encrypted system DNS untouched alongside on-demand VPN tunnels: [DNS Privacy Architecture Guide](dns-privacy-architecture-guide.md).)*

---

## 1. Open-Source Stack Architecture

- **Mesh VPN (replaces Tailscale):** **NetBird** (BSD-3). Use native OS clients (`.exe`/`.msi` on Windows, mobile app on Android) on the free cloud tier — do **not** run the Windows client in Docker.
- **Remote Desktop GUI (replaces TeamViewer):** **RustDesk** (AGPL-3.0). Install natively as a **Windows service** (not portable mode). No RustDesk account is needed.
- **Independent Layers:** They do not have to run together:
  - **RustDesk alone:** Standard ID + password GUI access.
  - **NetBird alone:** Private WireGuard mesh (`<NETBIRD_SUBNET>`) for SMB, SSH, and local web UIs / Docker apps.
  - **Combined (hardened setup):** NetBird tunnel (WireGuard PSK + MFA) + RustDesk **Direct IP Access** (`<HOST_NETBIRD_IP>:21118`, TCP) + RustDesk permanent password + RustDesk 2FA + Windows Defender Firewall locked to `<NETBIRD_SUBNET>`.

### Key Architectural Notes & Gotchas
- **No Docker for desktop clients:** Running NetBird or RustDesk inside Docker on Windows (WSL2) breaks GPU/display capture and host network adapter integration.
- **RustDesk "Download" vs. "Self-Hosting":**
  - *Download* = native client app.
  - *Self-Hosting* = `hbbs` (ID/rendezvous) + `hbbr` (relay) Docker containers — only needed if you want self-hosted IDs/relays without port-forwarding or a VPN mesh.
- **Raw WireGuard trade-off:** Underlying protocol for both Tailscale and NetBird. Self-managing raw WireGuard requires UDP `51820` port forwarding, a public IP (no CGNAT), DDNS, and manual key/config management.
- **Avoid VNC on Windows:** CPU capture, weak native encryption without a tunnel, and poor audio/latency. Consider **Sunshine + Moonlight** only if GPU-encoded 60–120 FPS streaming over the mesh is needed later.
- **Wake-on-LAN (WoL) limitation:** NetBird operates at Layer 3 (WireGuard), so WoL magic packets cannot cross directly to a powered-off host — remote wake requires an always-on LAN companion node (e.g., mini-PC/Raspberry Pi) or a router WoL trigger.
- **Official Android sources:**
  - **NetBird:** Official app on Google Play (`NetBird P2P VPN`).
  - **RustDesk:** **Not** on Google Play (voluntarily removed by the RustDesk team). Prefer installing via **F-Droid**, or download the official signed APK directly from GitHub Releases (`github.com/rustdesk/rustdesk/releases`).
- **RustDesk Windows Service quirk:** Install via `.msi` so it registers the `RustDesk` Windows service automatically. Clicking **"Stop service"** inside RustDesk's GUI actually **uninstalls** the Windows service (click **"Start service"** to re-register it, then verify firewall rules were not re-opened).

---

## 2. NetBird Configuration (Web → PC → Phone)

### Mesh Reference Layout
- **Assigned NetBird `/16` Subnet:** `<NETBIRD_SUBNET>` *(IPv4 only — check your assigned CGNAT `/16` under `app.netbird.io → Settings → Networks`; IPv6 overlay disabled)*
- **Host PC (`<HOST_PC>` / `host-pc.netbird.cloud`):** `<HOST_NETBIRD_IP>` *(Login Expiration: **OFF**)*
- **Phone (`my-phone.netbird.cloud`):** `<PHONE_NETBIRD_IP>` *(Login Expiration: **ON — 30 Days**)*
- **RustDesk Direct IP Target (from phone):** `<HOST_NETBIRD_IP>:21118`
- **RustDesk IP Whitelist:** `<NETBIRD_SUBNET>`

### WireGuard Pre-Shared Key (PSK) Generation
- Must be a valid **32-byte Base64 key** (**44 characters** ending in `=`, characters `A–Z`, `a–z`, `0–9`, `+`, `/` only — regular passwords fail on Android with *"invalid key format"*).
- Generate locally *(use `python` / `py -3` on Windows, `python3` on Linux/macOS, or `wg genpsk` if WireGuard tools are installed)*:

  ```bash
  python3 -c "import os, base64; print(base64.b64encode(os.urandom(32)).decode())"
  ```

  *(Clear terminal scrollback / close the tab and clear OS clipboard history such as Windows `Win + V` after saving the PSK into your password manager and NetBird.)*
- Paste the exact same key on **both** PC and phone. NetBird Cloud never sees the PSK — this adds zero-trust isolation against a cloud control-plane compromise plus static post-quantum resistance against passive traffic harvesting.

> **Why settings are split across Web vs. Local Apps:** Web Dashboard rules apply network-wide and sync automatically to all peers. Local app settings stay per-device by design so each device matches its role (PC = host, Phone = outbound-only client) and so the WireGuard PSK never touches NetBird's cloud servers.

### A. NetBird — Web Dashboard (`app.netbird.io`)

- **Peers:** Only your host PC (`<HOST_NETBIRD_IP>`, per-peer Login Expiration **OFF**) and mobile client (`<PHONE_NETBIRD_IP>`, Login Expiration **ON / 30 Days**).
- **Users & Setup Keys:** Sole Owner account, **MFA: Enabled**, IdP Sync: **Disabled**, **zero Service Users**, **zero Setup Keys**.
- **Access Control → Policies:** `Default` (`All` ↔ `All`) is acceptable for a 2-device personal mesh when host firewall + RustDesk IP whitelist + phone inbound block + PSK are all enforced *(see Section 7 for switching to a strict one-way `Mobile → Host-PC` TCP `21118` policy, strongly recommended if adding a 3rd device)*.
- **DNS → DNS Settings:** `Disable DNS management for these groups` = **`All`**; **Zones** & **Nameservers** empty.
- **Settings → Authentication:** Global default Peer Login Expiration = **ON (`30 Days`)** *(with per-peer override = **OFF** on the unattended host PC)*; Peer Inactivity Expiration (10 min) = **OFF** *(critical for on-demand phone workflow)*; Prompt for login = **OFF**; **NetBird MFA = ON**; `Remember Browser for MFA (30 days)` = personal preference (`OFF` = strictest).
- **Settings → Networks:** Leave default IPv4 `<NETBIRD_SUBNET>` untouched; IPv6 overlay = **Empty (disabled)**; DNS wildcard routing = **OFF**.
- **Settings → Clients:** Update notifications / Auto-update = **Disabled** *(avoid silent updates breaking an unattended PC)*; Minimum ML-KEM = **Off** *(unless every peer client meets NetBird's minimum ML-KEM version — see Section 7)*; Reverse proxy expose (public URL) = **OFF**; Lazy Connection = **ON**; Reject duplicate hostnames = **OFF**.
- **Settings → User Groups / Permissions:** Defaults *(multi-user team settings only)*.
- **Settings → Metrics / MCP:** Metrics = **OFF**; MCP = **Unused / OFF**.
- **Settings → Notifications (Email):** **ON** for security alerts *(new peer added, peer/user waiting approval, new user joined, new service user created)*; **OFF** for routing peer and IdP/EDR sync token alerts.
- **Networks / Routes / Exit Nodes / Services / Domains / Access Logs / Clusters:** All empty / unused.
- **Control Center (Draft Mode):** Use **Draft Mode** as a safe sandbox to sketch future homelab additions or strict one-way Zero-Trust policies and inspect the diff before clicking Deploy.

### B. NetBird — Windows 11 Host PC (`<HOST_PC>`)

- **General:**
  - `Automatically establish a connection when the service starts`: **ON** *(critical for unattended boot/reboot)*
  - `Connection stays up in the background after closing NetBird`: **ON**
  - `Start the NetBird interface automatically when you log in`: **OFF** *(GUI tray icon only; background service still auto-connects on boot and saves RAM)*
  - `Connection`: **Cloud**
- **Network:**
  - `Reconnect on Network Change`: **ON**
  - `Enable DNS`: **OFF** *(leaves Windows encrypted DoH/system DNS untouched)*
  - `Enable Client Routes`: **OFF**
  - `Enable Server Routes`: **OFF** *(prevents advertising/routing your home LAN)*
  - `Enable IPv6`: **OFF** *(clean IPv4-only)*
- **Security:**
  - `Block Inbound Traffic`: **OFF** *(must remain OFF on host PC so your phone can reach RustDesk)*
  - `Block LAN Access`: **ON** *(extra safeguard isolating other LAN devices)*
  - `Enable ML-KEM` / `Strict Mode`: **OFF** *(until all peers support ML-KEM — see Section 7)*
  - `Enable Rosenpass` / `Permissive Mode`: **OFF** *(deprecated)*
- **Advanced:**
  - `Interface` (`name` / `port` / `mtu`): **Defaults** (`wt0` / `51820` / `1280`)
  - `Security → Pre-shared key`: **Set** *(same 44-char Base64 key as phone; not a NetBird Setup Key)*
- **SSH / VNC / Troubleshoot:**
  - `SSH`: **OFF** | `VNC Server`: **OFF** | `Debug bundle`: **Do not run** *(diagnostic support upload only)*

### C. NetBird — Android Client (`my-phone.netbird.cloud`)

- **Daily Workflow (On-Demand):** Keep NetBird **OFF** day-to-day so Android's system Private DNS (DoT) runs natively with zero VPN overhead. When remoting into your PC: toggle **NetBird ON** → open **RustDesk** (`<HOST_NETBIRD_IP>:21118`) → when finished, close RustDesk and toggle **NetBird OFF**.
- **Settings → Advanced:**
  - `Pre-shared key`: **Set** *(matching 44-char Base64 key)*
  - `Enable Rosenpass` / `Rosenpass permissive mode`: **OFF** *(deprecated)*
  - `Enable SSH`: **OFF**
  - `Block inbound connections`: **ON** *(phone is strictly outbound-only)*
  - `Disable client routes` / `Disable server routes`: **OFF** *(default)*
  - `Disable DNS`: **ON** *(critical — stops Android VPN DNS from conflicting with system Private DNS / DoT)*
  - `Disable firewall`: **OFF** *(keep NetBird firewall enabled)*
  - `Disable IPv6`: **ON** *(matches IPv4-only mesh)*
  - `Force relay connection`: **OFF** *(enables fast direct P2P WireGuard with automatic relay fallback)*

---

## 3. RustDesk Configuration (PC Host → Android Client)

### A. RustDesk — Windows 11 Host PC (`<HOST_PC>`, Service Mode)

- **Source:** Official `.msi` installer (`rustdesk-<version>-x86_64.msi`) — runs natively as the `RustDesk` Windows service (`Automatic`). **Never click `Stop` under Service** *(clicking Stop uninstalls the Windows service)*. Optionally disable the tray startup shortcut (`RustDesk Tray` at `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\RustDesk Tray.lnk`) in **Task Manager → Startup apps** — the `RustDesk` Windows service still runs headless in the background and accepts remote connections.
- **General:**
  - `Enable hardware codec`: **ON** | `Capture screen using DirectX`: **ON** | `Adaptive bitrate`: **ON**.
  - `Audio input device`: `System sound` | `Automatically record incoming/outgoing sessions`: **OFF**.
  - `Check for software update on startup`: **ON** | **`Auto update`: `OFF`** *(prevents silent updates from breaking an unattended host or resetting firewall rules)*.
  - `Enable TCP hole punching`, `UDP hole punching`, `IPv6 P2P`, `WebRTC P2P`: **OFF**.
- **Security (admin-unlocked):**
  - `Permissions`: **ON** = `keyboard/mouse`, `clipboard`, `file transfer`, `audio`, `remote restart`, `blocking user input`, `privacy mode` *(+ `terminal` optional)*; **OFF** = `remote printer`, `camera`, `TCP tunneling` *(NetBird handles networking)*, `recording session`, **`remote configuration modification`**.
  - `Password`: **`Accept sessions via password`** *(not "via both" — blocks click-Accept popups)* + **`Use permanent password`** *(strong password saved in your password manager)*.
  - `2FA`: **`Enable two-factor authentication` = ON** *(TOTP saved in your authenticator/vault)*; `Telegram bot` = **OFF**; `Enable trusted devices` = optional (`30–90` days, or **OFF** for a 6-digit code every session).
  - `Security` section: **`Deny LAN discovery` = ON**; `Enable RDP session sharing` = **OFF**; **`Enable direct IP access` = ON (Port `21118`)**; **`Use IP whitelisting` = ON (`<NETBIRD_SUBNET>`)**; `Use ID whitelisting` = **OFF**; **`Automatically close incoming sessions on user inactivity` = ON** *(e.g., 15–30 min)*; `Keep screen awake during incoming sessions` = **ON**; **`Only allow connection if RustDesk window is open` = OFF** *(critical for headless/reboot access)*; `Unlock with PIN` = **OFF**.
- **Network:** `ID Server` = **`127.0.0.1`** *(Dark Mode — stops public ID-server traffic)*; Proxy = blank; `Use WebSocket` = **OFF**; `Allow insecure TLS fallback` = **OFF**; `Disable UDP` = **OFF**.
- **Display:** Defaults (`Scale original`, `Balanced`, `Auto`, `Privacy mode: Mode 1`, **`Lock after session end` = ON**).
- **Printer & Account:** Do **not** install RustDesk Printer; `Incoming Print Jobs` = **`Dismiss`**; stay logged out of `Account`.

### B. RustDesk — Android Client (`my-phone.netbird.cloud`, Client Only)

- **Source:** Prefer **F-Droid**, or official GitHub Releases APK (`rustdesk-<version>-aarch64-signed.apk`) *(never Google Play)*.
- **Account:** Stay logged out *(the `Login` button is only for paid RustDesk Server Pro)*.
- **Connection Tab:** Add **`<HOST_PC>`** (`<HOST_NETBIRD_IP>:21118`) to **Favorites (★)** *(an orange status dot is normal for Direct IP / Dark Mode)*.
- **Share Screen Tab:**
  - Keep **`Service is not running`** *(never tap `Start service`)*.
  - Keep all incoming permissions **OFF**: `Screen capture`, `Input control`, `Transfer file`, `Audio capture`, `Enable clipboard` *(these govern incoming sessions to your phone only — they do **not** block outbound clipboard or file transfer when controlling your PC)*.
- **Settings:**
  - `ID/Relay server`: `ID Server = 127.0.0.1` *(Dark Mode — stops public server pings; Direct IP unaffected)*.
  - `Proxy` / `Deploy` / `Use WebSocket`: Blank / **OFF**.
  - `Enable IPv6 P2P connection`: **OFF** *(matches IPv4-only NetBird mesh)*.
  - `Keep screen awake during outgoing sessions`: **ON**.
  - `Enable hardware codec` & `Adaptive bitrate`: **ON**.
  - `Automatically record incoming/outgoing sessions`: **OFF**.
  - `2FA` (phone): **OFF** *(host incoming protection only — enabled on PC instead)*.
  - `Share screen` section: `Deny LAN discovery` = **ON**; `Enable recording session` = **OFF**; `Direct IP access` = **OFF**; `Use IP/ID whitelisting` = **OFF**.
  - `Display settings`: `Default view style` = `Scale adaptive`; `Default image quality` = `Balanced`; `Default codec` = `Auto`; **`Lock after session end` = ON** *(automatically locks PC when phone disconnects)*; `Privacy mode` = **OFF** by default *(toggle per-session in toolbar if needed)*.
  - `Enhancements`: `Start on boot` = **OFF**; `Floating window` = **OFF**; `Check for software update on startup` = **ON** *(important if using GitHub Releases APK)*; `Show terminal extra keys` = **ON**.

> **Expected Direct IP Prompt:** Connecting via `<HOST_NETBIRD_IP>:21118` skips RustDesk's public ID-server asymmetric key exchange, triggering a *"Direct and unencrypted connection"* notice inside RustDesk. **WireGuard (NetBird + local PSK)** provides full transport encryption around the tunnel, while RustDesk's **permanent password + 2FA** remain enforced at the application layer. Never expose TCP `21118` publicly or outside your WireGuard tunnel, as Direct IP mode relies on the VPN layer for transport encryption.

---

## 4. Windows Defender Firewall Commands (Host PC)

### Apply Hardening (PowerShell as Administrator)

> **Scope note:** These commands **only** affect RustDesk's Windows Firewall rules. They do not change NetBird, any other installed application, or global Windows Firewall settings.
>
> **Why disable the installer's rule:** The RustDesk MSI automatically creates a wide-open Inbound rule (`Any Port`, `RemoteAddress: Any`, `Profile: Any`). Because Windows Firewall evaluates all enabled Allow rules, leaving it enabled bypasses the scoped NetBird-only rule. `-Profile Any` is used on the custom rule because Windows classifies NetBird's virtual Wintun adapter as an unidentified/Public profile; access is strictly restricted by `-RemoteAddress <NETBIRD_SUBNET>`.

```powershell
# Replace <NETBIRD_SUBNET> with your exact CIDR from app.netbird.io -> Settings -> Networks
# (or tighten further to "<PHONE_NETBIRD_IP>/32" for single-peer access)
$NetBirdSubnet = "<NETBIRD_SUBNET>"

# 1. Disable any wide-open Inbound rule pointing to RustDesk.exe (regardless of display name)
Get-NetFirewallApplicationFilter | Where-Object { $_.Program -like "*RustDesk*" } |
  Get-NetFirewallRule | Where-Object { $_.Direction -eq "Inbound" -and $_.DisplayName -ne "RustDesk Direct IP (NetBird Only)" } |
  Disable-NetFirewallRule

# 2. Remove existing custom rule if re-running (prevents duplicate rules), then allow TCP 21118 from NetBird ONLY
Remove-NetFirewallRule -DisplayName "RustDesk Direct IP (NetBird Only)" -ErrorAction SilentlyContinue

New-NetFirewallRule `
  -DisplayName "RustDesk Direct IP (NetBird Only)" `
  -Direction Inbound `
  -Action Allow `
  -Protocol TCP `
  -LocalPort 21118 `
  -Program "C:\Program Files\RustDesk\RustDesk.exe" `
  -RemoteAddress $NetBirdSubnet `
  -Profile Any
```

### Verify Current Rules & Post-Update Drift Check

> **Run immediately after applying, reverting, or after every RustDesk update/service reinstall:** MSI upgrades can re-create or re-enable a broad Inbound Allow rule. Matching by `Program` catches every RustDesk rule even if the display name changes. Confirm **only** `RustDesk Direct IP (NetBird Only)` is `Enabled = True` for `Direction = Inbound`.

```powershell
Get-NetFirewallApplicationFilter | Where-Object { $_.Program -like "*RustDesk*" } |
  Get-NetFirewallRule | ForEach-Object {
    [PSCustomObject]@{
        DisplayName   = $_.DisplayName
        Direction     = $_.Direction
        Action        = $_.Action
        Enabled       = $_.Enabled
        Protocol      = ($_ | Get-NetFirewallPortFilter).Protocol
        LocalPort     = ($_ | Get-NetFirewallPortFilter).LocalPort
        RemoteAddress = (($_ | Get-NetFirewallAddressFilter).RemoteAddress -join ",")
    }
} | Format-Table -AutoSize
```

### Restore / Revert (PowerShell as Administrator)

**Option A — Revert to RustDesk's original default firewall rules** (removes the custom NetBird-only rule and re-enables the installer's default Inbound rule):

```powershell
Remove-NetFirewallRule -DisplayName "RustDesk Direct IP (NetBird Only)"
Get-NetFirewallApplicationFilter | Where-Object { $_.Program -like "*RustDesk*" } |
  Get-NetFirewallRule | Where-Object { $_.Direction -eq "Inbound" } |
  Enable-NetFirewallRule
```

**Option B — Clean up custom rule only** (run if uninstalling RustDesk completely so no leftover rule remains):

```powershell
Remove-NetFirewallRule -DisplayName "RustDesk Direct IP (NetBird Only)"
```

---

## 5. Manual Stop / Start Services (Auto-Start on Reboot Preserved)

Both `Netbird` and `RustDesk` Windows services are set to **`Automatic`**, so they start automatically on every Windows boot/restart. Running `Stop-Service` stops them completely for the current session (0 MB RAM, port `21118` closed, NetBird disconnected) **without** changing `Automatic` — they automatically start again on the next reboot.

> **Warning:**
> - **Local PC Only:** Never run `Stop-Service` or `Set-Service ... Disabled` over an active remote session — stopping `Netbird` or `RustDesk` immediately drops your connection and can strand an unattended host until you have physical access.
> - **Avoid GUI Stop:** Never click **"Stop"** inside RustDesk's **Settings → General** (that uninstalls the Windows service so it will **not** start on reboot). Always use `Stop-Service` below (PowerShell as Administrator).

### Stop Both Until Next Restart (or Manual Start)

```powershell
Stop-Service -Name RustDesk -Force
Stop-Service -Name Netbird -Force
Stop-Process -Name netbird-ui, RustDesk -Force -ErrorAction SilentlyContinue
```

### Start Both Back Up Immediately (Without Rebooting)

```powershell
Start-Service -Name Netbird
Start-Service -Name RustDesk
```

### Keep Both Permanently OFF Across Reboots

Disables both services without uninstalling them or losing any settings/firewall rules:

```powershell
Stop-Service -Name RustDesk -Force
Stop-Service -Name Netbird -Force
Stop-Process -Name netbird-ui, RustDesk -Force -ErrorAction SilentlyContinue
Set-Service -Name RustDesk -StartupType Disabled
Set-Service -Name Netbird -StartupType Disabled
```

### Re-Enable Auto-Start on Boot

```powershell
Set-Service -Name Netbird -StartupType Automatic
Set-Service -Name RustDesk -StartupType Automatic
Start-Service -Name Netbird
Start-Service -Name RustDesk
```

### Check Current Service Status & Listening Port

*(Confirm clean shutdown/startup — when stopped, port `21118` should return nothing.)*

```powershell
Get-Service -Name Netbird, RustDesk | Format-Table Name, Status, StartType -AutoSize
Get-NetTCPConnection -LocalPort 21118 -ErrorAction SilentlyContinue | Format-Table LocalAddress, LocalPort, State -AutoSize
```

---

## 6. Clean Reinstall / Format Recovery

**Do NOT copy raw config folders (`C:\ProgramData\NetBird`, `%APPDATA%\RustDesk`, or service-profile paths under `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk`) across a Windows format** — both bind local cryptographic keys and encrypted secrets to the specific OS installation. With your password manager and NetBird Cloud, a clean rebuild takes ~5 minutes.

### Before Formatting
- Verify your password manager is synced and backed up (NetBird login + MFA recovery codes, **WireGuard PSK**, RustDesk permanent password + 2FA, and hidden RustDesk ID).

### Rebuilding the Windows Host PC (`<HOST_PC>`)
1. **Install NetBird** (`winget install Netbird.Netbird`) → sign in (Cloud + MFA).
2. In `app.netbird.io` → **Peers**: delete the old `<HOST_PC>` peer and turn **Login Expiration OFF** on the new peer.
3. Apply **Section 2B** toggles on NetBird PC and paste your **WireGuard PSK** from your password manager.
4. **Install RustDesk `.msi`** from official GitHub Releases → apply **Section 3A** settings from scratch (set permanent password, enroll fresh RustDesk 2FA TOTP, Direct IP `21118`, IP Whitelist `<NETBIRD_SUBNET>`, Dark Mode `127.0.0.1`, permissions, and optionally disable `RustDesk Tray` in Task Manager → Startup apps).
5. Run the **Section 4** Windows Defender Firewall PowerShell commands as Administrator (`<NETBIRD_SUBNET>` stays unchanged).
6. Update the new `<HOST_NETBIRD_IP>:21118` in your phone's RustDesk Favorite and password manager. *(Everything else on the phone stays untouched.)*

### Rebuilding or Replacing the Android Phone
- The host PC stays **100% untouched**.
- Install **NetBird P2P VPN** (Google Play) → sign in (Cloud + MFA), delete the old phone peer in `app.netbird.io`, rename the new peer, paste your **WireGuard PSK**, and apply **Section 2C** toggles (`Disable DNS: ON`, `Block inbound: ON`, `Disable IPv6: ON`, `Force relay: OFF`).
- Install **RustDesk** via **F-Droid (preferred)** or official GitHub Releases APK → apply **Section 3B** toggles and favorite `<HOST_NETBIRD_IP>:21118`.

---

## 7. Optional Next-Level Hardening & Ad-Hoc Support

### Optional Future Hardening
- **Post-Quantum Ephemeral Forward Secrecy (ML-KEM-1024):** Once both your desktop and mobile NetBird clients meet NetBird's minimum ML-KEM version, enable **ML-KEM-1024** (`Permissive` first to verify connectivity, then `Strict` in NetBird Web + `Enable ML-KEM` on PC) on top of the static WireGuard PSK.
- **Strict One-Way Zero-Trust Policy (Recommended for 3+ Peers):** Switch NetBird Web from `Default` (`All ↔ All`) to a one-way `Mobile → Host-PC` policy allowing **TCP `21118` only** — create `Mobile` and `Host-PC` groups, preview in **Control Center Draft Mode**, and verify RustDesk connects *before* disabling `Default`.
- **Remote Wake-on-LAN (WoL):** Add an always-on low-power LAN companion node (e.g., mini-PC/Raspberry Pi) or router WoL trigger if you want to wake a powered-off host remotely.

### Quick Ad-Hoc Support (Helping Friends / External PCs)

> **Golden Rule:** Never add a friend's PC to your NetBird mesh — keep your NetBird + RustDesk stack strictly for your own devices.

| Scenario | Best Tool | How to Connect (Zero Leftover Access) |
| :--- | :--- | :--- |
| **Windows → Windows** *(fastest)* | **Windows Quick Assist** *(built-in)* | Press `Ctrl + Win + Q` on both PCs → share the **6-digit one-time code** (no install, no leftover service) |
| **Windows ↔ Mac / Linux** *(browser)* | **Chrome Remote Desktop** *(Support)* | Open `https://remotedesktop.google.com/support` in browser → friend generates a **12-digit one-time code** |
| **View-Only Walkthrough** | **Discord** *(Screen Share)* | Safest option whenever you only need to guide someone without mouse/keyboard control |
| **Friend Already Uses RustDesk** | **RustDesk** *(temp outbound)* | Temporarily clear `127.0.0.1` in **Network → ID Server** (keep `Use IP whitelisting` **ON** so inbound stays blocked) → connect to their 9-digit ID → set `127.0.0.1` back right after |
