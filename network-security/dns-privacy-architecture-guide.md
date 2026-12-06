# DNS Privacy Architecture Guide (Android, Windows 11 & Router)

**Last Reviewed:** 2026-12-06

A practical reference for configuring encrypted DNS, system-wide ad/tracker blocking, and browser privacy across an **Android phone**, **Windows 11 PC**, and **home router** — without draining mobile battery on local loopback VPN apps.

---

## 1. The Optimal Multi-Tier Split Architecture

DNS follows a strict priority hierarchy from the innermost app out to your router (**Browser → Device OS → Router**). Splitting providers by device role maximizes privacy and ad-blocking while avoiding broken desktop tools, smart-home devices, or proctored exams:

| Device / Layer | Recommended Provider | Exact Hostname / IP | Protocol | Why This Provider Fits This Role |
| :--- | :--- | :--- | :--- | :--- |
| **1. Home Router** *(Fallback & Smart Home)* | **Cloudflare** *(or Google)* | `1.1.1.1` / `1.0.0.1` *(+ IPv6 `2606:4700:4700::1111` on WAN/LAN if IPv6 is active — note many consumer routers still advertise `fe80::1` on LAN and forward upstream)* | Plain DNS (Port 53) | **Zero breakage** for Smart TVs, consoles, guests, and proctored exams (e.g., Proctorio). Serves as a clean unfiltered "escape hatch" whenever you flip a phone or PC to *Automatic*. |
| **2. Android Phone** *(OS + Mobile Apps)* | **AdGuard DNS** | `dns.adguard-dns.com` | DoT (Port 853) | **Replaces local loopback VPN trackers** (like DuckDuckGo App Tracking Protection). Because Brave cannot block trackers inside *other* sandboxed Android apps, AdGuard filters in-app ads and mobile telemetry SDKs at the OS level with zero battery overhead. |
| **3. Windows 11 PC** *(OS + Desktop Apps)* | **Quad9** *(or Cloudflare)* | `9.9.9.9` / `149.112.112.112` *(or `1.1.1.1` / `1.0.0.1`)* | DoH (Port 443) | **Swiss privacy + malware blocking.** On PC, Brave already strips web ads/trackers. Quad9 encrypts OS/app lookups via its nearest anycast node with zero risk of breaking Docker or desktop utilities. |
| **4. Brave Browser** *(Android & PC)* | **Brave Shields** (*Aggressive*) | **Android & PC:** *Use your current service provider* *(inherits OS encrypted DNS)* | DoT / DoH | Inspects the HTML/DOM to strip first-party ads (Google "Sponsored" links, YouTube ads), cookie banners, and blank ad containers that DNS alone cannot hide. |

> **Using a VPN (full-tunnel WireGuard/Mullvad/ProtonVPN, split-tunnel work VPN, or Tailscale MagicDNS) or corporate/campus Wi-Fi?** Set Android Private DNS and Windows adapter DNS to **Automatic** while connected so the VPN or internal network resolves private domains cleanly without leaks or breakage.

---

## 2. Provider Comparison: AdGuard vs. Quad9 vs. DNS4EU

| Metric | **AdGuard DNS** (`dns.adguard-dns.com`) | **Quad9** (`dns.quad9.net` / `9.9.9.9`) | **DNS4EU** (`protective.joindns4.eu` / `noads.joindns4.eu`) |
| :--- | :--- | :--- | :--- |
| **Jurisdiction** | Cyprus (EU) — AdGuard Software Ltd. | Switzerland — Quad9 Foundation (Non-profit) | EU Consortium (Whalebone / ENISA co-funded) |
| **Blocks Malware & Phishing?** | **Yes** | **Yes (Gold Standard)** — 25+ threat-intelligence feeds | **Yes** (EU CERT feeds) |
| **Blocks In-App Ads & Trackers?** | **Yes (Best-in-class)** — dedicated mobile telemetry & SDK filters | **No** — intentionally leaves ads/analytics untouched | **Basic** (`noads.joindns4.eu` only; higher false positives) |
| **Logging Policy** | Zero IP logging; anonymized aggregate metrics purged within 24h | Strict zero IP logging under Swiss privacy law | Retains truncated `/24` IPv4 & `/48` IPv6 subnet logs up to 6 months |
| **Latency / Anycast Reach** | Global anycast network *(latency depends on nearest regional hub)* | Very low in regions with a local IXP node *(200+ global locations)* | Optimized for EU/EEA regions *(depends on nearest EU hub)* |
| **Best Role** | **Android Phone OS** *(blocks app trackers outside Brave)* | **Windows 11 PC OS** *(fast, private, zero Docker/app breakage)* | Secondary EU fallback |

---

## 3. Android Phone Setup (AdGuard DoT + Brave)

Local tracker-blocking apps like DuckDuckGo's "App Tracking Protection" work by running a fake local loopback VPN that burns battery and occupies Android's single VPN slot. Android's built-in **Private DNS (DoT)** handles system-wide DNS encryption and tracker blocking natively.

### A. Step-by-Step Android Configuration
1. **Remove Local Loopback VPNs:**
   - Disable DuckDuckGo App Tracking Protection (or similar local VPN blockers) and delete leftover profiles under **Settings → Network & internet → VPN**.
2. **Enable Native Private DNS:**
   - Open **Settings → Network & internet → Private DNS**.
   - Select **Private DNS provider hostname**.
   - Enter exactly: `dns.adguard-dns.com` *(no `https://`, no `tls://`, no trailing space)*.
   - Tap **Save**.

### B. Alternative Android Private DNS Hostnames
- **AdGuard (Ads + Trackers + Malware — Default):** `dns.adguard-dns.com`
- **Quad9 (Malware only, Swiss Privacy, Zero Ad-Blocking):** `dns.quad9.net`
- **Cloudflare Security (Malware only, Lowest Ping):** `security.cloudflare-dns.com`
- **Cloudflare Unfiltered (Pure Speed):** `one.one.one.one`
- **NextDNS (Custom Dashboard, 300k queries/mo free):** `<your-ID>.dns.nextdns.io`
- **DNS4EU:** `noads.joindns4.eu` *(Ad-blocking)* | `protective.joindns4.eu` *(Malware only)* | `unfiltered.joindns4.eu` *(Unfiltered)*

### C. 5-Second Troubleshooting Bypasses on Android
- **Single link in Brave fails (`DNS_PROBE_FINISHED_NXDOMAIN`):**
  - *Cause:* AdGuard blocked an affiliate redirect or Google "Sponsored" click tracker at the OS level.
  - *Fix:* Open **Brave → Settings → Privacy and security → Use secure DNS → Choose another provider → Cloudflare (`1.1.1.1`)** *(or Quad9)*. Reload the tab, then switch back to **Use your current service provider**.
- **Hotel/Airport/Ferry captive portal stalls, or an in-app game reward fails:**
  - *Note:* Android 10+ normally handles captive portals automatically — only use this bypass if a login page genuinely won't load.
  - *Fix:* Open **Android Settings → Network & internet → Private DNS → Automatic → Save** *(Android remembers `dns.adguard-dns.com` in the input box)*. **Switch back to `Private DNS provider hostname` immediately once logged in**, because `Automatic` sends DNS queries in plaintext to the Wi-Fi operator.

---

## 4. Windows 11 Desktop Setup (Encrypted Quad9 or Cloudflare DoH)

Setting DNS in the legacy Windows Control Panel leaves lookups **unencrypted** (`Auto-upgrade: No`) and allows your router to leak unencrypted IPv6 DNS (`fe80::1`). Configure **both IPv4 and IPv6** with strict DoH (`Fallback to plaintext: Off`).

> **Local intranet hostname note:** Locking Windows strictly to external encrypted DNS does not affect mDNS (`*.local`), but it will stop router-resolved single-label hostnames (e.g., `http://router` or `http://fritz.box`) from resolving — access those devices by IP address directly (e.g., `http://<router-ip>`).

### A. Option 1 — Manual Windows 11 Settings GUI
1. Open **Settings (`Win + I`) → Network & internet → Ethernet** *(repeat for **Wi-Fi → Hardware properties** if used)*.
2. Keep **IP assignment** on **Automatic (DHCP)**.
3. Next to **DNS server assignment**, click **Edit → Manual**:

**Quad9 (Recommended for Desktop):**
- **IPv4 ON:**
  - Preferred DNS: `9.9.9.9` | DNS over HTTPS: `On (automatic template)` *(or Manual: `https://dns.quad9.net/dns-query`)*
  - Alternate DNS: `149.112.112.112` | DNS over HTTPS: `On (automatic template)`
- **IPv6 ON** *(prevents router `fe80::1` plaintext IPv6 DNS leak)*:
  - Preferred DNS: `2620:fe::fe` | DNS over HTTPS: `On (automatic template)`
  - Alternate DNS: `2620:fe::9` | DNS over HTTPS: `On (automatic template)`

**Cloudflare Alternative (`1.1.1.1`):**
- **IPv4 ON:** `1.1.1.1` and `1.0.0.1` → `On (automatic template)` *(Manual: `https://cloudflare-dns.com/dns-query`)*
- **IPv6 ON:** `2606:4700:4700::1111` and `2606:4700:4700::1001` → `On (automatic template)`

4. Leave **Fallback to plaintext** set to **Off** for every entry, click **Save**, and confirm **`(Encrypted)`** appears next to all 4 IP addresses.

### B. Option 2 — Idempotent Admin PowerShell Scripts (Recommended After Fresh Install)

Run in an **Elevated (Administrator) PowerShell** window *(targets every currently connected physical network adapter while skipping virtual Docker/WSL/VPN adapters, and safely updates pre-registered Windows 11 DoH templates without duplicate-entry errors. Tips: because `$_.Status -eq 'Up'` skips offline adapters such as disconnected Wi-Fi, re-run once when switching interfaces — or omit `$_.Status -eq 'Up'` to configure offline physical adapters too; if a USB-C dock or mobile-tethered adapter is skipped by `HardwareInterface`, run `Get-NetAdapter` and pass `-InterfaceAlias "<name>"` directly; if your ISP is IPv4-only — check at `https://test-ipv6.com` — or you disabled IPv6 on your adapter, include only the 2 IPv4 addresses in `$quad9` / `$cf` to avoid IPv6 lookup timeouts; on untrusted/shared LANs, also consider disabling Windows LLMNR/NetBIOS alongside encrypted DNS)*:

**1. Lock Windows 11 to Encrypted Quad9 (IPv4 + IPv6 DoH):**

```powershell
$quad9 = @('9.9.9.9', '149.112.112.112', '2620:fe::fe', '2620:fe::9')
Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true } |
  Set-DnsClientServerAddress -ServerAddresses $quad9

foreach ($ip in $quad9) {
  if (Get-DnsClientDohServerAddress -ServerAddress $ip -ErrorAction SilentlyContinue) {
    Set-DnsClientDohServerAddress -ServerAddress $ip -DohTemplate 'https://dns.quad9.net/dns-query' -AllowFallbackToUdp $false -AutoUpgrade $true
  } else {
    Add-DnsClientDohServerAddress -ServerAddress $ip -DohTemplate 'https://dns.quad9.net/dns-query' -AllowFallbackToUdp $false -AutoUpgrade $true
  }
}
Clear-DnsClientCache
```

**2. Alternative — Lock Windows 11 to Encrypted Cloudflare (`1.1.1.1` IPv4 + IPv6 DoH):**

```powershell
$cf = @('1.1.1.1', '1.0.0.1', '2606:4700:4700::1111', '2606:4700:4700::1001')
Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true } |
  Set-DnsClientServerAddress -ServerAddresses $cf

foreach ($ip in $cf) {
  if (Get-DnsClientDohServerAddress -ServerAddress $ip -ErrorAction SilentlyContinue) {
    Set-DnsClientDohServerAddress -ServerAddress $ip -DohTemplate 'https://cloudflare-dns.com/dns-query' -AllowFallbackToUdp $false -AutoUpgrade $true
  } else {
    Add-DnsClientDohServerAddress -ServerAddress $ip -DohTemplate 'https://cloudflare-dns.com/dns-query' -AllowFallbackToUdp $false -AutoUpgrade $true
  }
}
Clear-DnsClientCache
```

**3. Rollback Script (Reset Adapters to Automatic DHCP — e.g., for Proctored Exams):**

```powershell
Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true } |
  Set-DnsClientServerAddress -ResetServerAddresses
Clear-DnsClientCache

# Note: Set-DnsClientDohServerAddress sets system-wide DoH rules (not per-adapter).
# To also restore Windows' default AutoUpgrade=$false on Quad9/Cloudflare IPs:
# '9.9.9.9','149.112.112.112','2620:fe::fe','2620:fe::9' | ForEach-Object { Set-DnsClientDohServerAddress -ServerAddress $_ -AutoUpgrade $false }
```

> **Proctoring Tip (Proctorio / Exam Browsers):** Keeping `1.1.1.1` or `8.8.8.8` on your **home router** does not interfere with proctored exams. Resetting Windows adapters to Automatic DHCP (and keeping **Random hardware addresses** set to **Off** on your home Wi-Fi profile) avoids false network warnings.

---

## 5. Brave Browser Configuration (Android & Desktop)

Brave's core engines (`Brave Default Adblock Filters` and `Brave First Party Adblock Filters` in `brave://components/`) run automatically out of the box.

### A. Core Shields & Secure DNS Settings
- **`brave://settings/shields` → Trackers & ads blocking:** Set to **Aggressive** on both Android and PC *(strips first-party sponsored listings and collapses empty ad boxes)*.
- **`brave://settings/security` → Use secure DNS:**
  - **Android:** **Use your current service provider** *(inherits Android's `dns.adguard-dns.com`)*.
  - **Windows PC:** **Use your current service provider** *(inherits Windows 11's encrypted Quad9/Cloudflare DoH)* — or enter custom `https://dns.quad9.net/dns-query` / select built-in **Cloudflare (`1.1.1.1`)** if you ever need browser-level override.

### B. Deduplicated Filter Lists (`brave://settings/shields/filters`)
Avoid enabling overlapping Fanboy lists: **`Fanboy's Annoyances + uBO Annoyances`** is the master bundle that **already includes** *EasyList Cookie*, *Fanboy's Social*, *Fanboy's Anti-Newsletter*, and *Fanboy's Mobile Notifications*. Checking sub-lists alongside the master bundle wastes RAM parsing duplicate rules.

- **Android (`Settings → Brave Shields & privacy → Content filtering`):**
  1. **Fanboy's Annoyances + uBO Annoyances** *(Annoying distractions blocker)* — **ON**
  2. **Your regional/language filter list** *(optional — e.g., German, French, Greek, etc.)* — **ON**
  *(Leave standalone Cookie notice, Mobile app promo, Newsletter popup, and Social media toggles **OFF** — already bundled in #1.)*
- **Windows 11 Desktop (`brave://settings/shields/filters`):**
  1. **Fanboy's Annoyances + uBO Annoyances** — **Checked**
  2. **AdGuard URL Tracking Protection Filters** *(strips `?utm_`, `fbclid`, `gclid`)* — **Checked**
  3. **Your regional/language filter list** *(optional)* — **Checked**
  *(Click **Update lists** after checking; confirm the new updaters appear in `brave://components`.)*

---

## 6. Verification & Diagnostic Checklist

1. **Check Active DNS Resolver & Zero Leaks (Phone & PC):**
   - Visit `https://www.dnsleaktest.com` → **Standard Test**.
   - **Phone (AdGuard):** `dns.adguard-dns.com` *(often routed via `Datacamp` / AdGuard anycast)*.
   - **PC (Quad9):** `PCH / WoodyNet` or your local regional IXP / research-network partner node.
   - **PC (Cloudflare):** `Cloudflare, Inc.` — also verify at `https://1.1.1.1/help` (`Using DNS over HTTPS (DoH): Yes`).
2. **Verify AdGuard DNS (Phone):**
   - Visit `https://adguard.com/en/test.html` *(replaces the retired `adguard-dns.io/en/welcome.html` status page)*.
3. **Verify Quad9 Protection (PC):**
   - Visit `https://on.quad9.net` to confirm active Quad9 malware-blocking protection.
4. **Verify Windows 11 Adapter & DoH Encryption Status (PowerShell):**
   - Confirm `fe80::1` does **not** appear in `ServerAddresses` and that `AutoUpgrade = True` / `AllowFallbackToUdp = False` on all 4 DoH entries:

```powershell
$activeIfs = (Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true }).InterfaceIndex
if ($activeIfs) {
  Get-DnsClientServerAddress -InterfaceIndex $activeIfs -AddressFamily IPv4,IPv6 |
    Select-Object InterfaceAlias, AddressFamily, ServerAddresses |
    Format-Table -AutoSize
} else {
  Write-Warning 'No active physical adapters found. Run Get-NetAdapter to check adapter names.'
}

# Quad9 (for Cloudflare, swap in: '1.1.1.1','1.0.0.1','2606:4700:4700::1111','2606:4700:4700::1001')
Get-DnsClientDohServerAddress -ServerAddress '9.9.9.9','149.112.112.112','2620:fe::fe','2620:fe::9' |
  Format-Table -AutoSize
```
