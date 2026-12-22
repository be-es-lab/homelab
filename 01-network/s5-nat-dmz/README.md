# S5: Publishing a server safely (NAT + DMZ) and following the packet

*10 Dec 2026 · FW-A (OPNsense) · rules and intents I8, I9 in [../s4-policy/policy-fw-a.md](../s4-policy/policy-fw-a.md)*

## A. Publishing a server: NAT + DMZ

### 1. The problem
Customers on the internet must reach the company's webshop. Opening a door from the internet means strangers talk to that server, and some will attack it. So it gets its own segment, the DMZ, where a break-in is a dead end.

### 2. Before → after
```
BEFORE  client2 ──✗──> 203.0.113.1           (default deny, nothing published)

AFTER   client2 ──443──> 203.0.113.1 ──DNAT──> web1 10.10.40.10:443   [DMZ, VLAN 40]
        web1 ──✗──> OFFICE / SERVERS / OT / internet     (logged)
        jump host ──22──> web1                            (admin door, logged)
```

### 3. What I did
1. **Read Source NAT** (Firewall → NAT → Source NAT, formerly "Outbound"). Mode Automatic, the list looked empty → proof on the wire instead: `tcpdump` on the WAN cable showed pc1's ping leaving as **203.0.113.1**.
2. **Proved NAT ≠ permission:** plc1 → 9.9.9.9 = 100% loss, "OT: block all from OT". The rule blocks first; NAT only rewrites packets a rule already passed.
3. **Chose the DMZ design:** not in SERVERS (same subnet = the switch carries it and the firewall never sees it). Own segment = VLAN 40 on the trunk. A physical DMZ port is for higher stakes.
4. **Switch:** saved the "before" config, added VLAN 40 to the trunk, read the live port to confirm. The blueprint and the running port are two places.
5. **FW-A:** VLAN 40 → interface **DMZ**, 10.10.40.1/24, **gateway empty**, **no DHCP** (servers get static, documented addresses).
6. **DMZ rules:** DNS + NTP to the DMZ address, then **block all from DMZ (logged)**. On SERVERS: "jump host SSH to web1" **above** "block other internal". Deny by default in all three directions; one admin door.
7. **web1:** a clone with a **new identity** (hostname, machine-id, new SSH host keys) → nginx on **443 only** (`ss -tln`: 22 + 443, no 80), `server_tokens off`, `nginx -t` before reload → static 10.10.40.10, gateway 10.10.40.1 → moved into VLAN 40 → reached through the jump host (`ProxyJump`).
8. **Destination NAT** (formerly "Port Forward"): WAN, TCP, WAN address:443 → 10.10.40.10:443, logged, firewall rule manual.
9. **WAN pass rule:** destination **web1's inside address**, port 443 (NAT happens first, then the rule sees the inside address), logged.
10. **Reply-to (lab only):** disabled on that rule; see below.

Lab shortcuts → in production: nginx installed before the move (→ internal mirror or update proxy) · self-signed certificate (→ a real one) · reply-to off (→ on; test from a real outside point) · admin GUI reachable from the office (→ management network only, fixed in [S7](../s7-mgmt/README.md)).

### 4. Commands and places

| Command / place | Tells you / does | Reach for it when | Look for |
|---|---|---|---|
| `sudo tcpdump -n -e -i <cable> -c N tcp port 443` | packets on one cable, with MAC addresses, stops by itself | "did it arrive? did anything come back?" | `A > B`, flags `[S]` `[S.]` `[R]`, destination MAC |
| `ss -tln` (on the server) | what the server listens on | after installing a service | only the ports you meant |
| `nmap -Pn -p <ports> <target>` | open / closed / filtered per port | attacker check after an exposure change | compare with your prediction |
| Firewall → NAT → Destination NAT / Source NAT | publishing / outbound NAT | publishing a server | firewall rule = manual; mode |
| Live View, **In** lines | which rule decided; **rdr** = NAT happened | any test | interface + rule name |

### 5. How it was proven
- Outside: client2 `nc` → succeeded, `curl -k` → page. Live View: rdr + "WAN: webshop…".
- Admin: `ssh web1` through the jump host → `web1`; Live View: "OFFICE: SSH to jump host" + "SRV: jump host SSH to web1".
- **Attacker check from outside** (client2 → 203.0.113.1: 22, 80, 443): predicted filtered / filtered / open → **3/3 match**; the 22 and 80 knocks logged as default deny.
- **Attacker check from inside** (pc1): FW-A GUI 443 **open** (anti-lockout → finding F4, fixed in S7), jump host 22 open (intended), web1 443 filtered (finding F5, a business question), web1 22 + plc1 502 filtered (intended).
- **Reading nmap:** pass + listening = **open** · block = **filtered** · reject or nothing listening = **closed**.

### 6. Traps
- **Empty Source NAT list ≠ no NAT** (Automatic mode). Look at the wire.
- **Gateway on a firewall's inside interface** must be empty. "GW .1" on the diagram is the devices' gateway = the firewall's own address.
- **"No rules = allow all"** is wrong: every new interface is default deny.
- **WAN rule destination = WAN address** never matches; the rule sees the address after NAT.
- **Reply-to:** the SYN-ACK left FW-A toward the gateway's MAC instead of the client's → the ISP router dropped it (no state) → timeout. Lab only.
- **Clones share SSH host keys and machine-id** until reset → expect "REMOTE HOST IDENTIFICATION HAS CHANGED" afterwards; `ssh-keygen -R <ip>`.

### 7. In a real company
- **When:** a new webshop, supplier portal, VPN or mail server must be reachable from outside; the business asks, the IT lead approves.
- **Change record:** intent + owner, port, server, DMZ rules in all three directions, logging on, rollback (disable the NAT + WAN rule), proof from outside + an attacker-view scan.
- **Attacks it limits:** exploitation of the public-facing server (MITRE ATT&CK T1190) → the DMZ stops the next step, lateral movement (TA0008); scanning (T1595) shows up in the logs. Never publishing admin doors limits abuse of external remote services (T1133).
- **Source:** NSA Network Infrastructure Security Guide (public systems in DMZ subnets).

### 8. Check yourself
1. pc1's ping leaves FW-A as 203.0.113.1. OT is in the NAT list too. Can plc1 reach the internet? Why?
2. Why must the WAN pass rule for a port forward point at the inside IP, not the WAN address?
3. nmap says *filtered*. What does that mean, which firewall action causes it, and what would *closed* mean instead?

---

## B. Troubleshooting: follow the packet

### 1. The problem
"It doesn't work" has dozens of possible causes. Guessing wastes hours. The method finds **the first place where the packet does something wrong**, using evidence.

### 2. Draw the path, both directions
```
client2 → FW-A WAN → NAT → WAN rule → DMZ → web1
client2 ← FW-A WAN ← un-NAT ← FW-A DMZ ← web1        (replies!)
```

### 3. The method
1. **Name the symptom exactly:** succeeded / refused / timeout. Timeout = silence (dropped or lost); refused = something alive said no.
2. **Draw the path**, both directions. Every arrow is a checkpoint.
3. **Tick off checkpoints with evidence**, cheapest first (the firewall's live log).
4. **The fault is right after the last ✅.** Pick one place to look that answers the next unknown.
5. **Read the output field by field** and compare with what it should be: direction, flag, IP, MAC. The first wrong field is the lead.
6. **Turn the mismatch into a precise question** ("the reply goes to the gateway's MAC", not "port forward timeout").
7. **Narrowest fix → predict → retest from both sides.**

Rules of thumb: IPs right but it doesn't arrive → look one layer down (MAC). Two paths fail the same way → look at what they share. Docs out of date → live evidence wins.

### 4. The two tickets
- **Reply-to:** timeout → Live View: rdr ✅ pass ✅ out to DMZ ✅ → capture on the WAN with `-e`: the SYN-ACK leaves FW-A toward the **ISP router's MAC** → router drops it → reply-to off on that rule → succeeded.
- **Missing gateway:** customer timeout + admin SSH "timed out during banner exchange" → both paths pass FW-A and leave on DMZ → the shared part = web1 → capture on web1's cable: only `[S]`, no reply, **not even `[R]`** → it can't send an answer anywhere → console → `ip r`: no `default via` → added the route; the config file already had the gateway → both paths work.

### 5. Traps
- Guessing a result ("it would time out") instead of looking.
- Writing the cause in the symptom slot, or the tool as the step.
- Reading "DMZ Out pass" as "web1 answered". It only means FW-A handed the packet over.
- No SSH to the broken server → the console (break-glass).

### 6. In a real company
- You can't touch the customer's PC → your own outside test point (phone on 4G, cloud VM), an uptime monitor, or the customer's IP + time → search the firewall log.
- Close every ticket with Step / Cause / Proof / Fix (see [S6 tickets](../s6-tickets/README.md)).
