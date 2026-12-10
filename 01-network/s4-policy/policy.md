# FW-A firewall policy (lab HQ, Site A)

*Version 1 · 9 Dec 2026 · Firewall: OPNsense 26.7.11 (FW-A) · Author: Simon · Review: every 6 months, or whenever a rule changes*

## What this document is

Every firewall rule exists because the business needs something. This document lists those needs (**intents**), the rules that implement each one, who owns it, why it exists and how to prove it works. If a rule isn't linked to an intent here, it shouldn't be on the firewall.

## Segments

| Segment | Network | VLAN | What lives there |
|---|---|---|---|
| OFFICE (OPNsense interface "LAN") | 10.10.10.0/24 | untagged | Staff PCs (`pc1` .161) |
| SERVERS | 10.10.20.0/24 | 20 | Jump host .10 · ERP server .20 · file server .21 · (planned: SQL .22, backup .30) |
| OT | 10.10.30.0/24 | 30 | PLCs and HMIs (`plc1` .145) |
| WAN | 203.0.113.0/24 | — | Upstream ISP router .254 |

Lab note: the ERP and file servers are extra addresses on `srv1` (the jump host). In a real company they would be separate machines.

## Aliases

| Alias | Type | Content |
|---|---|---|
| NET_OFFICE | Network | 10.10.10.0/24 |
| NET_SERVERS | Network | 10.10.20.0/24 |
| NET_OT | Network | 10.10.30.0/24 |
| NET_PRIVATE | Network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (RFC 1918) |
| HOST_JUMP | Host | 10.10.20.10 |
| HOST_ERP | Host | 10.10.20.20 |
| HOST_FILES | Host | 10.10.20.21 |
| PORTS_OT | Port | 502 (Modbus), 22 (SSH) |

## Intents

| # | Intent | Owner | Why | Proof (test → result → rule in Live View) |
|---|---|---|---|---|
| I1 | Devices use only the company DNS | IT lead | Lookups are logged and filtered in one place; malware using an outside DNS server is blocked. **Limit:** doesn't stop DNS tunnelling by itself, but makes it visible (see F3) | pc1 `nc -zv -w 3 8.8.8.8 53` → timeout → "OFFICE: block other DNS" |
| I2 | Admins reach production machines only through the jump host | IT lead + production manager | PLCs have no password, no encryption and can't be patched → one guarded, logged door. An infected office PC can't reach them | host `ssh -J anitab@10.10.20.10 anitab@10.10.30.145` → works · pc1 → plc1 → timeout → "OFFICE: block other internal" |
| I3 | Office staff use the ERP and file shares | ERP owner (finance), department heads | Staff need them to work. Only those two servers, only their own port (least privilege): SQL and backups stay out of reach of office ransomware | pc1 → 10.10.20.20:443 succeeded · pc1 → 10.10.20.21:445 succeeded · pc1 → 10.10.20.20:445 timeout → "OFFICE: block other internal" |
| I4 | Segments can't reach each other except through the doors above | IT lead | One infected machine can't spread to other segments (lateral movement) | pc1 `ping 10.10.30.145` → no reply → "OFFICE: block other internal" |
| I5 | Office and servers reach the internet | IT lead | Office: web, email, cloud apps. Servers: updates. **Servers' access is too broad (see F1)** | pc1 `ping -c 2 9.9.9.9` → replies; WAN Out line shows 203.0.113.1 (NAT) |
| I6 | Nothing can start from OT, except I7 | Production manager + IT lead | A compromised PLC/HMI (e.g. a vendor's USB stick) can't reach anything or call out. Replies to the jump host still pass (state table) | plc1 → 10.10.20.20:445 → blocked → "OT: block all from OT" |
| I7 | OT devices get correct time from the firewall only | Production manager + IT lead | Alarms, batch records and logs need correct timestamps. Time by **IP** from the firewall (synced to a public NTP server), so OT needs no DNS and no internet | plc1 `timedatectl timesync-status` → Server 10.10.30.1, packets > 0 · `timedatectl` → synchronized yes · hit counter on "OT: time (NTP) from firewall" grows · OT :53 blocks stopped |

## Rules (in order, first match wins)

Hits = the ◎ counter on 9 Dec 2026, ~18:00.

### OFFICE (interface LAN)

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent | Hits |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | NET_OFFICE | LAN address | 53 | no | OFFICE: DNS via firewall | I1 | 185 |
| 2 | Block | TCP/UDP | NET_OFFICE | any | 53 | yes | OFFICE: block other DNS | I1 | 8 |
| 3 | Pass | TCP | NET_OFFICE | HOST_JUMP | 22 | yes | OFFICE: SSH to jump host | I2 | 4 |
| 4 | Pass | TCP | NET_OFFICE | HOST_ERP | 443 | no | OFFICE: ERP web (HTTPS) to ERP server | I3 | new |
| 5 | Pass | TCP | NET_OFFICE | HOST_FILES | 445 | no | OFFICE: file shares (SMB) to file server | I3 | new, proven |
| 6 | Block | any | NET_OFFICE | NET_PRIVATE | any | yes | OFFICE: block other internal | I4 | 4 |
| 7 | Pass | any | NET_OFFICE | any | any | no | OFFICE: internet | I5 | 4 |

### SERVERS

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent | Hits |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | NET_SERVERS | SERVERS address | 53 | no | SRV: DNS via firewall | I1 | 1.8 K |
| 2 | Block | TCP/UDP | NET_SERVERS | any | 53 | yes | SRV: block other DNS | I1 | 15 |
| 3 | Pass | TCP | HOST_JUMP | NET_OT | PORTS_OT | yes | SRV: jump host to OT | I2 | 8 |
| 4 | Block | any | NET_SERVERS | NET_PRIVATE | any | yes | SRV: block other internal | I4 | 7 |
| 5 | Pass | any | NET_SERVERS | any | any | no | SRV: internet | I5 | 7 (F1) |

### OT

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent | Hits |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | NET_OT | OT address | 123 (NTP) | no | OT: time (NTP) from firewall | I7 | new, proven |
| 2 | Block | any | NET_OT | any | any | yes | OT: block all from OT | I6 | 1.8 K before F2 was fixed |

Device side (plc1, `/etc/systemd/timesyncd.conf`, `[Time]`): `NTP=10.10.30.1` and an empty `FallbackNTP=`, so the device never looks up Debian's pool names.

### Automatic rules (not edited here)
Anti-lockout (office → firewall GUI on 80/443), DHCP on each interface, default deny at the bottom of every interface.

## Logging policy

| Rule type | Logged? | Why |
|---|---|---|
| Blocks | Always | Evidence of what was stopped |
| Sensitive doors (SSH to the jump host, jump host → OT) | Yes | Who went into production, and when |
| Busy business traffic (DNS, ERP, files, internet) | No | Would drown real events in noise |

## Findings (open)

| # | Finding | Risk | Planned fix | Owner | Status |
|---|---|---|---|---|---|
| F1 | SRV: internet allows any destination | A hacked server can download tools and send data anywhere | Allow only update and cloud destinations (hostname alias or proxy), log the rest | IT lead | Open |
| F2 | OT: block all from OT had ~1.8 K hits: plc1 kept sending DNS lookups (UDP 53) to the firewall | Its clock wasn't synced (time client looked up `3.debian.pool.ntp.org`, blocked); log noise hid real events | Found with `tcpdump` on the host (the looked-up name showed the asker). Fixed: firewall NTP by IP + rule "OT: time (NTP) from firewall" + device config (I7) | Production manager + IT lead | **Closed 9 Dec 2026** |
| F3 | DNS only via the firewall doesn't stop DNS tunnelling | Data can leave inside DNS lookups through our own resolver | DNS query logging + alerts on long/random subdomains (logging block later) | IT lead | Open |

## Change log

| Date | Change | By |
|---|---|---|
| 9 Dec 2026 | Segmentation rules + aliases (S3) | Simon |
| 9 Dec 2026 | Deleted the disabled "Default allow LAN to any" rules; added HOST_ERP, HOST_FILES and the two office → servers rules; first review (F1–F3) | Simon |
| 9 Dec 2026 | F2: added "OT: time (NTP) from firewall" above the OT block-all; plc1 pointed at 10.10.30.1 | Simon |
