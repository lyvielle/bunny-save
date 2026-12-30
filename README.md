<p align="center">
  <img src="docs/banner.png" alt="Bunny Save" width="100%">
</p>

<p align="center">
  Back up folders, your server's files and remote machines into archives you can browse and restore from the browser.<br>
  Schedules, retention, encryption and a restore planner that shows what will happen before anything is written.
</p>

<p align="center">
  <img src="docs/screenshots/setup.png" alt="Editing a backup setup" width="88%">
</p>

---

## What you can do

| | |
|---|---|
| **Back up anything** | Folders inside the container, the host's own filesystem, and remote machines over SFTP (password, key or Tailscale SSH). |
| **Pick a format** | `tar.gz`, `tar.zst`, `tar.bz2` or `zip`, with the compression level you want. |
| **Encrypt** | gpg or age for tar archives (file names are hidden too), AES-256 for zip. |
| **Run on a schedule** | Every N hours or daily at a set time, plus a button for a manual run. |
| **Keep what matters** | Keep everything, the last N, everything younger than N days, or daily / weekly / monthly / yearly (GFS). The newest backup is never deleted. |
| **Trust the result** | Every archive is read back and checked after it is written, and its SHA-256 is recorded. |
| **Browse and preview** | Look inside any backup and read text files without downloading or unpacking it. |
| **Restore safely** | Back to the original place, to a folder or to an SFTP server. *Plan* shows every file and what will happen to it first; existing files are skipped, overwritten or kept as a renamed copy. |
| **Hooks** | Run a command before and after each backup, for example to pause a database. |

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/browse.png" alt="Archive browser with file preview"></td>
    <td width="50%"><img src="docs/screenshots/restore.png" alt="Restore plan"></td>
  </tr>
  <tr>
    <td align="center"><sub>Browse a backup and preview files</sub></td>
    <td align="center"><sub>Plan a restore before running it</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/backups.png" alt="Backup history with encrypted, verified archives"></td>
    <td width="50%"><img src="docs/screenshots/run.png" alt="Finished backup job with log"></td>
  </tr>
  <tr>
    <td align="center"><sub>Backup history</sub></td>
    <td align="center"><sub>A finished, verified run</sub></td>
  </tr>
</table>

> [!TIP]
> Want a copy of your backups on your own PC as well? [**Bunny Save Sync**](https://github.com/lyvielle/bunny-save-sync)
> runs on Windows and Linux and pulls the newest backups from this server automatically.

---

## Before you start

You need:

- **Docker** with Docker Compose on the machine whose data you want to back up.
- **Enough disk space** for the archives, in the data folder (or wherever you point it).
- **A safe way to reach it.** Bunny Save has no login of its own, see [Making it reachable](#making-it-reachable).

## Setup

**1. Get the code**

```bash
git clone https://github.com/lyvielle/bunny-save
cd bunny-save
```

**2. Tell it what to back up** in a `.env` file next to `docker-compose.yml` (copy `.env.example` to start)

```env
TZ=Europe/Berlin

# Folders to back up: the same path on both sides, so paths match on restore
SOURCE_1=/opt/homeassistant
SOURCE_1_AS=/opt/homeassistant
SOURCE_2=/srv/nextcloud
SOURCE_2_AS=/srv/nextcloud

# Needed for scheduled backups that are encrypted (see Settings)
MASTER_KEY_FILE=/root/bunnysave-master.key
```

Nothing else is required: every setting has a default, and `docker-compose.yml` never needs editing.

**3. Start it**

```bash
docker compose up -d --build
```

Open `http://127.0.0.1:8484`, click **+** to create your first setup, add the folders you mounted, and press **Run backup**.

**Updating** later: `git pull && docker compose up -d --build`

## Settings

All settings go in `.env` (or your environment). All of them are optional.

**Basics**

| Variable | Default | What it does |
|---|---|---|
| `BIND_ADDR` | `127.0.0.1` | Network interface the web page listens on. Keep it on localhost or a private/VPN address. |
| `HOST_PORT` | `8484` | Port on the host. |
| `TZ` | `UTC` | Time zone for "daily at" schedules and the times shown in the app. |
| `DATA_DIR` | `./data` | Where the database, the archives, keys and logs are kept. |
| `RESTORE_DIR` | `./restore` | A staging folder for "restore to a local folder". |

**What it can see**

| Variable | Default | What it does |
|---|---|---|
| `SOURCE_1` … `SOURCE_3` | unset | Host folders to back up. Set `SOURCE_n_AS` to the **same path** so the folder has the same name inside the container. |
| `SOURCE_MODE` | `ro` | `ro` is enough for backups. `rw` lets "restore to original locations" write back into those folders. |
| `HOSTFS_PATH` | unset | Mount a host folder (or `/` for the whole host) as the *Host* source. Unset, the Host source is hidden. |
| `HOSTFS_MODE` | `ro` | `rw` lets restores write back onto the host. |

**Encryption and schedules**

| Variable | Default | What it does |
|---|---|---|
| `MASTER_KEY_FILE` | unset | A file on the host holding a long random string. Bunny Save derives a separate password for each encrypted setup from it, so scheduled encrypted backups can run without you typing a password. Make one with `openssl rand -hex 32 > bunnysave-master.key`. |
| `BUNNYSAVE_MASTER_KEY` | unset | The same key given directly. Easier, but visible in `docker inspect`, so prefer the file. |
| `BUNNYSAVE_SCHEDULER` | `1` | `0` turns all schedules off (manual runs still work). |

**Container**

| Variable | Default | What it does |
|---|---|---|
| `CONTAINER_NAME` | `bunnysave` | Name of the container. |
| `BUNNYSAVE_IMAGE` | `bunnysave:latest` | Image name and tag. |
| `RESTART_POLICY` | `unless-stopped` | Docker restart policy. |

> [!IMPORTANT]
> Keep a copy of the master key somewhere safe, away from this server. Without it, backups encrypted in *master key* mode
> cannot be opened. If you ever need a setup's password by hand:
> `BUNNYSAVE_MASTER_KEY=… python -m bunnysave.secretstore derive <secret_ref>` (the `secret_ref` is in the `.json` file next to each archive).

### Passwords for encrypted setups

Each encrypted setup chooses where its password comes from:

| Mode | How it works | Good for |
|---|---|---|
| **Ask each time** | You type it when you start a backup or open an archive. Never stored. | Manual backups only |
| **Master key** | Derived from `MASTER_KEY_FILE`. Nothing to type. | Scheduled backups |
| **Keyring** | Stored in the system keyring. Usually not available inside Docker. | Running without Docker |

Passwords are never written to the database, the archive, the logs or the files next to the archive.

## Making it reachable

Bunny Save has **no login and serves plain HTTP**. Anyone who can open the page can read, restore and delete every backup.
By default it only listens on `127.0.0.1`, so it is reachable from the server itself and nowhere else. Common ways to use it
from other devices:

- **Over a VPN or private network.** Set `BIND_ADDR` to the server's VPN or LAN address and reach it through WireGuard,
  Tailscale, NetBird, ZeroTier or similar. Use the VPN's access rules to limit who gets in.
- **Behind a reverse proxy with HTTPS and a login.** Any proxy works, for example Caddy, nginx, Traefik or Apache, with a
  certificate from Let's Encrypt or your own. Because Bunny Save has no accounts, put authentication in front of it:
  basic auth at the proxy, or a single sign-on gateway such as Authelia, Authentik or oauth2-proxy.
- **Through an SSH tunnel** for occasional use: `ssh -L 8484:127.0.0.1:8484 your-server`, then open `http://127.0.0.1:8484`.

> [!WARNING]
> Never set `BIND_ADDR=0.0.0.0` on a network you don't fully trust, and never expose the port to the internet without a
> login in front of it.

<details>
<summary><b>Example: Caddy with a password</b></summary>

```caddy
backup.example.com {
    basic_auth {
        # caddy hash-password
        admin $2a$14$replace-with-your-hash
    }
    reverse_proxy 127.0.0.1:8484
}
```

Caddy gets the certificate for you and doesn't limit upload size.
</details>

<details>
<summary><b>Example: nginx</b></summary>

```nginx
server {
    listen 443 ssl;
    server_name backup.example.com;
    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    auth_basic           "Bunny Save";
    auth_basic_user_file /etc/nginx/bunnysave.htpasswd;

    client_max_body_size 0;      # uploading archives in "Open archive file"
    proxy_request_buffering off;
    proxy_read_timeout 1h;

    location / {
        proxy_pass http://127.0.0.1:8484;
        proxy_set_header Host $host;
    }
}
```
</details>

## Install it as an app

<img src="docs/screenshots/mobile.png" alt="Phone view" width="230" align="right">

Once it runs over HTTPS (or on `localhost`), your browser offers to install it:

- **Android (Chrome):** menu, then *Install app*.
- **iPhone / iPad (Safari):** share button, then *Add to Home Screen*.
- **Desktop (Chrome, Edge):** the install icon in the address bar.

The app always shows live data from your server. It works fine on a phone for checking backups and starting a run.

<br clear="right">

## Good to know

- **Restoring on another machine.** The upload icon in the sidebar opens any Bunny Save archive, for example one you
  downloaded or that [Bunny Save Sync](https://github.com/lyvielle/bunny-save-sync) copied to your PC. You browse and
  restore it with the same planner; nothing is added to the history.
- **Container and Host sources** can't be mixed in one setup, because their paths would collide. Use two setups.
- **SFTP servers** are trusted on first connect; if a server's key changes later, Bunny Save refuses to connect.
  Tailscale SSH needs no password or key, but its "check" mode (browser re-login) is not supported.
- **Scheduled encrypted backups** need the *master key* or *keyring* mode. A setup set to *ask each time* can only run by hand.
- **Commands stored in an archive** (post-restore commands) never run unless you switch them on, tick each one and type
  `RUN` to confirm. Read them first if the archive came from somewhere else.
- **Zip encryption** hides file contents but not file names. Use tar with gpg or age if names are private.
- **Hard links** are stored as separate copies; sockets, pipes and device files are skipped.
- The container runs as root so it can read and restore file owners and permissions. Mount only what it should see.
- Job progress and logs live in memory (last 60 jobs) and are cleared on restart. The backup history is kept.
- Run a **single instance** per data folder.
