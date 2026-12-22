# FW-B firewall policy (Site B)

*Version 1 · 21 Dec 2026 · OPNsense 26.7.11p1 (same version as FW-A) · Author: Simon · Review: every 6 months or whenever a rule changes*

FW-B follows FW-A's recipe: every room starts at default deny, each rule is tied to an intent, and every intent has a proof. The build itself is described in [../s8-site-b/README.md](../s8-site-b/README.md).

## Segments

Site B gives each room its own firewall port (HQ uses VLANs on a trunk); the rules work the same either way.

| Segment | Network | Port | What lives there |
|---|---|---|---|
| OFFICE (interface "LAN") | 10.20.10.0/24 | own port | Staff PCs (`b-pc1` .137, DHCP .100–.199) |
| MGMT | 10.20.99.0/24 | own port | Admin PC .50. Static only, no DHCP |
| OT | 10.20.30.0/24 | own port | `b-plc1` .145 (Modbus 502). Static only, no DHCP, no DNS |
| IPsec (tunnel to HQ) | 10.255.0.0/30 | — | FW-B .2 ⇄ FW-A .1; carries traffic to and from 10.10.0.0/16 |
| WAN | 203.0.113.0/24 | own port | ISP router .254 · FW-B .2 |

## Aliases

| Alias | Type | Content |
|---|---|---|
| NET_OFFICE | Network | 10.20.10.0/24 |
| NET_PRIVATE | Network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| HOST_ADMIN | Host | 10.20.99.50 |
| PORTS_FW_ADMIN | Port | 443 |
| PORTS_FW_BLOCK | Port | 22, 80, 443 |
| PORTS_IPSEC | Port | 500, 4500 |

## Intents

| # | Intent | Owner | Why | Proof |
|---|---|---|---|---|
| B1 | Office PCs reach the internet; DNS only via FW-B | IT lead | Staff need the web; one logged resolver | b-pc1 → a website ✅ "internet" rule; resolv.conf names 10.20.10.1 |
| B2 | The office can't reach the firewall's admin pages, on any address | IT lead | An infected PC must not reach the login page | b-pc1 → 10.20.10.1:443, 203.0.113.2:443 → timeout "block firewall admin pages" |
| B3 | The office can't reach OT, MGMT or HQ | IT lead | Blast radius | b-pc1 → 10.20.30.145:502 → timeout "OFFICE: block other internal" · b-pc1 → srv1:22 blocked |
| B4 | FW-B is administered only from the admin PC in MGMT | IT lead | The firewall controls every door | admin → https://10.20.99.1 ✅ MGMT rule (logged); office → login page timeout |
| B5 | Nothing can start from OT, except time from FW-B | Production manager + IT lead | A hacked PLC can't call out; correct timestamps | b-plc1 → 1.1.1.1:443 timeout "OT: block all" · time synced from 10.20.30.1 |
| B6 | Only the HQ jump host reaches the PLC, Modbus only, through the tunnel | Production manager + IT lead | One guarded, logged door (pairs with FW-A I13) | srv1 → 10.20.30.145:502 ✅ "IPsec: HQ jump host → PLC (Modbus)" · pc1 (HQ office) → timeout |
| B7 | Nothing is published to the internet | IT lead | Site B offers no public service | client2 nmap 203.0.113.2 22/80/443 → filtered ×3 |

## Rules (first match wins)

### OFFICE (interface LAN)

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Block | TCP | NET_OFFICE | This Firewall | PORTS_FW_BLOCK | yes | OFFICE: block firewall admin pages | B2 |
| 2 | Pass | TCP/UDP | NET_OFFICE | LAN address | 53 | no | OFFICE: DNS via firewall | B1 |
| 3 | Block | TCP/UDP | NET_OFFICE | any | 53 | yes | OFFICE: block other DNS | B1 |
| 4 | Block | any | NET_OFFICE | NET_PRIVATE | any | yes | OFFICE: block other internal | B3 |
| 5 | Pass | any | NET_OFFICE | any | any | no | OFFICE: internet | B1 |

The factory "Default allow LAN to any" rules (IPv4 + IPv6) were deleted. Rule 5's destination is *any*; only rule 4 above it makes "internet" mean "not internal". Build slip caught by testing: rule 3 was first saved as Pass, the opposite of its description.

### MGMT

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP | HOST_ADMIN | MGMT address | PORTS_FW_ADMIN | yes | MGMT: admin PC to firewall admin | B4 |
| 2 | Pass | ICMP | HOST_ADMIN | MGMT address | — | no | MGMT: admin PC ping firewall | B4 |

Everything else from MGMT: default deny. The anti-lockout rule was disabled last, from a browser tab that came in through MGMT.

### OT

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | OT net | OT address | 123 | no | OT: time from firewall | B5 |
| 2 | Block | any | OT net | any | any | yes | OT: block all | B5 |

PLC side: static 10.20.30.145/24, gateway 10.20.30.1 (so replies to HQ find their way back), no DNS server, timesyncd `NTP=10.20.30.1` with an empty fallback, the PLC program as an enabled service.

### IPsec (tunnel from HQ)

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP | 10.10.20.10 | 10.20.30.145 | 502 | yes | IPsec: HQ jump host → PLC (Modbus) | B6 |
| 2 | Block | any | any | any | any | yes | IPsec: block all | B6 |

### WAN

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | 203.0.113.1/32 (FW-A) | WAN address | PORTS_IPSEC | yes | WAN: IKE from FW-A | B6 |
| 2 | Pass | ESP | 203.0.113.1/32 (FW-A) | WAN address | — | yes | WAN: ESP from FW-A | B6 |

Everything else: default deny (B7).

### Routes and tunnel

| Item | Value |
|---|---|
| Tunnel | mirror of FW-A: IKEv2, route-based (reqid 10), local 203.0.113.2, remote 203.0.113.1, start action Start |
| Gateway | 10.255.0.1 on the tunnel interface, not upstream |
| Static route | 10.10.0.0/16 via the tunnel gateway |
| Reply-to | disabled globally (lab only, see FW-A F6) |

## Admin access
- Named admin `simon`; root = break-glass.
- No MFA on FW-B yet (lab shortcut: the GUI is reachable only from MGMT). Production: MFA on every firewall (finding FB1).

## Findings

| # | Finding | Risk | Fix | Status |
|---|---|---|---|---|
| FB1 | No MFA on FW-B's GUI | Stolen admin password = full control of Site B | TOTP like FW-A; test the break-glass right after | Open (lab shortcut) |
| FB2 | IPsec rule 1 uses typed addresses | Drift if the jump host or PLC moves | Aliases HOST_HQ_JUMP, HOST_PLC | Open |
| FB3 | Admin PC has a leg in every room (lab host) | Not how a company manages a remote site | Manage FW-B from HQ's MGMT over the tunnel or a jump host | Accepted (lab) |

## Change log

| Date | Change |
|---|---|
| 12 Dec 2026 | Base install from FW-A's recipe: ports matched by MAC, WAN/LAN, update to 26.7.11p1, hostname fw-b, named admin, encrypted backup; first office PC (DHCP, DNS = FW-B, internet) |
| 15 Dec 2026 | MGMT room (own port, 10.20.99.0/24) + admin rule; office rules 1–5, factory allow-all deleted; anti-lockout disabled last |
| 19 Dec 2026 | OT room (own port, 10.20.30.0/24) + b-plc1; OT rules; IPsec tunnel to FW-A, WAN IKE/ESP rules, route 10.10.0.0/16, IPsec rules 1–2; reply-to off (lab) |
| 21 Dec 2026 | This document (v1) |
