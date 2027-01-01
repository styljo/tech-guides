# Docker Compose `.yaml` Basics — A Guide for Dummies

**Last Reviewed:** 2026-12-06  
**Related:** [Docker Volume Backup & Automation](docker-volume-backup-guide.md) · [Docker Sandboxes (`sbx`)](docker-sandbox-guide.md)

A plain-English cheat sheet for writing your own `compose.yaml` files from scratch, understanding how **volumes** work, and knowing the exact workflow from blank file to running app.

---

## 1. What Is `compose.yaml`?

Think of a `compose.yaml` file as a **recipe card** for Docker.

Instead of typing long, complicated `docker run ...` commands every time, you write down:

- **Which apps** you want to run
- **Which ports** to open so you can visit them in your browser
- **Where to save their data** so nothing gets lost (volumes)
- **Any settings** they need (environment variables)

Then you run **one command** (`docker compose up -d`), and Docker builds and starts everything automatically.

> `.yml` and `.yaml` are 100% identical — Docker reads both. Standard filenames are `compose.yaml` (modern default) or `docker-compose.yaml` (legacy).

---

## 2. YAML Syntax Rules (Read This First!)

YAML is strict about spacing. Follow these 5 rules and you'll avoid 90% of errors:

1. **Use spaces, NEVER the Tab key.** Always indent with **2 spaces** per level.
2. **Key-value pairs need a space after the colon:**
   - Correct: `image: nginx`
   - Broken: `image:nginx`
3. **Lists start with a dash and a space (`- `):**
   ```yaml
   ports:
     - "8080:80"
   ```
4. **Comments start with `#`:** Docker ignores anything after `#`.
5. **Quote ports and special values:** Always wrap ports in quotes like `"8080:80"` so YAML doesn't misread them as numbers/times.

---

## 3. Anatomy of a Basic `compose.yaml`

Here is a minimal, generic template with every piece explained:

```yaml
services: # 1. List of apps (containers) you want to run
  my-app: # 2. Service name (you invent this — lowercase, no spaces)
    image: author/app:latest # 3. App to download from Docker Hub / GitHub
    container_name: my-app # 4. Friendly name shown in `docker ps`
    ports: # 5. Open a "door" from your PC to the container (127.0.0.1 = this PC only)
      - "127.0.0.1:8080:80" #    "127.0.0.1:YOUR_PC_PORT:APP_INSIDE_PORT"
    volumes: # 6. Permanent storage so data survives updates
      - app-data:/data #    "WHERE_YOU_SAVE_IT:WHERE_THE_APP_LOOKS"
    environment: # 7. App settings / config knobs
      - TZ=UTC #    e.g. America/New_York, Europe/London, UTC
    restart: unless-stopped # 8. Auto-start on reboot unless you manually stop it

volumes: # 9. Required ONLY if you use Named Volumes (see below)
  app-data:
```

### Quick breakdown of the tricky parts:

- **`ports: - "HOST:CONTAINER"`**
  - **Left number (`8080`):** The port you type in your browser (`http://localhost:8080`). You can change this freely if another app is already using `8080`.
  - **Right number (`80`):** The port the app listens on _inside_ the container. **Do not change this** unless the app's documentation tells you to.
  - **Local-only vs. LAN:**
    - `"8080:80"` -> Accessible from your PC **and** any device on your Wi-Fi/LAN (`http://<your-pc-ip>:8080`).
    - `"127.0.0.1:8080:80"` -> Accessible **only** from your own PC (`http://localhost:8080`).
- **`depends_on:`**
  - Lists services that must start _before_ the service declaring it (e.g., putting `depends_on: [db]` under `web` tells Docker to start `db` before `web`).
  - _Caveat:_ By default, `depends_on` only waits for the dependency container to **start**, not for the software inside (like Postgres) to finish booting and accept connections.
- **`restart: unless-stopped`**
  - Almost always what you want: if the app crashes or your PC reboots, Docker starts it back up automatically — unless you explicitly ran `docker compose stop` or `down`.

---

## 4. Volumes Explained for Dummies

### Why do you need volumes?

A Docker container is like a **disposable whiteboard**. If you delete, recreate, or update a container to a newer version, **everything saved inside it is wiped clean**.

A **volume** plugs a permanent storage drive into the container so your data (databases, settings, accounts) stays safe forever — even when you delete and rebuild the container.

### Reading a volume line: `LEFT:RIGHT`

```yaml
volumes:
  - LEFT:RIGHT
```

- **LEFT side (Host / Docker):** Where the files are actually stored outside the container. **You choose this.**
- **RIGHT side (Container):** The exact folder path the app writes to _inside_ the container. **Always copy this from the app's official Docker docs — don't guess or change it.**

---

### The 2 Types of Volumes

#### Type 1: Named Volumes (Docker's Managed Storage Locker)

```yaml
services:
  my-app:
    volumes:
      - my-app-data:/app/data # Just a name (no ./ or /)

volumes: # MUST also be declared at the bottom!
  my-app-data:
```

- **How it works:** Docker creates and manages a hidden folder inside its own Linux virtual disk (inside WSL2 on Windows).
- **Pros:**
  - Fastest performance on Windows + WSL2 (native Linux filesystem).
  - Zero file-permission headaches.
  - Keeps your project folder super clean.
- **Cons:**
  - You can't just double-click the files in Windows File Explorer.
  - Backups require a short Docker command (instead of copy-pasting a folder).

#### Type 2: Bind Mounts (A Normal Folder on Your Hard Drive)

```yaml
services:
  my-app:
    volumes:
      - ./my-app-data:/app/data # Any path with `/` (or `\` on Windows) — e.g. `./data`, `data/cfg`, or full path
# No bottom `volumes:` block needed!
```

- **How it works:** Docker links a real, visible folder right next to your `compose.yaml` file directly into the container.
- **Pros:**
  - Super easy to see, open, edit config files (`.json`, `.ini`), or zip up for backups.
  - No root `volumes:` section needed at the bottom.
- **Cons:**
  - Slower disk speed on Windows/WSL2 for heavy databases.
  - Can occasionally hit Linux user-permission issues.

### Which one should you pick?

| Goal                                                | Best Choice                         |
| --------------------------------------------------- | ----------------------------------- |
| Databases, dashboards, or Windows/WSL2 performance  | **Named Volume** (`app-data:/data`) |
| Easy folder backups or editing config files by hand | **Bind Mount** (`./config:/config`) |

> You can even mix both in the same file — e.g., a Named Volume for an app's database and a Bind Mount for a config file you want to edit in Notepad/VS Code!

---

## 5. How Containers Talk to Each Other (Mini-Network)

When you run `docker compose up -d`, Docker automatically puts all services in that `.yaml` file onto a **private mini-network**.

Inside that network, **do not use `localhost`** to connect Container A to Container B:

- Inside Container A, `localhost` means **Container A itself**.
- Instead, use the **service name** from your `compose.yaml` as the hostname!

**Example:**
If your YAML has two services named `commafeed` and `changedetection` (mapped as `"8085:5000"` — host port `8085`, internal port `5000`):

- From your **Windows browser**: `http://localhost:8085`
- From **inside `commafeed`**: `http://changedetection:5000`

_(Notice containers always talk to the **internal** port — the RIGHT side of `ports:` — even when you remap the host port on the left! Also note that each `compose.yaml` project gets its own isolated network, so services in two separate folders/projects can't reach each other by service name unless you configure a shared external network.)_

---

## 6. `.env` Files Explained (Secrets & Reusable Settings)

A `.env` file is a simple `KEY=VALUE` sticky note placed right next to `compose.yaml`. Docker Compose **reads it automatically** — no extra command flags needed.

### Why use a `.env` file?

- **Keep secrets out of `compose.yaml`:** Passwords, API keys, and tokens stay in `.env` (which you should never upload to GitHub or share), while `compose.yaml` stays safe to share.
- **Change repeated values in one place:** Store a port, timezone, or LAN IP once in `.env` instead of updating multiple places in `compose.yaml`.

### The 2 ways `.env` works (important difference!)

#### Option A: Fill in `${PLACEHOLDERS}` inside `compose.yaml` (Automatic)

```env
# .env
APP_PORT=8080
DB_PASSWORD=supersecret
```

```yaml
# compose.yaml
services:
  my-app:
    ports:
      - "127.0.0.1:${APP_PORT}:80"
    environment:
      - DB_PASS=${DB_PASSWORD}
```

> **Common gotcha:** Simply putting a `.env` file next to `compose.yaml` does **not** send those values into the container automatically — you must either reference them with `${...}` as above, or use `env_file:` below.

#### Option B: Load the entire `.env` file straight into a container (`env_file:`)

```yaml
services:
  my-app:
    env_file:
      - .env
```

Every `KEY=VALUE` line in `.env` is passed directly into `my-app` as an environment variable without listing them one by one under `environment:`.

### Quick `.env` rules

- No spaces around `=` (`APP_PORT=8080`, not `APP_PORT = 8080`).
- **Applying edits:** After changing `.env`, run `docker compose up -d` to recreate the container — `docker compose restart` will **not** reload updated `.env` values.
- Run `docker compose config --quiet` to validate syntax without printing secrets *(note: plain `docker compose config` prints every resolved `.env` password/token in plaintext to your terminal)*.
- If a project has no passwords or API keys, you don't need a `.env` file — keeping everything in `compose.yaml` is simpler.

---

## 7. Step-by-Step: Creating Your Own Stack From Scratch

Follow this 6-step process for any new self-hosted app:

### Step 1: Make a dedicated folder

Keep one folder per project so each `compose.yaml` stays organized:

```bash
mkdir my-new-app
cd my-new-app
```

### Step 2: Check the app's official docs for 4 things

Look up the app on Docker Hub or GitHub and note down:

1. **Image name** (e.g., `athou/commafeed:latest-h2`)
2. **Container port** (e.g., `8082`)
3. **Container data path** (e.g., `/commafeed/data`)
4. **Required environment variables** (if any, like passwords or API keys)

### Step 3: Write `compose.yaml`

Plug those 4 items into the template from Section 3.

### Step 4: Test your YAML for typos (Dry Run)

Before starting anything, ask Docker to check your syntax:

```bash
docker compose config
```

- If it prints your parsed config cleanly -> **your YAML is valid!**
- If it prints an error with a line number -> fix the spacing/typo there.

### Step 5: Start it up

```bash
docker compose up -d
```

(`-d` means **detached** — runs quietly in the background so you get your terminal back.)

### Step 6: Verify it's running

```bash
# Check if status says "Up" (not "Restarting" or "Exited")
docker compose ps

# Watch startup logs to spot any errors
docker compose logs -f
```

_(Press `Ctrl + C` to exit the live log view — this does **not** stop the containers.)_

---

## 8. Everyday Commands Cheat Sheet

> **Quick terminal navigation:** Type `cd <folder>` (press `Tab` to autocomplete names with spaces) to enter a project folder, and `cd ..` to go back up one folder.

### Inside a Project Folder (next to `compose.yaml`)

| What you want to do                                                  | Command                                       |
| -------------------------------------------------------------------- | --------------------------------------------- |
| Start in the background (normal daily use)                           | `docker compose up -d`                        |
| Start in the foreground (watch live output)                          | `docker compose up`                           |
| Check running containers in **this** folder                          | `docker compose ps`                           |
| Show all containers in **this** folder (including stopped)           | `docker compose ps -a`                        |
| View live logs for one service                                       | `docker compose logs -f <service-name>`       |
| Restart one service                                                  | `docker compose restart <service-name>`       |
| Stop & remove containers (**keeps volumes/data safe**)               | `docker compose down`                         |
| Update images to newest versions (recreates only changed containers) | `docker compose pull && docker compose up -d` |
| Validate YAML syntax without starting anything                       | `docker compose config --quiet`               |

### Global Commands (Work From Any Folder)

| What you want to do                                                                                  | Command                                   |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| List **every** active Compose project on your PC (great for spotting forgotten stacks using RAM/CPU) | `docker compose ls`                       |
| Stop a specific stack by project name without `cd`-ing into its folder                               | `docker compose -p "<project-name>" down` |
| List all Docker named volumes                                                                        | `docker volume ls`                        |
| List all Docker networks                                                                             | `docker network ls`                       |

> **DANGER WARNING:** Never add `-v` (e.g., `docker compose down -v`) unless you want to **permanently erase** all named volumes and start completely blank!

---

## 9. Top 5 Rookie Mistakes (and Quick Fixes)

1. **`yaml: line X: found character that cannot start any token`**
   - You pressed **Tab** instead of spaces. Replace tabs with 2 spaces.
2. **`undefined volume "my-data"`**
   - You used a named volume (`my-data:/data`) under a service, but forgot to add the matching `volumes:` block at the bottom of the file.
3. **`Bind for 0.0.0.0:8080 failed: port is already allocated`**
   - Another app on your PC is already using port `8080`. Change only the **left** number (e.g., `"8081:80"`).
4. **Container keeps restarting (`Restarting` in `docker compose ps`)**
   - Run `docker compose logs <service-name>` — the error message at the bottom will tell you exactly what's missing (usually an environment variable or typo).
5. **"Connection refused" when one container tries to reach another**
   - You probably used `localhost` instead of the other container's **service name** (e.g., `http://changedetection:5000`).
