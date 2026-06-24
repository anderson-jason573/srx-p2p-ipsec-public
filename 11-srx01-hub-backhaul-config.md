# srx01 — Static Hub Configuration (Full-Tunnel Backhaul)
## Junos OS 23.2R2.21 | Role: Hub + Internet Egress

> Complete hub configuration for the **static point-to-point hub-and-spoke**
> backhaul scenario. The hub terminates each spoke on its **own** `st0` unit
> (`st0.0`/`st0.1`/`st0.2`), source-NATs spoke internet-bound traffic out its WAN,
> and hairpins spoke-to-spoke traffic between tunnel interfaces. For the design
> rationale see [`10-backhaul-design-overview.md`](10-backhaul-design-overview.md).

---

## Device Summary

| Parameter        | Value              |
|------------------|--------------------|
| Hostname         | srx01              |
| Role             | Hub + Internet Egress |
| fxp0 (mgmt)      | 172.27.1.50/24     |
| ge-0/0/0 (WAN)   | 10.0.0.2/30        |
| ge-0/0/1 (LAN)   | 192.168.1.1/24     |
| st0.0 (tunnel)   | unnumbered (P2P) → srx02 |
| st0.1 (tunnel)   | unnumbered (P2P) → srx03 |
| st0.2 (tunnel)   | unnumbered (P2P) → srx04 |
| WAN peer (CSR1)  | 10.0.0.1           |
| NAT egress       | source-nat interface (PAT to 10.0.0.2) |

---

## Design Notes

srx01 is the hub **and** the single internet egress point for all spokes. Unlike the
AutoVPN hub (one dynamic gateway, one shared `st0.0`, traffic selectors + ARI), this
hub defines **one static tunnel per spoke** — a separate IKE gateway (by peer WAN IP),
IPsec VPN, and bound `st0` unit each. Routing to spoke LANs is **static**, not ARI.

What makes this the full-tunnel hub:
- Three route-based VPNs, one per spoke, each with **no traffic selector** — the
  default proxy-id (`0.0.0.0/0` ↔ `0.0.0.0/0`) lets each tunnel carry any
  source/destination, which is what allows internet + spoke-to-spoke through one SA.
- A default route `0.0.0.0/0 → 10.0.0.1` sends de-encapsulated internet traffic to CSR1.
- Static routes to each spoke LAN (`192.168.x.0/24 → st0.n`) — required because there
  is no Auto Route Insertion in a static design.
- Source NAT rule-set `VPN-BACKHAUL` (zone VPN → untrust) PATs spoke sources to the WAN IP.
- Security policies `VPN → untrust` (internet egress) and `VPN → VPN` (spoke-to-spoke
  hairpin across the three `st0` units, all in the VPN zone).

> **Adding a spoke is a hub change here.** A fifth spoke means a new `st0.3`, a new IKE
> gateway, a new IPsec VPN, and a new `192.168.5.0/24 → st0.3` route on this device —
> the cost of the static approach versus AutoVPN's zero-touch hub.

---

## Configuration — Flat Set Format

> **Before applying:** Substitute `$IPSEC_PSK` before pasting:
> ```bash
> source secrets.env
> sed "s/\$IPSEC_PSK/$IPSEC_PSK/g" 11-srx01-hub-backhaul-config.md > /tmp/srx01-deploy.md
> ```
> Apply from `/tmp/srx01-deploy.md`, then `rm /tmp/srx01-deploy.md`.

```
# ============================================================
# srx01 — Static Hub (FULL-TUNNEL BACKHAUL)
# Junos OS 23.2R2.21
# Per-spoke static P2P tunnels — hub is the internet egress
# ============================================================

# --- System ---
set system host-name srx01
set system services ssh
set system services netconf ssh

# --- Management interface (out-of-band) ---
set interfaces fxp0 unit 0 family inet address 172.27.1.50/24

# --- WAN interface (P2P to CSR1 gi2) ---
set interfaces ge-0/0/0 description "WAN P2P to CSR1"
set interfaces ge-0/0/0 unit 0 family inet address 10.0.0.2/30

# --- LAN interface ---
set interfaces ge-0/0/1 description "LAN - Trust Zone"
set interfaces ge-0/0/1 unit 0 family inet address 192.168.1.1/24

# --- Tunnel interfaces (point-to-point, unnumbered — one per spoke) ---
set interfaces st0 unit 0 description "P2P tunnel to srx02"
set interfaces st0 unit 0 family inet
set interfaces st0 unit 1 description "P2P tunnel to srx03"
set interfaces st0 unit 1 family inet
set interfaces st0 unit 2 description "P2P tunnel to srx04"
set interfaces st0 unit 2 family inet

# ============================================================
# IKE Phase 1 — shared proposal/policy, one gateway per spoke
# ============================================================

set security ike proposal IKE-PROP authentication-method pre-shared-keys
set security ike proposal IKE-PROP dh-group group14
set security ike proposal IKE-PROP authentication-algorithm sha-256
set security ike proposal IKE-PROP encryption-algorithm aes-256-cbc
set security ike proposal IKE-PROP lifetime-seconds 86400

set security ike policy IKE-POL mode main
set security ike policy IKE-POL proposals IKE-PROP
set security ike policy IKE-POL pre-shared-key ascii-text "$IPSEC_PSK"

# One gateway per spoke — address-based (no dynamic hostname / group-ike-id)
set security ike gateway GW-srx02 ike-policy IKE-POL
set security ike gateway GW-srx02 address 10.0.1.2
set security ike gateway GW-srx02 external-interface ge-0/0/0.0
set security ike gateway GW-srx02 version v2-only

set security ike gateway GW-srx03 ike-policy IKE-POL
set security ike gateway GW-srx03 address 10.0.2.2
set security ike gateway GW-srx03 external-interface ge-0/0/0.0
set security ike gateway GW-srx03 version v2-only

set security ike gateway GW-srx04 ike-policy IKE-POL
set security ike gateway GW-srx04 address 10.0.3.2
set security ike gateway GW-srx04 external-interface ge-0/0/0.0
set security ike gateway GW-srx04 version v2-only

# ============================================================
# IPsec Phase 2 — shared proposal/policy, one VPN per spoke
# ============================================================

set security ipsec proposal IPSEC-PROP protocol esp
set security ipsec proposal IPSEC-PROP encryption-algorithm aes-256-gcm
set security ipsec proposal IPSEC-PROP lifetime-seconds 3600

set security ipsec policy IPSEC-POL perfect-forward-secrecy keys group14
set security ipsec policy IPSEC-POL proposals IPSEC-PROP

# One route-based VPN per spoke, each bound to its own st0 unit.
# NO traffic-selector — default proxy-id 0.0.0.0/0 <-> 0.0.0.0/0 lets each tunnel
# carry internet-bound AND spoke-to-spoke traffic. Routing (below) decides what
# enters each st0 unit.
set security ipsec vpn VPN-srx02 bind-interface st0.0
set security ipsec vpn VPN-srx02 ike gateway GW-srx02
set security ipsec vpn VPN-srx02 ike ipsec-policy IPSEC-POL
set security ipsec vpn VPN-srx02 establish-tunnels immediately

set security ipsec vpn VPN-srx03 bind-interface st0.1
set security ipsec vpn VPN-srx03 ike gateway GW-srx03
set security ipsec vpn VPN-srx03 ike ipsec-policy IPSEC-POL
set security ipsec vpn VPN-srx03 establish-tunnels immediately

set security ipsec vpn VPN-srx04 bind-interface st0.2
set security ipsec vpn VPN-srx04 ike gateway GW-srx04
set security ipsec vpn VPN-srx04 ike ipsec-policy IPSEC-POL
set security ipsec vpn VPN-srx04 establish-tunnels immediately

# TCP MSS clamping for IPsec overhead
set security flow tcp-mss ipsec-vpn mss 1350

# ============================================================
# Security Zones
# ============================================================

# untrust — WAN facing
set security zones security-zone untrust host-inbound-traffic system-services ike
set security zones security-zone untrust host-inbound-traffic system-services ping
set security zones security-zone untrust interfaces ge-0/0/0.0

# trust — LAN
set security zones security-zone trust host-inbound-traffic system-services all
set security zones security-zone trust interfaces ge-0/0/1.0

# VPN — all three spoke tunnels share this overlay zone
set security zones security-zone VPN host-inbound-traffic system-services ping
set security zones security-zone VPN interfaces st0.0
set security zones security-zone VPN interfaces st0.1
set security zones security-zone VPN interfaces st0.2

# ============================================================
# Security Policies
# ============================================================

# trust -> untrust: default permit (internet access for hub LAN)
set security policies from-zone trust to-zone untrust policy default-permit match source-address any
set security policies from-zone trust to-zone untrust policy default-permit match destination-address any
set security policies from-zone trust to-zone untrust policy default-permit match application any
set security policies from-zone trust to-zone untrust policy default-permit then permit

# trust -> VPN: hub LAN to spokes
set security policies from-zone trust to-zone VPN policy trust-to-vpn match source-address any
set security policies from-zone trust to-zone VPN policy trust-to-vpn match destination-address any
set security policies from-zone trust to-zone VPN policy trust-to-vpn match application any
set security policies from-zone trust to-zone VPN policy trust-to-vpn then permit

# VPN -> trust: spokes to hub LAN
set security policies from-zone VPN to-zone trust policy vpn-to-trust match source-address any
set security policies from-zone VPN to-zone trust policy vpn-to-trust match destination-address any
set security policies from-zone VPN to-zone trust policy vpn-to-trust match application any
set security policies from-zone VPN to-zone trust policy vpn-to-trust then permit

# VPN -> untrust: backhauled spoke traffic out to the internet (gets source-NAT'd)
set security policies from-zone VPN to-zone untrust policy vpn-to-internet match source-address any
set security policies from-zone VPN to-zone untrust policy vpn-to-internet match destination-address any
set security policies from-zone VPN to-zone untrust policy vpn-to-internet match application any
set security policies from-zone VPN to-zone untrust policy vpn-to-internet then permit

# VPN -> VPN: spoke-to-spoke hairpin between st0 units (un-NAT'd, private-to-private)
set security policies from-zone VPN to-zone VPN policy spoke-to-spoke match source-address any
set security policies from-zone VPN to-zone VPN policy spoke-to-spoke match destination-address any
set security policies from-zone VPN to-zone VPN policy spoke-to-spoke match application any
set security policies from-zone VPN to-zone VPN policy spoke-to-spoke then permit

# ============================================================
# Source NAT — internet egress for backhauled spoke traffic
# ============================================================

# PAT spoke private sources to the WAN egress interface IP (10.0.0.2).
# Scoped zone VPN -> untrust, so ONLY internet egress is translated. Spoke-to-spoke
# (VPN -> VPN) and spoke-to-hub-LAN (VPN -> trust) never match and stay un-NAT'd.
set security nat source rule-set VPN-BACKHAUL from zone VPN
set security nat source rule-set VPN-BACKHAUL to zone untrust
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET match source-address 192.168.0.0/16
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET match destination-address 0.0.0.0/0
set security nat source rule-set VPN-BACKHAUL rule SNAT-INTERNET then source-nat interface

# ============================================================
# Routing
# ============================================================

# WAN underlay — reach each spoke's WAN /30 via CSR1 so tunnels can build.
# (10.0.0.0/30 is connected on ge-0/0/0.)
set routing-options static route 10.0.1.0/30 next-hop 10.0.0.1
set routing-options static route 10.0.2.0/30 next-hop 10.0.0.1
set routing-options static route 10.0.3.0/30 next-hop 10.0.0.1

# Spoke LAN routes — STATIC, one per spoke (no ARI in a static design).
# These send return traffic (and spoke-to-spoke hairpin) into the correct tunnel.
set routing-options static route 192.168.2.0/24 next-hop st0.0
set routing-options static route 192.168.3.0/24 next-hop st0.1
set routing-options static route 192.168.4.0/24 next-hop st0.2

# Default route to the internet via CSR1 — egress path for de-encapsulated spoke
# traffic. Spoke LAN /24s remain more-specific (via st0.x), so this only catches
# true internet-bound traffic.
# CAVEAT: many vSRX images ship a management default `0.0.0.0/0 -> 172.27.1.1 via fxp0`
# in inet.0. This line would ECMP with it (traffic leaking out fxp0, NAT not applying).
# Move fxp0 to a management routing-instance in production, OR for lab validation use a
# specific destination route instead, e.g.:
#   set routing-options static route 10.100.100.1/32 next-hop 10.0.0.1   (sim-internet)
# See 10-backhaul-design-overview.md §6. Validated with the /32 form.
set routing-options static route 0.0.0.0/0 next-hop 10.0.0.1

# ============================================================
# Commit
# ============================================================
commit check
commit
```

---

## Verification Commands

```
# IKE / IPsec SAs — one per spoke (10.0.1.2 / 10.0.2.2 / 10.0.3.2)
show security ike security-associations
show security ipsec security-associations

# Static spoke-LAN routes via the correct st0 units
show route 192.168.2.0/24                  # via st0.0 (srx02)
show route 192.168.3.0/24                  # via st0.1 (srx03)
show route 192.168.4.0/24                  # via st0.2 (srx04)

# Source NAT — translations for backhauled internet traffic
show security nat source rule all
show security nat source summary
show security flow session                 # expect spoke-src -> 10.100.100.1, xlated to 10.0.0.2

# Internet reachability from the hub itself
ping 10.100.100.1 count 5

# Data-plane stability (must stay zero on 23.2R2.21)
show system core-dumps

# IKE debug log on this platform
show log iked | last 50
```
