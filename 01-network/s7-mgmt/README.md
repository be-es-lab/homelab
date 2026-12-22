# S7: Locking down firewall admin access (MGMT VLAN 99)

*11 Dec 2026 · FW-A (OPNsense) · closes finding F4 · intent I11 in [../s4-policy/policy-fw-a.md](../s4-policy/policy-fw-a.md)*

## 1. The problem
Any office PC could reach the firewall's login page (attacker-view scan, 10 Dec: pc1 → 10.10.10.1:443 **open**). The firewall controls every door in the company, so an infected PC must not even be able to knock on its admin pages. Cause: OPNsense's automatic **anti-lockout** rule, which sits above your own rules on LAN.

## 2. Before → after

| | Before | After |
|---|---|---|
| Who reaches the login page | every office PC (anti-lockout), on 10.10.10.1 | only the admin PC (10.10.99.50), only on 10.10.99.1 |
| How the admin gets there | office LAN | MGMT network, VLAN 99 |
| Office / servers → any FW-A address :22/80/443 | open on 10.10.10.1 and on 203.0.113.1 (side door) | filtered everywhere |
| Office DNS from FW-A | works | still works |

## 3. What I did
1. Snapshot first. If the GUI locks you out, revert in a minute.
2. Switch: VLAN 99 added to FW-A's trunk; the admin PC gets an access port in VLAN 99, 10.10.99.50/24. A trunk carries only the VLANs listed on it.
3. FW-A: VLAN 99 → interface MGMT, 10.10.99.1/24, gateway empty, no DHCP.
4. First knock from the admin PC → MGMT **default deny** in Live View. That proved the switch plumbing (the knock reached FW-A) and that a new interface passes nothing.
5. Aliases HOST_ADMIN, PORT_FW_ADMIN → MGMT rules: admin → MGMT address :443 (logged) · admin ping (not logged) · SSDP discovery noise blocked without logging.
6. Proved the new path in a **second browser tab** (https://10.10.99.1), then **disabled anti-lockout from that tab**. Remove the old way in last, or you lock yourself out (the same idea as keeping a second terminal open when changing SSH settings).
7. Attacker-view scan from pc1 found a **side door**: 203.0.113.1, FW-A's public address, isn't private, so "OFFICE: internet" (destination any) let the login page through. Fix: alias PORTS_FW_BLOCK (22, 80, 443) + "block firewall admin pages" with destination **This Firewall**, at the top of OFFICE and SERVERS, logged.
8. Encrypted config backup.

**Pro practice:** manage network devices only from a dedicated management network and trusted hosts (CISA/NSA guidance); disable anti-lockout and allow only trusted hosts (Netgate/pfSense docs); dedicated admin workstations (CIS Controls 12.8); MFA on admin logins (added 19 Dec).

**Lab shortcuts → production:** the lab host has a leg in several networks → in production the admin PC sits only in MGMT, or reaches it through a VPN or bastion · one admin address → each admin PC, or one bastion; remote admins come in over VPN.

## 4. Commands and places

| Command / place | What it does | When |
|---|---|---|
| `ip r get <ip>` | which interface (`dev`) and which sender address (`src`) a machine will use | a machine with two legs: "which door will this knock use?" |
| Firewall → Settings → Advanced → Disable anti-lockout | removes the hidden LAN rule | only after your own admin path is proven |
| Firewall → Diagnostics → States | delete existing connections for an address | when a new block must take effect now |

## 5. How it was proven
- Admin: https://10.10.99.1 → login; Live View MGMT in pass "MGMT: admin PC to firewall admin"; ping 3/3 (not logged → the client output is the proof).
- pc1 `nmap -Pn -p 22,80,443 10.10.10.1 10.10.99.1 203.0.113.1` → before the fix: 203.0.113.1 80/443 **open** (side door) → after: all filtered.
- srv1 `nc -zv -w 3 203.0.113.1 443` → timeout; Live View SERVERS in block "SRV: block firewall admin pages" ×3 (SYN + 2 retries).
- Still works: pc1 `nslookup example.com 10.10.10.1` → answer; admin tab → ok.

## 6. Traps
- **Which list decides = the sender's door.** pc1 → 10.10.99.1 is judged by the **OFFICE** list; 10.10.99.1 is only a nameplate on FW-A's MGMT door.
- **Block = timeout, not refused.**
- **State table:** the old office tab kept working for a couple of minutes after the change (existing connections), then timed out.
- **"Block other internal" ≠ "block the firewall":** the public address isn't private → use **This Firewall**.
- **Source port vs destination port:** the alias in the source-port box matched nothing (a client's source port is random).
- **Wrong machine:** ran nmap on the admin host instead of pc1 → check the prompt before every test.
- **Filtered isn't always a rule:** FW-A stays silent on its own closed ports.
- **Noise:** SSDP 239.255.255.250:1900 from the admin PC filled the log → blocked without logging.

## 7. In a real company
Admin pages, SSH and SNMP of firewalls, switches, Wi-Fi controllers and server consoles (iLO/iDRAC) live on a management network. Only a few hardened admin workstations or a bastion can reach it; remote admins come in over VPN first. Every admin login is logged, uses a named account and MFA. After any change to admin access: scan from the wrong sides (office, servers, internet) and test that normal services still work.

## 8. Check yourself
1. pc1 knocks on 10.10.99.1:443. Whose list decides, which rule, and what does pc1 see?
2. Why did "block other internal" not protect 203.0.113.1, and why is the fix's destination *This Firewall* rather than 203.0.113.1?
3. You built a block rule and the test still passes. What do you check first?
4. Why must the anti-lockout be removed last, and from which tab?
