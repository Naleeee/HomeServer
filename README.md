# Home server

Docker stack for the home server, exposed through a Cloudflare Tunnel.

| Service     | Purpose                                                        |
| ----------- | -------------------------------------------------------------- |
| portfolio   | `www.nathanlemale.com`, image built by the Portfolio repo      |
| umami       | Analytics at `analytics.nathanlemale.com`                      |
| umami-db    | Postgres for Umami                                             |
| cloudflared | Outbound tunnel to Cloudflare; no inbound ports are opened     |
| watchtower  | Pulls new images for containers labeled `watchtower.enable`    |

## Setup

```sh
git clone git@github.com:Naleeee/HomeServer.git srv && cd srv
cp .env.example .env   # fill in values; secrets: openssl rand -hex 32
docker compose up -d
```

Tunnel public hostnames (Cloudflare Zero Trust → Networks → Tunnels):

- `www.nathanlemale.com` and `nathanlemale.com` → `http://portfolio:80`
- `analytics.nathanlemale.com` → `http://umami:3000`

## Updating

- Portfolio: push to its `main`; Watchtower deploys the new image automatically.
- This stack: `git pull && docker compose up -d`.
- Other images (not auto-updated): `docker compose pull && docker compose up -d`.
