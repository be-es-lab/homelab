# Site B guide: second site firewall + tunnel (vendor-neutral)

*21 Dec 2026 · Simon · vendor-neutral: the same steps on any firewall brand*

## 1 The problem

A second site gets its own firewall, its own address range and only the doors it needs. One tunnel to HQ carries the single conversation the business needs.

- **The site:** office PCs and a production line with a PLC, connected to the internet through one firewall (FW-B).
- **What the business needs:** the office gets the internet; the PLC stays cut off; the HQ OT engineer reaches the PLC through the HQ jump host; the firewall is managed from one place only.
- **The goal in one line (blast radius):** a hacked office PC can’t reach the PLC or the firewall, and a hacked PLC can’t phone home.

This guide is written for any firewall brand. Section 4 says where each step lives in OPNsense, pfSense, FortiGate and Sophos. The tunnel’s build steps are in the [VPN build guide](../s9-ipsec/vpn-build-guide.md); the rules are in the [FW-B policy](../s4-policy/policy-fw-b.md); this guide covers what Site B needs around it.

## 2 The map

Every room starts closed. Only the conversations in the table below are allowed; replies to them come back through the firewall’s state table.

![Site B: three closed rooms, one tunnel, one way in to the PLC](site-b-map.png)

FW-B routes between rooms; inside a room, devices reach each other through the room’s switch and never pass FW-B.

| From | To | Allowed? | Decided by (list → rule) | Why |
| --- | --- | --- | --- | --- |
| Office | internet | yes | Office → internet | staff need the web |
| Office | FW-B DNS (53) | yes | Office → DNS via firewall | one resolver, logged and filtered in one place |
| Office | any other DNS server | no | Office → block other DNS (logged) | malware can’t use its own DNS |
| Office | FW-B login page, any address | no | Office → block firewall admin pages | an infected PC can’t attack the firewall |
| Office | OT, MGMT, HQ | no | Office → block other internal | blast radius |
| MGMT admin PC | FW-B login (443) and ping | yes | MGMT → admin rule (logged) | the one place the firewall is managed from |
| MGMT | anything else | no | default deny | MGMT is not a master key |
| OT (PLC) | FW-B time (NTP, UDP 123) | yes | OT → time from firewall | the PLC needs a correct clock |
| OT (PLC) | anything else | no | OT → block all (logged) | a hacked PLC can’t phone home |
| HQ jump host srv1 | b-plc1:502 | yes | FW-A SERVERS → jump host to Site B PLC, then FW-B IPsec → HQ jump host to PLC | one guarded, logged door to the PLC |
| HQ, anything else | Site B | no | FW-B IPsec → block all (logged) | the tunnel carries one conversation |
| Site B, anything | HQ | no | Site B’s own lists, then FW-A IPsec → block all | Site B can’t start anything toward HQ |
| Internet | FW-B | no (only the tunnel handshake from FW-A’s address) | WAN default deny + IKE/ESP rules from the peer /32 | nothing published at Site B |

## 3 What we built, in order

Eleven steps, each with its reason and the check that proves it before the next step starts. Lab values are in brackets.

0. **Fill a values table for THIS site before touching anything.**
   - Why: you copy the pattern from HQ but change every value that names this site. Copied values were the most common slip (hostname, cable, network names).
   - What: address range with the site number in one place (10.20.x.x vs HQ’s 10.10.x.x), hostname (fw-b), which port is which room, DNS, admin user.
   - Check: no range overlaps another site. Overlapping ranges break the tunnel later, because neither firewall can tell the rooms apart.
1. **Install the firewall and match each port to its cable by MAC address.**
   - Why: the installer guesses which port is WAN and which is LAN. A wrong guess puts the office on the internet side.
   - Check: the MAC address on the switch or hypervisor side equals the MAC on the firewall’s interface page.
2. **Give WAN its address and gateway; give each inside room its .1 address and NO gateway.**
   - Why: a gateway points the way out, so it only belongs on WAN. Inside, the firewall IS the gateway for the room.
   - Check: from the firewall, ping the upstream router and an internet address.
3. **First login and base hardening.**
   - Compare the login page’s certificate fingerprint with the console before typing a password.
   - Wizard: hostname = this device. Update to the same version as HQ (take a snapshot or config backup first).
   - Create a named admin and test it in a second browser tab before leaving root. Root becomes the break-glass account.
   - Save an encrypted config backup named after this device.
4. **Office room and the first user PC.**
   - The firewall’s DHCP hands out an address plus the firewall’s own .1 as gateway and DNS.
   - Check: the lease shows this PC’s name and MAC; the PC’s DNS file names the firewall; the internet works; Live View shows the PC’s line.
   - A PC made by copying another needs its identity reset (hostname, machine ID, SSH keys, DHCP client ID) or two PCs fight over one lease.
5. **MGMT room: the only place the firewall can be administered from.**
   - Own port or VLAN, static address, no DHCP.
   - One logged rule: admin PC → firewall login page (443) and ping. Everything else in MGMT stays at default deny.
   - Prove the login works from MGMT in a second tab, THEN switch off the anti-lockout rule, last.
   - Check: from the office, the login page times out on every firewall address, including the public one.
6. **Office rules, top to bottom (first match wins).**
   1. Block firewall admin pages (destination = the firewall itself, every address)
   2. DNS to the firewall
   3. Block all other DNS (logged)
   4. Block other internal (destination = all private ranges, logged)
   5. Internet (destination = any)
   - Then delete the factory allow-all rules.
   - Why this order: rule 5’s destination is “any”, which includes every private address. Only rule 4 above it makes “internet” mean “not internal”.
   - Check: office PC → a website succeeds; → firewall login, → PLC 502 both time out, and Live View shows the blocking rule’s name.
7. **OT room and the PLC.**
   - Own port or VLAN, static devices only, no DNS.
   - Rules: 1 time (NTP, UDP 123) to the firewall, not logged · 2 block all from OT, logged.
   - PLC: static address, gateway = the firewall’s .1 (so replies to HQ can find their way back), time server by IP with no fallback names.
   - The PLC program runs as an enabled service, so it comes back after a restart.
   - Check: PLC → internet times out with “OT: block all”; the PLC’s clock syncs from 10.20.30.1.
8. **Tunnel to HQ (build steps in the [VPN build guide](../s9-ipsec/vpn-build-guide.md)).**
   - Values: peers 203.0.113.1 ⇄ 203.0.113.2, tunnel addresses 10.255.0.1 ⇄ 10.255.0.2, IKEv2, route-based.
   - WAN rules on both firewalls: IKE (UDP 500/4500) and ESP from the peer’s /32 only, logged.
   - One route per site: HQ sends 10.20.0.0/16 into the tunnel, Site B sends 10.10.0.0/16. Future rooms are already routed.
   - Check: phase 2 shows bytes going in AND out on both sides.
9. **Rules across the tunnel. A route is a signpost, not a permission: two lists must say yes.**
   - HQ, the sender’s door (SERVERS): jump host → 10.20.30.145:502, placed above “block other internal”.
   - Site B, the IPsec list: pass that one conversation, block everything else (logged).
   - HQ, the IPsec list: block everything that Site B starts (logged).
   - Check: jump host → PLC 502 succeeds, with both rule names in Live View; an HQ office PC → PLC times out; a Site B office PC → jump host is blocked.
10. **Close.** Encrypted backups of both firewalls, a snapshot (lab), and one policy-doc row per new rule (intent, owner, proof).

## 4 Brand names for each step

The steps are the same on every brand; only the menu names change. One real difference: OPNsense and pfSense keep one rule list per interface, while FortiGate and Sophos write each rule with both a source and a destination interface or zone.

| Step | OPNsense (26.x, our lab) | pfSense | FortiGate | Sophos Firewall |
| --- | --- | --- | --- | --- |
| Ports, rooms, VLANs | Interfaces → Assignments; Interfaces → Devices → VLAN | Interfaces → Assignments (VLANs tab) | Network → Interfaces | Network → Interfaces (Add VLAN) |
| DHCP for a room | Services → Dnsmasq DNS & DHCP | Services → DHCP Server | on the interface itself (Network → Interfaces → edit) | Network → DHCP |
| Rules | Firewall → Rules → (interface) | Firewall → Rules → (interface) | Policy & Objects → Firewall Policy | Rules and policies → Firewall rules |
| Aliases / objects | Firewall → Aliases | Firewall → Aliases | Policy & Objects → Addresses, Services | Hosts and services |
| Live log of decisions | Firewall → Log Files → Live View | Status → System Logs → Firewall | Log & Report → Forward Traffic | Log viewer |
| Open connections (states) | Firewall → Diagnostics → States | Diagnostics → States | Dashboard → FortiView Sessions | Current activities → Live connections |
| Static routes | System → Routes | System → Routing → Static Routes | Network → Static Routes | Routing → Static routes |
| Site-to-site IPsec | VPN → IPsec → Connections | VPN → IPsec | VPN → IPsec Tunnels | Site-to-site VPN → IPsec |
| Config backup | System → Configuration → Backups | Diagnostics → Backup & Restore | admin menu → Configuration → Backup | Backup & firmware → Backup & restore |

Menu names for pfSense, FortiGate and Sophos are from memory and move between versions. Check the vendor’s documentation for the version in front of you before relying on a path.

## 5 How we proved it

Every result below was seen in the lab (12–19 Dec 2026). A block counts as proven only when Live View names the rule, not just because the test timed out.

| Test | Expected | Proof |
| --- | --- | --- |
| b-pc1 → a website (443) | succeeded | Live View: OFFICE internet rule |
| b-pc1 → FW-B login on 10.20.10.1, 203.0.113.2 and 10.20.99.50 | timeout | Live View: block firewall admin pages / block other internal |
| b-pc1 → b-plc1 10.20.30.145:502 | timeout | Live View: OFFICE: block other internal |
| b-plc1 → 1.1.1.1:443 | timeout | Live View: OT: block all |
| b-plc1 clock | synced | time status shows server 10.20.30.1 |
| srv1 (HQ jump host) → b-plc1:502 | succeeded | FW-A SERVERS in: “SRV: jump host → Site B PLC (Modbus)” · FW-B IPsec in: “IPsec: HQ jump host → PLC (Modbus)” |
| pc1 (HQ office) → b-plc1:502 | timeout | not allowed by any list |
| b-pc1 → srv1:22 | blocked | Site B can’t start anything toward HQ |
| Tunnel carrying traffic | bytes in and out | phase 2 counters rising on both firewalls |

**Attacker check:** from the internet test client (client2), nmap of 203.0.113.2 on ports 22, 80 and 443 showed all three **filtered**. Nothing on FW-B answers from outside except the tunnel’s own handshake from FW-A’s address.

## 6 Traps we hit

Each trap below happened during the build, with the habit that prevents it.

| Trap | What happened | Habit |
| --- | --- | --- |
| Copied values | Hostname stayed fw-a; second cable landed on HQ’s office network (two DHCP servers in one room) | Read every word that names a thing: is this MY thing? |
| Guessed ports | The installer’s WAN/LAN guess was taken on trust | Match ports by MAC address |
| “No rules = open” | Predicted the new WAN would let the login page through | No rules = a wall (default deny) |
| Update before backup | Updated before taking a snapshot | Snapshot or config backup first, every time |
| Silent allow rule | Factory LAN rule didn’t log, so Live View showed nothing | Log allow rules you need to see; “no line” counts only if the rule logs |
| Wrong Live View line | Read the admin’s own GUI traffic as the user’s | Filter on the user’s IP; find the IN line at the sender’s door |
| Copied PC identity | Clone kept the old machine ID (two copies) and DHCP client ID | Reset as root, print before and after, check after the reboot |
| Name vs fields | “Block other DNS” was built as Pass; “internet” meant “any” | Read the fields, not the description |
| Anti-lockout | Office reached the login page, even on the public address | Switch it off last, from the MGMT tab, after MGMT is proven |
| Locked break-glass | After MFA, root couldn’t log in on the console | Test the break-glass after every login change, while still logged in |
| Tunnel lane never started | Phase 1 up, phase 2 empty (“Trap” start action) | Use Start; check bytes in and out |
| Answers sent the wrong way | Handshake replies went to the ISP router’s MAC (reply-to) | tcpdump with MAC addresses on the WAN; lab-only fix |
| Quiet retries | Retries matched an existing state, so Live View showed no new lines | Look at States, tcpdump or the IPsec log instead |

## 7 In a real company

The lab took shortcuts to keep the build small. A 200-person manufacturer would do these differently.

| Lab shortcut | In a real company |
| --- | --- |
| One firewall port per room at Site B | VLANs on a managed switch at both sites; separate ports only for tiny sites or OT kept physically apart on purpose |
| Admin PC with a leg in each room | Admins work from one MGMT network, reaching other sites over the tunnel or through a jump host |
| No MFA on FW-B | MFA on every firewall, named admins, root sealed (password in a vault, use logged and alerted, changed after use) |
| Pre-shared key for the tunnel | Fine for one tunnel if long and random; with many sites, certificates scale better and can be revoked one by one |
| Reply-to switched off | Left on; it was only needed because the lab’s test clients share the WAN cable |
| Fake PLC program | A real PLC; any change on it needs the OT owner and a maintenance window, never a surprise reboot |
| Backups by hand | Automatic, off-box config backups, a change record for every rule, the same firmware version at every site |
| Checking the tunnel by eye | Monitoring that alerts when the tunnel drops or its bytes stop counting |

## 8 Check yourself

Answer out loud first, then open the answer.

<details><summary>An office PC still opens the firewall login page on the firewall's public address. Which rule is missing, and where does it go?</summary>

“Block firewall admin pages” with destination = the firewall itself (every address), at the top of the office list. “Block other internal” misses the public address because it isn’t private, so the internet rule lets it through.

</details>

<details><summary>Why does one 10.20.0.0/16 route serve every future Site B room, and what still stops HQ from reaching a new room?</summary>

Every Site B range starts with 10.20, so one line covers them all. The route only points the way; the sender’s list at HQ and Site B’s IPsec list must both allow the traffic.

</details>

<details><summary>Why does the PLC have no DNS, and how does it get its time?</summary>

It only talks to a few fixed addresses, DNS is one more thing that can fail or be forged, and DNS is a way out. Its time server is set by IP (10.20.30.1) with no fallback names.

</details>

<details><summary>Site B uses a port per room; HQ uses VLANs on a trunk. When do you choose each?</summary>

Ports per room: a tiny site, or OT kept physically separate on purpose. VLANs: almost everywhere else; many rooms on one cable, desks moved in the switch config. The firewall’s rules work the same either way.

</details>

<details><summary>The tunnel keeps retrying, but Live View shows no new lines. Why, and where do you look?</summary>

The first packet created a state; retries ride that state and never reach the rule list, so nothing is logged. Look at States (filtered on the peer), tcpdump on WAN, or the IPsec log.

</details>

<details><summary>You just switched on MFA for the firewall. What do you test before logging out, and from where?</summary>

The break-glass login, from the console where you would really use it, while your working session is still open.

</details>

<details><summary>Someone swaps "block other internal" and "internet" on the office list. What happens?</summary>

“Internet” has destination any, so it now matches everything first: the office reaches the PLC, MGMT and the other site. “Block other internal” never gets a hit.

</details>

<details><summary>The HQ engineer can't reach the PLC at Site B. Which lists must all say yes, in order?</summary>

FW-A’s SERVERS list (the sender’s door), then FW-B’s IPsec list. The tunnel itself must also be up (WAN rules and the key), and the PLC must be listening on 502.

</details>

