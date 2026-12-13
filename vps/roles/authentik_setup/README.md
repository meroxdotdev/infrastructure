# authentik_setup

Deploys [Authentik](https://goauthentik.io/) SSO on the Oracle Cloud Docker server via Ansible.

## What it deploys

| Container | Image | IP |
|---|---|---|
| authentik-postgresql | postgres:16-alpine | 172.25.10.70 |
| authentik-server | ghcr.io/goauthentik/server | 172.25.10.72 |
| authentik-worker | ghcr.io/goauthentik/server | 172.25.10.73 |

All containers join the existing `network-cloud-merox` Docker network alongside Traefik.

## Prerequisites

- Traefik running on Oracle (role: `traefik_setup`)
- `network-cloud-merox` Docker network exists
- Cloudflare Tunnel (`one`) has a route: `sso.merox.dev` → `http://172.25.10.72:9000`
- DNS: `sso.merox.dev` CNAME managed by Cloudflare Tunnel (do NOT add an A record)

## Required vault variables

```yaml
authentik_pg_pass: "<output of: openssl rand -base64 36>"
authentik_secret_key: "<output of: openssl rand -base64 60 | tr -d '\n'>"   # min 50 chars
authentik_admin_password: "<strong password>"        # sets akadmin on deploy
```

Run the commands once and paste their output. Never store the command itself as
a `lookup('pipe', ...)`: it would generate a new secret on every run.

Add to vault:
```bash
make vault-edit
```

## Deploy

```bash
make authentik-setup
```

Idempotent — safe to re-run. On subsequent runs it only updates changed files and restarts containers if needed.

## Upgrade

**Pulling the containers on the host does nothing.** Every other service in
this stack (homepage, pihole, portainer, unbound) runs `:latest`, so
`docker compose pull && up -d` moves them. Authentik is the one service pinned
to an exact tag — `ghcr.io/goauthentik/server:{{ authentik_version }}` — so a
pull re-fetches the *same* image and the UI keeps reporting the old version
next to an "update available" notice. That notice is Authentik checking
upstream, not checking this deployment.

The version only moves from here:

```bash
# 1. edit authentik_version in defaults/main.yml
# 2. re-run the role
make authentik-setup
```

Authentik runs DB migrations automatically on startup, and it does not support
skipping releases arbitrarily — read the release notes between the current tag
and the target before jumping several minors.

Release trains here are quarterly, not monthly: 2026.2 → 2026.5 → 2026.8.
There is no 2026.6 or 2026.7, so 2026.5.6 → 2026.8.1 is one supported step,
not three skipped ones. Check the tag list before assuming a jump is illegal.

Worth knowing before the next upgrade: `Wait for Authentik server to be ready`
allows 120 s, and a release-train jump runs migrations for longer than that. A
timeout on that task alone is not a failed upgrade — check the containers
before concluding anything.

The `# renovate:` comment above `authentik_version` is what keeps this from
drifting silently: without it, Renovate's annotated-dependency manager has
nothing to latch onto in `vps/` and never opens a bump PR. Keep the comment
directly above the variable and leave the value unquoted — the regex in
[`.renovaterc.json5`](../../../.renovaterc.json5) reads the token after the
colon verbatim, quotes included.

## Backup

A daily cron job (`/usr/local/bin/backup-authentik.sh`, runs at 23:40 UTC —
02:40 EEST, alongside the rest of the VPS's UTC-scheduled nightly backups) dumps PostgreSQL to `/srv/backups/authentik/` with 7-day retention.
Deployed automatically by this role (re-run `make db-backups-setup` to
(re)install it).

For an on-demand dump:

```bash
make authentik-backup
```

This runs the standalone playbook, which dumps PostgreSQL to `/srv/backups/authentik/` (7-day retention).

## Restore

```bash
# Copy backup file to server, then:
docker exec -i authentik-postgresql psql -U authentik authentik < backup.sql
docker restart authentik-server authentik-worker
```

## Post-deploy manual steps

1. Log in at `https://sso.merox.dev/if/admin/` with `akadmin`
2. Configure Google OAuth source: Admin → Directory → Federation & Social Login → Add → Google
3. Configure Traefik forward auth for each service: add label `traefik.http.routers.<name>.middlewares=middlewares-authentik@file`

No Redis: authentik dropped it in 2025.10 (cache, tasks, sessions and
WebSocket moved to PostgreSQL). Removed here on 2026-11-27.

## Architecture

```
Internet
  └── Cloudflare Tunnel (one) → systemd cloudflared on Oracle
        └── http://172.25.10.72:9000 → authentik-server
              └── authentik-postgresql (172.25.10.70)

Traefik forward auth (for Oracle services):
  Request → Traefik → middlewares-authentik@file
    └── http://authentik-server:9000/outpost.goauthentik.io/auth/traefik
          ├── valid session → forward to service
          └── no session    → redirect to sso.merox.dev/login
```

## If Authentik comes up with "password authentication failed for user authentik"

`POSTGRES_PASSWORD` initialises the database **once**, when the data directory is
first created, and is ignored after that. If the rendered compose file carries a
different password, nothing notices until the containers are recreated. Then
`authentik-server` cannot log in and every route behind SSO returns 502.

This took SSO down on 2026-09-05, 2026-09-09, 2026-11-27 and 2026-12-13. Until
2026-12-13 the vault held `authentik_pg_pass` and `authentik_secret_key` as
`lookup('pipe', 'openssl rand ...')`, so every run of the role rendered a new
password and a new key. Each repair matched the database to that one render, and
the next run broke it again. Both are fixed values now. To check, run this twice;
the hash must not change:

```bash
ansible vps_servers -m debug -a 'msg={{ authentik_pg_pass | hash("sha256") }}'
```

Fix by making the database agree with the containers:

```bash
PW=$(sudo docker inspect authentik-postgresql \
      --format '{{range .Config.Env}}{{println .}}{{end}}' \
      | grep '^POSTGRES_PASSWORD=' | cut -d= -f2-)
printf "ALTER USER authentik WITH PASSWORD '%s';\n" "${PW//\'/\'\'}" \
  | sudo docker exec -i authentik-postgresql \
      psql -U authentik -d authentik -v ON_ERROR_STOP=1
sudo docker restart authentik-server authentik-worker
```

Do not test the result with `psql -h 127.0.0.1`. `pg_hba.conf` in this image
grants `trust` to `local` and `127.0.0.1/32`, so a loopback connection succeeds
with any password. `authentik-server` connects over the Docker network, which
uses `scram-sha-256`; watch its log instead.

No data is touched. A changed `authentik_secret_key` only ends active sessions:
user identifiers come from the install ID stored in the database.
