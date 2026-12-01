# things-transmission-vpn

Sends the **official Umbrel Transmission app** through a Tailscale Mullvad
exit node, with a kill switch. It does not replace or modify Transmission
(Radarr, Sonarr and Prowlarr depend on the official app); it only adds a
sidecar that joins Transmission's network namespace.

- Transmission's internet traffic leaves through Mullvad.
- Private ranges stay direct: the Umbrel UI, Radarr/Sonarr
  (`transmission_server_1:9091`) and Caddy keep working.
- Nothing else on the Umbrel is affected.

Its web UI is [Combustion](https://github.com/Secretmapper/combustion)
for the same Transmission: this app's icon (port 30107) opens it, and
Transmission's own icon keeps the stock UI. See [Web UI](#web-ui).

## How it works

| Service | Image | What |
|---------|-------|------|
| `tailscale` | `tailscale/tailscale` | `network_mode: "container:transmission_server_1"`; kill switch, then Tailscale, then the exit node |
| `watchdog` | `docker:cli` | reattaches `tailscale` when Transmission is recreated or starts later; **uses the Docker socket** |
| `web` | `ghcr.io/kic2807/combustion` | Combustion; passes `/transmission/rpc` to `transmission_server_1:9091` |

**Kill switch.** Before tailscaled starts, the sidecar puts a `KILLSWITCH`
chain into Transmission's `OUTPUT` (filter table; Docker's DNS rules in the
nat table are untouched). Allowed: loopback, `tailscale0`, tailscaled's own
packets (bypass mark `0x80000/0xff0000`), `10.0.0.0/8`, `172.16.0.0/12`,
`192.168.0.0/16`. Everything else is rejected; IPv6 only allows loopback,
`tailscale0` and the mark (if `ip6tables` works on this kernel; the Docker
network has no IPv6 anyway). The chain is rebuilt on every start without a
gap and never duplicated. The rules belong to Transmission's namespace, so
they **stay when the sidecar stops**: Transmission is blocked, not leaked.

**Exit node.** `EXIT_NODE` is a MagicDNS name (e.g.
`jp-tyo-wg-001.mullvad.ts.net`), set with `tailscale set` once the node is up
and again whenever Mullvad's own check (`am.i.mullvad.net`) fails;
`tailscale status` does not report Mullvad exit nodes, so Mullvad's check is
used instead (tested). `--reset` stays in `TS_EXTRA_ARGS` because
containerboot runs `tailscale up` on every start.

**Reattaching.** A container joined with `container:<name>` keeps the
namespace it was created in: Docker resolves the name to the container **ID**
at creation. Umbrel's stop/start and every update **recreate** Transmission
(new ID, new empty namespace: no VPN, no kill switch), and the sidecar can
then no longer even start (`No such container: <old id>`; tested). So the
watchdog **recreates** the sidecar with the same command umbrelOS uses
(`docker compose --project-name things-transmission-vpn … up -d --no-deps
--force-recreate tailscale`, this app's own compose file). Once `tailscale0`
has its address, it restarts `transmission-daemon` inside its container
(`s6-svc -r /run/service/svc-transmission`): Transmission started before that
address existed, so its bind from setup step 5 failed, and it does not retry
(`Couldn't bind port 51413 on 100.x.y.z`, no peer connections). The s6
restart keeps the container and its namespace, so the sidecar stays
attached; `docker restart` or the Umbrel Restart would not. It reacts to
Transmission's `start` event within about a second and also checks every
3 s (boot order, missed events): if Transmission runs and the sidecar is not
running or joined to an older Transmission ID, it recreates it. The new
sidecar's first action is the kill switch.

> **Docker socket:** the watchdog mounts `/var/run/docker.sock`, which gives
> it root-level control over the host's Docker. It runs with no network
> (`network_mode: none`), mounts this app's folder read-only, and only runs
> `docker inspect`, `docker events` and `docker compose … up` for this app's
> `tailscale` service.

**Bind address in Transmission (partial).** Setting Transmission's
`bind-address-ipv4` to this node's Tailscale address stops **peer**
connections while the sidecar is missing (the address does not exist then).
It does **not** cover tracker announces, which Transmission sends over HTTP
without that binding: in a test with the sidecar detached, ipleak.net still
saw the home IP. Keep it as an extra layer, not as the protection. See setup
step 5.

## Web UI

`web` serves the prebuilt files of
[Secretmapper/combustion](https://github.com/Secretmapper/combustion) (its
`release` branch, v0.6.4) with Caddy (image built in this repo by
`.github/workflows/build-combustion.yml`, tag `<version>-r<revision>`; the
upstream commit is pinned there). The page calls `/transmission/rpc` on its own
address, which Caddy passes to `transmission_server_1:9091` with that Host
header (the one Radarr/Sonarr use). It is the same Transmission, so torrents,
settings and the VPN are shared with the stock UI.

- Home screen: this app's icon, behind the Umbrel login.
- Outside: things-caddy's `download.` host →
  `things-transmission-vpn_web_1:8080` (private, LAN/Tailscale only, see the
  Caddyfile example).
- Combustion has not changed upstream since 2018 (v0.6.4). It talks to
  Transmission's RPC, which Transmission keeps compatible; the build checks a
  real Transmission. If a future Transmission breaks it, the stock UI
  (Transmission's own icon) still works.

The watchdog's own `docker compose` call adds a stub `app_proxy` image:
umbrelOS supplies that service's image from its own file, and compose
rejects the project without one.

## Setup

1. **Tailscale admin console:**
   - Settings → Keys → **Generate auth key**.
   - After step 3: allow the node `things-transmission-vpn` to use Mullvad
     (Settings → Mullvad VPN; check the device limit) and turn off key expiry.
2. **`.env` before installing** (the install keeps files already in the data
   folder):

   ```sh
   D=~/umbrel/app-data/things-transmission-vpn/data
   mkdir -p $D
   nano $D/.env     # TS_AUTHKEY and EXIT_NODE (keys from .env.example)
   chmod 600 $D/.env
   ```

3. **Install** (Transmission must be installed and running). Check:

   ```sh
   sudo docker ps --filter name=things-transmission-vpn --format '{{.Names}}  {{.Status}}'
   sudo docker logs things-transmission-vpn_tailscale_1 2>&1 | grep -E 'kill switch|exit node set'
   sudo docker exec things-transmission-vpn_tailscale_1 wget -T 10 -qO- https://am.i.mullvad.net/connected; echo
   ```

   Expected: `tailscale_1 (healthy)`, `kill switch: IPv4 rules applied`,
   `exit node set: …`, "You are connected to Mullvad".

   If the Mullvad nodes are missing (`tailscale exit-node list | grep -c
   mullvad` inside the container prints 0), restart the container once and
   check that the device is in Settings → Mullvad VPN (device limit) and that
   the ACL allows `autogroup:internet`.
4. **Transmission still reachable:** open Transmission from the Umbrel home
   screen; in Radarr/Sonarr, Settings → Download Clients → Transmission →
   **Test** (host `transmission_server_1`, port `9091`).
5. **Fail-closed: bind Transmission to the Tailscale address.**

   ```sh
   sudo docker exec things-transmission-vpn_tailscale_1 tailscale --socket=/tmp/tailscaled.sock ip -4
   ```

   Stop Transmission (right-click → Stop; it rewrites `settings.json` on
   exit, so edit only while it is stopped), then set the address:

   ```sh
   F=~/umbrel/app-data/transmission/data/config/settings.json
   sudo sed -i 's#"bind-address-ipv4": *"[^"]*"#"bind-address-ipv4": "100.x.y.z"#' $F
   sudo grep bind-address-ipv4 $F
   ```

   Replace `100.x.y.z` with the address from above, then start Transmission.
   The node's Tailscale address stays the same as long as its state folder
   (`data/state`) is kept.

## Tests

1. **Mullvad allowed** for `things-transmission-vpn` in the Tailscale console.
2. **Torrent IP:** on [ipleak.net](https://ipleak.net), "Torrent Address
   detection" → copy the magnet link → add it in Transmission. ipleak.net
   must show a **Mullvad** address, not your home IP. Remove the torrent.
3. **Kill switch:** stop the watchdog first (it would recreate the sidecar
   within seconds), then the sidecar:

   ```sh
   sudo docker stop things-transmission-vpn_watchdog_1 things-transmission-vpn_tailscale_1
   sudo docker exec transmission_server_1 curl -s -m 10 https://ifconfig.me; echo
   ```

   The `curl` must fail (rejected), and an active torrent stops. Start both
   again (restart the app) and repeat test 2.
4. **Reattach after a Transmission restart:** restart the Transmission app;
   within a few seconds the watchdog logs `recreating`, then `tailscale0 up:
   restarted transmission-daemon`
   (`sudo docker logs things-transmission-vpn_watchdog_1`). Transmission's
   log has no `Couldn't bind` line after that, a torrent finds peers, and
   test 2 still shows Mullvad.
5. **Reboot** the Umbrel, then repeat test 2.
6. **Radarr/Sonarr → Transmission** test passes, and the Umbrel UI opens
   Transmission.
7. **Web UI:** this app's icon opens Combustion and lists the same
   torrents; `https://download.<domain>:30443` does too once Caddy points
   there. Then repeat test 4 (the watchdog still recreates the sidecar).

## Test results

2026-10-16, Mullvad `jp-tyo-wg-001`, version 1.104.1-1/-2: ipleak torrent
address = Mullvad only; kill switch with the sidecar stopped blocked
Transmission's internet traffic while Radarr still reached it; after a
Transmission restart the watchdog recreated the sidecar; after a reboot the
sidecar was attached 13 s after Transmission (before the event-listener fix)
and ipleak still showed only the Mullvad address; Radarr/Sonarr download
client test and the Umbrel UI worked. With the sidecar detached, ipleak saw
the home IP despite `bind-address-ipv4` (tracker announces).

2026-10-21, 1.104.1-5: after Transmission restarts, torrents found no peers:
Transmission started about 5 s before `tailscale0` and could not bind to the
Tailscale address (the ipleak test above passed anyway, since announces do
not use that bind). `s6-svc -r /run/service/svc-transmission` in
`transmission_server_1` fixed it on the Umbrel (downloads resumed, ipleak
showed Mullvad); 1.104.1-6 has the watchdog do this after every reattach.

## Known limits

- **Gap after Transmission is recreated:** about 1–2 s from Transmission's
  start until the recreated sidecar has the kill switch in place. Transmission
  usually needs longer to load torrents and announce, but this is not
  guaranteed; tracker announces in that gap would use the home IP (the bind
  address does not cover them). **Pause torrents before updating or
  restarting Transmission.**
- **DNS:** Transmission's lookups (tracker host names) go to Docker's DNS and
  from there through your router, not through Mullvad (`TS_ACCEPT_DNS=false`).
  The connections themselves go through Mullvad.
- **No port forwarding:** Mullvad does not forward ports, so Transmission is
  not connectable from outside; it still downloads from connectable peers.
  The published port 51413 on the home IP gets no answers (the kill switch
  blocks replies).
- **Mullvad only:** the health check uses Mullvad's own service, so other
  exit nodes never count as healthy.
