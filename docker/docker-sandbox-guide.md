# Docker Sandboxes (`sbx`) + Antigravity IDE / VS Code Guide

**Last Reviewed:** 2026-12-06

A practical guide to setting up an isolated local Linux microVM sandbox on Windows using **Docker Sandboxes (`sbx`)**, **Antigravity IDE / VS Code (Remote-SSH)**, and a repository-scoped GitHub token.

> [!NOTE]
> Replace the placeholders (`<your-github-user>`, `C:\path\to\agent-sandbox`, `/c/path/to/agent-sandbox`, `<Your Name>`, and `<your-email>`) with your own values. **Requires Windows with Hyper-V / Virtual Machine Platform enabled.**

---

## 1. How This Setup Works

```mermaid
flowchart LR
    subgraph Host["Windows Host"]
        IDE["Antigravity IDE / VS Code<br/>(Remote-SSH: agy-sandbox.sbx)"]
        Folder["C:/path/to/agent-sandbox"]
        Proxy["sbx Daemon + Proxy<br/>(Global GitHub Secret & Policies)"]
    end

    subgraph VM["Hyper-V Linux MicroVM (agy-sandbox)"]
        Linux["Linux Kernel + Agent CLI / Shell"]
        Docker["Private Docker Engine"]
        Mount["/c/path/to/agent-sandbox"]
    end

    GitHub["GitHub (&lt;your-github-user&gt;/agent-sandbox)"]

    IDE -- "SSH over local named pipe" --> Linux
    Folder <--> Mount
    Linux --> Docker
    Linux -- "Filtered egress + injected token" --> Proxy --> GitHub
```

### Example Configuration

- **Sandbox name:** `agy-sandbox` (kit: `sbx/antigravity:latest`, or `shell` for a plain bash microVM)
- **SSH host:** `agy-sandbox.sbx` (configured via `sbx setup ssh`)
- **Windows folder:** `C:\path\to\agent-sandbox` _(use a path without spaces)_
- **Path inside microVM:** `/c/path/to/agent-sandbox`
- **GitHub repository:** `<your-github-user>/agent-sandbox` (Private, MIT License) — **use HTTPS** (`https://github.com/<your-github-user>/agent-sandbox.git`), not SSH (`git@github.com:...`), so `sbx`'s proxy can inject your GitHub token automatically.
- **Stored secret:** `github` (global, mapped to a GitHub fine-grained PAT scoped strictly to `<your-github-user>/agent-sandbox`)
- **Docker `sbx` auth:** Docker account via `sbx login` _(required for `sbx` daemon & `*.sbx` SSH)_
- **Antigravity auth:** Google OAuth _(separate from `sbx login`; no stored `google` API key to rotate unless you later switch to `sbx secret set google`)_

---

## 2. First-Time Setup (Windows PowerShell)

1. Create a dedicated private GitHub repository (e.g., `agent-sandbox`, with a README).
2. Create a **Fine-grained Personal Access Token** on GitHub (**Settings → Developer settings → Personal access tokens → Fine-grained tokens**):
   - **Repository access:** Only select repositories → `agent-sandbox`
   - **Repository permissions:**
     - **Contents:** Read and write
     - **Metadata:** Read-only _(auto-selected)_
     - **Pull requests / Issues:** Read and write _(optional)_
     - **Workflows:** Read and write _(optional — omit unless strictly needed; granting `Workflows` lets compromised sandbox code push `.github/workflows/*.yml` to execute on GitHub Actions runners, so never store sensitive Actions secrets in the sandbox repo)_
3. Run the bootstrap commands in **PowerShell** (on a Windows machine with Hyper-V / Virtual Machine Platform enabled):

```powershell
# Run in PowerShell (uses $ws variable syntax)
winget install Docker.sbx
sbx login
sbx diagnose
sbx secret set github     # paste your fine-grained PAT (characters stay hidden)
sbx setup ssh
mkdir C:\path\to\agent-sandbox
sbx run -d --name agy-sandbox sbx/antigravity:latest C:\path\to\agent-sandbox

# Clone inside the VM (uses sbx's proxy token & avoids host git hooks), then set repo-local git settings
$ws = "/c/path/to/agent-sandbox"
sbx exec -w $ws agy-sandbox git clone https://github.com/<your-github-user>/agent-sandbox.git .
sbx exec -w $ws agy-sandbox git config --local user.name "<Your Name>"
sbx exec -w $ws agy-sandbox git config --local user.email "<your-email>"
sbx exec -w $ws agy-sandbox git config --local core.autocrlf input   # avoids Windows CRLF / Linux LF line-ending issues
```

4. Connect from **Antigravity IDE** or **VS Code** via **Remote-SSH → `agy-sandbox.sbx`** (see **Section 7**), then open `/c/path/to/agent-sandbox`.

_(Because git identity is stored in `.git/config` inside your mounted Windows folder, it persists across future `sbx rm` rebuilds. Optionally add `* text=auto eol=lf` in a `.gitattributes` file to enforce LF line endings across both Windows and Linux tools.)_

---

## 3. Everyday Workflow

### Starting a Session (One Click)

1. Open **Antigravity IDE** (or **VS Code**).
2. Go to **File → Open Recent → `agent-sandbox [SSH: agy-sandbox.sbx]`**.
   - Connecting over SSH **automatically wakes up `agy-sandbox`** if it was stopped — no `cmd` needed!
3. Check the **bottom-left corner** of the IDE window:
   - **`SSH: agy-sandbox.sbx`** = you are **inside the isolated Linux microVM**.
   - No SSH badge = you are on your Windows host.
4. Leave the automatically opened `sbx.exe` `cmd` window **minimized** (it's the SSH bridge; closing it drops the SSH connection).

### Ending a Session (Free RAM & CPU)

1. **Close the `SSH: agy-sandbox.sbx` IDE window first** _(important — otherwise Remote-SSH will immediately auto-reconnect and wake the sandbox back up!)_.
2. In Windows `cmd` or PowerShell, stop the microVM:
   ```powershell
   sbx stop agy-sandbox
   ```
3. Verify it's stopped:
   ```powershell
   sbx ls
   ```

---

## 4. Isolation Rules (What's Protected vs. What's Not)

- **Protected inside `SSH: agy-sandbox.sbx` (or `sbx run`):**
  - Every shell command, `apt`/`pip`/`npm` install, build script, and `docker` container runs strictly inside the Linux microVM.
  - The microVM **cannot** see your Windows Desktop, Documents, other repos, SSH keys, or system files — only the single mounted `agent-sandbox` folder.
  - Your GitHub PAT is stored on the host and injected by `sbx`'s proxy; raw secrets never sit inside the microVM filesystem.
- **Not isolated on Windows:**
  - Opening `C:\path\to\agent-sandbox` _locally_ in Antigravity IDE / VS Code (without `SSH: agy-sandbox.sbx`) executes commands on your Windows host like any normal folder.
  - Viewing or editing markdown/code files in a plain text editor is fine, **but never run untrusted executables/scripts, run host `git` commands (tampered `.git/hooks` or `.git/config` directives such as `core.fsmonitor` / `core.sshCommand`), or open untrusted Mode 1 folders locally in VS Code/Antigravity (tampered `.vscode/tasks.json`, `.vscode/settings.json`, `.agents/` rules) or Obsidian (malicious `.obsidian/plugins/`)** — always interact inside the microVM.
  - In **Mode 1 (Direct Mount)**, the sandbox has full read/write/delete access to `agent-sandbox` itself; for truly untrusted code that might `rm -rf` its workspace or tamper with `.git`, use **Mode 2 (`--clone`)** or **Mode 3 (No Host Mount)** instead.

---

## 5. The 3 Workspace Mount Modes

You can run multiple sandboxes side-by-side or recreate a sandbox with a different mode anytime.

| Mode                              | Folder / Sandbox Name                     | How It Works                                                                                                     | Command                                                                                               |
| :-------------------------------- | :---------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **1. Direct Mount** _(Default)_   | `agent-sandbox` / `agy-sandbox`           | Dedicated Windows folder live-shared with the microVM. Easiest for IDE review.                                   | `sbx run -d --name agy-sandbox sbx/antigravity:latest C:\path\to\agent-sandbox`                       |
| **2. Isolated Clone (`--clone`)** | `agent-sandbox-clone`                     | Windows repo mounted read-only; sandbox edits a private copy. Pull commits back with `git fetch sandbox-<name>`. | `sbx run -d --name agent-sandbox-clone --clone sbx/antigravity:latest C:\path\to\agent-sandbox-clone` |
| **3. No Host Mount**              | `agent-sandbox-isolated` _(no PC folder)_ | Zero Windows files mounted. Clone repo inside the VM and sync only via `git push` or `sbx cp`.                   | `sbx run -d --name agent-sandbox-isolated sbx/antigravity:latest`                                     |

_(Swap `sbx/antigravity:latest` for `shell` if you want a plain Linux bash microVM without the Antigravity CLI pre-installed.)_

---

## 6. Essential `sbx` Command Reference (Run on Windows Host)

> Always run `sbx ...` commands in a **Windows `cmd` / PowerShell** window, never inside the sandbox itself.

### Sandbox Lifecycle

```powershell
# List all sandboxes and their status
sbx ls

# Open the interactive TUI dashboard
sbx

# Start an existing sandbox in the background (detached)
sbx run -d --name agy-sandbox

# Attach directly to the Antigravity CLI inside the microVM (press Ctrl+\ to detach)
sbx run --name agy-sandbox

# Run a single command inside a running sandbox from Windows
sbx exec agy-sandbox docker ps

# Stop a sandbox (keeps Linux packages & internal VM state)
sbx stop agy-sandbox

# Delete a sandbox microVM for a clean slate
# (Wipes VM-only state like apt/pip packages & internal Docker images;
#  NEVER deletes your Windows folder files or saved secrets)
sbx rm agy-sandbox
```

### Inspecting What's Installed & Disk Usage (Docker Desktop Equivalents)

```powershell
# Disk usage summary, or `-v` to list every cached image, sandbox, and volume
sbx df
sbx df -v

# List saved template snapshots
sbx template ls

# Remove all stopped sandboxes
sbx prune

# Inspect Docker containers & images running *inside* agy-sandbox
sbx exec agy-sandbox docker ps -a
sbx exec agy-sandbox docker images

# Check Windows apps installed on your host via winget (e.g., Docker.sbx)
winget list docker
winget upgrade
```

### SSH, File Copy, Ports, Secrets & Policies

```powershell
# Connect directly via terminal SSH
ssh agy-sandbox.sbx

# Reconfigure or remove *.sbx SSH integration
sbx setup ssh
sbx setup ssh remove

# Copy files between Windows and a sandbox (sandbox paths must be absolute)
# Note: files copied from Windows are owned by root inside Linux (fix with: sudo chown -R agent:agent <path>)
sbx cp .\config.json agy-sandbox:/home/agent/
sbx cp agy-sandbox:/home/agent/output.log .\

# Forward a sandbox port to Windows localhost (see Section 10A for full web preview workflow)
sbx port publish agy-sandbox 3000:3000

# List or update stored secrets (`-f` overwrites an existing secret)
sbx secret ls
sbx secret set github -f
sbx secret set google              # optional: Gemini API key instead of OAuth

# View sandbox network policies (see Section 10B for allow/deny/reset rules)
sbx policy ls

# Health check if anything acts up
sbx diagnose
```

---

## 7. Connecting a Fresh IDE Window (Antigravity IDE / VS Code)

If **`agent-sandbox [SSH: agy-sandbox.sbx]`** isn't in **File → Open Recent**:

1. Install the **Remote - SSH** extension (if not already installed).
2. Press **`Ctrl+Shift+P`**.
3. Pick **`Remote-SSH: Connect to SSH Host...`** _(new window)_ or **`Connect to SSH Host in Current Window...`**.
4. Type **`agy-sandbox.sbx`** and press **Enter** _(choose **Linux** if asked)_.
5. Click **File → Open Folder...**, replace `/home/agent/` with:
   ```text
   /c/path/to/agent-sandbox
   ```
   and press **Enter**.

---

## 8. Renewing Your GitHub Token (When It Expires)

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens**.
2. Regenerate or create a new token scoped to **Only select repositories → `agent-sandbox`** with the same minimal permissions from **Section 2**.
3. Copy the token and overwrite it in Windows `cmd` / PowerShell _(characters stay hidden when pasting)_:
   ```powershell
   sbx secret set github -f
   ```
4. Make sure any repo remote inside the sandbox uses **HTTPS** (`https://github.com/<your-github-user>/agent-sandbox.git`) rather than `git@github.com:...` so `sbx`'s proxy injects the token seamlessly.

---

## 9. Updating Your Sandbox (Months From Now)

Run these in order from Windows `cmd` / PowerShell:

```powershell
# 1. Update the sbx CLI & restart its daemon
winget upgrade Docker.sbx
sbx daemon restart
sbx diagnose

# 2. Refresh the sandbox microVM image (close your SSH IDE window first!)
#    Note: sbx rm never deletes your Windows folder files or saved secrets.
sbx rm agy-sandbox
sbx run -d --pull always --name agy-sandbox sbx/antigravity:latest C:\path\to\agent-sandbox

# 3. Refresh SSH config if needed (safe/idempotent to re-run anytime)
sbx setup ssh
```

_(If you use Antigravity CLI inside the VM via Google OAuth, re-authenticate once after `sbx rm` since OAuth state lives inside the VM's home directory. If your fine-grained GitHub PAT also expired, see **Section 8** above and run `sbx secret set github -f`.)_

---

## 10. Optional Features (When You Need Them)

### A. Preview a Web App Built Inside the Sandbox

1. Start your dev server inside the sandbox bound to `0.0.0.0` (e.g., `npm run dev -- --host 0.0.0.0` or `python3 -m http.server 3000 --bind 0.0.0.0`).
2. Publish the port from Windows `cmd` / PowerShell (`HOST_PORT:SANDBOX_PORT`, loopback `127.0.0.1` only):
   ```powershell
   sbx port publish agy-sandbox 3000:3000
   ```
3. Open `http://localhost:3000` in your Windows browser *(security tip: for untrusted sandbox web apps, use an **Incognito / separate browser profile** or distinct loopback host like `http://127.0.0.2:3000` — browsers share cookies across ports on `localhost`, which could touch other local web apps you run on `:5000` / `:8082`)*.
4. Check or remove mappings anytime:
   ```powershell
   sbx port ls agy-sandbox
   sbx port unpublish agy-sandbox 3000:3000
   ```

### B. Tighten the Sandbox Internet Firewall (`sbx policy`)

- **Inspect current rules & blocked/allowed traffic:**
  ```powershell
  sbx policy ls
  sbx policy inspect local-policy
  sbx policy log
  ```
- **Block or allow a specific host** _(add `--sandbox agy-sandbox` to scope to one sandbox only; deny always overrides allow)_:
  ```powershell
  sbx policy deny network example.com:443
  sbx policy allow network api.example.com:443
  sbx policy rm network --id <RULE_ID>
  ```
- **Switch global preset** (`balanced`, `deny-all`, or `allow-all`):
  ```powershell
  sbx policy reset
  sbx policy init deny-all               # blocks everything — re-allow GitHub & AI endpoints below
  sbx policy allow network github.com:443
  sbx policy allow network api.github.com:443
  # Check `sbx policy log` for any blocked Antigravity/Google endpoints you need to allow
  # Or restore the recommended dev default anytime:
  # sbx policy reset; sbx policy init balanced
  ```

### C. Working With Extra Sandbox Modes Side-by-Side

Use the `sbx run -d ...` commands from **Section 5** to spin up extra modes alongside `agy-sandbox`:

- **Clone mode (`--clone`):** First clone `<your-github-user>/agent-sandbox` to `C:\path\to\agent-sandbox-clone` on Windows, then start `agent-sandbox-clone` (Section 5) and connect via Remote-SSH → `agent-sandbox-clone.sbx`. Pull approved commits back into Windows with `git fetch sandbox-agent-sandbox-clone`.
- **Completely isolated mode:** Start `agent-sandbox-isolated` (Section 5), connect via Remote-SSH → `agent-sandbox-isolated.sbx`, clone `https://github.com/<your-github-user>/agent-sandbox.git` inside the VM, and sync only via `git push` or `sbx cp`.
- **Cleanup when done:** Close the SSH IDE window, then run `sbx rm <sandbox-name>`.

---

## 11. Quick Troubleshooting

- **Sandbox fails to start or won't boot at all:**
  Run `sbx daemon status` and `sbx diagnose` in Windows `cmd` / PowerShell to check daemon health and verify Hyper-V / Virtual Machine Platform virtualization is enabled (and that your Windows user has Hyper-V access / is in the `Hyper-V Administrators` group on a fresh PC). If the daemon is stuck, run `sbx daemon restart`.
- **`sbx stop agy-sandbox` finishes, but `sbx ls` still shows `● running`:**
  An `SSH: agy-sandbox.sbx` IDE window is still open and auto-reconnected. Close the IDE window first, then run `sbx stop agy-sandbox`.
- **`agy-sandbox.sbx` isn't recognized in PowerShell:**
  Use `ssh agy-sandbox.sbx` in PowerShell, or enter `agy-sandbox.sbx` inside the IDE's **Remote-SSH: Connect to Host** palette.
- **Windows Firewall prompts for `Antigravity` / `sbx.exe`:**
  Keep **`Private` checked** and **`Public` unchecked** in _Allow an app through Windows Firewall_. Outbound traffic and local `sbx` SSH work even when your hotspot/Wi-Fi is marked Public.
- **Verify you're really inside the sandbox:**
  Run `uname -a && pwd && docker --version` inside the IDE terminal — it should show **Linux**, `/c/path/to/agent-sandbox`, and the sandbox's Docker version.
