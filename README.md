# Home server

Docker Compose stack running on my home server, exposed to the internet through a Cloudflare Tunnel with no inbound port opened on the router.

## Services

| Service     | Purpose                                                                                |
| ----------- | -------------------------------------------------------------------------------------- |
| portfolio   | [www.nathanlemale.com](https://www.nathanlemale.com), image built by [Naleeee/Portfolio](https://github.com/Naleeee/Portfolio) |
| umami       | Self-hosted analytics at `analytics.nathanlemale.com`                                  |
| umami-db    | Postgres for Umami                                                                     |
| cloudflared | Outbound tunnel to Cloudflare                                                          |
| watchtower  | Pulls new images for containers labeled `com.centurylinklabs.watchtower.enable=true`   |

## How it works

```mermaid
flowchart LR
    visitor((Visitor)) -- HTTPS --> cf[Cloudflare edge]
    cf <-- outbound tunnel --> cfd[cloudflared]
    subgraph Docker network
        cfd -- http --> portfolio[portfolio :80]
        cfd -- http --> umami[umami :3000]
        umami --> db[(umami-db)]
        wt[watchtower] -. pulls from GHCR .-> portfolio
    end
```

- `cloudflared` keeps outbound connections open to Cloudflare. Requests are sent down those connections and routed by hostname to containers on the Docker network.
- No service publishes a port: the home IP is never exposed and nothing is reachable from the internet or the LAN except through the tunnel.
- Cloudflare terminates TLS and absorbs DDoS traffic.
- Pushing to the Portfolio `main` branch builds a new image on GitHub Actions; Watchtower pulls it within a minute.

## Setup

Requires Docker with the Compose plugin.

```sh
git clone https://github.com/Naleeee/HomeServer.git srv && cd srv
cp .env.example .env && chmod 600 .env
openssl rand -hex 32   # run once each for UMAMI_DB_PASSWORD and UMAMI_APP_SECRET
docker compose up -d
```

`CLOUDFLARE_TUNNEL_TOKEN` comes from Cloudflare → Networking → Tunnels → the tunnel's details.

Tunnel published applications:

| Hostname                                   | Service               |
| ------------------------------------------ | --------------------- |
| `www.nathanlemale.com`, `nathanlemale.com` | `http://portfolio:80` |
| `analytics.nathanlemale.com`               | `http://umami:3000`   |

## Updating

- Portfolio: push to its `main`; Watchtower deploys the new image automatically.
- This stack: `git pull && docker compose up -d`.
- Other images (not auto-updated): `docker compose pull && docker compose up -d`.

## License

[MIT](LICENSE)
