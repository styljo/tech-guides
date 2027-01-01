# Git SSH Commit Signing Guide (Windows, Linux & GitHub)

**Last Reviewed:** 2027-01-01

A quick, zero-GPG guide for signing Git commits (**Git 2.34+**) on **Windows 11** and **Linux** using native **OpenSSH** so every commit you push gets GitHub's green **`Verified`** badge.

---

## 1. Why Use SSH Commit Signing?

- **Prevents impersonation:** Without signing, anyone can set `git config user.email` to your email and create commits showing your GitHub avatar.
- **Digital wax seal:** Your **private key** (`id_ed25519_signing`) stays strictly on your PC and stamps every `git commit` automatically; your **public key** (`id_ed25519_signing.pub`) sits on GitHub so GitHub can verify the signature and display **`Verified`**.
- **Scoped safely:** When uploaded to GitHub with **Key type = `Signing Key`** *(not `Authentication Key`)*, this key **cannot** log into GitHub or push/pull repositories — it can only prove commit authorship.

---

## 2. What to Save in Your Password Manager (and What Not to Sync)

| Item | Where to Save | Why |
| :--- | :--- | :--- |
| **SSH key passphrase** | **Password manager (e.g., Bitwarden)** | Protects your private key file on disk if ever copied; Windows `ssh-agent` caches it across reboots (`ssh-add` once), while Linux desktop keyrings / `ssh-agent` cache it per login session. |
| **Private key (`~/.ssh/id_ed25519_signing`)** | **Nowhere in cloud / encrypted vaults (keep local-only!)** | Best practice is **1 unique signing key per PC**. Never sync or back up private signing keys across machines. |
| **Public key (`~/.ssh/id_ed25519_signing.pub`)** | **GitHub → Settings → SSH and GPG keys → Signing keys** | Public verification half — stays on GitHub permanently so old commits remain **`Verified`** even after you format your PC. |

---

## 3. Fresh Setup (4 Steps)

### Step 1 — Enable `ssh-agent`

**Windows *(Run Once in Admin PowerShell)*:**
```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

**Linux *(Bash)*:**
Most Linux desktops already start an `ssh-agent` / keyring (`GNOME Keyring`, `KWallet`) that persists for your login session — check with `echo "$SSH_AUTH_SOCK"`. If empty (e.g., headless or minimal session), start one for the current shell *(note: `eval` is shell-local; for persistence across shells, use a desktop keyring or `systemd --user` `ssh-agent` + `AddKeysToAgent yes` in `~/.ssh/config`)*:
```bash
eval "$(ssh-agent -s)"
```

### Step 2 — Generate Signing Key & Load Into `ssh-agent`
Choose a strong passphrase and save it in **Bitwarden** *(replace the `-C` comment with your GitHub `noreply` email)*:

**Windows *(Normal PowerShell)*:**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -C "<your-id>+<username>@users.noreply.github.com" -f "$env:USERPROFILE\.ssh\id_ed25519_signing"
ssh-add "$env:USERPROFILE\.ssh\id_ed25519_signing"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_signing.pub" | Set-Clipboard
```

**Linux *(Bash)*:**
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "<your-id>+<username>@users.noreply.github.com" -f ~/.ssh/id_ed25519_signing
chmod 600 ~/.ssh/id_ed25519_signing
ssh-add ~/.ssh/id_ed25519_signing
cat ~/.ssh/id_ed25519_signing.pub   # copy the single-line output
```

### Step 3 — Upload the `.pub` Key to GitHub
1. Open **[https://github.com/settings/ssh/new](https://github.com/settings/ssh/new)**.
2. **Title:** `Windows PC - Git Signing Key (YYYY)` *(or `Linux PC - Git Signing Key (YYYY)`)*
3. **Key type:** Switch dropdown from `Authentication Key` to **`Signing Key`**.
4. **Key:** Paste (`Ctrl+V` — the single-line `ssh-ed25519 ...` string) and click **Add SSH key**.

### Step 4 — Configure Git Globally

**Windows *(Normal PowerShell)*:**
```powershell
# Confirm Git user.email matches a verified (or noreply) email on your GitHub account — otherwise signed commits show Unverified
git config --global user.name
git config --global user.email

git config --global gpg.format ssh
git config --global gpg.ssh.program "C:/Windows/System32/OpenSSH/ssh-keygen.exe"
git config --global user.signingkey '~/.ssh/id_ed25519_signing.pub'
git config --global commit.gpgsign true
# Optional: also sign annotated release tags
# git config --global tag.gpgsign true
```
*(Important on Windows: pointing `gpg.ssh.program` to Windows' built-in `C:/Windows/System32/OpenSSH/ssh-keygen.exe` ensures Git talks to the Windows `ssh-agent` service cleanly instead of Git for Windows' bundled `usr/bin/ssh-keygen.exe`.)*

**Linux *(Bash)*:**
Same settings, **without** `gpg.ssh.program` (Git uses the system `ssh-keygen` automatically):
```bash
git config --global user.name
git config --global user.email

git config --global gpg.format ssh
git config --global user.signingkey '~/.ssh/id_ed25519_signing.pub'
git config --global commit.gpgsign true
# Optional: also sign annotated release tags
# git config --global tag.gpgsign true
```

---

## 4. Add or Change Your Key Passphrase Later (Zero GitHub Changes)

If you initially left the passphrase empty (or want to rotate it), you can add/change it in place without regenerating the key or touching GitHub:

**Windows *(PowerShell)*:**
```powershell
# 1. Set or change passphrase on the existing private key (press Enter for old passphrase if empty)
ssh-keygen -p -f "$env:USERPROFILE\.ssh\id_ed25519_signing"

# 2. Reload into Windows ssh-agent (remove only this key's old cached copy, then re-add with new passphrase)
ssh-add -d "$env:USERPROFILE\.ssh\id_ed25519_signing.pub"
ssh-add "$env:USERPROFILE\.ssh\id_ed25519_signing"
```

**Linux *(Bash)*:**
```bash
ssh-keygen -p -f ~/.ssh/id_ed25519_signing
ssh-add -d ~/.ssh/id_ed25519_signing.pub
ssh-add ~/.ssh/id_ed25519_signing
```
Save the new passphrase in **Bitwarden**.

---

## 5. Verification & Post-Format / New-PC Recovery

- **Verify a commit is signed locally:**

  **Windows *(PowerShell)*:**
  ```powershell
  git log -1 --format="%h | %an <%ae> | %s"
  git cat-file -p HEAD | Select-String -Pattern "BEGIN SSH SIGNATURE"
  ```

  **Linux *(Bash)*:**
  ```bash
  git log -1 --format="%h | %an <%ae> | %s"
  git cat-file -p HEAD | grep "BEGIN SSH SIGNATURE"
  ```
  *(Note: `git cat-file` only checks that a signature header is **present**, not cryptographically valid locally — GitHub validates it on push, or configure `gpg.ssh.allowedSignersFile` if you want local `git log --show-signature` verification.)*
- **Quick troubleshooting (`error: gpg failed to sign the data`):** Run `ssh-add -l` to confirm your signing key is loaded into `ssh-agent` (on Windows, verify `Get-Service ssh-agent` is `Running` and `gpg.ssh.program` points to `C:/Windows/System32/OpenSSH/ssh-keygen.exe`; if commits push as `Unverified`, check `git config user.email` matches your GitHub email).
- **After an OS format or on a new PC:**
  1. Do **not** restore an old private key — just run **Section 3** to create a fresh key (e.g., `Windows PC - Git Signing Key (2027)` or `Linux PC - Git Signing Key (2027)`) and add its `.pub` to GitHub.
  2. **Leave the old `.pub` key listed on GitHub** so all your previous commits keep their green **`Verified`** badge.
  3. **Only delete an old `.pub` key from GitHub** if that PC was lost, stolen, or compromised *(note: deleting a signing key immediately marks all past commits signed by it as `Unverified`, which is expected since a compromised key could backdate commits)*.
- **Vigilant mode (optional):** Under **GitHub → Settings → SSH and GPG keys**, leave *Flag unsigned commits as unverified* **OFF** if you don't want older pre-signing commits highlighted in orange; new signed commits still display the green **`Verified`** badge automatically.
