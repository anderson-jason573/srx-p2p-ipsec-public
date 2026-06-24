# SRX Static Point-to-Point Hub-and-Spoke — Full-Tunnel Backhaul

A Juniper **static point-to-point hub-and-spoke IPsec** lab where every spoke
**backhauls all non-local traffic** up its tunnel to a central hub. The hub
source-NATs internet-bound traffic out its WAN and hairpins spoke-to-spoke traffic
between tunnel interfaces un-NAT'd.

Built on four vSRX firewalls (Junos OS **23.2R2.21**) plus a Cisco IOS-XE router
acting as the WAN transit / simulated internet.

> **Full design write-up:** [`10-backhaul-design-overview.md`](10-backhaul-design-overview.md)
> — topology, addressing, static per-spoke tunnel mechanics, routing, NAT, and the
> tradeoffs of full-tunnel backhaul. Start there.

---

## What "full-tunnel backhaul" means

A conventional spoke runs a **split tunnel**: only hub-LAN-bound traffic enters the
tunnel, internet traffic breaks out locally, and spokes never talk to each other.
This lab does the opposite — **if traffic is not local to a spoke, it goes to the
hub:**

```
   spoke LAN host
        │  dest = internet  OR  another spoke
        ▼
   spoke ── default route 0.0.0.0/0 via st0.0 ──► IPsec tunnel
        │
        ▼
   HUB ├─ internet-bound → source-NAT out WAN → upstream
       └─ spoke-bound    → static route out the destination spoke's st0 unit → spoke (no NAT)
```

The motivation is **centralized egress**: all internet traffic can be inspected,
filtered, and logged at a single point (UTM/IDP on the hub).

---

## What makes this "static point-to-point" (not AutoVPN)

The hub has no dynamic gateway. Each spoke is an explicit peer:

- **One IKE gateway per spoke**, pinned by the spoke's **WAN IP** — no dynamic
  hostname / group-ike-id, no hostname identities.
- **One `st0` unit per spoke** on the hub (`st0.0`/`st0.1`/`st0.2`); each spoke has a
  single `st0.0` to the hub.
- **No traffic selectors** — plain route-based tunnels; **routing** decides what each
  tunnel carries.
- **No Auto Route Insertion** — the hub carries an **explicit static route** to each
  spoke LAN.

The tradeoff: **adding a spoke is a hub change** (new gateway, VPN, `st0` unit, and
route). Clean and explicit for a few stable sites; this is exactly what AutoVPN
removes at scale.

---

## Topology

```
                    CSR1 (WAN transit, loopback 10.100.100.1 = "internet")
        10.0.0.0/30  10.0.1.0/30  10.0.2.0/30  10.0.3.0/30
              │          │            │            │
           srx01      srx02        srx03        srx04
            HUB       spoke        spoke        spoke
        192.168.1/24  .2/24        .3/24        .4/24   (LANs)

   srx01 st0.0 <══> srx02   srx01 st0.1 <══> srx03   srx01 st0.2 <══> srx04
```

| Device | Role | WAN | LAN |
|--------|------|-----|-----|
| srx01  | Hub + internet egress | 10.0.0.2/30 | 192.168.1.1/24 |
| srx02  | Spoke | 10.0.1.2/30 | 192.168.2.1/24 |
| srx03  | Spoke | 10.0.2.2/30 | 192.168.3.1/24 |
| srx04  | Spoke | 10.0.3.2/30 | 192.168.4.1/24 |
| CSR1   | WAN transit / sim-internet | four `/30` links | loopback 10.100.100.1 |

---

## Repository layout

| File | Purpose |
|------|---------|
| [`10-backhaul-design-overview.md`](10-backhaul-design-overview.md) | Design write-up — read first |
| `11-srx01-hub-backhaul-config.md` | Hub config (Junos, flat `set` format) |
| `12-srx02-spoke-backhaul-config.md` | Spoke config |
| `13-srx03-spoke-backhaul-config.md` | Spoke config |
| `14-srx04-spoke-backhaul-config.md` | Spoke config |
| `05-csr1-config.md` | CSR1 WAN transit router (Cisco IOS-XE) |
| `secrets.env.example` | Template for the local `secrets.env` holding the PSK |
| `network-diagram.html` | Interactive diagram — lab topology + the backhaul traffic flow |
| `CLAUDE.md` | Deployment instructions / context for Claude Code |

---

## Prerequisites

- Four SRX (vSRX or hardware) running a Junos release with route-based IPsec /
  IKEv2 support. This lab used vSRX **23.2R2.21**.
- One Cisco IOS-XE router (this lab used a CSR1000v) for the WAN fabric.
- Management reachability to every device (this lab uses out-of-band `fxp0` on
  `172.27.1.0/24`).

---

## Quick start

**1. Create your PSK file**

`secrets.env` is a plain-text file holding one variable, `IPSEC_PSK`, in
`NAME=value` form (no spaces around the `=`). It keeps the real key out of git so the
configs in this repo can ship with a placeholder instead. Copy the template and put
your key in it:

```bash
cp secrets.env.example secrets.env
# edit secrets.env so the line reads, for example:
#   IPSEC_PSK=Y0ur-Str0ng-PSK!-here
```

Use a strong key (20+ chars, mixed case, numbers, symbols), identical on every
device. Because `.gitignore` excludes `secrets.env`, this file stays local and is
never pushed.

**2. Deploy in order** — WAN fabric first, then hub, then spokes:

```
1. CSR1   → 05-csr1-config.md
2. srx01  → 11-srx01-hub-backhaul-config.md
3. srx02  → 12-srx02-spoke-backhaul-config.md
4. srx03  → 13-srx03-spoke-backhaul-config.md
5. srx04  → 14-srx04-spoke-backhaul-config.md
```

**3. Substitute the PSK** into each SRX config before applying (the configs ship
with an `$IPSEC_PSK` placeholder, never the real key):

```bash
source secrets.env
sed "s/\$IPSEC_PSK/$IPSEC_PSK/g" 11-srx01-hub-backhaul-config.md > /tmp/srx01-deploy.md
# apply /tmp/srx01-deploy.md to the device, then:
rm /tmp/srx01-deploy.md
```

`source secrets.env` loads `IPSEC_PSK` into your shell; the `sed` swaps the literal
`$IPSEC_PSK` placeholder (the `\$` keeps the shell from expanding the search term)
for the real key and writes a temporary deploy file. The original repo file is never
modified.

**Applying the deploy file to the SRX** — two ways:

*Option A — manually via the CLI.* Copy the block of `set` lines, then on the device:

```
ssh admin@172.27.1.50        # the SRX's fxp0 management IP
configure
# load set terminal, paste, Ctrl-D
commit check                 # validate
commit                       # apply
```

*Option B — with Claude Code.* Driven from Claude Code using the
[junos-mcp-server](https://github.com/Juniper/junos-mcp-server) MCP, which pushes
config over NETCONF. With the device in `devices.json` and NETCONF enabled
(`set system services netconf ssh`), ask Claude Code to load and commit the deploy
file. See `CLAUDE.md`.

Repeat for each SRX, using that device's management IP. Delete each
`/tmp/*-deploy.md` once applied — it contains the real key in cleartext.

---

## Validation

On the hub, expect **three IKE SAs UP** (one per spoke), **three IPsec SAs** bound to
`st0.0`/`st0.1`/`st0.2`, and the three static spoke-LAN routes resolving via the
correct tunnels.

```
# Internet backhaul — from a spoke, reach the sim-internet through the hub:
ping 10.100.100.1 source 192.168.2.1 count 5

# Spoke-to-spoke — backhauled and hairpinned through the hub (un-NAT'd):
ping 192.168.3.1 source 192.168.2.1 count 5
```

On the hub, `show security nat source rule all` shows the internet flows translated,
while spoke-to-spoke flows match the `VPN → VPN` policy with no translation. See
design doc §9 for the full procedure.

> **Heads-up — the `0.0.0.0/0` routing caveat.** vSRX ships a default route via
> `fxp0` for out-of-band management; a second `0.0.0.0/0` (into the tunnel on a
> spoke, or toward the WAN on the hub) ECMPs with it — traffic leaks out `fxp0` and
> NAT never applies. In production you'd put `fxp0` in its own management
> routing-instance. This lab instead uses specific routes (`10.100.100.1/32` and
> `192.168.0.0/16`) so they stay more-specific than the management default and NAT
> works. See design doc §6.

---

## Security note

The pre-shared key is **never** stored in this repository. Configs carry an
`$IPSEC_PSK` placeholder that is substituted at deploy time from a local,
git-ignored `secrets.env`. Use a strong PSK (20+ chars, mixed case, numbers,
symbols), identical on the hub and all spokes.
