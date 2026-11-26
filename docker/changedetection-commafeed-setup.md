# Setup Guide: Changedetection.io + CommaFeed on Docker

This stack runs **Changedetection.io** (with **sockpuppetbrowser / Playwright Chrome** for JavaScript-heavy sites) and **CommaFeed** (with an embedded H2 database) together using `compose.yaml`, using **Docker named volumes** and **LAN-accessible ports**.

---

## 1. Prerequisites & `compose.yaml`

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose (`docker compose`) installed and running.

Create a dedicated project folder (e.g., `rss-watcher/`) and save the following as `compose.yaml`:

```yaml
services:
  changedetection:
    image: ghcr.io/dgtlmoon/changedetection.io:latest
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - changedetection-data:/datastore
    environment:
      - PLAYWRIGHT_DRIVER_URL=ws://playwright-chrome:3000
      - HIDE_REFERER=true
      # Uncomment for clickable LAN links in RSS items:
      # - BASE_URL=http://<your-pc-lan-ip>:5000
    depends_on:
      - playwright-chrome

  playwright-chrome:
    image: dgtlmoon/sockpuppetbrowser:latest
    restart: unless-stopped
    cap_add:
      - SYS_ADMIN
    shm_size: 2gb

  commafeed:
    image: athou/commafeed:latest-h2
    restart: unless-stopped
    ports:
      - "8082:8082"
    volumes:
      - commafeed-data:/commafeed/data
    environment:
      - COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false
    deploy:
      resources:
        limits:
          memory: 256M # raise to 512M if you subscribe to hundreds of feeds

volumes:
  changedetection-data:
  commafeed-data:
```

---

## 2. Start the Stack

Open a terminal in the folder containing `compose.yaml` and run:

```bash
docker compose up -d
```

Once the images finish pulling and the containers start, open the web UIs:

| Service                | Local URL               | LAN URL                    | Default Login                           |
| ---------------------- | ----------------------- | -------------------------- | --------------------------------------- |
| **Changedetection.io** | `http://localhost:5000` | `http://<your-pc-ip>:5000` | None _(set a password in Settings)_     |
| **CommaFeed**          | `http://localhost:8082` | `http://<your-pc-ip>:8082` | `admin` / `admin` _(change right away)_ |

> **Security tip:** Because ports `5000` and `8082` are exposed to your local network (`0.0.0.0`), change CommaFeed's default `admin` password on first login and consider enabling password protection in Changedetection.io's **Settings**.

---

## 3. Watch a Page and Connect It to CommaFeed

1. Open **Changedetection.io** at `http://localhost:5000`.
2. Paste the URL you want to monitor into the top box and click **Watch**.
3. Click **Edit** next to the new watch to fine-tune it (optional):
   - **Visual Filter Selector tab:** Click the specific block you want to track so ads, timestamps, or footers don't trigger false alerts.
   - **Request tab:** Switch the fetcher to **Playwright Chromium** if the site requires JavaScript rendering or blocks standard requests.
4. Copy the RSS link from the **RSS** icon at the top of the Changedetection dashboard (for all watches) or from an individual watch's RSS link.
5. Open **CommaFeed** at `http://localhost:8082`, click **Subscribe**, and paste the RSS URL — **replacing `localhost` with `changedetection`**:
   - Copied URL: `http://localhost:5000/rss?...`
   - URL to enter in CommaFeed: `http://changedetection:5000/rss?...`
   - _Tip:_ CommaFeed polls feeds periodically (typically every 5–15 minutes); click the **refresh** icon in CommaFeed to test your first watch immediately.

> **Why `changedetection` instead of `localhost`?**  
> Inside Docker, `localhost` inside the CommaFeed container refers to CommaFeed itself. Using the Compose service name (`changedetection`) routes requests directly over Docker's internal network.
>
> **Checking CommaFeed from your phone or another LAN device?**  
> Uncomment `BASE_URL=http://<your-pc-lan-ip>:5000` in `compose.yaml` (and restart with `docker compose up -d`) so links inside RSS items open your PC's LAN IP instead of `localhost`.

---

## 4. How the Configuration Works

- **Named Volumes (`changedetection-data`, `commafeed-data`):** Managed by Docker inside its Linux virtual disk (WSL2 on Windows). Faster I/O than Windows bind mounts and no host file-permission issues.
- **Browser Engine (`dgtlmoon/sockpuppetbrowser:latest`):** Official Chromium companion built by the Changedetection.io author for `ws://playwright-chrome:3000`, with stealth patches included.
- **`cap_add: - SYS_ADMIN`:** Allows Chromium's internal process sandbox to work cleanly inside Docker.
- **`shm_size: 2gb`:** Raises `/dev/shm` from Docker's 64 MB default to a 2 GB ceiling to prevent `"Aw, Snap!"` tab crashes on heavy pages. Memory is only allocated on demand, not reserved upfront.
- **`HIDE_REFERER=true`:** Strips the `Referer` header on outgoing requests.
- **`COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false`:** Disables CommaFeed's default SSRF block on private/local addresses so it can fetch RSS feeds from `http://changedetection:5000`. Keep this stack private to your trusted local network.

---

## 5. Backups & Named Volumes

Data persists across container restarts and updates in two Docker named volumes (`changedetection-data` and `commafeed-data`). Note that `docker compose down` keeps volumes intact, while **`docker compose down -v` deletes them permanently**.

To inspect the exact volume names created by Compose:

```bash
docker volume ls
```

To back up your named volumes into `.tar.gz` archives in your current folder, run in **PowerShell** _(replace `rss-watcher` with the exact volume prefix shown by `docker volume ls` — Docker Compose prefixes volumes with your project/folder name, and passing the wrong prefix will silently back up an empty volume!)_:

```powershell
# Run in PowerShell (in cmd.exe replace ${PWD} with %cd%; in bash use $(pwd))
$prefix = "rss-watcher"   # verify exact prefix via `docker volume ls`

# Stop containers first for a clean backup
docker compose down

# Back up Changedetection.io
docker run --rm -v "${prefix}_changedetection-data:/data" -v "${PWD}:/backup" alpine tar czf /backup/changedetection-backup.tar.gz -C /data .

# Back up CommaFeed
docker run --rm -v "${prefix}_commafeed-data:/data" -v "${PWD}:/backup" alpine tar czf /backup/commafeed-backup.tar.gz -C /data .

# Start containers back up
docker compose up -d
```

To **restore** from those archives later (PowerShell, with containers stopped):

```powershell
$prefix = "rss-watcher"
docker compose down

docker run --rm -v "${prefix}_changedetection-data:/data" -v "${PWD}:/backup" alpine sh -c 'find /data -mindepth 1 -delete && tar xzf /backup/changedetection-backup.tar.gz -C /data'
docker run --rm -v "${prefix}_commafeed-data:/data" -v "${PWD}:/backup" alpine sh -c 'find /data -mindepth 1 -delete && tar xzf /backup/commafeed-backup.tar.gz -C /data'

docker compose up -d
```

---

## 6. Common Management Commands

```bash
# Check container status
docker compose ps

# View live logs (all services or one service)
docker compose logs -f
docker compose logs -f commafeed

# Stop and remove containers (keeps your named volumes safe)
docker compose down

# Update all images to the latest versions
docker compose pull && docker compose up -d
```

---

## 7. Optional Tweaks

### Restrict access to this computer only

Because `COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false` disables CommaFeed's SSRF protection for local/private IPs, **never expose this stack to untrusted networks or the public internet** (use a private VPN like Tailscale or a locked-down reverse proxy if you need remote access). To restrict dashboards to this computer only, change the `ports:` entries in `compose.yaml` to:

- `"127.0.0.1:5000:5000"`
- `"127.0.0.1:8082:8082"`

### Lower RAM usage (without Playwright Chrome)

- **Changedetection.io alone:** ~100–150 MB RAM
- **With `playwright-chrome`:** ~400–800 MB RAM while rendering pages
- **CommaFeed (H2):** capped at 256 MB RAM in `compose.yaml` _(raise to `512M` if you track hundreds of feeds)_

If you only watch static HTML sites and want to save RAM, remove the `playwright-chrome` service, the `depends_on: - playwright-chrome` block, and the `PLAYWRIGHT_DRIVER_URL` line from `changedetection`.
