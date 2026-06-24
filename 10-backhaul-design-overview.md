# SRX Static Point-to-Point Hub-and-Spoke — Full-Tunnel Backhaul Design

A Juniper **static point-to-point hub-and-spoke IPsec** lab where every spoke
**backhauls all non-local traffic** up its tunnel to a central hub. The hub
source-NATs internet-bound traffic out its WAN and hairpins spoke-to-spoke traffic
between tunnel interfaces un-NAT'd. Built on four vSRX firewalls (Junos OS
23.2R2.21) plus a Cisco IOS-XE router acting as the WAN transit / simulated
internet.

---

## 1. Topology and Addressing

```
                         ┌─────────────────────────┐
                         │  CSR1 (Cisco IOS-XE)     │
                         │  WAN transit router      │
                         │  loopback 10.100.100.1   │  ← "the internet"
                         └────────────┬────────────┘
                  10.0.0.0/30  10.0.1.0/30  10.0.2.0/30  10.0.3.0/30
                        │          │           │           │
                  ┌─────┴───┐  ┌───┴────┐  ┌───┴────┐  ┌───┴────┐
                  │ srx01   │  │ srx02  │  │ srx03  │  │ srx04  │
                  │  HUB    │  │ spoke  │  │ spoke  │  │ spoke  │
                  └────┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
              192.168.1.0/24  .2.0/24      .3.0/24     .4.0/24   (LANs)

   Three static P2P tunnels, one per spoke:
     srx01 st0.0 <══> srx02 st0.0
     srx01 st0.1 <══> srx03 st0.0
     srx01 st0.2 <══> srx04 st0.0
```

| Device | Role | Mgmt (fxp0) | WAN (ge-0/0/0) | WAN peer (CSR1) | LAN (ge-0/0/1) |
|--------|------|-------------|----------------|-----------------|----------------|
| srx01  | Hub + internet egress | 172.27.1.50 | 10.0.0.2/30 | 10.0.0.1 | 192.168.1.1/24 |
| srx02  | Spoke | 172.27.1.51 | 10.0.1.2/30 | 10.0.1.1 | 192.168.2.1/24 |
| srx03  | Spoke | 172.27.1.52 | 10.0.2.2/30 | 10.0.2.1 | 192.168.3.1/24 |
| srx04  | Spoke | 172.27.1.54 | 10.0.3.2/30 | 10.0.3.1 | 192.168.4.1/24 |
| CSR1   | WAN transit / sim-internet | 172.27.1.53 | four `/30` links | — | loopback 10.100.100.1 |

- **WAN underlay:** each SRX connects to CSR1 over a dedicated `/30`. CSR1 routes
  between all four `/30`s, so any SRX WAN IP can reach any other — this is the
  transport the IPsec tunnels ride over.
- **Management:** out-of-band on `172.27.1.0/24` via `fxp0`. Never used for tunnel
  traffic.
- **"The internet":** CSR1's loopback `10.100.100.1` stands in for an upstream
  internet destination. CSR1 has the hub's `10.0.0.0/30` connected, so it can
  return traffic to the hub's NAT address (`10.0.0.2`) with no extra config.
- **Tunnel interfaces:** `st0` units are **unnumbered** point-to-point — routing is
  handled entirely by static routes, so no IP is needed on the tunnel.

---

## 2. Static Point-to-Point Fundamentals (how the tunnels form)

In this design the hub has **no dynamic gateway**. Each spoke is an explicitly
configured peer:

- **One IKE gateway per spoke**, identified by the spoke's **WAN IP address**
  (`address 10.0.x.2`). There is no `dynamic hostname` / `ike-user-type
  group-ike-id`, and no local/remote hostname identities — peers are pinned by IP.
- **IKEv2 / IPsec.** Phase 1: pre-shared key, DH group 14, SHA-256, AES-256-CBC,
  `v2-only`. Phase 2: ESP, AES-256-GCM, PFS group 14, 3600 s lifetime. TCP MSS
  clamped to 1350. (Same crypto as the AutoVPN lab.)
- **One bound `st0` unit per tunnel.** The hub carries `st0.0` (→srx02), `st0.1`
  (→srx03), `st0.2` (→srx04); each spoke carries a single `st0.0` to the hub.
- **No traffic selectors.** Each VPN is a plain **route-based** tunnel. The
  negotiated proxy-id defaults to `0.0.0.0/0` ↔ `0.0.0.0/0`, so a single SA per
  spoke can carry internet-bound *and* inter-spoke traffic — **routing**, not a
  selector, decides what enters each `st0`.
- **No Auto Route Insertion.** The hub needs an **explicit static route** to each
  spoke LAN (`192.168.x.0/24 → st0.n`). Nothing is installed automatically.

### Static hub-and-spoke vs. AutoVPN — same backhaul, different mechanism

| | AutoVPN backhaul ([`srx-autovpn-backhaul-public`](https://github.com/anderson-jason573/srx-autovpn-backhaul-public)) | **Static P2P hub-spoke (this lab)** |
|---|---|---|
| Hub gateways | One dynamic `group-ike-id` gateway | **One static gateway per spoke (by IP)** |
| Hub tunnel interfaces | Single shared `st0.0` | **One `st0` unit per spoke** |
| Peer identity | `hostname *.homelab.local` | **Peer WAN IP address** |
| What scopes the tunnel | Traffic selectors (`local-ip`/`remote-ip`) | **Routing only — no selectors** |
| Hub → spoke-LAN routes | Auto Route Insertion (`ARI-TS`) | **Static, one route per spoke** |
| Add a new spoke | **Zero hub change** | **Hub change: +gateway +VPN +`st0` +route** |
| Spoke-to-spoke | Hairpin on shared `st0.0` | **Hairpin across two `st0` units** |
| Backhaul behavior, NAT, anti-recursion | — | **Identical** |

> **Authentication — lab PSK vs. production PKI.** This lab authenticates IKE with a
> single shared **pre-shared key** across the hub and all spokes (kept out of git as
> `$IPSEC_PSK`; see §8). That keeps the focus on the topology and backhaul mechanics,
> but it is not production practice. In production, prefer **certificate-based (PKI)
> authentication** with a per-device identity, or at minimum strong, unique per-tunnel
> PSKs held in a secrets manager with rotation.

---

## 3. Design Rationale

### 3.1 When is static point-to-point the right call?

Static per-spoke tunnels are the simplest, most explicit way to build a
hub-and-spoke overlay, and they're the right tool when:

- **The spoke count is small and fairly static** (a handful of sites). The hub edit
  required to add a spoke is trivial at this scale.
- **You want every tunnel visible in the config** — each peer, key, and route is
  spelled out, which some operators and auditors prefer over a dynamic gateway whose
  membership is implicit.
- **Spokes are third-party or mixed-vendor** and you're pinning each by IP anyway.

### 3.2 Where it stops scaling — and what to switch to

The cost is **hub churn**: every spoke you add is a hub configuration change (a new
IKE gateway, IPsec VPN, `st0` unit, and static route). At tens of sites this becomes
error-prone and operationally heavy. That is exactly the problem **AutoVPN** solves —
a single dynamic gateway accepts any spoke with no hub edit, and ARI installs the
spoke routes automatically. The
[`srx-autovpn-backhaul-public`](https://github.com/anderson-jason573/srx-autovpn-backhaul-public)
repo demonstrates the same backhaul with that zero-touch-hub model.

| | Static P2P hub-spoke | AutoVPN + traffic selectors |
|---|---|---|
| Hub config changes per new spoke | One block (gw + vpn + st0 + route) | None |
| Practical spoke count | Small (≈ <5, operationally) | Thousands (platform-bound) |
| Routing to spoke LANs | Static, manual | ARI (automatic) |
| Config explicitness | Every tunnel visible | Membership implicit/dynamic |
| Best for | Few, stable, explicit sites | Many or churning sites |

### 3.3 Point-to-point st0 mode

Every `st0` unit is in the default **point-to-point** mode (no `multipoint`
keyword) — each unit terminates exactly one peer. The hub simply has several of
them. `st0` units are **unnumbered**; routing is by static route, so no tunnel IP is
required.

---

## 4. Split Tunnel vs. Full-Tunnel Backhaul

A conventional spoke runs a **split tunnel**: only hub-LAN-bound traffic enters the
IPsec tunnel; internet traffic breaks out locally at each spoke; spokes never talk to
each other.

This design implements **full-tunnel backhaul** instead: a spoke sends
**everything that is not local to its own LAN** up the tunnel to the hub. The hub
then:

- **Source-NATs** internet-bound traffic out its WAN toward CSR1 (the simulated
  internet)
- **Hairpins** spoke-to-spoke traffic out the destination spoke's tunnel (un-NAT'd)

Design intent, stated plainly: **if traffic is not local to a spoke, it goes to
the hub.**

```
        192.168.2.10 (srx02 LAN host)
              │  dest = 10.100.100.1 (internet)  OR  192.168.3.10 (another spoke)
              ▼
        srx02  ── default route 0.0.0.0/0 via st0.0 ──► IPsec tunnel
              │
              ▼
        srx01 HUB
          ├─ internet-bound → source-NAT to 10.0.0.2 → ge-0/0/0 → CSR1
          └─ spoke-bound (192.168.3.0/24) → static route via st0.1 → srx03 (no NAT)
```

The differences from a split tunnel are confined to four things: the spoke's default
route into the tunnel, hub egress routing/NAT, two added hub security policies, and
the hub's per-spoke static routes. Everything else — topology, addressing,
IKE/IPsec parameters, the per-spoke tunnel mechanics — is standard route-based IPsec.

---

## 5. The Per-Spoke Tunnel and Routing (the core of it)

Because there are no traffic selectors, **routing is the entire story** — it decides
what each `st0` carries.

### Spoke side
Each spoke has exactly one tunnel and pushes everything non-local into it:

| Route | Purpose |
|---|---|
| `0.0.0.0/0 → st0.0` | Default into the tunnel — internet, hub LAN, and other spokes |
| `10.0.0.2/32 → <CSR /30>` | **Anti-recursion** — ESP to the hub WAN must NOT enter the tunnel |
| WAN `/30`s `→ <CSR /30>` | Underlay reachability |

A single route-based SA (proxy-id `0.0.0.0/0`) carries all of it.

### Hub side
The hub terminates three tunnels and must route each spoke's LAN into the matching
`st0` unit — **manually**, since there is no ARI:

| Route | Purpose |
|---|---|
| `192.168.2.0/24 → st0.0` | Reach / return to srx02 (also receives srx-to-srx02 hairpin) |
| `192.168.3.0/24 → st0.1` | Reach / return to srx03 |
| `192.168.4.0/24 → st0.2` | Reach / return to srx04 |
| `0.0.0.0/0 → 10.0.0.1` | Internet egress for de-encapsulated spoke traffic |
| WAN `/30`s `→ 10.0.0.1` | Reach each spoke's WAN IP to build its tunnel |

Spoke-to-spoke needs **no special tunnel config**: srx02→srx03 traffic follows
srx02's default into `st0.0`, arrives at the hub, matches the hub's
`192.168.3.0/24 → st0.1` route, and leaves on the srx03 tunnel. Because all three
`st0` units are in the hub's **VPN** zone, that hairpin is a `VPN → VPN` flow (§7).

---

## 6. Routing Changes and the Two Gotchas

### Spoke

| | Split tunnel | Full-tunnel backhaul |
|---|---|---|
| Tunnel route | `192.168.1.0/24 → st0.0` (hub LAN only) | **`0.0.0.0/0 → st0.0`** (default into tunnel) |
| Hub WAN host route | `10.0.0.2/32 → <CSR /30>` | **same — and now CRITICAL** |
| WAN `/30` routes | via `<CSR /30>` | same |

**The anti-recursion route is the #1 gotcha of full tunnel.** The spoke default now
points into `st0.0`, but the ESP packets that *carry* the tunnel are destined to the
hub's WAN IP (`10.0.0.2`). If that traffic also followed the default into the tunnel
you'd get infinite recursion and an instant black-hole. The host route
`10.0.0.2/32 → <CSR /30 next-hop>` (and the connected WAN `/30`) must stay
more-specific than the new default. Keep them.

### Hub

| | Split tunnel | Full-tunnel backhaul |
|---|---|---|
| WAN `/30` routes | via `10.0.0.1` | same |
| Spoke LAN routes | `192.168.x.0/24 → st0.n` (static) | same (static — no ARI) |
| Default route | none | **add `0.0.0.0/0 → 10.0.0.1`** (egress for de-encapsulated internet traffic) |

> **Caveat — competing management default route (gotcha #2).** The vSRX image used in
> this lab ships a **management default route** `0.0.0.0/0 → 172.27.1.1 via fxp0` in
> `inet.0` by default (not in the configs here). This collides with the `0.0.0.0/0`
> routing changes above:
>
> - Adding a second `0.0.0.0/0` (via `st0.0` on a spoke, or via `10.0.0.1` on the
>   hub) does **not** override it — Junos installs both next-hops as **ECMP**, so
>   half the traffic would wrongly egress `fxp0`, and the NAT / `untrust`-zone
>   security policy would not even apply. *Removing* the management default risks
>   cutting the out-of-band management path back to the device.
> - **Production fix:** put management (`fxp0`) in a dedicated routing-instance (a
>   management VRF) so `inet.0`'s default can legitimately point into the tunnel /
>   WAN. Then the `0.0.0.0/0` routes above are correct exactly as written.
> - **Lab shortcut (validated):** instead of a full default, route the
>   *simulated-internet destination* specifically — `10.100.100.1/32 → st0.0` on the
>   spoke and `10.100.100.1/32 → 10.0.0.1` on the hub. Each spoke also carries
>   `192.168.0.0/16 → st0.0` so hub-LAN and spoke-to-spoke traffic backhauls the same
>   way. Being more-specific than the management default, these exercise the full
>   backhaul + NAT data path without disturbing management. The config files carry the
>   production `0.0.0.0/0` form plus these specific-route alternatives as a commented
>   note.

---

## 7. Hub NAT and Security Policy Changes

### Source NAT (internet egress only)

The hub translates spoke private sources to its own routable WAN IP so the upstream
has an address to return traffic to. PAT to the egress interface:

```
set security nat source rule-set VPN-BACKHAUL from zone VPN
set security nat source rule-set VPN-BACKHAUL to zone untrust
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET match source-address 192.168.0.0/16
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET match destination-address 0.0.0.0/0
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET then source-nat interface
```

The rule-set is scoped `from zone VPN to zone untrust`, so it matches **only internet
egress**. All three spoke tunnels are in the VPN zone, so this one rule-set covers
every spoke. Spoke-to-spoke (`VPN → VPN`) and spoke-to-hub-LAN (`VPN → trust`) never
match it and stay un-NAT'd — real private source IPs are preserved between sites.

> Hub-LAN hosts (`192.168.1.0/24`) reaching the internet are `trust → untrust` and
> are *not* covered by this rule-set. To make the hub the single NAT egress for its
> own LAN too, add a parallel `from zone trust to zone untrust` rule. Out of scope for
> the stated requirement (spoke backhaul), so not included by default.

### Security policies (hub)

| Policy | Split tunnel | Full-tunnel backhaul |
|--------|--------------|----------------------|
| `trust → untrust` | permit | same |
| `trust → VPN` | permit | same |
| `VPN → trust` | permit | same |
| `VPN → untrust` | — | **add permit** (spoke internet egress) |
| `VPN → VPN` | — | **add permit** (spoke-to-spoke hairpin between st0 units) |

All three tunnel interfaces share one **VPN** zone, so the spoke-to-spoke hairpin
(srx02's `st0.0` → srx03's `st0.1`) is an **intra-zone** `VPN → VPN` flow — one
policy covers every spoke pair. Return traffic for both NAT'd internet flows and
inter-spoke flows is handled by the stateful session table — no reverse policy is
required.

### Security policies (spoke)

No changes. `trust → VPN` (outbound) and `VPN → trust` (inbound, incl. traffic from
another spoke arriving via the hub) already permit. Under full tunnel the spoke's
`trust → untrust` policy is effectively dead (no local breakout) but is harmless to
leave.

---

## 8. Deployment Order

Deploy CSR1 first (the WAN fabric must be up before any SRX can reach its peers),
then the hub, then the spokes in any order:

```
1. CSR1   (WAN transit) → 05-csr1-config.md
2. srx01  (hub)         → 11-srx01-hub-backhaul-config.md
3. srx02  (spoke)       → 12-srx02-spoke-backhaul-config.md
4. srx03  (spoke)       → 13-srx03-spoke-backhaul-config.md
5. srx04  (spoke)       → 14-srx04-spoke-backhaul-config.md
```

The pre-shared key is kept out of the config files as an `$IPSEC_PSK` placeholder
and substituted at deploy time from a local `secrets.env` (see the README and
`secrets.env.example`). The same PSK is used on the hub and every spoke.

---

## 9. Validation

Bring-up checks on the **hub** — expect three IKE SAs UP (one per spoke), three IPsec
SAs (bound to `st0.0`/`st0.1`/`st0.2`), and the three static spoke-LAN routes
resolving via the correct tunnel interfaces, with a stable data plane (no core
dumps).

> Validate using the `/32` + `/16` lab routing form rather than a real default route
> (see the management-default caveat in §6): on each spoke, `10.100.100.1/32 → st0.0`
> (sim-internet) and `192.168.0.0/16 → st0.0` (hub LAN + all other spoke LANs, for
> spoke-to-spoke). These stay more-specific than the image's management default and
> exercise the full backhaul + NAT + hairpin data path without disturbing management.

### Internet backhaul

From a spoke LAN host, reach the simulated internet (CSR1 loopback `10.100.100.1`):

```
# sourced from the spoke LAN gateway:
ping 10.100.100.1 source 192.168.2.1 count 5     # on the spoke
```

On the **hub**, confirm the translation and the flow path:

```
show security flow session                       # expect 192.168.2.x -> 10.100.100.1, xlated to 10.0.0.2
show security nat source rule all                # SNAT-INTERNET hit count incrementing
show route 192.168.2.0/24                         # static, via st0.0
show security ipsec security-associations         # SAs up; data plane stable, zero cores
```

### Spoke-to-spoke

```
# from srx02 LAN, reach srx03 LAN, backhauled through the hub:
ping 192.168.3.1 source 192.168.2.1 count 5       # on srx02
```

On the hub, the session should show `192.168.2.x -> 192.168.3.x` entering on `st0.0`
and leaving on `st0.1` (zone `VPN → VPN`), **with no NAT translation** applied.

---

## 10. Caveats and Tradeoffs

1. **Anti-recursion route (see §6)** — the single most common way full tunnel
   breaks. Each spoke must keep a more-specific route to the hub's WAN IP via the
   physical underlay.
2. **Adding a spoke is a hub change.** Unlike AutoVPN, a new spoke requires a new IKE
   gateway, IPsec VPN, `st0` unit, and static route on the hub. This is the defining
   tradeoff of the static approach — fine for a few stable sites, painful at scale.
3. **No local breakout — everything hairpins through the hub.** All spoke internet
   traffic concentrates on the hub's WAN link, CPU (encrypt/decrypt), and NAT table.
   The upside — and usually the motivation — is **centralized egress**: all internet
   traffic can be inspected/filtered/logged at one point (UTM/IDP at the hub).
4. **MTU / MSS** — backhauling large flows over ESP makes fragmentation more likely.
   The `tcp-mss ipsec-vpn 1350` clamp is retained; lower it if PMTU issues appear
   with the added NAT.
5. **Spoke-to-spoke hairpin** enters and leaves the hub on *different* `st0` units
   (unlike the AutoVPN lab's single shared `st0.0`). The `VPN → VPN` policy permits it
   because all tunnel interfaces share the VPN zone.
6. **Lab "internet" = CSR1 loopback `10.100.100.1`.** CSR1 has the `10.0.0.0/30` link
   connected, so it can return traffic to the hub's NAT address (`10.0.0.2`) without
   extra CSR config.

---

## 11. Files in This Repository

| File | Device | Contents |
|------|--------|----------|
| `10-backhaul-design-overview.md` | All | This document |
| `11-srx01-hub-backhaul-config.md` | srx01 | Hub — three per-spoke tunnels, static spoke routes, source NAT, `VPN→untrust` + `VPN→VPN` policies |
| `12-srx02-spoke-backhaul-config.md` | srx02 | Spoke — single tunnel to hub, default route via `st0.0`, anti-recursion |
| `13-srx03-spoke-backhaul-config.md` | srx03 | Spoke — same pattern |
| `14-srx04-spoke-backhaul-config.md` | srx04 | Spoke — same pattern |
| `05-csr1-config.md` | CSR1 | WAN transit router / simulated internet |
| `secrets.env.example` | — | Template for the local `secrets.env` holding `IPSEC_PSK` |
| `network-diagram.html` | — | Interactive topology + backhaul traffic-flow diagram |

---

## 12. Common Commands and Troubleshooting

General-purpose Junos commands for operating and troubleshooting route-based IPsec
VPNs on SRX. These are not specific to this lab — they apply to any SRX IKE/IPsec
deployment. See the Juniper references in §13 for full command documentation.

### Tunnel status

All are operational-mode `show` commands, safe to run at any time:

| Command | What it shows |
|---------|---------------|
| `show security ike security-associations` | Phase 1 (IKE) SA state, peers, and IKE version |
| `show security ike security-associations detail` | Per-SA crypto, lifetimes, role, and identity detail |
| `show security ipsec security-associations` | Phase 2 (IPsec) SA state and the bound tunnel interface |
| `show security ipsec security-associations detail` | Proxy-IDs, protocol, lifetimes, and the SPIs per SA |
| `show security ipsec statistics` | Per-tunnel ESP encap/decap counters and error counts |
| `show security ipsec inactive-tunnels` | Tunnels that are configured but not currently established |

### Routing, policy, and NAT

| Command | What it shows |
|---------|---------------|
| `show route <prefix>` | Which next-hop / tunnel interface a destination resolves to |
| `show security flow session` | Live sessions, the in/out interfaces, and any NAT translation |
| `show security policies` / `show security match-policies` | Configured policy and which policy a given flow matches |
| `show security nat source rule all` | Source-NAT rule hit counts and translation detail |
| `show security zones` | Interface-to-zone bindings (including `st0` units) |

### Debugging IKE/IPsec negotiation

When an SA won't establish, enable IKE tracing and read the log:

```
set security ike traceoptions file ike-trace
set security ike traceoptions flag ike
set security ike traceoptions level detail
commit
```

```
show log ike-trace            # traceoptions output
clear security ike security-associations       # force Phase 1 to renegotiate
clear security ipsec security-associations     # force Phase 2 to renegotiate
```

> **IKE log daemon varies by platform/release.** On SRX platforms running the
> `iked` process (the modern IKE daemon, including recent vSRX releases) the live
> daemon log is `show log iked`; older releases use the `kmd` process and
> `show log kmd`. Configured `traceoptions` write to whatever filename you set
> regardless of daemon.

### General troubleshooting flow

| Stage | Symptom | Common causes |
|-------|---------|---------------|
| Underlay | Peers can't reach each other | Routing/firewall on the transport; verify with `ping` between WAN IPs |
| Phase 1 (IKE) | No IKE SA, or stuck negotiating | Pre-shared-key mismatch, IKE proposal/DH-group mismatch, wrong peer address or IKE identity, IKEv1-vs-IKEv2 mismatch |
| Phase 2 (IPsec) | IKE SA up but no IPsec SA | IPsec proposal/PFS mismatch, proxy-ID or traffic-selector mismatch between peers |
| Data plane | Tunnel up but traffic doesn't pass | Missing/incorrect route into the `st0` interface, security policy not permitting the flow, or `st0` in the wrong zone |
| Fragmentation | Large flows fail, small ones work | Tunnel MTU/MSS — clamp TCP MSS (`security flow tcp-mss ipsec-vpn`) to allow for ESP overhead |

---

## 13. References

- Juniper Networks — *IPsec VPN User Guide (Junos OS)*
  https://www.juniper.net/documentation/us/en/software/junos/vpn-ipsec/index.html

- Juniper Networks — *Route-Based IPsec VPNs*
  https://www.juniper.net/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/security-route-based-ipsec-vpns.html

- Juniper Networks — *IPsec VPN with Multiple Sites (Hub-and-Spoke)*
  https://www.juniper.net/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/security-ipsec-vpn-hub-and-spoke.html

- Juniper Networks — *IPsec VPN Configuration Overview*
  https://www.juniper.net/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/security-ipsec-vpn-configuration-overview.html

- Cisco — *IOS-XE Configuration Guide*
  https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpnips/configuration/xe-16/sec-sec-for-vpns-w-ipsec-xe-16-book.html
