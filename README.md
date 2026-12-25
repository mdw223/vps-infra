# vps-infra

Ansible for the Contabo ops VPS: Uptime Kuma (`monitor.islamcalendar.org`) and Syncthing (GUI on localhost only; sync on `22000`).

The ICS API, Postgres, and Redis run on Render. The frontend stays on Vercel. Follow [`docs/ics-render.md`](docs/ics-render.md) for that stack.

## Host map

| Hostname | Host | Upstream | Notes |
|----------|------|----------|-------|
| `monitor.islamcalendar.org` | ops VPS | `127.0.0.1:3002` | Uptime Kuma |
| ICS API | Render | — | `api.islamiccalendarsync.com` |
| ICS frontend | Vercel | — | `www.islamiccalendarsync.com` |
| Syncthing GUI | ops VPS | `127.0.0.1:8384` | Localhost only (SSH tunnel); peers use TCP/UDP `22000` |

## Layout

```text
ansible/
  inventory/hosts.yml.example
  inventory/group_vars/ops_vps/public.yml
  inventory/group_vars/ops_vps/secrets.yml.example
  playbooks/ops.yml            # Docker, UFW, nginx, Kuma, Syncthing
  roles/docker ufw nginx_edge certbot uptime_kuma syncthing
docs/ics-render.md
```

## Config

Ops VPS needs [`ops_vps/secrets.yml`](ansible/inventory/group_vars/ops_vps/secrets.yml.example) (`certbot_email`) plus [`ops_vps/public.yml`](ansible/inventory/group_vars/ops_vps/public.yml).

## One-time setup

1. DNS: A record for `monitor.islamcalendar.org` → the ops VPS.
2. On your laptop:

```bash
cd ansible
cp inventory/hosts.yml.example inventory/hosts.yml
# edit ansible_user / ansible_ssh_private_key_file / host IP if needed

cp inventory/group_vars/ops_vps/secrets.yml.example inventory/group_vars/ops_vps/secrets.yml
# set certbot_email

ansible-playbook playbooks/ops.yml
```

`ops.yml` installs Docker and UFW (22/80/443 + Syncthing `22000` tcp/udp), nginx + cert for `monitor.islamcalendar.org`, then:

1. Deploys Uptime Kuma to `/opt/uptime-kuma`
2. Ensures the Syncthing apt package and `syncthing@syncthing` are running with GUI on `127.0.0.1:8384` only

## ICS on Render

ICS API, Postgres, and Redis are on Render. See [`docs/ics-render.md`](docs/ics-render.md).

## Notes

- Inventory and `secrets.yml` are gitignored. Do not commit them.
- Syncthing: manage folders/devices in the GUI (SSH tunnel to `127.0.0.1:8384`). Ansible does not rewrite `config.xml`.
- Uptime Kuma pulls `louislam/uptime-kuma:2` from Docker Hub when `ops.yml` runs.
