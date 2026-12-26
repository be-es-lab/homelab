# FW-A firewall policy (HQ, Site A)

*Version 8 · 26 Dec 2026 · OPNsense 26.7.11p1 · Author: Simon · Review: every 6 months or whenever a rule changes · Next forced review: 31 Jan 2027 (I10 expiry)*

Every rule exists because the business needs something. This document lists those needs (**intents**), the rules that implement them, who owns each one, why it exists and how it was proven. A rule that isn't linked to an intent here shouldn't be on the firewall.

Lab note: 203.0.113.0/24 is a documentation range (RFC 5737) standing in for the internet. The ERP and file servers are extra addresses on `srv1`; in a real company they would be separate machines.

## Segments

| Segment | Network | VLAN | What lives there |
|---|---|---|---|
| OFFICE (interface "LAN") | 10.10.10.0/24 | untagged | Staff PCs (`pc1` .161) |
| SERVERS | 10.10.20.0/24 | 20 | Jump host .10 · ERP .20 · file server .21 |
| OT | 10.10.30.0/24 | 30 | PLCs and HMIs (`plc1` .145) |
| DMZ | 10.10.40.0/24 | 40 | `web1` .10 (webshop, HTTPS; agency SFTP jail). Static only, no DHCP |
| MGMT | 10.10.99.0/24 | 99 | Admin PCs only (.50). Static only, no DHCP |
| IPsec (tunnel to Site B) | 10.255.0.0/30 | — | FW-A .1 ⇄ FW-B .2; carries traffic to and from 10.20.0.0/16 |
| WAN | 203.0.113.0/24 | — | ISP router .254 · FW-A .1 (public address) |

## Aliases

| Alias | Type | Content |
|---|---|---|
| NET_OFFICE / NET_SERVERS / NET_OT / NET_DMZ | Network | 10.10.10/20/30/40.0/24 |
| NET_PRIVATE | Network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (RFC 1918) |
| HOST_JUMP / HOST_ERP / HOST_FILES / HOST_WEB1 | Host | 10.10.20.10 / .20.20 / .20.21 / 10.10.40.10 |
| HOST_AGENCY | Host | 203.0.113.10 (web agency, fixed IP; ticket S6-R1) |
| HOST_ADMIN | Host | 10.10.99.50 (admin PC in MGMT) |
| HOST_SALES | Host | 10.10.10.161 (Sales PC; needs a DHCP reservation) |
| PORTS_OT | Port | 502 (Modbus), 22 (SSH) |
| PORT_FW_ADMIN | Port | 443, 22 (see F9) |
| PORTS_FW_BLOCK | Port | 22, 80, 443 (every admin door on the firewall) |
| PORTS_IPSEC | Port | 500, 4500 (IKE + NAT traversal) |
| *This Firewall* (built-in) | — | every address FW-A owns, on every interface, incl. WAN |

## Intents

| # | Intent | Owner | Why | Proof (test → result → rule in Live View) |
|---|---|---|---|---|
| I1 | Devices use only the company DNS | IT lead | Lookups logged and filtered in one place; malware's own DNS blocked. Doesn't stop DNS tunnelling (F3) | pc1 `nc -zv -w 3 8.8.8.8 53` → timeout → "OFFICE: block other DNS" |
| I2 | Admins reach production machines and the DMZ only through the jump host | IT lead + production manager | PLCs have no password, no encryption, can't be patched → one guarded, logged door | host → jump host → plc1 works · pc1 → plc1 → timeout "OFFICE: block other internal" · `ssh web1` via jump host → "SRV: jump host SSH to web1" |
| I3 | Office staff use the ERP and file shares | ERP owner, department heads | Only those two servers, only their own port | pc1 → .20.20:443 ✅ · → .20.21:445 ✅ · → .20.20:445 timeout |
| I4 | Segments can't reach each other except through the doors above | IT lead | One infected machine can't spread (lateral movement) | pc1 ping plc1 → no reply "OFFICE: block other internal" · nmap from pc1: web1 22/443, plc1 502 filtered |
| I5 | Office and servers reach the internet | IT lead | Web, mail, cloud, updates. "Internet" = destination any, safe only below "block other internal" and below the admin-page blocks. Servers' access too broad (F1) | pc1 ping 9.9.9.9 ✅; capture on WAN shows source 203.0.113.1 (Source NAT) |
| I6 | Nothing can start from OT, except I7 | Production manager + IT lead | A compromised PLC/HMI can't reach anything or call out; replies to the jump host pass via state. OT in the Source NAT list gives no internet: rules decide first | plc1 → 9.9.9.9 → 100% loss "OT: block all from OT" |
| I7 | OT devices get time from the firewall only, by IP | Production manager + IT lead | Correct timestamps; no DNS or internet needed | plc1 time status: server 10.10.30.1, synchronized |
| I8 | Customers reach the webshop from the internet on HTTPS only | E-commerce owner + IT lead | Only the service port is published; no admin door ever published to everyone | client2 → 203.0.113.1:443 ✅ page · nmap 22/80/443 → filtered/filtered/open |
| I9 | The DMZ is a dead end | IT lead | If web1 falls, the attacker can't reach the inside or the internet; web1 gets only DNS and time from FW-A | web1 ping 9.9.9.9 → 100% loss "DMZ: block all from DMZ" |
| I10 | The web agency uploads product images by SFTP, from its office IP only, into one jailed folder, no shell; expires 31 Jan 2027 | E-commerce owner + IT lead | Weekly uploads; VPN not built yet. Layers: source IP · keys only · own account · chroot jail · SFTP only · logged · expiry | agency `sftp` → `/images`, upload ✅, `/etc` invisible · `ssh` → "sftp connections only" · any other IP → timeout |
| I11 | Only admin PCs reach the firewall's admin pages, only through MGMT | IT lead | Whoever controls the firewall controls every door; an infected PC must not even reach the login page (CISA/NSA management-network guidance) | admin → https://10.10.99.1 ✅ "MGMT: admin PC to firewall admin" · nmap from pc1 on every FW-A address → filtered · srv1 → 203.0.113.1:443 timeout "SRV: block firewall admin pages" |
| I12 | Sales staff open the webshop from the office at its inside address, HTTPS only | Sales owner + IT lead | Sales checks product pages during calls; the public address from inside is FW-A itself (blocked by I11) | pc1 → 10.10.40.10:443 ✅ "SALES: access to webshop server" · non-Sales address → timeout |
| **I13** | **The OT engineer reaches the Site B PLC from the HQ jump host, Modbus (502) only, through the IPsec tunnel** (19 Dec) | Production manager + IT lead | One guarded, logged door to Site B's PLC, the same pattern as I2. Nothing else crosses the tunnel | srv1 → 10.20.30.145:502 ✅; Live View FW-A SERVERS in "SRV: jump host → Site B PLC (Modbus)" + FW-B IPsec in "IPsec: HQ jump host → PLC (Modbus)" · pc1 → 10.20.30.145:502 timeout · Site B office → srv1:22 blocked |

### Server side of I10 (web1)
- Group `sftponly`; user `agency` (shell nologin, own key). Jail `/srv/sftp/agency` (root-owned walls); only `images/` writable by agency.
- Drop-in `/etc/ssh/sshd_config.d/20-sftp-jail.conf`:
  ```
  Match Group sftponly
      ChrootDirectory /srv/sftp/%u
      ForceCommand internal-sftp -d /images
      AllowTcpForwarding no
      X11Forwarding no
      PermitTTY no
  ```
- Proven before reload: `sshd -t` ok · `sshd -T -C user=agency,...` shows the jail; the same for the admin user shows none → reload, admin login retested from a second terminal.

## Rules (first match wins)

### OFFICE (interface LAN)

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Block | TCP | NET_OFFICE | This Firewall | PORTS_FW_BLOCK | yes | OFFICE: block firewall admin pages | I11 |
| 2 | Pass | TCP/UDP | NET_OFFICE | LAN address | 53 | no | OFFICE: DNS via firewall | I1 |
| 3 | Block | TCP/UDP | NET_OFFICE | any | 53 | yes | OFFICE: block other DNS | I1 |
| 4 | Pass | TCP | NET_OFFICE | HOST_JUMP | 22 | yes | OFFICE: SSH to jump host | I2 |
| 5 | Pass | TCP | NET_OFFICE | HOST_ERP | 443 | no | OFFICE: ERP web (HTTPS) to ERP server | I3 |
| 6 | Pass | TCP | NET_OFFICE | HOST_FILES | 445 | no | OFFICE: file shares (SMB) to file server | I3 |
| 7 | Pass | TCP | HOST_SALES | HOST_WEB1 | 443 | yes | SALES: access to webshop server | I12 |
| 8 | Block | any | NET_OFFICE | NET_PRIVATE | any | yes | OFFICE: block other internal | I4 |
| 9 | Pass | any | NET_OFFICE | any | any | no | OFFICE: internet | I5 |

**Why rule 1 exists (side door found by an attacker-view scan, 11 Dec):** "block other internal" covers FW-A's private addresses but not its public one, so the "internet" rule (destination any) let the office reach the login page on 203.0.113.1. Destination *This Firewall* covers every FW-A address, now and later. Build slip caught by testing: the port alias was first put in the source-port field, where it never matches.

NET_PRIVATE (10.0.0.0/8) also covers Site B (10.20.0.0/16), so the office can't reach Site B either.

### SERVERS

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Block | TCP | NET_SERVERS | This Firewall | PORTS_FW_BLOCK | yes | SRV: block firewall admin pages | I11 |
| 2 | Pass | TCP/UDP | NET_SERVERS | SERVERS address | 53 | no | SRV: DNS via firewall | I1 |
| 3 | Block | TCP/UDP | NET_SERVERS | any | 53 | yes | SRV: block other DNS | I1 |
| 4 | Pass | TCP | HOST_JUMP | HOST_WEB1 | 22 | yes | SRV: jump host SSH to web1 | I2 |
| 5 | Pass | TCP | HOST_JUMP | NET_OT | PORTS_OT | yes | SRV: jump host to OT | I2 |
| **6** | **Pass** | **TCP** | **HOST_JUMP** | **10.20.30.145** (F10) | **502** | **yes** | **SRV: jump host → Site B PLC (Modbus)** | **I13** |
| 7 | Block | any | NET_SERVERS | NET_PRIVATE | any | yes | SRV: block other internal | I4 |
| 8 | Pass | any | NET_SERVERS | any | any | no | SRV: internet | I5 (F1) |

Rules 4–6 sit above rule 7 on purpose: NET_PRIVATE includes the DMZ and Site B, so below it the block would win.

### OT

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | NET_OT | OT address | 123 | no | OT: time (NTP) from firewall | I7 |
| 2 | Block | any | NET_OT | any | any | yes | OT: block all from OT | I6 |

Device side (plc1, timesyncd): `NTP=10.10.30.1` and an empty `FallbackNTP=`, so the PLC never looks up time-server names (this was finding F2: 1.8 K blocked DNS lookups).

### DMZ

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | NET_DMZ | DMZ address | 53 | no | DMZ: DNS via firewall | I9 |
| 2 | Pass | UDP | NET_DMZ | DMZ address | 123 | no | DMZ: time (NTP) from firewall | I9 |
| 3 | Block | any | NET_DMZ | any | any | yes | DMZ: block all from DMZ | I9 |

If an outbound allow is ever added to the DMZ (e.g. updates), "block other DNS" and "block firewall admin pages" rules must go above it, the same pattern as OFFICE.

### MGMT

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP | HOST_ADMIN | MGMT address | PORT_FW_ADMIN | yes | MGMT: admin PC to firewall admin | I11 |
| 2 | Pass | ICMP | HOST_ADMIN | MGMT address | — | no | MGMT: admin PC ping firewall | I11 |
| 3 | Block | UDP | any | 239.255.255.250 | 1900 | no | MGMT: drop SSDP discovery noise | log hygiene |

No internet from MGMT (default deny). Rule 3: the admin PC's SSDP multicast filled the log every few seconds; noise hides real events.

### IPsec (tunnel to Site B, 19 Dec)

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Block | any | any | any | any | yes | IPsec: block all from Site B | I13 |

Site B can't start anything toward HQ. Replies to srv1's connections come back through the state table.

### WAN

| # | Action | Proto | Source | Destination | Port | Log | Description | Intent |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP | any | HOST_WEB1 | 443 | yes | WAN: webshop (HTTPS) to web1 (DMZ) | I8 |
| 2 | Pass | TCP | HOST_AGENCY | HOST_WEB1 | 22 | yes | WAN: agency SFTP to web1 · S6-R1 · expires 31 Jan 2027 → VPN | I10 |
| **3** | **Pass** | **UDP** | **203.0.113.2/32** (FW-B) | **WAN address** | **PORTS_IPSEC** | **yes** | **IPsec: IKE from FW-B** | **I13** |
| **4** | **Pass** | **ESP** | **203.0.113.2/32** (FW-B) | **WAN address** | — | **yes** | **IPsec: ESP from FW-B** | **I13** |

Rules 1–2 point at web1's **inside** address: Destination NAT rewrites the destination before the rule is checked. Rule 2's source restriction lives in the rule, not only in the NAT: NAT never gives permission. Everything else on WAN hits the default deny (logged).

### NAT

| Type | Rule | Notes |
|---|---|---|
| Source NAT | Automatic: all inside segments → 203.0.113.1 | The list can look empty in Automatic mode; proof is on the wire. The route-based tunnel is left alone (Site B sees srv1's real address) |
| Destination NAT | WAN, TCP, any → WAN address:443 ⇒ 10.10.40.10:443, logged, firewall rule manual | webshop (I8) |
| Destination NAT | WAN, TCP, HOST_AGENCY → WAN address:22 ⇒ 10.10.40.10:22, logged, manual | agency SFTP (I10) |

### Routes and tunnel

| Item | Value |
|---|---|
| Tunnel | IKEv2, route-based (VTI, reqid 10), peers 203.0.113.1 ⇄ 203.0.113.2, IDs = WAN addresses, pre-shared key (production: certificates, F11), phase 2 selectors 0.0.0.0/0 ⇄ 0.0.0.0/0, start action Start |
| Gateway | IPSEC10_GW = 10.255.0.2 on the tunnel interface, not upstream, monitoring off |
| Static route | 10.20.0.0/16 via IPSEC10_GW (one line covers every Site B room) |

### Automatic and global settings
- **Anti-lockout: disabled** (11 Dec), only after the MGMT path was proven from a second browser tab.
- **Reply-to: disabled globally** (19 Dec, Firewall → Settings → Advanced). Lab only: the test client and the peer firewall share one pretend-internet segment with the ISP router, so replies were sent to the router's MAC. Production keeps it on (F6).
- Default deny at the bottom of every interface, logged.

## Admin access
- GUI only from HOST_ADMIN through MGMT (I11). SSH to the firewall is off.
- Named admin account with TOTP MFA (closes F8). Root = break-glass with its own TOTP seed (19 Dec). **Lesson:** after MFA was enabled, the console used the same login check and root had no seed, so the break-glass was locked. Test the break-glass after every change to how admins log in, while a working session is still open.

## Host firewalls (not on FW-A, but part of the policy)
- **srv1 (jump host):** no local rules since the CHG-1210 rollback (11 Dec): a contractor's outbound drop to OT had broken I2. Redo as a new change that tests the path it touches.

## Logging policy

| Rule type | Logged? | Why |
|---|---|---|
| Blocks | Always, except known noise (MGMT rule 3) | Evidence of what was stopped |
| Sensitive doors (jump host, firewall admin, tunnel) | Yes | Who went into production, the DMZ, Site B or the firewall, and when |
| Inbound from the internet (published services, third party, IKE/ESP) | Yes | Every connection from outside is evidence |
| Busy business traffic (DNS, ERP, files, internet, ping) | No | Would drown real events; proof = client output or the counter |

## Attacker-view checks (summary)

| Date | From | Target | Result |
|---|---|---|---|
| 10 Dec | client2 (internet) | 203.0.113.1: 22, 80, 443 | filtered, filtered, open (webshop only) ✅ |
| 10 Dec | pc1 (infected office PC) | FW-A GUI, jump host, web1, plc1 | GUI open → F4; rest as intended |
| 11 Dec | client2 vs isp | 203.0.113.1:22 | agency IP succeeded, any other IP timeout ✅ |
| 11 Dec | agency account | the SFTP jail | files in `images/` only, no shell ✅ |
| 11 Dec | pc1 | every FW-A address: 22, 80, 443 | side door on the public address found → rule 1 → all filtered ✅ |
| 19 Dec | pc1, b-pc1 | across the tunnel | only srv1 → b-plc1:502 passes ✅ |

## Findings

| # | Finding | Risk | Fix | Owner | Status |
|---|---|---|---|---|---|
| F1 | SRV: internet allows any destination | A hacked server can download tools and send data anywhere | Allow only update/cloud destinations or a proxy; log the rest | IT lead | Open |
| F2 | OT block rule had 1.8 K hits: plc1 looked up time-server names | Wrong clock; noise hid real events | NTP by IP from the firewall + rule I7 | Production + IT | Closed 9 Dec |
| F3 | Firewall-only DNS doesn't stop DNS tunnelling | Data can leave inside DNS lookups | DNS query logging + alerts | IT lead | Open |
| F4 | Firewall GUI reachable from the whole office (anti-lockout) | An infected PC can attack the login page | MGMT VLAN + HOST_ADMIN rule, anti-lockout off, admin-page blocks on This Firewall | IT lead | Closed 11 Dec |
| F5 | Staff can't open the webshop from inside | Business need? | Asked the owner → I12 for Sales only | Sales owner | Closed 15 Dec |
| F6 | Reply-to disabled (globally since 19 Dec) | In production, breaks replies with two internet lines | Lab only; production keeps it on and tests from a real outside point | IT lead | Accepted (lab) |
| F7 | Third-party SSH door on WAN (I10) | Hacked agency office, pre-auth sshd bugs, shared IP, exceptions outliving their reason | Jail + SFTP only + keys done; still: patch OpenSSH, confirm the IP, review 31 Jan, move to VPN | IT lead + sales | Mitigated |
| F8 | GUI login password-only | Stolen password = full control | Named admin + TOTP; root break-glass with own seed | IT lead | Closed 19 Dec (record a must-break test: password only → refused) |
| F9 | Drift: alias PORT_FW_ADMIN holds 443 + 22; docs said 443 only | Low (SSH off) | Remove 22 or document why; same name and content on FW-A and FW-B | IT lead | Open |
| F10 | SERVERS rule 6 used typed addresses | Drift if the jump host or the PLC moves | Source → HOST_JUMP (done 26 Dec); destination → an alias for the Site B PLC | IT lead | Open (source done) |
| F11 | Tunnel authenticates with a pre-shared key | A leaked key lets anyone pose as the peer | Fine for one tunnel if long and random; with more sites move to certificates | IT lead | Accepted |
| F12 | OFFICE rule 4 "SSH to jump host" allowed PORTS_FW_BLOCK (22, 80, 443) instead of 22, found by comparing the rules with this document | Any web page started on the jump host would have been open to the whole office | Port set to 22. pc1 → jump host: 80 and 443 changed from refused to timeout, 22 still works | IT lead | Closed 24 Dec |

## Change log

| Date | Change |
|---|---|
| 9 Dec 2026 | Segmentation rules + aliases; office → ERP/files; F2 fixed (NTP from firewall) |
| 10 Dec 2026 | DMZ (VLAN 40) + web1; Destination NAT 443 + WAN rule; first attacker checks; F4–F6 |
| 10–11 Dec 2026 | CHG-1210 (contractor) broke I2 on srv1 → rolled back, owner + IT lead told |
| 11 Dec 2026 | Agency SFTP door (I10) with jail; MGMT VLAN 99 (I11), anti-lockout off, side door closed; F4 closed |
| 15 Dec 2026 | HOST_SALES + OFFICE rule 7 (I12); F5 closed |
| **19 Dec 2026** | **Named admin + TOTP MFA, root break-glass seed (F8 closed) · IPsec tunnel to FW-B (route-based, reqid 10), WAN rules 3–4 (IKE/ESP from FW-B, logged), gateway IPSEC10_GW, route 10.20.0.0/16, SERVERS rule 6 (I13), IPsec tab block all · reply-to disabled globally (lab) · snapshots `pre-ipsec` / `ipsec-done`, encrypted backups** |
| 21 Dec 2026 | Document v7: I13, rules and findings F10–F11 added |
| 24 Dec 2026 | F12: OFFICE rule 4 allows only port 22 again |
| 26 Dec 2026 | Document v8, compared with a real export: MGMT rule 3 was in this document but missing on the firewall → added · OFFICE rule 6 logged although busy traffic shouldn't be → logging off · SERVERS rule 6 source → HOST_JUMP (F10) · descriptions of WAN rules 2–4 corrected here |
