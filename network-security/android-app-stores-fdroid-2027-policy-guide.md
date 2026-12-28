# Android — App Stores, F-Droid Repos & 2027 Developer Verification Policy

**Last Updated:** 2026-12-28

> **Scope & Prerequisites:**
> - Covers Android app distribution channels (Google Play, F-Droid clients, Obtainium, Aurora Store) and Google's **2026–2027 Android Developer Verification Policy** on **certified Android devices** (devices shipping with Google Play Services).
> - Always verify repository **SHA-256 signing fingerprints** directly on each project's official website before enabling third-party F-Droid repositories.
> - Policy rollouts and OEM Settings menu labels evolve across Android builds — verify exact wording on your device before making changes.

---

## 1. App Stores & Installers Comparison

| App | Category / Role | Key Strength | Main Drawback |
| :--- | :--- | :--- | :--- |
| **Play Store** | Official Marketplace | Essential for banking, Play Integrity, DRM, auto-updates, and proprietary apps. | Data tracking, telemetry, regional/account locks. |
| **Droid-ify** | F-Droid Client | Clean Material You UI, fast repo syncing, modern design. | Occasional background sync hiccups. |
| **Neo Store** | F-Droid Client | Rich power-user settings, automated background installs (via Shizuku/Root). | Heavier footprint; occasional UI quirks. |
| **F-Droid (Official)** | F-Droid Client | Reference client; reliable repo signing. | Dated UI and sluggish index syncing. |
| **F-Droid Basic** | F-Droid Client | Lightweight, minimal footprint, simple UI. | Barebones UI; lacks advanced repo toggles. |
| **Aurora Store** | Anonymous Play Frontend | Downloads Play Store apps anonymously without Google login. | Occasional rate-limits; avoid signing in with a primary Google account (ToS/ban risk). |
| **Obtainium** | Upstream Release Tracker | Pulls APKs directly from GitHub/GitLab/Codeberg releases with original developer signatures (avoids F-Droid build delays and re-signing). | Requires adding app URLs manually; relies on trusting each upstream repo directly. |
| **APKMirror Installer** | Package Installer | Handles `.apkm` split-APKs safely from APKMirror. | Ad-supported unless premium; utility, not a store. |
| **APK Installer** | Package Installer | Generic batch APK installer/backup tool. | Redundant on modern Android; often ad-heavy. |

### Store Hygiene Rules
- **Keep only ONE F-Droid client** to avoid duplicate caches and conflicting update prompts.
- **Skip generic APK installers:** Modern Android handles standard `.apk` files natively (only use a split-aware installer like `APKMirror Installer` or `SAI` when installing `.apkm`/`.apks` split bundles).
- **One install source per app (migration data-loss warning):** Never mix Google Play, F-Droid, and upstream GitHub/Obtainium builds for the same app — cryptographic signature mismatches block in-place updates *(reproducible-build exceptions exist)*. Switching from an F-Droid-signed build to an upstream APK (or vice versa) requires **uninstalling first**, which wipes app data unless exported/backed up inside the app beforehand.

---

## 2. Notable Trusted & Official F-Droid Repositories (Examples)

### Standard Trusted Repositories *(Pre-Pinned in Most F-Droid Clients)*
- **F-Droid:** `https://f-droid.org/repo`
- **IzzyOnDroid:** `https://apt.izzysoft.de/fdroid/repo`
- **Guardian Project:** `https://guardianproject.info/fdroid/repo`
- **KDE Android Release Builds:** `https://cdn.kde.org/android/stable-releases/fdroid/repo`

### Optional Upstream Project Repos *(Only Add If Used Outside Play Store)*
*(Keep third-party repos minimal — adding a repo trusts its maintainer for any package served from it. Always fetch and verify the official **SHA-256 signing fingerprint** directly from each project's official website **before** enabling/syncing, rather than copying fingerprints from third-party guides.)*
- **NewPipe:** `https://archive.newpipe.net/fdroid/repo`
- **Cryptomator:** `https://static.cryptomator.org/android/fdroid/repo`
- **Cromite:** `https://www.cromite.org/fdroid/repo`
- **Molly-FOSS:** `https://molly.im/fdroid/foss/fdroid/repo`
- **FUTO:** `https://app.futo.org/fdroid/repo` *(FUTO Voice Input / Grayjay)*
- **microG Repo:** Not needed unless running a de-Googled custom ROM with signature spoofing.

---

## 3. Google Android Developer Verification Policy (2026–2027 Rollout)

- **What it is:** Google requires developers distributing apps on certified Android devices — even outside the Play Store — to verify identity via government ID, pay a one-time **$25** registration fee *(free **Limited Distribution** accounts with no gov ID exist, but are capped at 50 QR/link-authorized devices and **brand-new package names only** — existing package names require a full verified account)*, and register signing keys and package names *(tracked by `keepandroidopen.org`)*.
- **Rollout & Impact:** Initial regional enforcement began **Sept 30, 2026** on participating app stores in **Brazil, Indonesia, Singapore, and Thailand**, expanding **globally across 2027** to all certified Android devices and installation sources.
  - **Why F-Droid is heavily affected:** Standard F-Droid builds are compiled and re-signed with F-Droid's own keys rather than upstream developer keys, blocking unverified installs unless reproducible builds match registered upstream keys or an opt-in bypass below is enabled.
  - **Play Store apps:** Already registered — continue updating normally.
  - **Already-installed F-Droid / sideloaded apps:** Keep working locally, but standard one-tap installs/updates of unverified APKs via GUI installers (like F-Droid) are blocked by default unless bypassed below. If keeping offline APK backups, note that standard F-Droid builds are monolithic `.apk` files, whereas modern Play/App Bundle apps use split APKs (`.apkm`/`.apks`) that require a split-aware installer like `APKMirror Installer` or `SAI` to restore *(and APK files back up only the installer binary, not app data — export settings inside each app separately)*.

### Workarounds to Keep Updating F-Droid / Sideloaded Apps
1. **One-Time "Advanced Flow" Toggle (Easiest):** Enable **Developer Options** → toggle **Allow apps from unverified developers** → confirm device screen lock (PIN/biometric) and anti-coercion warning → **restart your phone** *(mandatory reboot to break active scam calls/remote sessions)* → wait out the **24-hour cooling-off period** → re-authenticate and choose **7 days** or **indefinitely** *(one-time setup per device; exact menu wording varies slightly by OEM/Android build)*.
2. **Shizuku + Obtainium:** Obtainium (GitHub/GitLab release tracker) + Shizuku (local Wireless Debugging shell) installs/updates APKs via internal ADB calls *(can vary by OEM/Android version; disable **Wireless Debugging** when idle — especially on untrusted Wi-Fi — to limit local network attack surface; PC `adb` below is the guaranteed official developer path)*.
3. **PC ADB (Developer Path Exempt):** `adb install -r <app>.apk` bypasses consumer GUI verification prompts on standard certified builds while preserving app data and enforcing signature + downgrade checks *(enterprise/MDM policies can still restrict USB Debugging; turn **USB Debugging** back OFF when finished, as leaving Developer Options or USB Debugging active can trigger blocks in banking/anti-cheat apps)*.
4. **De-Googled Custom ROMs:** GrapheneOS or LineageOS **without Google Play Services / certified verifier components** are unaffected *(custom ROMs bundling full GApps/Play Services may still be subject to checks, while fully de-Googled setups often break banking, RCS, and Play Integrity/DRM apps)*.
