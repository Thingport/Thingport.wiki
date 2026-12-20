<!-- Generated from README.md by .github/wiki/build.mjs. Edit that file, not the wiki. -->

## Installation

<p align="center">
  <a href="Install-on-Unraid"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-unraid-dark.webp"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-unraid-light.webp" width="263" alt="Install on Unraid"></picture></a>
  <a href="Install-on-TrueNAS-SCALE"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-truenas-dark.webp"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-truenas-light.webp" width="263" alt="Install on TrueNAS SCALE"></picture></a>
  <a href="Install-on-CasaOS"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-casaos-dark.webp"><img src="https://raw.githubusercontent.com/TautvydasDerzinskas/Thingport/main/docs/assets/readme/install-casaos-light.webp" width="263" alt="Install on CasaOS"></picture></a>
</p>

These guides, and the one for Docker Compose below, are also on the **[Thingport website](https://thingport.net/docs/)**.

### Docker Compose

Runs entirely from the pre-built images on GHCR -- no local build, no git clone needed. Works on any Docker host, including a NAS (Synology, QNAP, Unraid, etc).

> **Running the older two-container setup** (separate `backend` and `frontend` containers)? It works until Thingport
> 2.0.0. [Move to one container](Move-to-one-container): same folder, same data, a few minutes.

Create a folder for Thingport and add these two files to it:

<details>
<summary><code>docker-compose.yml</code></summary>

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${POSTGRES_USER:-thingport}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD:-thingport}
      - POSTGRES_DB=${POSTGRES_DB:-thingport}
    volumes:
      - thingport_db:/var/lib/postgresql/data
    networks:
      - app-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-thingport}"]
      interval: 5s
      timeout: 5s
      retries: 10

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    restart: unless-stopped
    environment:
      - LOG_LEVEL=${FLARESOLVERR_LOG_LEVEL:-info}
      - TZ=${TZ:-UTC}
    networks:
      - app-net

  # Thingport: the web app and the backend in one container. It uses the db service above through DATABASE_URL.
  thingport:
    image: ghcr.io/tautvydasderzinskas/thingport:latest
    restart: unless-stopped
    # Time for saves under way to finish when it's stopped (SHUTDOWN_GRACE_MS), and for the parts to close in turn.
    stop_grace_period: 30s
    environment:
      - PUID=${PUID:-1000}
      - PGID=${PGID:-1000}
      - AUTH_SECRET=${AUTH_SECRET:-changeme-secret}
      - AUTH_TOKEN_TTL=${AUTH_TOKEN_TTL:-43200}
      - SHUTDOWN_GRACE_MS=${SHUTDOWN_GRACE_MS:-8000}
      # The most one upload may carry, in MB: the web server's limit and the backend's cap on one file.
      - UPLOAD_MAX_MB=${UPLOAD_MAX_MB:-512}
      - PUBLIC_URL=${PUBLIC_URL:-}
      - SMTP_HOST=${SMTP_HOST:-}
      - SMTP_PORT=${SMTP_PORT:-587}
      - SMTP_SECURE=${SMTP_SECURE:-false}
      - SMTP_USER=${SMTP_USER:-}
      - SMTP_PASS=${SMTP_PASS:-}
      - SMTP_FROM=${SMTP_FROM:-Thingport <no-reply@localhost>}
      - FILE_STORAGE=/app/storage
      - DATABASE_URL=postgresql://${POSTGRES_USER:-thingport}:${POSTGRES_PASSWORD:-thingport}@db:5432/${POSTGRES_DB:-thingport}?schema=public
      - CORS_ORIGINS=${CORS_ORIGINS:-}
      - FLARESOLVERR_URL=${FLARESOLVERR_URL:-http://flaresolverr:8191/v1}
      - FLARESOLVERR_REQUIRE_HTTPS=${FLARESOLVERR_REQUIRE_HTTPS:-false}
    depends_on:
      db:
        condition: service_healthy
      flaresolverr:
        condition: service_started
    ports:
      - "${WEB_PORT:-80}:8080"
    volumes:
      - thingport_storage:/app/storage
      # Optional consume folder: files and folders dropped in it are imported automatically
      # (Administration -> Storage -> Consume Folder). Uncomment and point it at a host folder.
      # - /path/to/consume:/app/consume
      # Optional: another Thingport instance's database dump and storage folder, read by Administration -> Migrate.
      # - /path/to/old-thingport:/app/migrate:ro
    networks:
      - app-net

volumes:
  thingport_storage:
  thingport_db:

networks:
  app-net:
    driver: bridge
```

</details>

<details>
<summary><code>.env</code></summary>

```env
# Required
# AUTH_SECRET signs login tokens -- use your own random value
AUTH_SECRET=b1193c7014e833a063f750d6e4644d615e90e6ee81dbde619e1818e9675a3374
POSTGRES_PASSWORD=change-this-password

# Optional (defaults shown)
PUID=1000
PGID=1000
WEB_PORT=80
POSTGRES_USER=thingport
POSTGRES_DB=thingport
# e.g. https://thingport.example.com -- needed for links in emails and for single sign-on (OIDC).
# Read on the first run only; after that it's managed in Administration -> Auth.
PUBLIC_URL=
# access token lifetime, in seconds; the browser renews it
AUTH_TOKEN_TTL=43200
# how long a stop lets saves under way finish, in milliseconds; keep it well under the compose file's stop_grace_period (10 s where none is set)
SHUTDOWN_GRACE_MS=8000
# the most one upload may carry, in MB (one file, or all of a model's files); a reverse proxy in front must allow as much
UPLOAD_MAX_MB=512
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=
SMTP_FROM=Thingport <no-reply@localhost>
# first-run default only; once Thingport has started, change it in Administration -> Connections -> FlareSolverr
FLARESOLVERR_URL=http://flaresolverr:8191/v1
# true refuses a plain HTTP FlareSolverr unless it runs locally (flaresolverr, localhost); System Health says when it's safe
FLARESOLVERR_REQUIRE_HTTPS=false
TZ=UTC
```

</details>

Then start it:

```bash
docker compose up -d
```

Thingport will be available at `http://<host>:<WEB_PORT>` (default port 80). The first
account you register becomes the admin account. To give it a domain name or HTTPS, put it
[behind a reverse proxy](Behind-a-reverse-proxy).

Then open **Administration → Overview → System Health** and click **Run full test**. Ideally everything is green:
anything marked **Required** or **Recommended** that isn't means Thingport, or part of it, won't work properly until
it's fixed, and each problem says how. It's also the first place to look whenever something stops working. See
[System Health](System-Health).

> **Just want to try it?** On Linux or macOS, one command creates a `thingport` folder with the same two files,
> generates the secrets in `.env` and starts Thingport on port 80:
>
> ```bash
> curl -fsSL https://thingport.net/install.sh | sh
> ```
>
> Edit `.env` there and run `docker compose up -d` again to change settings. Pick the folder and port up front with
> `curl -fsSL https://thingport.net/install.sh | WEB_PORT=8080 sh -s -- ~/thingport`. The script is
> [install.sh](https://github.com/TautvydasDerzinskas/Thingport/blob/main/install.sh) in this repo.

<details>
<summary>Building from source instead</summary>

```bash
git clone https://github.com/TautvydasDerzinskas/Thingport.git
cd Thingport
cp .env.example .env
docker compose up -d
```

This builds the images locally rather than pulling from GHCR.

</details>

### Consume folder

To have Thingport import whatever you drop into a folder on the server, uncomment the consume volume in
`docker-compose.yml`. See the [consume folder guide](Import-a-library-with-the-consume-folder).
