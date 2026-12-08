# S1 / Ex 0: IP plan for a two-site manufacturing company

*8 Dec 2026. Designed step by step from questions; this is the plan the lab is built on (S1–S13).*

**The company:** HQ (Site A) with ~80 office PCs, ~10 servers, ~15 production machines (PLCs/HMIs) and an admin network; a Plant (Site B) with ~20 office PCs and ~20 production devices; ~15 people working from home over VPN. The two sites are connected by a site-to-site VPN between their firewalls.

## The pattern

```
10 . [site] . [VLAN] . [device]
```

- **10.0.0.0/8** for the whole company: the largest private range, so every site gets its own big block.
- **Site:** 10 = HQ, 20 = Plant.
- **Third octet = VLAN ID**, and VLAN IDs mean the same thing at every site (10 office, 20 servers, 30 OT, 99 management). `10.20.30.15` reads as "Plant, OT, device 15" without looking anything up.
- **Inside every /24:** `.1` gateway (the firewall's interface) · `.2–.99` static addresses · `.100–.199` DHCP pool.

## Site A: HQ (summary route 10.10.0.0/16)

| Segment | VLAN | Subnet | Gateway | Addresses | Internet | Can reach | Reachable from |
|---|---|---|---|---|---|---|---|
| Office | 10 | 10.10.10.0/24 | 10.10.10.1 | DHCP .100–.199 | yes (web) | servers (files, ERP) | nobody |
| Servers | 20 | 10.10.20.0/24 | 10.10.20.1 | static; jump host 10.10.20.10 | updates only | — | Office + Plant office (service ports only), admins |
| OT (production) | 30 | 10.10.30.0/24 | 10.10.30.1 | static | **no** | nothing | **jump host only**, machine ports only |
| Management | 99 | 10.10.99.0/24 | 10.10.99.1 | static | no | firewall GUI, switch admin pages | admins only |

## Site B: Plant (summary route 10.20.0.0/16)

| Segment | VLAN | Subnet | Gateway | Addresses | Internet | Can reach | Reachable from |
|---|---|---|---|---|---|---|---|
| Office | 10 | 10.20.10.0/24 | 10.20.10.1 | DHCP .100–.199 | yes (web) | HQ servers over the VPN | nobody |
| OT (production) | 30 | 10.20.30.0/24 | 10.20.30.1 | static | **no** | nothing | HQ jump host only, over the VPN |

## VPN users and the "internet"

| Network | Subnet | Notes |
|---|---|---|
| Remote users (VPN) | 10.10.66.0/27 | 30 usable addresses for ~15 users + growth. A tunnel network, not a VLAN, so no VLAN ID. Inside 10.10.0.0/16, so the Plant reaches it through the HQ summary route with no extra config |
| Simulated internet (lab `lab-wan`) | 203.0.113.0/24 | RFC 5737 documentation range playing "public" addresses. `isp` = .254, FW-A (HQ) WAN = .1, FW-B (Plant) WAN = .2, `client2` = .10 (plays a host on the internet) |

## Why each decision

| Decision | Reason |
|---|---|
| HQ = 10.10, Plant = 10.20 | Each site needs its own non-overlapping block; overlapping sites can't be told apart across the VPN |
| One /16 per site | One summary route per site: the other firewall needs a single line (`10.10.0.0/16 → via VPN`) to reach every network there |
| One segment per group with different rules | Segment = subnet = VLAN = one firewall interface; rules are written between segments |
| /24 per segment | 254 usable hosts, plenty for 80 PCs, easy to read. If the office grew to 300: a /23 (510 usable; must start on an even third octet) or, more often, split into two VLANs |
| Office on DHCP | PCs come and go; nobody connects *to* them, so their address doesn't matter |
| Servers, OT, management static | Other machines and firewall rules point at these addresses; management must still work when DHCP is the broken thing. Middle option: a DHCP reservation ("static mapping" in OPNsense) |
| Office "reachable from: nobody" | Office PCs only start connections; the firewall's state table lets the replies back in, so no inbound rule is needed |
| OT: no internet, jump host only | Production machines are old, rarely patched and expensive to stop; one controlled door in, nothing out |
| Management: no internet | Admins browse from their normal PC; the firewall fetches its own updates via its WAN |
| VPN users: /27 | Sized to need (15 users) with room to grow |
| Not 192.168.0.x / 192.168.1.x | Those are what home routers use (also 192.168.178.x on Fritz!Box). See the ticket below |

## The ticket this plan prevents: overlapping subnets

> "The VPN says connected, but I can't open the file server."

If the company used 192.168.1.0/24 and the user's home router is also 192.168.1.1, the laptop's routing table has two matching lines:

```
192.168.1.0/24  dev wlan0            <- home Wi-Fi (on-link)
192.168.1.0/24  via VPN tunnel       <- company network
```

The laptop picks its home network, ARPs for the file server on the home Wi-Fi, and gets a timeout (or reaches some home device that happens to have that address). The packet never enters the tunnel, and NAT never comes into it. Client checklist passes, tunnel is up, the cause is the overlap. Prevention: company ranges that homes don't use (10.10.x, 10.20.x).

## Lab mapping (what exists now and when the rest comes)

| Plan | Lab network | When |
|---|---|---|
| Simulated internet 203.0.113.0/24 | `lab-wan` (with `isp` at .254) | exists |
| HQ Office 10.10.10.0/24 | `lab-office` | S1 (OPNsense LAN) |
| HQ Servers 10.10.20.0/24 | `lab-servers` | S2 |
| HQ OT 10.10.30.0/24 | `lab-ot` | S2 |
| HQ Management 10.10.99.0/24 | not created yet | later, if needed |
| Plant networks 10.20.x | not created yet | S11 (FW-B) |
| VPN users 10.10.66.0/27 | tunnel, no lab network | after the sprint (WireGuard) |

**Lab-only exception:** on FW-A's WAN, *Block private networks* and *Block bogon networks* get unticked, because 203.0.113.0/24 is on the bogon list. In production they stay on.

## Say it aloud (interview version, ~1 minute)

"Each site gets its own block from 10.0.0.0/8, HQ 10.10 and the Plant 10.20, so each site is one summary route across the VPN and nothing overlaps. Inside a site, the third octet is the VLAN ID and means the same everywhere: 10 office, 20 servers, 30 production, 99 management. Office PCs use DHCP; servers, machines and management are static because rules and people point at them. The office gets web and the server ports, the servers get updates only, production has no internet and is reachable only from one jump host, and management is admins only. I avoid 192.168.0 and 1 because home VPN users would overlap with them."
