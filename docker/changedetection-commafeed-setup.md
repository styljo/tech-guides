# Setup Guide: Changedetection.io + CommaFeed on Docker

**Last Reviewed:** 2026-12-06  
**Related:** [RSS-Bridge & CommaFeed Quick-Reference](../rss/rss-bridge-commafeed-guide.md) · [Docker Compose `.yaml` Basics](docker-compose-basics.md) · [Docker Volume Backup & Automation](docker-volume-backup-guide.md)

This stack runs **Changedetection.io** (with **sockpuppetbrowser / Playwright Chrome** for JavaScript-heavy sites) and **CommaFeed** (with an embedded H2 database) together using `compose.yaml`, **Docker named volumes**, and **loopback-only (`127.0.0.1`) ports by default** *(with optional LAN/VPN access in Section 7)*.

---

## 1. Prerequisites & `compose.yaml`

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose (`docker compose`) installed and running.

Create a dedicated project folder (e.g., `rss-watcher/`) and save the following as `compose.yaml`:

```yaml
name: rss-watcher

services:
  changedetection:
    image: ghcr.io/dgtlmoon/changedetection.io:latest
    container_name: changedetection
    hostname: changedetection
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - changedetection-data:/datastore
    environment:
      - PLAYWRIGHT_DRIVER_URL=ws://playwright-chrome:3000
      - HIDE_REFERER=true
      # Recommended: uncomment http://localhost:5000 (or your LAN/VPN URL if exposed) so diff links inside CommaFeed resolve in your browser
      # - BASE_URL=http://localhost:5000
    depends_on:
      - playwright-chrome
    networks:
      - feed-net
      - browser-net
    deploy:
      resources:
        limits:
          memory: 512M
    restart: unless-stopped

  playwright-chrome:
    image: dgtlmoon/sockpuppetbrowser:latest
    container_name: playwright-chrome
    hostname: playwright-chrome
    security_opt:
      - no-new-privileges:true
    # Enables Chromium's internal sandbox inside Docker; on shared/hardened Linux hosts, prefer a custom Chrome seccomp profile instead of SYS_ADMIN
    cap_add:
      - SYS_ADMIN
    shm_size: 2gb
    environment:
      - SCREEN_WIDTH=1920
      - SCREEN_HEIGHT=1024
      - SCREEN_DEPTH=16
      - MAX_CONCURRENT_CHROME_PROCESSES=5
    networks:
      - browser-net
    deploy:
      resources:
        limits:
          memory: 1G
    restart: unless-stopped

  commafeed:
    image: athou/commafeed:latest-h2
    container_name: commafeed
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:8082:8082"
    volumes:
      - commafeed-data:/commafeed/data
    environment:
      # Allows CommaFeed to fetch RSS feeds from the local changedetection container
      - COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false
    depends_on:
      - changedetection
    networks:
      - feed-net
    deploy:
      resources:
        limits:
          memory: 256M   # raise to 512M if you subscribe to hundreds of feeds
    restart: unless-stopped

networks:
  feed-net:
  browser-net:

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

| Service | Local URL | Default Login |
| :--- | :--- | :--- |
| **Changedetection.io** | `http://localhost:5000` | None *(set a password in Settings right away)* |
| **CommaFeed** | `http://localhost:8082` | `admin` / `admin` *(change right away)* |

> **Security tip:** Ports `5000` and `8082` bind strictly to **`127.0.0.1` (this machine only)** by default so neither app is accidentally exposed on LAN/Wi-Fi before passwords are set. Still change CommaFeed's default `admin` password and enable password protection in Changedetection.io's **Settings** on first login *(Changedetection's RSS feed URLs authenticate via their `?token=...` query parameter, so CommaFeed will continue polling normally even with a UI password enabled)*.

---

## 3. Watch a Page and Connect It to CommaFeed

1. Open **Changedetection.io** at `http://localhost:5000`.
2. Paste the URL you want to monitor into the top box and click **Watch**.
3. Click **Edit** next to the new watch to fine-tune it (optional):
   - **Visual Filter Selector tab:** Click the specific block you want to track so ads, timestamps, or footers don't trigger false alerts.
   - **Request tab:** Switch the fetcher to **Playwright Chromium** if the site requires JavaScript rendering or blocks standard requests.
4. Copy the RSS link from the **RSS** icon at the top of the Changedetection dashboard (for all watches) or from an individual watch's RSS link.
5. Open **CommaFeed** at `http://localhost:8082`, click **Subscribe**, and paste the RSS URL — **replacing the host (`localhost` or your `BASE_URL` IP) with `changedetection`**:
   - Copied URL: `http://localhost:5000/rss?...` *(or `http://<your-pc-lan-ip>:5000/rss?...`)*
   - URL to enter in CommaFeed: `http://changedetection:5000/rss?...`
   - *Tip:* CommaFeed polls feeds periodically (typically every 5–15 minutes); click the **refresh** icon in CommaFeed to test your first watch immediately.

> **Why `changedetection` instead of `localhost`?**  
> Inside Docker, `localhost` inside the CommaFeed container refers to CommaFeed itself. Using the Compose service name (`changedetection`) routes requests directly over Docker's internal network.
>
> **Diff links inside CommaFeed pointing to `http://changedetection:5000/...` (or opening from your phone/LAN)?**  
> Uncomment `BASE_URL=http://<your-pc-lan-ip>:5000` (or `http://localhost:5000` for PC-only) in `compose.yaml` and restart with `docker compose up -d`. Without `BASE_URL`, Changedetection builds diff/view links from the `Host` header CommaFeed sends (`changedetection:5000`), which won't resolve in your browser.

---

## 4. How the Configuration Works

- **Explicit Project Name (`name: rss-watcher`):** Locks the Compose volume prefix to `rss-watcher_` (`rss-watcher_changedetection-data`, `rss-watcher_commafeed-data`) even if you rename or move the project folder.
- **Named Volumes (`changedetection-data`, `commafeed-data`):** Managed by Docker inside its Linux virtual disk (WSL2 on Windows). Faster I/O than Windows bind mounts and no host file-permission issues.
- **Browser Engine (`dgtlmoon/sockpuppetbrowser:latest`):** Official Chromium companion built by the Changedetection.io author for `ws://playwright-chrome:3000`, with stealth patches included (`MAX_CONCURRENT_CHROME_PROCESSES=5` caps simultaneous headless tabs).
- **Isolated Compose Networks (`feed-net` & `browser-net`):** Keeps `playwright-chrome` (`:3000` unauthenticated CDP driver) reachable **only** by `changedetection`, never directly by `commafeed`.
- **`cap_add: - SYS_ADMIN` & `no-new-privileges`:** `SYS_ADMIN` allows Chromium's internal process sandbox to work cleanly inside Docker *(note: `CAP_SYS_ADMIN` is a broad Linux capability — on shared or hardened Linux hosts, prefer a custom Chrome seccomp profile instead)*. `security_opt: [no-new-privileges:true]` prevents privilege escalation across all three services. *(For stricter supply-chain stability in production, pin specific version tags or image digests instead of floating `:latest` tags.)*
- **`shm_size: 2gb`:** Raises `/dev/shm` from Docker's 64 MB default to a 2 GB ceiling to prevent `"Aw, Snap!"` tab crashes on heavy pages. Memory is only allocated on demand, not reserved upfront.
- **`HIDE_REFERER=true`:** Strips the `Referer` header on outgoing requests.
- **`COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false`:** Disables CommaFeed's default SSRF block on private/local addresses so it can fetch RSS feeds from `http://changedetection:5000`. Keep this stack private to your trusted local network.

---

## 5. Backups & Named Volumes

Data persists across container restarts and updates in two Docker named volumes (`rss-watcher_changedetection-data` and `rss-watcher_commafeed-data`). Note that `docker compose down` keeps volumes intact, while **`docker compose down -v` deletes them permanently**.

To inspect the exact volume names created by Compose:

```bash
docker volume ls
```

To back up your named volumes into `.tar.gz` archives in your current folder, run in **PowerShell** *(replace `rss-watcher` only if you changed `name:` in `compose.yaml` — passing the wrong prefix will create a new empty named volume and silently back up nothing!)*:

```powershell
# Run in PowerShell (in cmd.exe replace ${PWD} with %cd%; in bash use $(pwd))
$prefix = "rss-watcher"   # verify exact prefix via `docker volume ls`

# Stop containers first (required so CommaFeed's H2 database isn't copied mid-write)
docker compose down

# Back up Changedetection.io
docker run --rm -v "${prefix}_changedetection-data:/data:ro" -v "${PWD}:/backup" alpine tar czf /backup/changedetection-backup.tar.gz -C /data .

# Back up CommaFeed
docker run --rm -v "${prefix}_commafeed-data:/data:ro" -v "${PWD}:/backup" alpine tar czf /backup/commafeed-backup.tar.gz -C /data .

# Start containers back up
docker compose up -d
```

> **Warning:** The restore commands below permanently wipe and overwrite current data inside the volumes (`find /data -mindepth 1 -delete`).
>
> **Fresh PC / clean reinstall?** If the named volumes don't exist yet on the target machine, run `docker compose up --no-start` once *before* restoring so Docker Compose creates the volumes with its own project labels (otherwise `docker run -v` creates unlabeled volumes that Compose will warn about or reject).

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
# Start stack in background
docker compose up -d

# Check container status
docker compose ps

# View live logs (all services or one service)
docker compose logs -f
docker compose logs -f commafeed

# Stop and remove containers (keeps your named volumes safe)
docker compose down

# Update all images to the latest versions
docker compose pull
docker compose up -d
```

---

## 7. Optional Tweaks

### Optional: Access from Your Phone or Local Network (LAN / VPN)

Because `COMMAFEED_HTTP_CLIENT_BLOCK_LOCAL_ADDRESSES=false` disables CommaFeed's SSRF protection for local/private IPs — and plain HTTP transmits logins, cookies, and `?token=...` RSS URLs in cleartext — **never expose this stack to untrusted Wi-Fi or the public internet**, and **set strong passwords on both apps first**.

- **Safest remote/phone access:** Keep `127.0.0.1:` bindings and put the stack behind a private encrypted tunnel (e.g., **Tailscale** / **WireGuard**) or a **TLS reverse proxy** (Caddy / Nginx / Traefik).
- **Trusted home LAN only:** If you choose to bind on LAN, change `ports:` to `"5000:5000"` and `"8082:8082"`, set `BASE_URL=http://<your-pc-lan-ip>:5000`, and remember that on Linux hosts Docker's `iptables` rules bypass `ufw` by default for `0.0.0.0` port bindings.

### Lower RAM usage (without Playwright Chrome)

- **Changedetection.io alone:** ~100–150 MB RAM
- **With `playwright-chrome`:** ~400–800 MB RAM while rendering pages
- **CommaFeed (H2):** capped at 256 MB RAM in `compose.yaml` *(raise to `512M` if you track hundreds of feeds)*

If you only watch static HTML sites and want to save RAM, remove the `playwright-chrome` service, the `depends_on: - playwright-chrome` block, and the `PLAYWRIGHT_DRIVER_URL` line from `changedetection`.
