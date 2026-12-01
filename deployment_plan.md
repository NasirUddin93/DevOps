# Zylvexa — CI/CD & Deployment Plan

Deploying **zylvexa_frontend** (Next.js) and **zylvexa_backend** (Laravel 13 + Filament) to the Contabo VPS that
already runs another SaaS application with Docker and Nginx, without disturbing it.

| | |
|---|---|
| Domain | `zylvexa.com` (public website), `www.zylvexa.com` → redirects to apex, `admin.zylvexa.com` (admin panel) |
| Server folder | `/opt/zylvexa/` with `frontend/`, `backend/`, `backups/` |
| Repos | [NasirUddin93/zylvexa_frontend](https://github.com/NasirUddin93/zylvexa_frontend) (branch `main`) · [NasirUddin93/zylvexa_backend](https://github.com/NasirUddin93/zylvexa_backend) (branch `master`) |
| Images | `ghcr.io/nasiruddin93/zylvexa-website` · `ghcr.io/nasiruddin93/zylvexa-backend` (GitHub Container Registry) |
| Pipeline files | frontend: `.github/workflows/ci.yml`, `.github/workflows/deploy.yml` · backend: same two paths |

---

## 1. Architecture

```
                        Internet
                           │
              ┌────────────▼────────────┐
              │   Host Nginx :80/:443   │  ← already serves your other SaaS; we only ADD two site files
              │  (Let's Encrypt TLS)    │
              └──────┬───────────┬──────┘
     zylvexa.com     │           │   admin.zylvexa.com   (/api/* blocked → 404)
                     ▼           ▼
          127.0.0.1:3100   127.0.0.1:8100            ← loopback only, never public
  ┌──────────────────────┐   ┌──────────────────────────────────────────┐
  │ zylvexa-web          │   │ zylvexa-backend      (Laravel + Filament) │
  │ Next.js (port 3000)  │──▶│ Nginx + PHP-FPM (port 8080)               │
  └──────────────────────┘   │ zylvexa-backend-queue (sends emails)      │
     /opt/zylvexa/frontend   │ zylvexa-mysql        (MySQL 8.4)          │
                             └──────────────────────────────────────────┘
                                /opt/zylvexa/backend
     └──── Docker network "zylvexa-net" ────┘   └─ private network "internal" (MySQL only here) ─┘
```

**How a contact/quote form travels:** browser → `zylvexa.com/api/contact` (Next.js validates, rate-limits, spam-checks)
→ `http://zylvexa-backend:8080/api/v1/inquiries` over `zylvexa-net` with the shared Bearer key → Laravel stores it
in MySQL → the queue worker emails the team → it appears in the admin panel.

**Why this shape**

- **Isolation from the other SaaS:** Zylvexa uses its own Compose projects, containers, network, MySQL and
  volumes, all prefixed `zylvexa`. Nothing is shared except host Nginx, where we only add two site files.
- **Nothing exposed by accident:** containers bind to `127.0.0.1` only; MySQL has no published port at all; the
  inquiry API is unreachable from the internet (Nginx returns 404 for `admin.zylvexa.com/api/*`) and is called
  container-to-container.
- **Images, not git pulls:** GitHub Actions builds an immutable image per commit (`sha-abc1234`); the server
  only pulls and runs it. No build tools, source code or Composer/Node on the VPS.
- **Ports 3100 / 8100:** chosen to avoid the ports other apps typically use (3000, 8000, 8080). Check in step 3.1.

---

## 2. CI/CD pipelines

Both repos follow the same pattern: **CI** on every PR and push → on a green push to the main branch,
**Deploy** builds, pushes, deploys, health-checks and auto-rolls back.

### 2.1 Frontend (`zylvexa_frontend`)

**`ci.yml`** — on every pull request and push to `main`:

1. `pnpm install --frozen-lockfile`
2. Lint (ESLint) → format check (Prettier) → typecheck (tsc) → unit tests (Vitest)
3. Production build (`NEXT_PUBLIC_SITE_URL=https://zylvexa.com`)
4. End-to-end tests (Playwright, Chromium) against the production build; report uploaded on failure

**`deploy.yml`** — runs when CI succeeds on `main` (or manually):

| Job | Steps |
|---|---|
| `build` | Tag = `sha-<7 chars of commit>` → build `Dockerfile` with the public `NEXT_PUBLIC_*` values → push `ghcr.io/nasiruddin93/zylvexa-website:<tag>` |
| `deploy` (environment `production`) | Upload `compose.yaml` to `/opt/zylvexa/frontend` → SSH in → `docker login ghcr.io` → `docker compose pull web && up -d web` → poll `http://127.0.0.1:3100/api/health` for 60 s → record tag in `.current-tag`; on failure print logs and **restart the previous tag** |
| | Public check: `https://zylvexa.com/api/health` must answer |

### 2.2 Backend (`zylvexa_backend`)

**`ci.yml`** — on every pull request and push to `master`:

1. Job **Pint + PHPUnit**: PHP 8.5 (intl, bcmath, pdo_mysql) + a MySQL 8.4 service container →
   `composer install` → `.env` from `.env.example` + `key:generate` → `pint --test` → `php artisan test`
2. Job **Production image builds**: builds the `production` Docker target (no push) so a broken Dockerfile fails
   in CI, not during a deploy

**`deploy.yml`** — runs when CI succeeds on `master` (or manually):

| Job | Steps |
|---|---|
| `build` | Tag = `sha-<commit>` → build target `production` → push `ghcr.io/nasiruddin93/zylvexa-backend:<tag>` |
| `deploy` (environment `production`) | Upload `compose.yaml` to `/opt/zylvexa/backend` → SSH in → pull `app` + `queue` images (fails early if missing) → **`mysqldump` of the live DB to `/opt/zylvexa/backups/pre-deploy-<date>-<tag>.sql.gz`** (last 20 kept) → ensure MySQL is up → `up -d app queue` (app runs `migrate --force` + config/route/view caching on boot) → poll `http://127.0.0.1:8100/up` for 90 s → on failure print logs and **restart the previous tag** |
| | Public check: `https://admin.zylvexa.com/up` must answer |

> **Database rollbacks are manual.** An image rollback does not undo a migration. If a migration must be undone,
> restore the matching `pre-deploy-*.sql.gz` (section 7.3). Write migrations to be backwards compatible
> (add columns, don't rename/drop in the same release) so the previous image keeps working.

### 2.3 Release flow

```
feature branch ──PR──▶ CI (both jobs green) ──merge──▶ main/master ──▶ CI ──▶ Deploy ──▶ live
                                                                            │
                                         health check fails ──▶ auto-rollback to previous tag, job fails (red)
```

- Deploy backend changes **before** frontend changes that depend on them (e.g. a new API field).
- Each repo's deploy is serialised (`concurrency`), so two merges never deploy at the same time.
- You push manually; the pipelines take over from the push.

---

## 3. One-time VPS setup

Run these as your sudo user on the VPS. Replace nothing unless a step says so.

### 3.1 Check what the other SaaS already uses

```bash
sudo ss -ltnp | grep -E ':(80|443|3100|8100)\b'
docker ps --format 'table {{.Names}}\t{{.Ports}}'
docker network ls
free -h && df -h /
```

- **3100 / 8100 must be free.** If either is taken, pick another free port and change it in *both* places:
  `compose.yaml` (`127.0.0.1:<port>:…`) and the Nginx `upstream`, plus the health-check URL in `deploy.yml`.
- **Who owns 80/443?** If the process is `nginx` → follow this plan (host Nginx).
  If it is `docker-proxy` → your Nginx runs in a container; see **section 9**.
- **Memory:** Zylvexa needs ~1.5 GB at the limits set (web 512 MB, backend 512 MB, queue 256 MB, MySQL 768 MB).

### 3.2 Deploy user (used only by GitHub Actions)

```bash
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG docker deploy
sudo mkdir -p /home/deploy/.ssh && sudo chmod 700 /home/deploy/.ssh
```

On **your laptop**, create a key used only for deployments:

```bash
ssh-keygen -t ed25519 -C "github-actions-zylvexa" -f ~/.ssh/zylvexa_deploy -N ""
```

Put `~/.ssh/zylvexa_deploy.pub` into `/home/deploy/.ssh/authorized_keys` on the VPS (owner `deploy`, mode 600).
The **private** key goes into GitHub secrets (section 5). Confirm SSH password login is disabled
(`PasswordAuthentication no` in `/etc/ssh/sshd_config`).

### 3.3 Folders and the shared network

```bash
sudo mkdir -p /opt/zylvexa/{frontend,backend,backups}
sudo chown -R deploy:deploy /opt/zylvexa
sudo chmod 750 /opt/zylvexa/backups
docker network create zylvexa-net
```

Final layout:

```
/opt/zylvexa/
├── frontend/
│   ├── compose.yaml      ← uploaded by every deploy
│   ├── .env              ← created by you, never in git
│   └── .current-tag      ← written by deploys (rollback bookkeeping)
├── backend/
│   ├── compose.yaml
│   ├── .env
│   └── .current-tag
└── backups/              ← pre-deploy and nightly MySQL dumps
```

### 3.4 Environment files

**`/opt/zylvexa/backend/.env`** (`chmod 600`). Generate secrets with the commands in the comments:

```dotenv
APP_NAME=Zylvexa
APP_ENV=production
APP_DEBUG=false
# docker run --rm php:8.4-cli php -r 'echo "base64:".base64_encode(random_bytes(32)).PHP_EOL;'
APP_KEY=base64:CHANGE_ME
APP_URL=https://admin.zylvexa.com

LOG_CHANNEL=stderr
LOG_LEVEL=info

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=zylvexa
DB_USERNAME=zylvexa
DB_PASSWORD=CHANGE_ME            # openssl rand -hex 24
MYSQL_ROOT_PASSWORD=CHANGE_ME    # openssl rand -hex 24 (different from DB_PASSWORD)

SESSION_DRIVER=database
SESSION_SECURE_COOKIE=true
QUEUE_CONNECTION=database
CACHE_STORE=database

# Real SMTP so inquiry emails are delivered (e.g. your mail provider, Resend SMTP, Brevo...)
MAIL_MAILER=smtp
MAIL_HOST=CHANGE_ME
MAIL_PORT=587
MAIL_USERNAME=CHANGE_ME
MAIL_PASSWORD=CHANGE_ME
MAIL_FROM_ADDRESS=noreply@zylvexa.com
MAIL_FROM_NAME="Zylvexa Website"

# Shared secret with the frontend: openssl rand -hex 32
FRONTEND_API_KEY=CHANGE_ME
INQUIRY_NOTIFY_EMAILS=hello@zylvexa.com
```

**`/opt/zylvexa/frontend/.env`** (`chmod 600`):

```dotenv
# Backend container, reached over the zylvexa-net Docker network
BACKEND_API_URL=http://zylvexa-backend:8080
# Exactly the same value as FRONTEND_API_KEY above
BACKEND_API_KEY=CHANGE_ME
```

(`NEXT_PUBLIC_*` values are baked in at build time from GitHub variables, not read from this file.)

### 3.5 Firewall

Keep whatever the other SaaS needs; Zylvexa needs nothing beyond 22/80/443:

```bash
sudo ufw status
sudo ufw allow OpenSSH && sudo ufw allow 'Nginx Full'   # only if not already allowed
```

Docker publishes Zylvexa ports on `127.0.0.1` only, so they are not reachable from outside even though Docker
bypasses ufw for published ports.

---

## 4. DNS, TLS and Nginx

### 4.1 DNS (at your domain registrar or Cloudflare)

| Type | Name | Value |
|---|---|---|
| A | `zylvexa.com` (`@`) | VPS public IPv4 |
| A | `www` | VPS public IPv4 |
| A | `admin` | VPS public IPv4 |
| AAAA (optional) | same three | VPS IPv6 |

Check before continuing: `dig +short zylvexa.com admin.zylvexa.com` returns the VPS IP.
If you use Cloudflare, set the records to **DNS only (grey cloud)** until the certificate is issued; you can turn
the proxy on afterwards with SSL mode **Full (strict)**.

### 4.2 TLS certificate (Let's Encrypt, one cert for all three names)

```bash
sudo apt install -y certbot python3-certbot-nginx     # skip if the other SaaS already uses certbot
sudo certbot certonly --nginx -d zylvexa.com -d www.zylvexa.com -d admin.zylvexa.com
```

`certonly` only issues the certificate into `/etc/letsencrypt/live/zylvexa.com/`; it does not touch the other
site's config. Renewal is automatic (`systemctl list-timers | grep certbot`); add a reload hook once:

```bash
echo -e '#!/bin/sh\nsystemctl reload nginx' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

### 4.3 Nginx sites

Both files are in the repos and were tested together with `nginx -t`:

- `zylvexa_frontend/nginx/zylvexa.conf` → `zylvexa.com`, `www` → apex, HTTP → HTTPS, form rate limit, static caching
- `zylvexa_backend/nginx/admin.zylvexa.conf` → `admin.zylvexa.com`, blocks `/api/`, `noindex`

They are written to coexist with other sites: real-IP settings are scoped inside the Zylvexa server block, and
the rate-limit zone and SSL cache have Zylvexa-specific names.

```bash
# copy from your laptop
scp zylvexa_frontend/nginx/zylvexa.conf      you@VPS:/tmp/
scp zylvexa_backend/nginx/admin.zylvexa.conf you@VPS:/tmp/

# on the VPS
sudo mv /tmp/zylvexa.conf /tmp/admin.zylvexa.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/zylvexa.conf       /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/admin.zylvexa.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Always run `nginx -t` before reloading** — a broken config would take the other SaaS down too. Until the first
deploy, the Zylvexa sites return 502 (nothing listening yet); the other SaaS is unaffected.

---

## 5. GitHub configuration (both repositories)

In each repo: **Settings → Environments → New environment `production`**, then add these **environment secrets**:

| Secret | Value |
|---|---|
| `VPS_HOST` | VPS IP or hostname |
| `VPS_USER` | `deploy` |
| `VPS_SSH_KEY` | full contents of `~/.ssh/zylvexa_deploy` (private key) |
| `VPS_HOST_FINGERPRINT` | output of `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub \| awk '{print $2}'` on the VPS (`SHA256:…`) — protects against a spoofed server |
| `VPS_PORT` | only if SSH is not on 22 |

Frontend only — **Settings → Secrets and variables → Actions → Variables**: `NEXT_PUBLIC_GA_ID`,
`NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION`, `NEXT_PUBLIC_BING_SITE_VERIFICATION` (leave empty to disable).

Recommended:
- **Settings → Actions → General → Workflow permissions**: "Read and write" is *not* needed — the workflows request
  `packages: write` themselves.
- **Environment `production` → Deployment branches**: restrict to `main` (frontend) / `master` (backend).
- **Branch protection** on `main`/`master`: require the CI checks to pass before merging.
- GHCR images are private by default. The deploy job logs the VPS into GHCR with the workflow's short-lived token
  and logs out afterwards, so no long-lived registry password is stored on the server.

---

## 6. First deployment (in this order)

1. **Backend first.** Push the backend repo (or *Actions → Deploy → Run workflow* on `master`). Watch the run;
   it creates MySQL, runs all migrations and starts the queue worker. Verify:
   ```bash
   cd /opt/zylvexa/backend && export IMAGE_TAG=$(cat .current-tag)
   docker compose ps                                     # 3 containers "healthy"
   curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8100/up   # 200
   ```
2. **Create your admin account** (password typed interactively, never in a file):
   ```bash
   docker exec -it zylvexa-backend php artisan zylvexa:create-admin
   ```
   Sign in at `https://admin.zylvexa.com/admin`.
3. **Frontend.** Push the frontend repo (or run its Deploy workflow). Verify `https://zylvexa.com` and
   `https://zylvexa.com/api/health`.
4. **End-to-end test:** submit the contact form on `https://zylvexa.com/contact` → the success message shows a
   reference like `ZX-ABC123` → the inquiry appears in the admin panel → the notification email arrives.
5. Delete the test inquiry in the admin panel.

**Importing the local data (optional):** if you want inquiries from your local DB on the server, copy a dump and
import it once — `gunzip -c dump.sql.gz | docker exec -i zylvexa-mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'`.

---

## 7. Operations

### 7.1 Everyday commands (on the VPS)

The compose files require `IMAGE_TAG` (so a deploy can never silently run the wrong version); export it from
`.current-tag` before any `docker compose` command:

```bash
cd /opt/zylvexa/backend   # or /opt/zylvexa/frontend
export IMAGE_TAG=$(cat .current-tag)
docker compose ps                      # status + health
docker compose logs -f --tail=100 app  # backend logs   (frontend: web; worker: queue)
cat .current-tag .previous-tag         # what is deployed / what was before
docker exec -it zylvexa-backend php artisan about
docker exec -it zylvexa-backend php artisan queue:failed   # emails that could not be sent
```

### 7.2 Rollback

- **Automatic:** a deploy whose health check fails restarts the previous tag and the workflow turns red.
- **Manual (to any earlier version):** GitHub → *Actions → Deploy → Run workflow* → `image_tag` = e.g.
  `sha-1a2b3c4` (tags are listed under the repo's *Packages*). This skips the build and redeploys that image.
- **Emergency on the server:**
  ```bash
  cd /opt/zylvexa/backend && IMAGE_TAG=$(cat .previous-tag) docker compose up -d app queue
  ```

### 7.3 Backups and restore

Pre-deploy dumps are automatic. Add a **nightly** dump with 14-day retention as `/opt/zylvexa/backup.sh`:

```bash
#!/bin/sh
set -eu
cd /opt/zylvexa/backend
docker compose exec -T mysql sh -c \
  'exec mysqldump --single-transaction --routines --no-tablespaces -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' \
  | gzip > "/opt/zylvexa/backups/nightly-$(date +%Y%m%d).sql.gz"
find /opt/zylvexa/backups -name 'nightly-*.sql.gz' -mtime +14 -delete
```

```bash
chmod +x /opt/zylvexa/backup.sh
(crontab -u deploy -l 2>/dev/null; echo "30 2 * * * IMAGE_TAG=unused /opt/zylvexa/backup.sh >> /opt/zylvexa/backups/backup.log 2>&1") | sudo crontab -u deploy -
```

(`IMAGE_TAG=unused` only satisfies Compose's variable check; the script does not start containers.)
Copy backups off the server regularly (e.g. `rclone` to cloud storage) — a backup on the same disk does not
survive losing the VPS.

**Restore** (stops writes, imports, restarts):

```bash
cd /opt/zylvexa/backend && export IMAGE_TAG=$(cat .current-tag)
docker compose stop app queue
gunzip -c /opt/zylvexa/backups/<file>.sql.gz | docker compose exec -T mysql sh -c \
  'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'
docker compose up -d app queue
```

Test a restore once into a scratch database before you need it.

### 7.4 Housekeeping

- Old images accumulate with each deploy. Remove Zylvexa images older than the last few occasionally:
  `docker image ls 'ghcr.io/nasiruddin93/zylvexa-*'` then `docker image rm <old tags>`.
  Avoid `docker system prune -a` on a shared VPS — it also removes the other SaaS's unused images.
- Container logs are capped (10 MB × 5 files) by the compose files.
- Rotate `FRONTEND_API_KEY`/`BACKEND_API_KEY` together: update both `.env` files, then
  `docker compose up -d` in backend and frontend.

### 7.5 Monitoring

- Free uptime check (UptimeRobot / Better Stack) on `https://zylvexa.com/api/health` and
  `https://admin.zylvexa.com/up`, alerting by email.
- GitHub emails you when a Deploy run fails (Settings → Notifications → Actions).

---

## 8. Security checklist

- [ ] `APP_DEBUG=false` in production (debug pages leak stack traces and paths).
- [ ] `.env` files are `chmod 600`, owned by `deploy`, and not in git (both repos ignore `.env*`).
- [ ] MySQL has no published port; `docker port zylvexa-mysql` prints nothing.
- [ ] `curl -s -o /dev/null -w '%{http_code}' https://admin.zylvexa.com/api/v1/inquiries` → `404`.
- [ ] Only admin users exist in the panel; use a strong unique password for each.
- [ ] SSH: key-only login, deploy key used for nothing else, `VPS_HOST_FINGERPRINT` set.
- [ ] Local SQL dumps (`zylvexa_backend/DB_backup/`) stay out of git — now covered by `.gitignore`.
- [ ] Optional: restrict `admin.zylvexa.com` to your office IP with `allow <ip>; deny all;` in its Nginx block.

---

## 9. If the existing Nginx runs inside Docker

If step 3.1 shows `docker-proxy` on 80/443, the other SaaS's Nginx is a container and host Nginx does not exist.

1. Put both Zylvexa site files into that container's config directory (the folder it mounts as
   `/etc/nginx/conf.d/`), renamed to `.conf` if needed.
2. Change the two upstreams so they point to the containers instead of loopback ports, and attach the Nginx
   container to Zylvexa's network:
   ```nginx
   upstream zylvexa_app     { server zylvexa-web:3000; }
   upstream zylvexa_backend { server zylvexa-backend:8080; }
   ```
   ```bash
   docker network connect zylvexa-net <other-saas-nginx-container>
   ```
   To make this survive the other SaaS being recreated, add `zylvexa-net` (as `external: true`) to that
   container's compose file.
3. Certificates: issue with the method that stack already uses (often a certbot container with a shared
   `/etc/letsencrypt` volume) and point the `ssl_certificate` lines at it.
4. Test inside the container: `docker exec <nginx> nginx -t && docker exec <nginx> nginx -s reload`.

The pipelines need no change: their health checks use `127.0.0.1:3100` / `:8100`, which stay published.

---

## 10. Launch checklist

- [ ] DNS for `@`, `www`, `admin` points to the VPS
- [ ] TLS certificate issued; `https://zylvexa.com`, `https://www.zylvexa.com` (→ apex), `https://admin.zylvexa.com` load
- [ ] GitHub `production` environment + secrets in **both** repos
- [ ] Backend deployed, 3 containers healthy, admin account created
- [ ] Frontend deployed; contact and quote forms create inquiries visible in the admin panel
- [ ] Notification email received (SMTP settings correct; `php artisan queue:failed` is empty)
- [ ] Nightly backup cron installed and one restore tested
- [ ] Uptime monitoring on both health URLs
- [ ] Google Search Console / Bing set up for `zylvexa.com`; admin domain is `noindex`
- [ ] Other SaaS verified still working after the Nginx reload

---

## 11. Troubleshooting

| Symptom | Likely cause → fix |
|---|---|
| Deploy fails at SSH step | Wrong `VPS_SSH_KEY`/`VPS_USER`, or fingerprint mismatch → compare `VPS_HOST_FINGERPRINT` with `ssh-keygen -lf` on the VPS |
| `network zylvexa-net declared as external, but could not be found` | Run `docker network create zylvexa-net` once (step 3.3) |
| `denied: … ghcr.io` on pull | The image was built by another repo or the package is not linked → check *Packages* in the repo; rerun the full Deploy (not image_tag-only) |
| zylvexa.com shows 502 | Container not running or port mismatch → `docker compose ps` in `/opt/zylvexa/frontend`; Nginx upstream must match `127.0.0.1:3100` |
| Forms say "We couldn't send your message" | Frontend can't reach backend → `docker exec zylvexa-web wget -qO- http://zylvexa-backend:8080/up`; check both API keys are identical |
| Forms return 401 in backend logs | `BACKEND_API_KEY` ≠ `FRONTEND_API_KEY` |
| Inquiries saved but no email | Queue worker or SMTP → `docker compose logs queue`, `php artisan queue:failed` |
| Admin panel without styling / mixed-content warnings | `APP_URL` must be `https://admin.zylvexa.com`; Nginx must send `X-Forwarded-Proto` (it does in the provided file) |
| Port already allocated on first deploy | 3100/8100 used by another app → change port in compose + Nginx + `deploy.yml` health URL (section 3.1) |

---

## Appendix — files changed for this setup

**zylvexa_backend**
- `.github/workflows/ci.yml` (new) — Pint + PHPUnit on MySQL, production image build check
- `.github/workflows/deploy.yml` (new) — build → GHCR → backup → deploy → health check → rollback
- `compose.yaml` (new) — `app`, `queue`, `mysql`; `internal` + `zylvexa-net` networks
- `nginx/admin.zylvexa.conf` (new)
- `bootstrap/app.php` — trusts the reverse proxy so the admin panel generates `https://` URLs
- `routes/web.php` — `/` redirects to `/admin` (the old welcome page needed Vite assets that the image doesn't build)
- `.gitignore` / `.dockerignore` — exclude `DB_backup/` and `*.sql(.gz)` dumps; keep CI/Nginx files out of the image

**zylvexa_frontend**
- `.github/workflows/deploy.yml` — deploys to `/opt/zylvexa/frontend`, port 3100, uploads `compose.yaml`, logs on failure
- `compose.yaml` — host port 3100, joins `zylvexa-net`
- `nginx/zylvexa.conf` — upstream 3100, Let's Encrypt paths, real-IP settings scoped for a shared server
- `.env.example`, `README.md` — `BACKEND_API_URL`/`BACKEND_API_KEY` instead of the unused Resend variables

**Verified locally before writing this plan:** both Nginx files pass `nginx -t` together; both compose files
validate; all four workflows pass `actionlint`; the backend production image builds and, with the production
compose file, migrates, serves `/up` and the admin login with `https://` asset URLs, accepts an inquiry from a
container on `zylvexa-net` (201), sends the notification through the queue worker, keeps MySQL unreachable from
`zylvexa-net`, and the pre-deploy `mysqldump` command produces a valid backup.
