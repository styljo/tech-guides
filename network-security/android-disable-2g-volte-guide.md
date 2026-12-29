# Android — Disable 2G, Network Modes & VoLTE Configuration

**Last Reviewed:** 2026-12-19

A practical security guide for disabling insecure **2G (GSM/EDGE)** on Android, configuring **4G/5G + VoLTE** cleanly, avoiding travel/roaming call failures, and using OEM-specific fallbacks (Stock/Near-Stock Android & Xiaomi MIUI/HyperOS).

> **Prerequisites & Applicability**
> - **Method A (Native toggle):** Requires **Android 12+** with **Radio HAL 1.6+** (exposed on most modern Pixel, Motorola, Samsung, and AOSP-based devices).
> - **Method B (Testing menu):** Fallback for older Android versions or OEM skins that hide the native 2G toggle.
> - **Carrier VoLTE:** In regions where 3G has been shut down, your SIM/carrier plan must support **VoLTE (4G Calling)** for voice calls to work with 2G disabled.

---

## 1. Method A: Native Android Toggle (Recommended — Android 12+)

Modern Android devices support disabling 2G natively. **Prefer this over dialer-code overrides** — it persists across reboots and Airplane Mode, and is designed to allow emergency calls (`112` / E911) to fall back when no 4G/5G network is reachable *(actual behavior still depends on modem firmware, carrier IMS, and local regulations)*.

1. Open `Settings → Network & internet → SIMs` *(or `SIM cards` / `Mobile network`, depending on OEM)*.
2. Select the **SIM** (or **eSIM**) you want to harden.
3. Block 2G on that SIM — watch the toggle polarity carefully across Android versions:
   - **`Allow 2G`** → turn **OFF**.
   - **`2G network protection`** *(Android 15/16 & some OEM Safety Center / SIM menus)* → turn **ON**.
   - *(Carrier/ROM note: Some carrier-locked builds or regional CSC overlays hide 2G, VoLTE, or VoWiFi toggles regardless of Android version.)*
4. *(Optional — Android 14+ where supported)* Open `Settings → Security & privacy → More security & privacy → Mobile network security` *(or your OEM's network protection menu)* and enable **Mobile network security** / **Require encryption** (null-cipher protection) and **Network notifications** if available.
5. **Verify immediately (Wi-Fi OFF):** Place one outgoing call, receive one incoming call, and send/receive one SMS over cellular to confirm VoLTE and SMS work cleanly.

---

## 2. Method B: Hidden Testing Menu Fallback (`*#*#4636#*#*`)

Use this only on **older Android versions or OEM skins** (such as legacy MIUI builds) that hide the native **Allow 2G** toggle.

1. Open the Phone Dialer and enter `*#*#4636#*#*`.
   - **Dialer caveat:** Some carrier builds or **Google Phone** configurations restrict secret dialer codes from triggering automatically.
2. Select **Phone information** *(or **Phone information1 / 2**, matching your active SIM slot)*.
3. Note your current default under **Set Preferred Network Type** (for rollback), then choose a GSM-free mode matching your device's modem:
   - **5G-capable phones:** `NR/LTE/WCDMA` *(5G + 4G + 3G, blocks 2G)* — or `NR/LTE` *(5G + 4G only, if VoLTE is confirmed working; otherwise inbound/outbound calls may fail)*.
   - **4G-only phones:** `LTE/WCDMA` *(4G + 3G, blocks 2G)* — or `LTE only` *(only if VoLTE is confirmed working; otherwise voice calls will fail, and while SMS over IMS may work, **MMS** or inbound call routing can still fail depending on carrier IMS/SGs and APN provisioning)*.
   - **Hardware limit:** On 4G-only devices, never select `NR/...` (5G) options — they will not work and may drop signal.
4. **Verify immediately (Wi-Fi OFF):** Test an outgoing & incoming voice call and an SMS.

### Method B Caveats & Rollback
- **Not persistent:** `*#*#4636#*#*` overrides can silently reset to default after a **reboot**, toggling **Airplane Mode**, or changing **Preferred network type** in normal Settings.
- **Emergency calls (`112` / E911):** Unlike the native **Allow 2G** toggle, hard-forcing a radio mask (especially `LTE only` / `NR/LTE`) can interfere with emergency call fallback if VoLTE/IMS emergency routing fails on a local tower.
- **Rollback:** Re-select your normal **Preferred network type** (e.g., `5G (recommended)` or `Prefer LTE`) in standard SIM settings — or restore the original value you noted in `*#*#4636#*#*` — and **reboot** if signal or voice stays stuck.

---

## 3. Security Rationale

- **2G Vulnerability (IMSI Catchers):** 2G (GSM) lacks mutual authentication — the phone cannot verify whether a cell tower is legitimate, exposing it to rogue base station ("Stingray") downgrade attacks.
- **Weak Encryption:** 2G ciphers (`A5/1`, or cleartext `A5/0`) are broken; 4G (LTE) and 5G (NR) enforce mutual authentication and stronger modern encryption.
- **3G Sunsetting & Local 2G Retirement:** Many carriers across Europe and North America have already shut down 3G (and some have retired 2G), making **4G/5G + VoLTE** the practical baseline. Even where legitimate 2G towers are retired locally, leaving 2G enabled on the modem still lets a nearby rogue base station probe or force a downgrade — so client-side 2G blocking remains worthwhile.
- **Protection Scope:** Blocking 2G only protects while the setting remains active — if a `*#*#4636#*#*` override resets or you temporarily re-enable 2G while roaming, downgrade exposure returns until you switch it back.

---

## 4. Travel & Roaming Checklist

- **Data Roaming:** Enable under `Settings → Network & internet → SIMs → <Your SIM> → Roaming` *(on MIUI/HyperOS: `SIM cards & mobile networks → Advanced settings → Data roaming`)*.
- **VoLTE Required for Calls:** Ensure **VoLTE** / **4G Calling** is **ON** per SIM. Without 2G/3G fallback — or on foreign roaming networks lacking VoLTE roaming agreements — mobile data can work while voice calls silently fail. Place a quick test call after landing; temporarily re-enable **Allow 2G** (or roll back `4636`) only if roaming calls fail to connect.
- **Persistence Check (Method B only):** Re-verify `*#*#4636#*#*` after landing or exiting Airplane Mode.

---

## 5. OEM Notes & Diagnostic Dialer Codes

### Stock & Near-Stock Android (Pixel, Motorola, AOSP — Android 12–16)
- **Use Method A (Native):** No `*#*#4636#*#*` workaround needed.
- **Typical Recommended Settings (per SIM / eSIM):**
  - **Allow 2G:** **OFF** *(or **2G network protection** → **ON**)*
  - **Preferred network type:** **5G** *(or **4G** if conserving battery)*
  - **Wi-Fi Calling:** **ON** → **Call over mobile network** *(uses cellular VoLTE when strong; falls back to Wi-Fi when indoor cellular signal is weak)*
  - **Mobile network security:** `Settings → Security & privacy → More security & privacy → Mobile network security` → **ON** *(where exposed by the OS/modem)*
- **If using `*#*#4636#*#*` on a 5G phone:** Keep `NR` included (`NR/LTE/WCDMA` or `NR/LTE`) so 5G stays enabled.

### Xiaomi / Redmi / Poco (MIUI & HyperOS)
- **Older MIUI vs. newer HyperOS:** Legacy MIUI builds often hide the native **Allow 2G** toggle — use **Method B (`*#*#4636#*#*`)**. Newer HyperOS builds increasingly expose the native toggle (Method A) and may restrict or deprecate the legacy MIUI dialer codes below.
- **MIUI Testing Menu Fallback *(ROM/build-dependent)*:** If Google Phone blocks `*#*#4636#*#*`, try `Settings → About phone → All specs` *(or `Detailed info and specs`)* → tap **Internal storage** 4 times *(distinct from **Kernel version**, which opens the CIT hardware test menu)*.

| Xiaomi / MIUI Code | Purpose | Notes |
| :--- | :--- | :--- |
| `*#*#4636#*#*` | Open Android Testing menu (Phone / Wi-Fi info) | Generic Android code; dialer/carrier-dependent |
| `*#*#86583#*#*` | Toggle VoLTE carrier whitelist check | Exact toast wording varies by ROM/region; re-dialing toggles disabled/enabled — keep **carrier check disabled** so the SIM VoLTE toggle appears *(carrier must still provision VoLTE on your plan)* |
| `*#*#869434#*#*` | Toggle Wi-Fi Calling (VoWiFi) carrier check | Same ROM-dependent toggle behavior — keep **carrier check disabled** to unlock the SIM VoWiFi toggle *(carrier must still provision VoWiFi on your plan)* |
