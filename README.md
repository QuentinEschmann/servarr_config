# Servarr Media Stack

A complete, Docker Compose–based media automation stack: requests (*arr), automated downloading through a VPN kill switch, and streaming with Jellyfin.

## Stack Overview

| Service | Image | Purpose | URL |
|---|---|---|---|
| Jellyfin | `ghcr.io/jellyfin/jellyfin` | Media server | `http://<host>:8096` |
| Sonarr | `lscr.io/linuxserver/sonarr` | TV series management | `http://<host>:8989` |
| Radarr | `lscr.io/linuxserver/radarr` | Movie management | `http://<host>:7878` |
| Seerr | `ghcr.io/seerr-team/seerr` | Media requests | `http://<host>:5055` |
| Prowlarr | `lscr.io/linuxserver/prowlarr` | Indexer management | `http://<host>:9696` |
| qBittorrent | `lscr.io/linuxserver/qbittorrent` | Torrent client | `http://<host>:8090` |
| Gluetun | `qmcgaw/gluetun` | VPN gateway (ProtonVPN / WireGuard) | — |
| Gluetun Web UI | `scuzza/gluetun-webui` | VPN monitoring dashboard | `http://127.0.0.1:3000` (host only) |

## Architecture

Two isolation zones are used:

- **`arr-net`** (`10.10.10.0/24`) — services with no internet exposure requirement (Jellyfin, Sonarr, Radarr, Seerr, Gluetun Web UI) plus the VPN gateway itself.
- **VPN namespace** — Prowlarr and qBittorrent share the Gluetun container's network namespace (`network_mode: service:vpn`). All their traffic goes through the VPN tunnel, and Gluetun's built-in firewall acts as a kill switch: if the tunnel drops, traffic is blocked rather than leaked.

```
                        HOST
                         │
        ┌────────────────┼─────────────────────────┐
        │            arr-net: 10.10.10.0/24        │
        │                                          │
  ┌─────┴─────┐  ┌────────┐  ┌────────┐ ┌──────────┴───┐
  │  Jellyfin │  │ Sonarr │  │ Radarr │ │     vpn      │
  │  .:.8096  │  │ .2     │  │ .3     │ │ (gluetun)    │
  └───────────┘  └────────┘  └────────┘ │  .10  ▲      │
        ┌──────────────┐  ┌──────────┐  │       │      │
        │ gluetun-webui│  │  Seerr   │  │ ┌─────┴────┐ │
        │ .20  :3000   │  │   :5055  │  │ │VPN tunnel│ │
        └──────────────┘  └──────────┘  │ └─────┬────┘ │
                                        │  Prowlarr    │
                                        │  qBittorrent │
                                        └──────────────┘
                                        (share vpn's netns)
```

Services behind the VPN run a self-terminating healthcheck: if the VPN reconnects and they lose connectivity, they exit and are restarted automatically.

## Prerequisites

- Linux host with Docker Engine and the Compose v2 plugin (`docker compose version`)
- A **ProtonVPN** account with WireGuard support
  - Generate a WireGuard private key from the ProtonVPN dashboard (*Downloads → WireGuard configuration*), or use `docker run --rm qmcgaw/gluetun wireguard-keygen` for a local keypair (the public key must then be registered with ProtonVPN)
- Ports forwarding enabled on the chosen ProtonVPN server (for seeding)

## 1. Create the media user and group

All download/media containers run as `PUID=1000` / `PGID=1000`. Create a dedicated unprivileged user for file ownership:

```bash
sudo groupadd -g 1000 media
sudo useradd -u 1000 -g 1000 -d /home/media -s /usr/sbin/nologin media
```

> If UID/GID 1000 already exists on your host (common on desktop installs), use the existing user's IDs and set them in `.env` instead.

## 2. Create the directory structure

### Media filesystem (`/data`)

Sonarr, Radarr and qBittorrent all see `/data` via a bind mount, which keeps hardlinks/atomic moves possible (no slow cross-filesystem copies):

```
/data
├── torrents/          # incomplete + completed downloads
│   ├── tv
│   ├── movies
│   └── music
└── media/             # organized library (Jellyfin reads from here)
    ├── tv
    ├── movies
    └── music
```

Create it:

```bash
sudo mkdir -p /data/{torrents,media}/{tv,movies,music}
sudo chown -R media:media /data
```

Or use the provided Makefile target:

```bash
make file_structure
```

### Application config (project directory)

Relative bind mounts are used for container configuration, created automatically on first start. To pre-create them with correct ownership:

```bash
mkdir -p config/{jellyfin,sonarr,radarr,seerr,prowlarr,qbittorrent,wireguard/config} cache
sudo chown -R 1000:1000 config cache
```

```
servarr_config/
├── compose.yaml
├── .env
├── Makefile
├── cache/                        # Jellyfin transcoding cache
└── config/
    ├── jellyfin/
    ├── sonarr/
    ├── radarr/
    ├── seerr/
    ├── prowlarr/
    ├── qbittorrent/
    └── wireguard/config/         # Gluetun state (resumable sessions, forwarded port)
```

## 3. Configure environment

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `TZ` | Timezone (IANA format, e.g. `Europe/Bern`) |
| `PUID` / `PGID` | UID/GID of the `media` user created in step 1 |
| `WIREGUARD_PRIVATE_KEY` | ProtonVPN WireGuard private key |
| `GLUETUN_API_KEY` | Random secret authenticating Gluetun's control server. Generate one: `openssl rand -hex 32` |
| `VPN_FORWARDED_PORT` | *(helper)* ProtonVPN forwarded port — used when configuring qBittorrent in step 5 |

> `.env` contains secrets and is gitignored. Never commit it.

## 4. Deploy

```bash
docker compose pull
docker compose up -d
```

Verify the VPN tunnel is up:

```bash
docker logs vpn --tail 50        # look for "connection is up"
docker compose ps
```

Open **http://127.0.0.1:3000** (Gluetun Web UI) to confirm the tunnel shows the VPN exit IP and the forwarded port.

## 5. Post-deployment configuration

### qBittorrent (`:8090`)
1. Log in (temporary password in `docker logs qbittorrent`) and change it.
2. *Settings → Connection → Listening port*: set it to the ProtonVPN forwarded port (`VPN_FORWARDED_PORT`, also visible in the Gluetun Web UI). Re-set it after each VPN server change.
3. *Settings → Downloads*: default save path `/data/torrents/`, enable categories `tv` / `movies` pointing to `/data/torrents/tv` and `/data/torrents/movies`.

### Prowlarr (`:9696`)
1. Add your indexers.
2. *Settings → Apps*: add Sonarr and Radarr — the hostnames `sonarr` and `radarr` resolve thanks to the `extra_hosts` entries on the `vpn` container.
3. Sync pushes indexers automatically to both apps.

### Sonarr / Radarr
1. Root folder: `/data/media/tv` (Sonarr) and `/data/media/movies` (Radarr).
2. Download client: qBittorrent at `http://<host-LAN-IP>:8090` — the UI port is published by the `vpn` container, since Sonarr/Radarr live outside the VPN namespace.
3. In the qBittorrent download-client settings, leave remote path mapping empty — both containers see the same `/data` tree, so paths match 1:1.

### Jellyfin (`:8096`)
1. Complete the setup wizard.
2. Add libraries: `/series` → host `/data/media/tv`, `/films` → host `/data/media/movies`.

### Seerr (`:5055`)
1. Sign in and connect it to Jellyfin.
2. Link Sonarr/Radarr by hostname (`sonarr:8989`, `radarr:7878` — same `arr-net` network).

## Networking reference

| Container | IP | Exposed ports |
|---|---|---|
| `jellyfin` | DHCP (arr-net) | `8096/tcp`, `7359/udp` (autodiscovery) |
| `sonarr` | `10.10.10.2` | `8989` |
| `radarr` | `10.10.10.3` | `7878` |
| `seerr` | DHCP | `5055` |
| `vpn` (gluetun) | `10.10.10.10` | `8090` (qBittorrent UI), `9696` (Prowlarr UI) |
| `gluetun-webui` | `10.10.10.20` | `3000` on `127.0.0.1` only |

Static IPs matter because Gluetun maps `sonarr`/`radarr` hostnames to fixed addresses so Prowlarr can reach them from inside the VPN namespace.

## Maintenance

```bash
docker compose pull && docker compose up -d   # update all
docker compose logs -f <service>              # follow logs
docker compose restart vpn                    # force VPN reconnect
docker compose down                           # stop (data persists in bind mounts)
```

**Backups:** everything stateful lives in `config/` — back up this directory (stop containers or use filesystem snapshots for consistency). `/data` holds media only and can be rebuilt.

**Security notes:**
- Gluetun's control server requires API-key auth on every route (`HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE`); the same key is set in the Web UI via `GLUETUN_API_KEY`. Rotate by changing it in `.env` and recreating both containers.
- The Gluetun Web UI can modify VPN state and is bound to loopback only. Expose it beyond the host only behind an authenticated reverse proxy.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Prowlarr/qBittorrent unreachable | VPN is likely down or reconnecting — check `docker logs vpn`; the affected containers self-restart once the tunnel is back |
| Downloads stall after VPN reconnect | Update qBittorrent's listening port with the new forwarded port (see Gluetun Web UI) |
| `vpn` container unhealthy | Verify `WIREGUARD_PRIVATE_KEY` and that the selected ProtonVPN server supports WireGuard + port forwarding |
| Permission errors in `/data` | Ensure the host `/data` tree is owned by `PUID:PGID` (`media:media`) |
| Web UI shows connection error | Confirm the API key matches on both `vpn` and `gluetun-webui` services |
