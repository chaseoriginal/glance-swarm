# Glance

Second fleet dashboard, alongside Homepage. Renders a single YAML config into
a grid of widgets: live status for every fleet service, release tracking, and
the service link directory.

| | |
|---|---|
| URL | `https://glance.echoinggreen.net` |
| Portainer host | ore-dock-110-1 |
| Endpoint | 3 (local swarm 110-1) |
| Swarm | True |
| Git repo | https://github.com/chaseoriginal/glance-swarm |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 15m |
| Node | `ore-dock-110-1` (pinned) |
| Port | 8084, published in host mode |
| Image | `glanceapp/glance:v0.8.8` (pinned) |

## What it is

Glance renders `config/glance.yml` into two pages:

- **Fleet** - nine `monitor` widgets (Media, Books & Music, Servarr,
  Downloads, Infrastructure, Monitoring, Home & Network, Virtualization &
  Backup, Docker Hosts), laid out two across, plus a clock and a
  `releases` widget showing new upstream versions. **106 tiles.**
- **Links** - the fleet service directory. **150 bookmarks in 15 groups.**

## Coverage: everything in the fleet is accounted for

Reconciled 2026-12-23 against the live estate - the local NPM
`proxy_host` table on `ore-dock-110-1` (**105 rows, 110 hostnames** after
the `mcplan` addition, of which 2 rows are soft-deleted and excluded), the
Swarm and standalone container inventory on all 22 Docker hosts, the
`fleet.yaml` host list, and the Ansible inventory.

The reconciliation covers three classes of thing, because a link list built
only from the proxy's vhost table misses two of them:

1. **Every hostname the local NPM serves** has a bookmark.
2. **Every service with NO hostname** - it is reachable only by IP, so no
   vhost exists and a vhost-driven sweep cannot find it. These are listed
   under their own group with the host:port in the description: Beets,
   LazyLibrarian, Cacti, phpMyAdmin, OpenVPN-AS, Watchstate, SLSKD,
   MPG x2, Airsonic Advanced, Subsonic, cAdvisor, Immich RC.
3. **Every non-Docker host** - the workstation and control-node tier
   (`ore-claw1`, `ore-peachpi1`, the rpi5s), the Windows tier (the two
   DCs, `ore-mm-110-1`, the backup VMs, `ore-fs1`), the ESXi hosts, and
   the appliances (`ore-ha1`, `ore-udm1`, TrueNAS, VCSA). These are
   invisible to any Docker-only fleet sweep, so the **Non-Docker Hosts**
   group lists them explicitly.

**A name whose upstream does not answer is still listed, with a
description saying so.** The upstream is checked from a client VLAN in
`10.77.0.0/16` before the description is written, so the list stays honest
instead of quietly dropping a vhost. The **Retired Names** group keeps
`accounts` and `wizarr` listed rather than silently dropping them, so the
inventory is complete rather than short.

**Re-reconciling after an NPM change** is a read of the `proxy_host` table
plus a diff against the bookmark URLs in `config/glance.yml`. Join on
hostname, not on row id - row ids mean nothing across instances, and one
row can carry two hostnames.

## Monitor tiles only read OK on HTTP 200

This is the constraint that decides how every tile is written, and it is
easy to get wrong:

- A tile reads **OK only when the check returns HTTP 200**. Any other code
  reads as an error. Services that answer `302`/`303`/`401` to a login
  page therefore carry **`alt-status-codes`** so the tile reads OK:
  ```yaml
  - title: Tautulli
    url: https://tautulli.echoinggreen.net/
    alt-status-codes: [303]
  ```
- **Glance's Go HTTP client ABORTS mid-chain on long redirect chains**
  (nginx logs `499`, client closed). Prefer a `check-url` that resolves on
  the FIRST hop. Nextcloud's root path redirects into a SAML round-trip to
  Microsoft, so its check points at `/status.php`. Calibre-Web's root
  redirects `/ -> /admin/dbconfig -> /login`, so its check points at
  `/login`.
- **Two tiles need `allow-insecure: true`** - Subsonic
  (`10.77.110.50:8443`) and OpenVPN-AS (`10.77.110.100:9443`) present
  certificates that do not match the address they are reached by.
- **iDRAC answers `400`** on its root path; that is the healthy answer for
  those appliances, so they carry `alt-status-codes: [400, 404]`.

**Verify a check from INSIDE the container** - that is the vantage the
monitors use, and it differs from a probe run on a host:

```bash
docker exec <container> wget -q -S --timeout=20 -O /dev/null <check-url>
```

The Glance image has **no curl** - only busybox `wget`. `wget` follows
redirects the way the Go client does, so the LAST `HTTP/` status line is
the one that matters.

All 106 tiles were verified this way on 2026-12-23 and all read OK.

## Two vhost defects found during the reconciliation

- **`media.echoinggreen.net` forwards to `10.77.110.60:4533`, which is
  Navidrome, not Subsonic.** Both the Fleet tile and the Links bookmark
  were labelled "Subsonic" and pointed at the wrong application. Subsonic
  itself runs on `110-5:8443` and has no hostname of its own.
- **The `ovpn.echoinggreen.net` vhost points at `10.77.110.225:943`,
  which is dead.** The live OpenVPN-AS console is `110-10:9443`, so the
  vhost answers `502` for every request. The tile and bookmark point at
  the live console; the vhost itself is still wrong and is tracked
  separately.

## Known upstream-offline names

These have no working upstream and are listed with that description rather
than given a tile: `ovpn` (vhost misrouted), `rdconsole`, `core10g`,
`wvpn`, `azbackup` (disabled in NPM), `tns1` (disabled in NPM),
`accounts` / `wizarr` (vhosts deleted), and the `chase4.us` /
`chaseoriginal.com` / `echoinggreen.net` / `echoinggreen.info` sites.

**The `monitor` widget is the only source of fleet-wide status.** Glance has
no swarm mode: the `docker-containers` widget calls the Docker API
`/containers/json`, which returns only the containers on the node its socket
points at, and the names it derives leak Swarm task IDs
(`portainer-agents_portainer-agents.<taskid>`). One monitor entry per service
URL is the only way to see the whole fleet from one dashboard, so this stack
does not mount the Docker socket at all.

`server-stats` is deliberately absent: upstream flags it work-in-progress
(`widget.widgetBase.WIP = true`).

## Proxy

`glance.echoinggreen.net` is served by the local Nginx Proxy Manager on
`ore-dock-110-1`, forwarding to `10.77.110.10:8084`. The vhost carries
access list id 1 ("Private Site Access"), the same list the other internal
names use, so the name is reachable only from allowed sources.

## Placement

- **Node:** pinned to `ore-dock-110-1` by `node.hostname` constraint. The
  config volume is node-local, and the published port is node-local too.
- **Port:** 8084, published in host mode. The swarm ingress mesh drops IPv4
  to IPv6-only listeners, so host mode is the safe form here.
- **No Docker socket:** see above. Glance gets fleet status from HTTP
  checks, so it does not need the socket, and not mounting it keeps the
  container from having host-root-equivalent access.

## Files

- `docker-compose.yml` - the deployed compose. The named volume is declared
  with an explicit `name:`, because Docker Swarm prefixes a plain named
  volume with the stack name and a rename would mount a fresh EMPTY volume.
- `config/glance.yml` - **the authoritative dashboard configuration.** It is
  seeded byte-for-byte into the `glance-swarm_config` volume on the node.
  Glance only ever reads this file, so the volume stays an identical copy
  and git remains authoritative for the layout.
- `ops/add-dns-records.yml` - Ansible playbook that adds the AD DNS CNAME
  for the dashboard name. Run from `ore-peachpi1`:
  `ansible-playbook -i hosts add-dns-records.yml`. It asserts each record on
  the authoring DC before the run is considered successful.
- `.env.example` - placeholder only. The real values live in the Portainer
  stack environment and are deliberately NOT committed.

## Auth

Glance ships its own login gate, on top of the NPM vhost:

- `GLANCE_SECRET_KEY` - base64 of exactly 64 random bytes. Signs the
  session cookie. Glance refuses to start if it does not decode to exactly
  64 bytes.
- `GLANCE_PASSWORD_HASH` - bcrypt hash of the login password.

**The password is the same one that unlocks the Homepage dashboard**, so one
credential covers both dashboards. The username is `chase`.

Both values live only in the Portainer stack environment and in
`~/.hermes/secrets/glance.env` (mode 600) on the control node. If the stack
env is ever lost, rotate by updating the stack env and redeploying; there is
no recovery path through the volume.

### Secrets are not in the config file

The config file contains `${GLANCE_SECRET_KEY}` and `${GLANCE_PASSWORD_HASH}`
placeholders, not values. Glance expands `${VAR}` from the process
environment when it parses the config, so the live file on disk is
byte-identical to the one in git and carries no credential material. That is
what makes it safe for this repo to be public and cloned anonymously by
Portainer.

## DNS

Both halves are needed, matching every other fleet name:

- **Route 53** (public) - CNAME `glance.echoinggreen.net` ->
  `lproxy.echoinggreen.net`, TTL 300, in zone `Z1F3FV8MI2BKA0`.
- **AD DNS** (internal) - CNAME in the `echoinggreen.net` zone on the
  authoring DC, created by `ops/add-dns-records.yml`.

The public half resolves to the UDM WAN address; the internal half resolves
to `10.77.110.10` directly. The NPM access list is what actually restricts
who can reach the dashboard.

## Changing the dashboard

Two options, pick one and stick to it:

1. **Edit the volume in place** (simplest). The live config lives in the
   `glance-swarm_config` volume on `ore-dock-110-1`. Changes made here are
   NOT in git.
2. **Edit in git and re-seed** (keeps git authoritative). Change
   `config/glance.yml` in the repo, push, then re-run the seed step below.
   The seed overwrites the volume's copy of the file.

Glance watches the config file and reloads on change, so a re-seed does not
need the service to be restarted.

## Re-seeding the config from git

```bash
# on ore-dock-110-1
rsync -az config/ ladmin@ore-dock-110-1:/tmp/glance-config/
ssh ladmin@ore-dock-110-1 'docker run --rm -v glance-swarm_config:/data \
  -v /tmp/glance-config:/src:ro alpine sh -c "cp -a /src/. /data/" && \
  rm -rf /tmp/glance-config'
```

## Verifying a deployment

```bash
docker service ls --filter name=glance-swarm
curl -s -o /dev/null -w '%{http_code}\n' http://10.77.110.10:8084/api/healthz
curl -sk -o /dev/null -w '%{http_code}\n' https://glance.echoinggreen.net/
```

A healthy stack shows `1/1`, the healthcheck returns `200`, and the vhost
returns `200` for the healthcheck path.

**Widget content is not in the page HTML.** `GET /` returns the app shell.
Probe the content endpoint instead:

```bash
curl -s http://10.77.110.10:8084/api/pages/fleet/content/ | head -40
```

**Test the vhost from a client VLAN, not from the proxy host itself.** A
probe from `ore-dock-110-1` traverses a different path than a real client
and can produce a false negative.

To check the monitors actually work, run the fetch from INSIDE the
container - that is the vantage the monitors use:

```bash
docker exec <container> wget -qO- https://radarr.echoinggreen.net/ >/dev/null && echo OK
```

Every proxied monitor returning `403` means the container's egress address
is missing from NPM's access list, not that the service is down.

## The `403`-across-many-tiles failure mode

On 2026-12-03, 27 of the 37 monitor tiles read `403 Forbidden` at once.
The cause was NOT a service outage and NOT a Glance fault:

- Glance's container reaches NPM over the **same node's own published
  port 443**. That path hairpins, so nginx records the source as the
  docker bridge gateway of the network the destination container sits on.
- NPM's `Private Site Access` access list (id 1, shared by 79 vhosts)
  allowed `172.17.0.1/32` - the docker0 gateway, correct back when NPM
  ran as a bare `docker run`.
- NPM was later migrated to a git-backed compose stack with its own
  bridge, `local-npm_default` on `172.18.1.0/24`, gateway `172.18.1.1`.
  **The hairpin address moved; the allow list did not.**

The tell is a clean 1:1 split: every failing tile was a vhost with
`access_list_id=1`, every passing tile had `access_list_id=0`. A uniform
403 across many tiles is an access-control verdict, not an outage verdict.

**The allow list must carry the CURRENT hairpin gateway.** Whenever NPM's
networking changes, that entry goes stale and every proxied tile fails at
once. Re-check it whenever NPM is redeployed:

```bash
# what address does nginx actually see from the dashboard container?
docker exec local-npm sh -c 'grep -aho "Client 172\\.[0-9.]*" \
  /data/logs/proxy-host-*_access.log | sort | uniq -c | sort -rn | head'

# what does the allow list currently permit?
docker exec local-npm python3 -c "
import sqlite3
c = sqlite3.connect('/data/database.sqlite')
for r in c.execute('select id,address,directive from access_list_client order by id'):
    print(r)
"
```

To add the missing address, use NPM's own API - **not** a direct DB
write, because the generated `.conf` files are what nginx actually reads:

```bash
# GET-then-mutate; `directive` is REQUIRED on every client or the
# backend CRASHES and leaves the list half-written
PUT /api/nginx/access-lists/1
{"name":"Private Site Access","satisfy_any":true,"pass_auth":false,
 "clients":[{"address":"172.18.1.1/32","directive":"allow"}, ...]}
```

Then verify all three layers: the DB row, the generated
`/data/nginx/proxy_host/*.conf` (`grep 172.18.1.1`), and the behaviour
(re-fetch the page content endpoint).

### The root cause is fixed - the subnet is pinned

The ACL entry above is the fix for the symptom. The **cause** was that
the hairpin gateway address was an accident of Docker's network pool, so
it could move again on any redeploy. That is now pinned in NPM's compose
file (`chaseoriginal/local-npm`):

```yaml
networks:
  default:
    ipam:
      driver: default
      config:
        - subnet: 172.18.1.0/24
```

The gateway is therefore deterministically `172.18.1.1` - the address the
allow list already permits - and cannot silently change again.

**Adding the ipam block makes Docker recreate the network on the next
deploy. That is expected.** It comes back with the SAME subnet and
gateway, so the allow list stays valid. Verified on 2026-12-03: the
network was recreated, the gateway held at `172.18.1.1`, `nginx -t`
passed, and these tiles re-verified 37/37 green.

### Drift is now watched automatically

`~/.hermes/scripts/npm_acl_watchdog.py` compares the live gateway against
the allow list every 30 minutes (cron job "NPM ACL / hairpin gateway
watchdog") and reports only on divergence - silent when healthy. The
audit helper in the `nginx-proxy-manager` skill does the same check on
demand:

```bash
npm_acl_audit.py --host ore-dock-110-1
```

This class of failure is silent by nature: the proxy keeps serving every
vhost correctly, and the only symptom is some other application's tiles
turning red.

## A tile that reads "Timed Out" is a different fault from `403`

`403 Forbidden` and `Timed Out` are NOT the same problem and must not be
bucketed together. A missing status code entirely means the probe timed
out.

Calibre-Web read `Timed Out` even after the ACL fix. The service was
healthy - it has no library configured yet, so `/` redirects to
`/admin/dbconfig` and then to `/login`. That 3-hop chain IS the healthy
answer, but Glance's Go HTTP client aborts mid-chain: NPM's access log
shows a **499**, which means the CLIENT closed the connection, not that
the upstream failed. The fix was to point `check-url` at a path that
answers 200 on the first hop:

```yaml
- title: Calibre-Web
  url: https://calibre-web.echoinggreen.net
  check-url: https://calibre-web.echoinggreen.net/login
```

The click-through `url` is unchanged. Use `check-url` for any service
whose root redirects into a login page.


## Link annotations removed from the dashboard

On 2026-12-24 the per-link subtitles were removed from the Glance
Links page so every link renders like the Portainer group (icon,
title, arrow - no subtitle). The detail they carried is recorded
here instead of on the dashboard.

| Group | Link | Annotation |
|---|---|---|
| Media | Tautulli | Tautulli, 110-1:83 |
| Media | Tautulli (L) | Tautulli, 110-1:8182 |
| Media | Tautulli (W) | Tautulli, 110-6:82 |
| Media | Navidrome | Navidrome, 110-6:4533 |
| Media | Subsonic | No hostname, 110-5:8443 |
| Media | Airsonic Advanced | No hostname, 110-6:4040 |
| Books & Music | Beets | No hostname, 110-1:8337 |
| Books & Music | LazyLibrarian | No hostname, 110-1:5299 |
| Servarr | Radarr 4K | 4K instance, 110-80 |
| Servarr | Radarr SP | Standard instance for special editions, 110-60 |
| Servarr | Radarr 4K SP | 4K instance for special editions, 110-60 |
| Servarr | Sonarr 4K | 4K instance, 110-80 |
| Servarr | MPG | Media Preview Generator, no hostname, 110-5 |
| Servarr | MPG 2 | Media Preview Generator, no hostname, 110-6 |
| Downloads | SABnzbd 4K | 4K instance, 110-80 |
| Downloads | SLSKD | No hostname, 110-6:5030 |
| Downloads | Watchstate | No hostname, 110-4:8081 |
| Apps & Tools | Cacti | No hostname, 101-1:81 |
| Apps & Tools | phpMyAdmin | No hostname, 110-10:8001 |
| Apps & Tools | OpenVPN-AS | OpenVPN-AS console, 110-10:8443 (vhost fixed 2026-12-23) |
| Apps & Tools | RustDesk Console | upstream offline |
| Apps & Tools | Certs Host | IIS host |
| Games | MC Plan | Player analytics, 111-1:8804 |
| Games | Minecraft Server (Geyser) | Status JSON - connect mc.echoinggreen.net Java 25565 / Bedrock 19132 |
| Games | Minecraft (charlescraft) | Game port, no web UI - connect 110-10:25565 |
| Web Sites | Chase4 | upstream offline |
| Web Sites | Chase4 (www) | upstream offline |
| Web Sites | Chase Original | upstream offline |
| Web Sites | Chase Original (www) | upstream offline |
| Web Sites | Echoinggreen | upstream offline |
| Web Sites | Echoinggreen (www) | upstream offline |
| Web Sites | Echoinggreen Info | upstream offline |
| Web Sites | Echoinggreen Info (www) | upstream offline |
| Management | NGINX Proxy Manager (Azure) | Azure instance admin UI |
| Management | NGINX Proxy Manager (local) | Local instance admin UI |
| Monitoring | Notifiarr (local) | Local instance, 110-1 |
| Monitoring | Immich RC | No hostname, 101-11:2284 |
| Monitoring | cAdvisor | No hostname, 110-7:8080 |
| Network | Pi-hole 1 | Pi-hole admin |
| Network | Pi-hole 2 | Pi-hole admin |
| Network | Pi-hole 3 | Pi-hole admin |
| Network | Pi-hole 1 (Delavan) | Remote site, 10.77.50.5 |
| Network | Pi-hole 2 (Delavan) | Remote site, 10.77.50.4 |
| Network | Pi-hole 1 (old) | Remote site alias |
| Network | OpenVPN | OpenVPN-AS console - vhost repointed 2026-12-23 |
| Network | WireGuard VPN | upstream offline |
| Network | Core 10G | upstream offline |
| Virtualization & Backup | vCenter | vCenter web UI |
| Virtualization & Backup | TrueNAS (tns1) | disabled in NPM |
| Virtualization & Backup | Azure Backup | disabled in NPM |
| Non-Docker Hosts | Home Assistant (ore-ha1) | ore-ha1, 10.77.102.6 |
| Non-Docker Hosts | UniFi Dream Machine (ore-udm1) | ore-udm1, 10.77.104.1 |
| Non-Docker Hosts | vCenter (ore-vc1) | ore-vc1, 10.77.101.3 |
| Non-Docker Hosts | TrueNAS Scale (10.77.105.100) | 10.77.105.100 |
| Non-Docker Hosts | ESXi 1 | ore-vh1, 10.77.105.111 |
| Non-Docker Hosts | ESXi 2 | ore-vh2, 10.77.105.112 |
| Non-Docker Hosts | ESXi Standalone | ore-mgmt1, 10.77.105.110, no hostname |
| Non-Docker Hosts | DC 1 | ore-dc-101-1, domain controller |
| Non-Docker Hosts | DC 2 | ore-dc-101-2, domain controller |
| Non-Docker Hosts | Windows Media | ore-mm-110-1, 10.77.110.241 |
| Non-Docker Hosts | Backup 1 | ore-backup1, 10.77.101.147 |
| Non-Docker Hosts | Backup 2 | ore-backup2, 10.77.101.148 |
| Non-Docker Hosts | Fileserver | ore-fs1, 10.77.101.15 |
| Non-Docker Hosts | Control Node | ore-claw1, Hermes control node |
| Non-Docker Hosts | Ansible Node | ore-peachpi1, Ansible runner |
| Non-Docker Hosts | Pi-hole 3 (rpi5-1) | ore-rpi5-1, native Pi-hole |
| Non-Docker Hosts | Pi-hole 4 (rpi5-2) | ore-rpi5-2 |
| Non-Docker Hosts | Pi-hole 5 (rpi5-3) | ore-rpi5-3 |
| Non-Docker Hosts | qBittorrent Node | ore-qbit1 |
| Non-Docker Hosts | Workstation (rog) | ore-rog1 |
| Non-Docker Hosts | Workstation (mbp) | ore-mbp1 |
| Retired Names | Accounts | vhost deleted, upstream 110-50:5690 |
| Retired Names | Wizarr | vhost deleted, upstream 110-50:5690 |


## The bare echoinggreen.info apex

The `Echoinggreen Info` monitor tile was removed on 2026-12-24. The
`echoinggreen.info` APEX points at the domain controllers internally
(`10.11.101.6`, `10.77.101.201`, `10.77.101.102`, `10.77.101.101`) - it is
the AD domain's own zone, and the controllers register themselves at its
apex. They serve no HTTP for the name, so the tile could only ever read
red from inside the LAN. `www.echoinggreen.info` is the web-facing name
and still goes to the proxy (`lproxy.echoinggreen.net` -> `10.77.110.10`);
it keeps its own tile.
