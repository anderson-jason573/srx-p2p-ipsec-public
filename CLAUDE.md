# CLAUDE.md — SRX Static P2P Hub-and-Spoke Full-Tunnel Backhaul

Context and deployment instructions for Claude Code working in this repository.
Read the design overview before making changes:
[`10-backhaul-design-overview.md`](10-backhaul-design-overview.md).

---

## What this is

A Juniper **static point-to-point hub-and-spoke IPsec** lab in **full-tunnel
backhaul** mode: spokes send all non-local traffic up the tunnel to the hub, which
source-NATs internet-bound traffic out its WAN and hairpins spoke-to-spoke traffic
back out the destination spoke's tunnel un-NAT'd. Four vSRX (Junos **23.2R2.21**) +
one Cisco IOS-XE WAN router.

**Same backhaul behavior as the AutoVPN lab (`srx-autovpn-backhaul-public`), built a
different way:** explicit per-spoke tunnels (one IKE gateway by IP, one `st0` unit,
one static route each) instead of a single dynamic AutoVPN gateway with traffic
selectors and ARI. The defining tradeoff: **adding a spoke is a hub change here.**

This repo is **self-contained**: each config file is a complete device config, not a
diff against another scenario.

---

## Devices

| Device | Role | Mgmt (fxp0) | WAN (ge-0/0/0) | WAN peer | LAN (ge-0/0/1) |
|--------|------|-------------|----------------|----------|----------------|
| srx01  | Hub + internet egress | 172.27.1.50 | 10.0.0.2/30 | 10.0.0.1 | 192.168.1.1/24 |
| srx02  | Spoke | 172.27.1.51 | 10.0.1.2/30 | 10.0.1.1 | 192.168.2.1/24 |
| srx03  | Spoke | 172.27.1.52 | 10.0.2.2/30 | 10.0.2.1 | 192.168.3.1/24 |
| srx04  | Spoke | 172.27.1.54 | 10.0.3.2/30 | 10.0.3.1 | 192.168.4.1/24 |
| CSR1   | WAN transit / sim-internet | 172.27.1.53 | four `/30`s | — | loopback 10.100.100.1 |

Hub tunnel map: `st0.0`→srx02, `st0.1`→srx03, `st0.2`→srx04. Each spoke: `st0.0`→hub.

---

## Repo structure

| File | Device | Format |
|------|--------|--------|
| `10-backhaul-design-overview.md` | — | Design write-up (read first) |
| `11-srx01-hub-backhaul-config.md` | srx01 | Junos flat `set` |
| `12-srx02-spoke-backhaul-config.md` | srx02 | Junos flat `set` |
| `13-srx03-spoke-backhaul-config.md` | srx03 | Junos flat `set` |
| `14-srx04-spoke-backhaul-config.md` | srx04 | Junos flat `set` |
| `05-csr1-config.md` | CSR1 | Cisco IOS |
| `secrets.env.example` | — | PSK template |

---

## The PSK is never in git

Configs carry an `$IPSEC_PSK` placeholder. The real key lives only in a local,
git-ignored `secrets.env` (`.gitignore` excludes `secrets.env` and deploy artifacts).

Before applying any SRX config, substitute the placeholder:

```bash
source secrets.env
sed "s/\$IPSEC_PSK/$IPSEC_PSK/g" 11-srx01-hub-backhaul-config.md > /tmp/srx01-deploy.md
# apply /tmp/srx01-deploy.md to the device, then:
rm /tmp/srx01-deploy.md
```

The same PSK is used on the hub and every spoke (20+ chars, mixed case, numbers,
symbols). **Never commit `secrets.env`.**

---

## Deployment order

WAN fabric first, then hub, then spokes (spoke order doesn't matter):

```
1. CSR1   → 05-csr1-config.md      (conf t … end / write memory)
2. srx01  → 11-srx01-hub-backhaul-config.md
3. srx02  → 12-srx02-spoke-backhaul-config.md
4. srx03  → 13-srx03-spoke-backhaul-config.md
5. srx04  → 14-srx04-spoke-backhaul-config.md
```

Each SRX config block ends in `commit check` then `commit`.

---

## Live deploy runbook (automated apply via junos MCP)

This is the validated procedure for pushing the SRX configs to running vSRX with the
`junos` MCP server. CSR1 comes up first by hand (`05-csr1-config.md`); this runbook
covers the four SRX only. **Follow it end-to-end without asking** — every decision
that used to need a human is now a standing rule here.

**Device-name map (junos MCP `router_name` → mgmt IP).** The devices register with a
`-test` suffix, not the bare hostname:

| Config file | junos MCP name | Mgmt IP | Auth |
|-------------|----------------|---------|------|
| `11-srx01-hub-backhaul-config.md` | `srx01-test` | 172.27.1.50 | root + SSH key |
| `12-srx02-spoke-backhaul-config.md` | `srx02-test` | 172.27.1.51 | root + SSH key |
| `13-srx03-spoke-backhaul-config.md` | `srx03-test` | 172.27.1.52 | root + SSH key |
| `14-srx04-spoke-backhaul-config.md` | `srx04-test` | 172.27.1.54 | root + SSH key |

> Confirm with `get_router_list`. If a device refuses NETCONF on the first call, retry
> once — the error is usually transient (or a stale host key after a same-IP VM swap;
> see vSRX notes). Ports 22 and 830 should both be open.

**Devices arrive with base config already present** (interfaces, `fxp0`, the WAN `/30`
underlay routes). `load_and_commit_config` does a `load set` **merge**, so re-applying
is idempotent — overlapping lines just update (e.g. interface descriptions). You are
adding the IPsec / tunnel / NAT / spoke-route layer on top.

**Build each device's config text** (do not hand-transcribe — derive it from the file):

```bash
source secrets.env
# Pull only the active set-lines: this drops the ``` fences, the # comments, the
# commented-out specific-route alternatives, AND the trailing commit/commit check.
grep '^set ' 11-srx01-hub-backhaul-config.md \
  | sed "s|\$IPSEC_PSK|$IPSEC_PSK|g" \
  | sed 's|^set routing-options static route 0\.0\.0\.0/0 next-hop 10\.0\.0\.1$|set routing-options static route 10.100.100.1/32 next-hop 10.0.0.1|' \
  > /tmp/srx01-deploy.set            # HUB: swap default for /32

# Spokes: swap the tunnel default for the /32 + /16 pair
grep '^set ' 12-srx02-spoke-backhaul-config.md \
  | sed "s|\$IPSEC_PSK|$IPSEC_PSK|g" \
  | sed 's|^set routing-options static route 0\.0\.0\.0/0 next-hop st0\.0$|set routing-options static route 10.100.100.1/32 next-hop st0.0\nset routing-options static route 192.168.0.0/16 next-hop st0.0|' \
  > /tmp/srx02-deploy.set
```

Sanity-check before applying: `grep -c IPSEC_PSK` must be **0** (placeholder fully
substituted), and the only `next-hop` defaults present should be the `10.100.100.1/32`
(and `192.168.0.0/16` on spokes) lines — no bare `0.0.0.0/0` route.

**Apply** with `load_and_commit_config` (`config_format: set`). **Do not include the
`commit` / `commit check` lines** — the tool commits for you (and `grep '^set '`
already stripped them). The PSK is committed in cleartext and Junos re-encrypts it to
`$9$…` automatically. Order: **hub (`srx01-test`) first, then the three spokes** (spoke
order doesn't matter; they can go in parallel).

**Validate** (see Verification quick-reference below for exact commands + expected
output): on the hub — 3 IKE + 3 IPsec SAs **UP**, `show system core-dumps` **zero**,
`show security nat source rule all` shows `SNAT-INTERNET` hits; then data-path pings
from a spoke LAN gateway — `ping 10.100.100.1 source 192.168.2.1` (internet, NAT'd) and
`ping 192.168.3.1 source 192.168.2.1` (spoke-to-spoke, un-NAT'd). A brief duplicate SA
to a spoke right after commit is benign — both ends initiate at once under
`establish-tunnels immediately`, and it collapses on the next rekey.

> **Divergence note — do not "fix" this.** After a live deploy, the running config
> **intentionally differs** from the repo files on exactly one line per device: the
> files ship `0.0.0.0/0` active (for documentation/readability), while the running
> devices carry the `10.100.100.1/32` (+ `192.168.0.0/16` on spokes) specific-route
> form per the standing rule above. This is expected. Do **not** reconcile the devices
> back to `0.0.0.0/0`, and do **not** edit the repo files to match the devices, unless
> the design changes (e.g. `fxp0` is moved to a management routing-instance).

---

## Key facts — do not deviate

- **Anti-recursion route is mandatory on every spoke.** The spoke default points into
  `st0.0`, but the ESP packets carrying the tunnel are destined to the hub WAN IP
  (`10.0.0.2`). The host route `10.0.0.2/32 → <CSR /30 next-hop>` must stay
  more-specific than the default, or the tunnel recurses into itself and black-holes.
  See design §6.
- **Live deploy uses the specific-route form, not `0.0.0.0/0` — do not ask.** These
  vSRX images ship a management default `0.0.0.0/0 → 172.27.1.1 via fxp0` in `inet.0`.
  A second `0.0.0.0/0` (into the tunnel on a spoke, or toward CSR1 on the hub) **ECMPs**
  with it — traffic leaks out `fxp0` and NAT never applies. The repo files keep
  `0.0.0.0/0` **active for documentation**, but when applying to a live device you
  **must** swap it for the validated specific routes:
  - **Hub (srx01):** `0.0.0.0/0 → 10.0.0.1` ⟶ `10.100.100.1/32 → 10.0.0.1`
  - **Spokes:** `0.0.0.0/0 → st0.0` ⟶ `10.100.100.1/32 → st0.0` **and**
    `192.168.0.0/16 → st0.0`

  Only apply the literal `0.0.0.0/0` form if `fxp0` has first been moved to a management
  routing-instance (the production fix). This is a standing decision — apply the
  specific-route form automatically, don't surface it as a question. See the
  **Live deploy runbook** below.
- **The hub needs a static route per spoke LAN** (`192.168.x.0/24 → st0.n`). There is
  **no ARI** in a static design — nothing is installed automatically.
- **No traffic selectors.** Each VPN is route-based with the default proxy-id
  (`0.0.0.0/0` ↔ `0.0.0.0/0`); routing decides what each `st0` carries. Do **not** add
  traffic-selectors — that would narrow what the tunnel accepts and break backhaul.
- **Address-based IKE gateways.** Peers are pinned by WAN IP. There is no dynamic
  hostname / group-ike-id and no local/remote hostname identity — that machinery
  belongs to the AutoVPN lab, not this one.
- **Adding a 5th spoke = a hub edit:** new `st0.3`, new IKE gateway (by IP), new IPsec
  VPN, and new `192.168.5.0/24 → st0.3` route on srx01.
- **IKE debug log is `show log iked` / `show log iked-trace`** — not `kmd` on this
  platform.

---

## vSRX environment notes

- NIC driver must be `e1000` (for `ge-0/0/x` interface naming); enable promiscuous
  mode on the WAN bridge so IKE/ESP packets aren't dropped.
- SSH-as-root on a vSRX may land in the shell — run Junos commands via
  `cli -c "..."` from there, or use NETCONF.
- vSRX has no SFTP subsystem — transfer files with `ssh host 'cat > /tmp/f'`, not
  `scp`.
- After a same-IP VM swap, clear the stale `known_hosts` entry (the SSH host key
  changes).
- If the data plane shows 0 MB after boot, reboot the VM before configuring.

---

## Verification quick-reference

From the hub (srx01):

```
show security ike security-associations        # 3 SAs UP (10.0.1.2 / 10.0.2.2 / 10.0.3.2)
show security ipsec security-associations       # 3 SAs bound to st0.0 / st0.1 / st0.2
show route 192.168.2.0/24                        # static via st0.0 (and .3 via st0.1, .4 via st0.2)
show security nat source rule all                # SNAT-INTERNET hits for internet egress
show system core-dumps                           # must be zero — data plane stable
```

Data-path tests (always source from a LAN gateway):

```
ping 10.100.100.1 source 192.168.2.1 count 5     # spoke → internet via hub (NAT'd)
ping 192.168.3.1  source 192.168.2.1 count 5     # spoke → spoke via hub (un-NAT'd)
```
