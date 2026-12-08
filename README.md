# homelab

Infrastructure-as-code for my home server. Every service runs as a Docker Compose stack defined in this repo, and [Arcane](https://github.com/ofkm/arcane) deploys them straight from Git — the repo is the source of truth for what's running.

## Hardware

`homeserver` runs Ubuntu Server 26.04 LTS on bare metal, headless over SSH. Full part list on [PCPartPicker](https://pcpartpicker.com/list/JTcdGk).

| Component | Part |
|---|---|
| CPU | Intel Core i3-14100 (4C/8T, UHD 730 iGPU with QuickSync) |
| Motherboard | ASUS PRIME H610I-PLUS D4 (Mini-ITX, LGA1700) |
| Memory | Silicon Power 16 GB (2× 8 GB) DDR4-3200 CL16 |
| Boot drive | Patriot P300 128 GB NVMe |
| Data drives | 2× WD Red Plus 6 TB (5400 RPM, CMR) in ZFS RAIDZ1 (`tank`) |
| Case | Fractal Design Node 304 (Mini-ITX) |
| Power supply | SAMA G650 650 W 80+ Gold, fully modular |
| Router | TP-Link Archer A7 running OpenWrt |

## Build notes

The first build didn't go smoothly.

**Used parts from eBay.** To keep costs down, I started with used parts off eBay, including an obscure motherboard that was cheap for a reason. The machine froze partway through the Ubuntu install, and after some troubleshooting it was clear the parts were faulty. I ended up swapping out both the CPU and the motherboard, which is how it landed on the i3-14100. The lesson was that a cheap, obscure board isn't a bargain if it won't boot an installer.

**The drives.** I bought the two 6 TB WD drives around the start of 2026, before AI datacenter demand drove hard drive prices up. That turned out to be the best-timed purchase of the build.

## Architecture

```mermaid
flowchart LR
    subgraph Remote
        phone[Phone / laptop]
    end
    subgraph Home network
        router[OpenWrt router<br/>VLANs · Tailscale]
        subgraph homeserver
            pihole[Pi-hole<br/>DNS]
            npm[Nginx Proxy Manager]
            apps[Immich · Homarr · Uptime Kuma · ...]
            arcane[Arcane]
            zfs[(ZFS RAIDZ1<br/>tank)]
        end
    end
    gh[GitHub<br/>this repo]

    phone -- Tailscale --> router
    router --> pihole
    pihole -- "*.homeserver.lan" --> npm
    npm --> apps
    gh -- sync --> arcane
    arcane -- deploys --> apps
    apps --- zfs
```

- **Remote access** is Tailscale only. Nothing is port-forwarded to the internet. Tailscale split DNS sends `homeserver.lan` lookups to Pi-hole, so the same hostnames work away from home.
- **DNS:** Pi-hole is the LAN's DNS server and ad blocker. It resolves `*.homeserver.lan` to the server; Nginx Proxy Manager routes each name to its container (e.g. `home.homeserver.lan` → Homarr, `kuma.homeserver.lan` → Uptime Kuma, `photos.homeserver.lan` → Immich).
- **The server itself doesn't use Pi-hole.** It resolves through `1.1.1.1` / `9.9.9.9`, so if a Pi-hole update breaks DNS, Arcane can still reach GitHub and Docker can still pull images to roll it back. The flip side: the host and its containers can't resolve `*.homeserver.lan`, so anything running *on* the server (host scripts, Uptime Kuma monitors, Homarr integrations) talks to services by `192.168.1.152:<port>`.
- **Network:** the server has a static DHCP lease on OpenWrt, which also handles VLAN segmentation.

## Deployment workflow

```
edit compose file ──► commit to GitHub ──► Arcane syncs ──► stack redeployed
```

1. A change to a compose file is committed to `main`.
2. Arcane checks the repo every 5 minutes and, with **Redeploy After Sync** on, recreates the affected stack with the new images. Merging a PR is deploying it.
3. [Renovate](https://docs.renovatebot.com/) watches pinned image tags and opens a PR when a new version ships, so updates are reviewed and versioned like any other change. Major versions wait for manual approval.

Image tags are pinned to exact versions — no `:latest` — so what's in Git is exactly what's running.

### Why Arcane

I started on Dockge, evaluated Komodo, and settled on Arcane:

- **Dockge** is a good compose UI but has no Git sync, so the server and repo drifted apart.
- **Komodo** does GitOps well but is more platform than a single host needs.
- **Arcane** syncs stacks straight from a Git repo with a clean UI and a light footprint — the right size for one server.

## Repository layout

```
stacks/
├── homarr/        compose file + .env.example
├── immich/
├── npm/
├── pihole/
└── uptime-kuma/
host/
├── restic/        nightly offsite backup (script, systemd units, installer)
└── sanoid/        local ZFS snapshot policy
renovate.json
```

Each stack folder holds its compose file and a `.env.example` listing the variables it needs. Real `.env` files live only on the server and are never committed.

`host/` holds jobs that run on the host instead of in Docker, because they need direct access to ZFS. Arcane doesn't deploy these; each folder has an `install.sh` to run after `git pull`.

## Services

### Running

| Service | Purpose |
|---|---|
| [Arcane](https://github.com/ofkm/arcane) | Stack manager, deploys from this repo |
| [Nginx Proxy Manager](https://nginxproxymanager.com/) | Reverse proxy for `*.homeserver.lan` |
| [Pi-hole](https://pi-hole.net/) | Network DNS and ad blocking |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Monitoring and alerts (Discord) |
| [Homarr](https://homarr.dev/) | Dashboard |
| [Immich](https://immich.app/) | Photo and video library, iPhone backup ([notes](#immich)) |

### Planned

| Service | Purpose |
|---|---|
| Paperless-ngx | Document archive with OCR |
| Jellyfin + Sonarr / Radarr / Prowlarr / Bazarr | Media server and library automation |
| Navidrome | Music streaming |
| Actual Budget, Ghostfolio | Budgeting and investment tracking |
| Prometheus + Grafana | Metrics and dashboards |

## Immich

Photo library and iPhone backup, at `photos.homeserver.lan` ([compose](stacks/immich/compose.yaml)).

- **Storage:** library in `/tank/photos/immich`, database in `/tank/appdata/immich/postgres` (`DB_STORAGE_TYPE: HDD`, since it's on spinning drives). The ML model cache is a Docker volume on the boot drive: it can be re-downloaded, so it stays out of backups.
- **Storage template:** `{{y}}/{{y}}-{{MM}}/{{filename}}`, so the library is readable as plain folders (`library/<user>/2022/2022-02/IMG_1234.heic`) without Immich.
- **iGPU:** both containers get `/dev/dri`. The server uses Quick Sync for video transcoding; the ML container uses the `-openvino` image so face detection and smart search run on the UHD 730, not the CPU (`docker logs immich_machine_learning | grep -i openvino` confirms it).
- **Updates:** images are pinned, and `renovate.json` groups everything under `ghcr.io/immich-app/` into one PR. Immich releases sometimes need compose or database changes, so read the release notes before merging.
- **Backups:** Immich's own nightly database dump (2 AM) lands in `tank/photos`, so restic picks it up an hour later along with the photos.
- **iPhone:** the app backs up Recents over Wi-Fi or Tailscale. iCloud-only originals are downloaded by the app before upload, so it never uploads the low-res copies.

### Lessons from setting it up

- **Not every version has an `-openvino` build.** `v3.4.2-openvino` doesn't exist, so the ML image is on `v3.4.1-openvino` while the server is on `v3.4.2`. A patch version apart is fine. Check a tag exists before pinning it (`docker manifest inspect <image:tag>`).
- **`env_file: .env` broke validation.** The real `.env` lives in `/opt/stacks/immich/`, not next to the compose file in the repo, so the containers now get their variables through `environment:` with `${VAR}` interpolation, like Pi-hole.
- **Arcane won't adopt an existing folder.** Creating `/opt/stacks/immich/.env` before the Git sync made Arcane refuse to create the project. Moving the `.env` out, syncing, then putting it back fixed it.
- **First deploy reported "unhealthy."** Arcane checked while Immich was still running its first-boot migrations. All four containers were healthy a minute later.
- **NPM proxy host.** The forward hostname had been entered as `http://192.168.1.152/` (NPM showed `http://http://...`); it must be just the IP. Immich also needs Websockets Support and `client_max_body_size 0;` in the host's custom Nginx config, or large videos fail to upload.
- **Homarr and Uptime Kuma use the IP** (`http://192.168.1.152:2283`), not `photos.homeserver.lan`, because containers can't resolve `.lan` names. Homarr's Immich integration gets its own API key, scoped to read-only `server.*` permissions (plus `user.read` if its connection test asks for it), never full access.

## Monitoring

Uptime Kuma watches the stack and the network, and sends alerts to Discord. Homarr shows its status on the dashboard.

| Monitor | What it checks |
|---|---|
| Arcane, npm, Pi Hole | The core services are up |
| Pi Hole DNS, Cloudflare DNS | Local and upstream DNS resolve |
| Internet, Router | The WAN link and OpenWrt router |
| Disk Space | Free space on the server |
| ZFS health | The `tank` pool is healthy |
| Restic backup | Push monitor: the nightly offsite backup succeeded in the last 25 hours |
| Immich | Keyword monitor on `/api/server/ping` (expects `pong`), by IP since Kuma can't resolve `.lan` |

Give monitors 2 retries, so the minute a stack is down during a Renovate redeploy doesn't fire a false alert.

## Storage

All persistent data lives on the ZFS pool `tank`, one dataset per kind of data, so snapshots and backups can be scoped independently:

| Dataset | Contents |
|---|---|
| `tank/appdata` | Container config and databases, one folder per service (including Immich's Postgres) |
| `tank/media` | Movies and TV, with downloads alongside so imports are hardlinks, not copies |
| `tank/music` | Music library |
| `tank/photos` | Immich library under `immich/`, plus Immich's nightly database dumps |
| `tank/files` | Documents |

`tank` is a RAIDZ1 pool, so it survives one dead drive. It started as a 2-drive mirror and was rebuilt as RAIDZ1 in October 2026 while still nearly empty, so it can grow one drive at a time with RAIDZ expansion (`zpool attach tank raidz1-0 <disk>`, then `zfs rewrite` to rebalance existing data). New drives should be 6 TB or larger CMR drives; ZFS counts every drive as the size of the smallest.

[Sanoid](https://github.com/jimsalterjrs/sanoid) snapshots every dataset in `tank` and keeps 24 hourly, 30 daily and 6 monthly snapshots ([config](host/sanoid/sanoid.conf)). Those are the first stop for undoing a mistake.

### Offsite backup

Immich dumps its database to `tank/photos/immich/backups` at 2 AM. Then every night at 3 AM, [`host/restic`](host/restic) backs everything up to Backblaze B2 with [restic](https://restic.net/):

1. Take a recursive snapshot `tank@restic`, so every dataset (and every app database) is captured at the same instant.
2. Mount each dataset's snapshot read-only under `/mnt/backup`.
3. Upload it, plus `/opt/stacks` for the `.env` files, encrypted. Keep 7 daily, 4 weekly and 6 monthly versions.
4. Unmount and destroy the snapshot, then ping an Uptime Kuma Push monitor. No ping for 25 hours means an alert.

Secrets live in `/etc/restic/env` (see [`env.example`](host/restic/env.example)) and `/etc/restic/password`, both outside the repo, with copies in my password manager.

## Setting up a stack

1. Add `stacks/<name>/compose.yaml` and `.env.example`, validate it, and merge it to `main`:
   ```bash
   sudo docker compose --env-file /path/to/real.env config -q   # prints nothing if valid
   ```
2. Create any data folders on `tank` the stack needs.
3. In Arcane, **Git Syncs → Add Sync**: this repo, branch `main`, path `stacks/<name>/compose.yaml`, Auto Sync on, **Redeploy After Sync** on.
4. Once Arcane has created `/opt/stacks/<name>/`, add the real `.env` there and redeploy:
   ```bash
   sudo cp stacks/<name>/.env.example /opt/stacks/<name>/.env   # fill in real values
   sudo chmod 600 /opt/stacks/<name>/.env
   ```

Order matters: Arcane refuses to create a project if `/opt/stacks/<name>/` already exists, so don't create that folder (or its `.env`) before the sync.

Use `${VAR}` interpolation in compose files rather than `env_file: .env`. `env_file` looks for `.env` next to the compose file, which only exists on the server.

## Roadmap

- [x] Migrate all app data from the boot drive to `tank/appdata`
- [x] Pin image tags and let Renovate handle updates
- [x] ZFS snapshots with sanoid
- [x] Uptime Kuma alerts to Discord
- [x] Offsite backups to Backblaze B2 from ZFS snapshots
- [x] Immich
- [ ] Paperless-ngx
- [ ] Media stack
- [ ] Finance tools
- [ ] Prometheus + Grafana
