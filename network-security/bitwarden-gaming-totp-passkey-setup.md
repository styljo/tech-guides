# Bitwarden — Gaming TOTP & Passkey Setup (Steam, Battle.net, PlayStation)

**Last Updated:** 2026-12-28

> **Prerequisites:**
> - Generating live TOTP codes inside **Bitwarden Password Manager** requires **Bitwarden Premium**, a paid organization, or self-hosted **Vaultwarden** *(the standalone **Bitwarden Authenticator** mobile app generates TOTP codes for free)*.
> - Storing and using **Passkeys** in Bitwarden is included on the Free tier.
> - Keep automatic **NTP clock sync** enabled on PC and mobile — even minor clock drift breaks TOTP codes.
> - Replace `<PLACEHOLDER>` values with your own secrets locally; never paste live 2FA seeds into online tools.

A practical reference for the non-standard TOTP URI formats, trade-hold penalties, mobile app constraints, and Passkey caveats across **Steam**, **Battle.net**, and **Sony / PlayStation** when using **Bitwarden**.

---

## 1. Bitwarden TOTP Formatting Rules

* **Standard RFC 6238 Services (Google, GitHub, Discord, etc.):**
  * Default parameters: `digits=6`, `period=30`, `algorithm=SHA1`.
  * **Storage:** A bare Base32 secret key works without needing a full URI.
* **Non-Standard Gaming Services:** Require explicit URI formats so Bitwarden overrides its defaults.
  * **Battle.net:**
    ```text
    otpauth://totp/Battle.net?secret=<YOUR_BASE32_SECRET>&digits=8&algorithm=SHA1&period=30
    ```
    * *Reason:* Uses **8 digits** (30s period). Pasting a bare secret defaults to 6 digits and fails.
    * *Encoding Gotcha:* Blizzard does not provide a standard QR code — this URI only applies if you have an extracted/converted secret (if extracted as **hex**, convert to **Base32** first).
  * **Steam:**
    ```text
    steam://<YOUR_BASE32_SHARED_SECRET>
    ```
    * *Reason:* Uses a custom 5-character alphanumeric alphabet rather than standard numeric TOTP. Do **not** use `otpauth://totp/...`.
    * *Encoding Gotcha:* Steam natively stores `shared_secret` in **Base64**, whereas Bitwarden expects **Base32** — decode Base64 to raw bytes and re-encode as Base32 before pasting, or codes will mismatch.

### Offline-Only Seed Conversion (OPSEC)
**Never** paste a live 2FA secret into an online Base64 or Hex converter. Convert locally offline using Python's `getpass` so the secret is neither echoed on screen nor written to shell history *(use `python` / `py -3` on Windows or `python3` on Linux/macOS)*:

```bash
# Steam (Base64 -> Base32)
python3 -c "import base64, getpass; print(base64.b32encode(base64.b64decode(getpass.getpass('Base64 secret: ').strip())).decode().rstrip('='))"

# Battle.net (Hex -> Base32)
python3 -c "import base64, getpass; print(base64.b32encode(bytes.fromhex(getpass.getpass('Hex secret: ').strip())).decode().rstrip('='))"
```

> **Verification & Cleanup:** Always verify that Bitwarden generates valid, matching codes *before* removing or resetting your existing authenticator. Clear your terminal scrollback (or close the terminal tab) and OS clipboard history (e.g., Windows `Win + V`) immediately after pasting the converted secret.

---

## 2. Steam Guard

### Key Technical Gotchas
* **Legacy vs. Modern Tools:** *Steam Desktop Authenticator (SDA)* is deprecated/unsupported; `steamguard-cli` is the modern open-source CLI alternative *(verify current maintenance status before relying on it)*.
* **Save Revocation Code First:** Record your Steam Guard **Revocation Code (`R...`)** offline *before* attempting any transfer, removal, or extraction.
* **Trade & Market Hold Penalties:**
  * Enabling a new Mobile Authenticator requires **7 days** of active protection before trade/market holds lift.
  * Removing or disabling an authenticator (or lacking mobile guard protection) triggers up to a **15-day trade/market hold**.
  * Moving an authenticator via Steam's built-in transfer historically triggers a shorter **~2-day trade cooldown** *(transferring to a rooted device to extract `shared_secret` from `/data/data/com.valvesoftware.android.steam.community/files/Steamguard-<SteamID64>` incurs the transfer cooldown each way — verify current Steam Support hold rules before migrating)*.
* **Bitwarden Limitation (No Push Approvals):** Bitwarden only uses `shared_secret` to generate the 5-character login code — Steam Community Market listings, item trades, and push confirmations require Steam's separate `identity_secret`, which Bitwarden does **not** support.

### Official App vs. Bitwarden (Trade-Off)
* **Keep the Official Steam Mobile App** if you actively use the Steam Community Market, trade items, or want push login approvals on an unrooted daily phone.
* **Use Bitwarden (`steam://`)** only if you strictly need login codes centralized (or already run an extracted setup) and don't rely on mobile push confirmations.

---

## 3. Battle.net

### Key Technical Gotchas
* **Mandatory In-App Enrollment:** Blizzard merged the standalone authenticator into the main Battle.net mobile app. Using Bitwarden TOTP alone locks out the mobile app's dashboard/chat.
* **Secret Overwrite Warning:** Re-enrolling inside the Battle.net mobile app overwrites the server-side secret and **immediately invalidates any existing Bitwarden TOTP entry**.
* **WinAuth Is Retired:** **WinAuth** is abandoned/broken for new Battle.net registrations due to retired Blizzard API endpoints.
* **Save Serial & Restore Code First:** Record your Battle.net authenticator **Serial** and **Restore Code** offline before attempting any migration or extraction.
* **Dual-Use Friction & Risk:** Running both the mobile app and Bitwarden simultaneously requires extracting `deviceSecret` from the enrolled app via a rooted device/emulator or unofficial community scripts (`python-bnet` / `bnet-auth` — *carries breakage/lockout risk; verify current Blizzard API compatibility first*).

### Official App vs. Bitwarden (Trade-Off)
* **Official Battle.net App:** True out-of-band 2FA (protects the account even if your password manager vault is compromised) and preserves full mobile app access.
* **Bitwarden TOTP:** Centralizes backups and disaster recovery while reducing phone app bloat, but stores password + TOTP together ("1.5FA") unless the Bitwarden vault itself is strongly hardened (high-entropy passphrase, Argon2id KDF, and FIDO2 hardware keys).

---

## 4. Sony / PlayStation (Passkey vs. 2SV)

### Key Technical Gotchas
* **Mutually Exclusive Modes:** On Sony / PlayStation accounts, **Passkeys and 2-Step Verification (2SV) are mutually exclusive**. Enabling 2SV automatically deactivates Passkey sign-in.
* **Orphaned Passkey Behavior:** When switching from Passkey back to Password + 2SV, Sony invalidates the public key on their servers, leaving any saved passkey in Bitwarden **orphaned/dead** (it will silently fail if tried later — delete the stale passkey entry from Bitwarden to avoid confusion).
* **Prefer Authenticator App Over SMS:** If using PlayStation 2SV instead of a Passkey, use a standard **Authenticator App (TOTP)** rather than SMS to avoid SIM-swap risk.
* **Single-Use Backup Codes & Passkey Recovery:** PlayStation 2SV backup codes are single-use (10 per set), and disabling/re-enabling 2SV invalidates previous codes — always save the fresh set after any toggle. Because Passkeys deactivate 2SV, **2SV backup codes do not recover a Passkey-only account** (keep a second passkey or verified offline Bitwarden backup so you are not forced into PlayStation Support recovery).
* **Re-Enabling Passkeys Later:** A brand-new passkey must be generated in Sony Account Security settings and saved into Bitwarden (overwriting or creating a new entry).

---

## 5. Recovery Codes & Vault Hardening
* **Backup / Recovery Codes:** Save Steam, Battle.net, and PlayStation 2SV recovery codes in your Bitwarden vault **and** include them in periodic offline **Password-Protected Encrypted JSON** vault backups stored on cold/offline media.
* **Vault Hardening:** If storing gaming TOTP seeds or passkeys inside Bitwarden, harden the vault itself with **Argon2id KDF**, a strong unique Master Password, and **FIDO2/WebAuthn hardware keys** (with your Bitwarden 2FA Recovery Code stored offline).
