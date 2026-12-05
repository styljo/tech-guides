# Bitwarden KDF & Encryption Key Settings (Argon2id vs. PBKDF2)

**Last Reviewed:** 2026-12-05

Reference for choosing Bitwarden's **Key Derivation Function (KDF)** settings under **Bitwarden Web Vault → Settings → Security → Keys** (*Encryption key settings*).

> **Before Changing KDF Settings:**
> 1. Export a **Password-Protected Encrypted JSON** backup first (**Tools → Export Vault** → `.json (Encrypted)` → *Password protected*, not *Account restricted*). Note that individual vault exports do **not** include **file attachments** or **Organization vaults** — back up attachments manually and export Organization vaults separately if you use them.
> 2. Confirm your **master password** and **2FA device / recovery code** are accessible *outside* Bitwarden before saving. Changing KDF algorithms or parameters immediately logs out all active Bitwarden sessions across every device.

---

## KDF Profiles Compared

| Profile | Algorithm | Memory (MiB) | Iterations | Parallelism | Verdict & Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Higher-Memory Upgrade *(Recommended for PC/Android)*** | **Argon2id** | **`64`** | **`3`** | **`4`** | Doubles memory hardness against GPU/ASIC cracking while staying snappy on PC, Android, and modern iOS |
| **Official Argon2id Default *(Best Compatibility)*** | **Argon2id** | `32` | `6` | `4` | **Bitwarden's official Argon2id default** — strong GPU/ASIC resistance with maximum headroom for iOS AutoFill and lower-RAM devices |
| **Legacy Stock Default** | **PBKDF2 SHA-256** | — | `600,000` | — | Secure OWASP/FIPS baseline (`600,000+` recommended), but far less GPU-resistant than Argon2id |

---

## Practical Guardrails

- **Keep KDF Memory at `32–64 MiB`:** iOS enforces strict memory ceilings on AutoFill extensions (which is why Bitwarden lowered its official Argon2id default from `64 MiB / 3` to `32 MiB / 6`). Pushing memory above `64 MiB` triggers iOS AutoFill warnings and risks mobile unlock crashes.
- **Use Biometric Unlock on Mobile:** Enabling biometrics lets mobile apps and AutoFill extensions unlock without repeatedly running heavy KDF derivations.
- **Prioritize Master Password Entropy:** A strong, randomly generated passphrase (4+ random words) provides vastly more protection than pushing KDF parameters beyond `64 MiB`.
- **KDF change vs. key rotation:** Changing KDF re-wraps your vault's encryption key with stronger derivation without rotating the underlying symmetric key itself. Only run **encryption key rotation** if an unlocked device/session or the key itself was compromised *(never as routine maintenance — it re-encrypts the entire vault and invalidates older Account-restricted JSON backups)*.
- **Test across all devices immediately:** After updating KDF settings, log back in on desktop, browser extension, and phone to verify smooth unlock times before walking away.
