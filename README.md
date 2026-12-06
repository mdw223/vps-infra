# vps-infra

Ansible for the app VPS: ICS API + Redis + Postgres, a single ezytools API + Postgres, and Beszel (host metrics). Host nginx terminates TLS. Frontends stay on Vercel.

Modeled on the deploy pattern from [devops-project](https://github.com/mdw223/devops-project) (GHCR image + Ansible compose pull/up). Postman / e2e / rollback are out of scope here.

## Host map

| Hostname | Upstream | Notes |
|----------|----------|-------|
| `api.islamiccalendarsync.com` | `127.0.0.1:3000` | ICS API (`/api` → container) |
| `api.ezytools.site` | `127.0.0.1:8000` | ezytools API |
| `resources.ezytools.site` | `127.0.0.1:8090` | Beszel hub (`henrygd/beszel`); agent needs `beszel_agent_token` / `beszel_agent_key` after UI pairing |
| ICS frontend / `ezytools.site` | Vercel | Not served from this VPS |

## Layout

```text
ansible/
  inventory/hosts.yml.example
  inventory/group_vars/app_vps/public.yml
  inventory/group_vars/app_vps/secrets.yml.example
  playbooks/bootstrap.yml      # docker + ufw
  playbooks/site.yml           # full bring-up
  playbooks/pull_images.yml    # daily / manual image pull
  roles/docker ufw nginx_edge certbot ics ezytools beszel
.github/workflows/pull-images.yml
```

## Config: secrets vs public vs env templates

`.env` on the VPS is rendered from `roles/*/templates/env.j2`. Values come from three places:

| Source | File | Holds |
|--------|------|--------|
| Secrets | [`inventory/group_vars/app_vps/secrets.yml`](ansible/inventory/group_vars/app_vps/secrets.yml.example) (gitignored; copy from `.example`) | Passwords, PATs, OAuth client secrets, encryption keys, `certbot_email`, optional Beszel agent `TOKEN`/`KEY` |
| Public | [`inventory/group_vars/app_vps/public.yml`](ansible/inventory/group_vars/app_vps/public.yml) | Domains, image names, frontend URLs, DB names, host ports |
| Template defaults | `roles/ics/templates/env.j2`, `roles/ezytools/templates/env.j2` | Stable app settings (Redis port, JWT expiry, rate limits, SMTP port) and URLs derived from public vars (e.g. Google callback from `*_api_domain`) |

Put credentials in secrets, deploy identity in public, leave knobs you rarely change in the templates.

## One-time setup

1. DNS: A records for `api.islamiccalendarsync.com`, `api.ezytools.site`, and `resources.ezytools.site` → your app VPS. Point `ezytools.site` (and the ICS frontend domain) at Vercel.
2. Publish API images to GHCR (see app repos):  
   `ghcr.io/mdw223/islamic-calendar-sync-api:latest`  
   `ghcr.io/mdw223/ezytools-api:latest`
3. On your laptop:

```bash
cd ansible
cp inventory/hosts.yml.example inventory/hosts.yml
# edit ansible_user / ansible_ssh_private_key_file if needed

cp inventory/group_vars/app_vps/secrets.yml.example inventory/group_vars/app_vps/secrets.yml
# fill secrets (Postgres passwords, JWT/API secrets, OAuth, ghcr_token, certbot_email)

ansible-playbook playbooks/site.yml
```

`site.yml` installs Docker and UFW (22/80/443), places HTTP nginx sites, obtains Let's Encrypt certs, switches nginx to HTTPS, then:

1. Fetches each app’s **`compose.ghcr.yml`** from GitHub into `/opt/ics/compose.yml` and `/opt/ezytools/compose.yml` (single source of truth in the app repos)
2. Writes `.env` from `env.j2` (public.yml + secrets.yml + template defaults; see [Config](#config-secrets-vs-public-vs-env-templates))
3. Pulls GHCR images and starts the ICS / ezytools stacks
4. Deploys Beszel from the role’s compose template into `/opt/beszel` (Docker Hub images); starts the hub always, and the agent only when `beszel_agent_token` / `beszel_agent_key` are set

App compose files are **not** duplicated in this repo. Edit them in:

- [Islamic-Calendar-Sync/compose.ghcr.yml](https://github.com/mdw223/Islamic-Calendar-Sync/blob/main/compose.ghcr.yml)
- [Commute_Calculator/compose.ghcr.yml](https://github.com/mdw223/Commute_Calculator/blob/main/compose.ghcr.yml)

`ghcr_token` needs `read:packages` and `contents:read` (private Commute_Calculator).

## Manual image pull

```bash
cd ansible
ansible-playbook playbooks/pull_images.yml
```

Re-fetches each app’s `compose.ghcr.yml`, logs into GHCR, then `docker compose pull` + `up -d` for ICS/ezytools, and pulls/recreates Beszel from `/opt/beszel`. Does not rewrite `.env` or nginx.

## Daily GitHub Actions pull

Workflow [`.github/workflows/pull-images.yml`](.github/workflows/pull-images.yml) runs on a daily cron and `workflow_dispatch`.

Repository secrets:

| Secret | Purpose |
|--------|---------|
| `APP_HOST` | App VPS hostname or IP (Actions secret; do not commit) |
| `SSH_USER` | SSH user (e.g. `root`) |
| `SSH_KEY` | Private key for that user |
| `GHCR_TOKEN` | PAT with `read:packages` (and `contents:read` if `site.yml` fetches private compose) |
| `GHCR_USERNAME` | Optional; defaults to `mdw223` in the workflow env |

## App repos

- **Islamic-Calendar-Sync** — CI builds/pushes the API image; frontend on Vercel with `VITE_API_BASE_URL=https://api.islamiccalendarsync.com/api`.
- **Commute_Calculator** — CI builds/pushes `ezytools-api`; frontend on Vercel at `https://ezytools.site` with CORS/`FRONTEND_URL` matching that origin. Consolidate to one backend in that repo; this Ansible stack expects a single API image.

## Notes

- App containers bind to `127.0.0.1` only; do not publish them publicly.
- `docker compose down` is not used with `-v`, so Postgres volumes persist across pulls.
- Inventory and `secrets.yml` are gitignored — never commit them.
- Beszel: create the admin user in the hub UI, Add System, then put the agent `TOKEN` and hub public `KEY` in `secrets.yml` and re-run the `beszel` role (or full `site.yml`) so the agent profile starts.
