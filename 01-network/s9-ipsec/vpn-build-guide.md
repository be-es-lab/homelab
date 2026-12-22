# VPN build guide: IPsec, WireGuard, OpenVPN on any platform

*19 Dec 2026 · Simon*

## How to use this guide

Every tunnel, on any firewall brand, is built in the same order: plan both ends, open the doors, give both ends an identity, configure the side that waits before the side that calls, bring it up, route traffic in, allow it on both ends, then prove it. The menus differ between vendors; the order and the checks don’t.

**The rule: one step, one check.** If a check fails, stop and fix it there. A step built on top of an unproven one turns a 2-minute fault into an hour of guessing.

**The universal order, with the check that closes each step:**

1. **Plan both ends** in one values table (Step 0 below).
   - Check: no overlapping networks; every value names a real thing at *this* site.
2. **Way back first:** a config backup on both firewalls (a snapshot too, if they are VMs).
   - Check: the backup file exists and opens; the snapshot is listed.
3. **Reachability and doors:** each end can reach the other’s public address, and each end’s WAN allows the VPN’s ports, from the peer only.
   - Check: the WAN rules exist on both ends, logged.
4. **Identities:** keys, certificates or a pre-shared key.
   - Check: what one side shows as “remote” is exactly what the other side shows as “local”.
5. **Configure the waiting side first** (server, responder, hub).
   - Check: the service is running and listening on its port.
6. **Configure the calling side** (client, initiator, spoke): a mirror of the waiting side.
   - Check: read both configs side by side; every local value on one side is the remote value on the other.
7. **Bring it up.**
   - Check: the status page on **both** ends shows it up, and the log says so.
8. **Route traffic into the tunnel.**
   - Check: the route table sends the far networks into the tunnel, and the byte counters rise when you test.
9. **Allow it on both ends:** a knock through a tunnel passes two lists, the sender’s door at one end and the tunnel’s tab at the other.
   - Check: the firewall log at each end names your rule.
10. **Prove and document** (the Prove section).
    - Check: what must work works, what must break breaks, it survives a reboot, and a fresh backup exists.

**Site-to-site vs remote access.** In a site-to-site tunnel both ends are equal and either can call; you still finish one end, then mirror it on the other. In remote access there is one server and many clients: the server is built and proven first, then each client.

## Step 0 for every tunnel: the plan

Fill this table for both ends before you touch either firewall. Most tunnel faults are one value that differs between the two ends, and this table is where you catch it.

| Value | Side A | Side B | Rule |
| --- | --- | --- | --- |
| Role |  |  | Site-to-site: either end can call. Remote access: the company firewall is the server, devices are clients. |
| Public address or DNS name |  |  | Reachable from the other end. Static, or a DNS name that follows it. |
| Inside networks |  |  | Must not overlap with the other end, or with remote users’ home networks (avoid 192.168.0.x and 192.168.1.x for company ranges). |
| Tunnel addresses |  |  | A small unused range only for the tunnel: a /30 for a site-to-site link, a pool such as a /24 for remote users. |
| Type and mode |  |  | IPsec IKEv2 route-based or policy-based · WireGuard · OpenVPN. |
| Authentication |  |  | IPsec: certificates, or a long random pre-shared key. WireGuard: a key pair per peer. OpenVPN: a certificate per user or device, plus a user login where needed. |
| Crypto settings |  |  | Identical on both ends. Vendor defaults only when both ends run the same product and version. |
| Port and protocol |  |  | IPsec: UDP 500, UDP 4500 and ESP. WireGuard: one UDP port (51820 is common). OpenVPN: UDP 1194 is the official port. |
| What may cross |  |  | Source → destination : port, for each direction. These become the firewall rules (least privilege). |
| Owner and contact |  |  | Who runs each end, who approves changes. Essential when the other end belongs to another company. |
| Monitoring |  |  | What alerts you when the tunnel drops. |

**Lab example (HQ ⇄ Site B, 19 Dec):** 203.0.113.1 ⇄ 203.0.113.2 · 10.10.0.0/16 ⇄ 10.20.0.0/16 · tunnel 10.255.0.1 ⇄ 10.255.0.2 · IPsec IKEv2 route-based · pre-shared key (lab only) · allowed: 10.10.20.10 → 10.20.30.145 : 502.

**Choosing the type:**

| Need | Usual choice | Why |
| --- | --- | --- |
| Tunnel to another company, a cloud provider or a different firewall brand | IPsec IKEv2 | The standard every vendor speaks. |
| Your own sites, both ends under your control | IPsec or WireGuard | WireGuard has very few settings: keys, addresses, one port. |
| Staff working from home | The firewall’s remote-access VPN: OpenVPN, IPsec IKEv2 or WireGuard | OpenVPN and IPsec tie into user accounts and MFA. WireGuard has no user logins of its own: each device is a key. |

**Route-based or policy-based (IPsec):** route-based puts a tunnel interface on each firewall, and normal routes decide what goes in. Adding a network later means one route, not a new phase 2. Use policy-based only when the other end supports nothing else.

## IPsec site-to-site, step by step

IPsec comes up in two phases. **Phase 1** (IKE) is the handshake: the two firewalls agree on settings and prove who they are. **Phase 2** (the child or IPsec SA) is the encrypted lane that actually carries traffic. Finish one end, mirror it on the other, and prove each phase before you move on.

1. **Agree the settings with the other end.** IKEv2; certificates in production, a long random pre-shared key only where certificates aren’t possible; one proposal both ends accept; route-based or policy-based.
   - NIST recommends IKEv2 and lists IKEv1 as legacy. It calls pre-shared keys less secure than certificates and requires them to be highly random. Recommended: AES (GCM or CBC), HMAC-SHA-256 or stronger, DH group 14 or higher; lifetimes of 24 h for phase 1 and 8 h for phase 2. [NIST SP 800-77r1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf)
   - Check: both admins hold the same values table (Step 0), including the ID each end will present.
2. **Open the doors on both WANs.** Allow UDP 500 and UDP 4500 (the handshake, including NAT traversal) and ESP (the encrypted data), from the peer’s public address only, logged. Some products add these rules for you; others don’t, e.g. [OPNsense Connections](https://docs.opnsense.org/manual/vpnet.html).
   - Check: the rules exist on both ends. Later, the other end shows a pass line or a state with your rule’s name.
3. **Make the identity material.** A pre-shared key: generate it randomly (for example `openssl rand -base64 32`) and hand it over out of band, never by email or chat. Certificates: both ends trust the issuing CA, and both clocks are right (NTP), because certificates carry validity dates.
   - Check: each end’s local ID is exactly the other end’s remote ID.
4. **Phase 1 on side A:** local address, remote address, IKE version, proposal, local and remote authentication, lifetime, dead peer detection.
   - Check: saved and applied; the IPsec service is running.
5. **Phase 2 on side A.**
   - Route-based: a tunnel interface with its own small addresses (for example 10.255.0.1/30) and an ID that links it to phase 2 (called reqid on some products). Traffic selectors 0.0.0.0/0 ⇄ 0.0.0.0/0. The lane starts automatically when the service starts, not only on demand.
   - Policy-based: list the local and remote networks exactly; the other end lists the same networks, swapped.
   - Both: PFS group and lifetime.
   - Check: the phase 2 entry sits under phase 1, enabled.
6. **Mirror everything on side B.** Swap local and remote everywhere: addresses, IDs, networks, tunnel addresses.
   - Check: read the two configs side by side. Every local value on A is the remote value on B.
7. **Bring it up** from one end: initiate, connect, or restart the IPsec service.
   - Check on **both** ends: phase 1 established, phase 2 installed, and the log says established. Not up? Go to the ladder below: the log names the reason.
8. **Route traffic in (route-based only).** Add a gateway whose address is the peer’s tunnel address, on the tunnel interface, never marked as an upstream or default gateway. Then a static route for the far networks via that gateway (at scale: dynamic routing such as BGP over the tunnel). Policy-based needs no route: the policy pulls matching traffic in.
   - Check: the route table sends the far networks into the tunnel, and a test makes the phase 2 bytes rise on both ends.
9. **Keep the real addresses (no NAT).** Traffic in the tunnel must not be translated. Automatic outbound NAT usually leaves a route-based tunnel alone; policy-based setups on some products need an explicit no-NAT rule.
   - Check: the far end’s log shows the sender’s real inside address.
10. **Allow it on both ends.** At the sender’s end, on the sender’s own interface: source → far destination : port, above any broader block. At the far end, on the IPsec or tunnel rules: the same allow, then block all, logged. Replies come back through the state table.
    - Check: the firewall log at each end names your rule.

Then prove it (the Prove section).

**Lab-only trap (19 Dec):** both lab firewalls sit on one pretend-internet segment, so reply-to sent each firewall’s answers to the ISP router instead of the peer. Real sites sit on different ISP networks, where this doesn’t happen.

## WireGuard, step by step: server first, then each peer

WireGuard has no phases and nothing to negotiate. Each device has a key pair, each end knows the other’s public key, and each end has a list of which addresses belong to which peer. When the keys and the lists match, it works; when they don’t, it stays silent, so the checks matter even more.

**Four words to know:**

- **Key pair:** the private key stays on its device; only the public key goes to the other end.
- **AllowedIPs:** the addresses that belong to that peer. Traffic *to* them goes to that peer, and traffic *from* that peer is accepted only from them. The man page defines it as the addresses “from which incoming traffic for this peer is allowed”. [wg(8)](https://www.man7.org/linux/man-pages/man8/wg.8.html)
- **Endpoint:** where to reach the peer (public IP:port). The server needs none for roaming laptops; it learns their address when they connect.
- **PersistentKeepalive:** a small packet every few seconds so a NAT router keeps the way back open. Off by default; the suggested value is 25 seconds. [WireGuard quick start](https://wireguard.com/quickstart)

**The steps:**

1. **Plan** (Step 0): a tunnel network (for example a /24 for remote users), one /32 per peer, the listen port.
   - Check: no overlap with any inside network or a typical home network.
2. **Way back:** a config backup on the firewall.
   - Check: the file exists.
3. **Open the door on the server’s WAN:** the listen port, UDP. From anywhere for roaming laptops; from the peer’s public IP only for site-to-site.
   - Check: the rule exists, logged.
4. **Server: keys and interface.** Generate the server’s key pair (`wg genkey | tee privatekey | wg pubkey > publickey`, or the firewall’s Generate button), set the listen port and the server’s tunnel address.
   - Check: the interface is up and listening on that port (status page, or `wg show` shows “listening port”).
5. **Client: generate its key pair on the client itself.** Only its public key leaves the device.
   - Check: you hold the client’s public key, and its private key never left it.
6. **Server: add the peer.** The client’s public key; AllowedIPs = the client’s tunnel /32 (plus the networks behind it, for site-to-site). No endpoint for a roaming laptop.
   - Check: the peer is listed with the right public key and AllowedIPs.
7. **Client: its config.** Its own private key and tunnel address; the peer = the server’s public key; Endpoint = the server’s public IP:port; AllowedIPs = what should go through the tunnel (company networks only for a split tunnel, 0.0.0.0/0 for everything); PersistentKeepalive = 25 when it sits behind NAT.
   - Check: read both ends side by side. The public key on each end is the other end’s own, and the addresses mirror.
8. **Bring it up from the client.** WireGuard only speaks when there is traffic, so ping the server’s tunnel address.
   - Check on the server: “latest handshake: a few seconds ago” and the transfer counters rising. A peer with no handshake line has never connected. [Ubuntu: troubleshooting WireGuard](https://ubuntu.com/server/docs/how-to/wireguard-vpn/troubleshooting/)
9. **Route it.** Site-to-site: a route on each firewall for the far networks into the WireGuard interface, and the far networks listed in that peer’s AllowedIPs. The servers behind each firewall need their own firewall as gateway, so the answers find the way back.
   - Check: a test to an inside server succeeds; the counters rise on both ends.
10. **Allow it.** On the WireGuard interface’s rules at the server: tunnel network → the inside destinations and ports it needs, logged, then block all. Site-to-site: also the sender’s door at the other end.
    - Check: the firewall log names your rule.
11. **A lost or stolen device:** delete its peer, which means its public key, on the server. That is how you revoke it.

**Error words:** “Required key not available” means a route sends traffic into WireGuard, but the target address isn’t in any peer’s AllowedIPs.

## OpenVPN remote access, step by step: certificates, server, then each client

OpenVPN runs over TLS. Every device proves itself with a certificate signed by your own small certificate authority (CA), and the server hands each client an address and the routes it needs. Build the CA first, then the server, then one client end to end, and only then the rest of the users.

1. **Plan** (Step 0): a client address pool used nowhere else (for example a /24), the port (UDP 1194 is the official one), what users may reach, and whether a user login or MFA is required on top of the certificate.
   - Check: the pool overlaps no inside network and no typical home network.
2. **Certificate authority.** Create the CA in the firewall’s certificate manager, or with easy-rsa on Linux. Keep the CA’s private key safe and backed up; whoever holds it can create valid users.
   - Check: the CA certificate exists, its dates are right, and the server’s clock is right (NTP).
3. **Server certificate and control-channel key.** A certificate for the server, signed by the CA and marked for server use. A tls-crypt key, which encrypts and authenticates all control-channel packets and makes OpenVPN harder to spot and attack. [OpenVPN 2.6 manual](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual/)
   - Check: the server certificate shows your CA as issuer and “server” as its use.
4. **Server instance:** protocol and port, a tun device, the client pool, the CA and server certificates, the tls-crypt key, a pushed route for each inside network users may reach, DNS if needed, and user authentication (certificate required, plus a username and password or MFA through the firewall’s user database).
   - Check: the server runs and listens on its port. On Linux the log says “Initialization Sequence Completed”. [Ubuntu: install OpenVPN](https://ubuntu.com/server/docs/how-to/security/install-openvpn/)
5. **Open the door on the WAN:** the server’s port and protocol, to the firewall’s own address, from anywhere (users move around), logged.
   - Check: the rule exists.
6. **First client.** A certificate for that user or device, marked for client use, signed by the CA. Export the client profile: `client`, `remote <public address> 1194 udp`, the CA certificate, the client’s certificate and key, the tls-crypt key, and `remote-cert-tls server`. That last line stops an authorized client from impersonating the server to other clients.
   - Check: the profile names the right public address, port and protocol. Hand it over securely: it holds the client’s private key.
7. **Connect.**
   - Check on the client: it gets an address from the pool and can ping the server’s first pool address. On the server: the client appears in the connected list with its certificate name and address.
8. **Routes and the way back.** The pushed routes appear on the client. Inside servers must reach the client pool through the firewall (their gateway). A network *behind* a client, as in a small office connected with OpenVPN, also needs a per-client config file with an `iroute`.
   - Check: the client’s route table lists the pushed networks via the tunnel, and a test to an inside server succeeds.
9. **Allow it.** On the OpenVPN interface’s rules: client pool → the inside destinations and ports they need, logged, then block all. For different rights per user, give users fixed tunnel addresses (per-client config) and write rules per address or group.
   - Check: the firewall log names your rule, and a destination that isn’t allowed times out.
10. **Leavers and lost devices:** revoke the certificate (it goes on the revocation list) and disable the user account.
    - Check: their profile no longer connects, and the server log shows the refusal.

## Prove, close and document: every tunnel

A tunnel is finished when these proofs are done and written down, not when the status page turns green. NIST’s list of what to test before rollout also covers authentication, application compatibility, logging and performance. [NIST SP 800-77r1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf)

| Proof | How | Lab example (19 Dec) |
| --- | --- | --- |
| Must work | Each allowed flow, tested from the real sender (not your admin PC): it succeeds, and the log at each end names the allow rule. | srv1 → b-plc1:502 succeeded; FW-A and FW-B both named their rule. |
| Must break | One flow per direction that is not allowed: it times out, with the block rule’s name in the log. | HQ pc1 → b-plc1:502 timed out; b-pc1 → srv1:22 blocked. |
| Counters | The tunnel’s byte counters rise on both ends during the test. | Phase 2 bytes on both firewalls. |
| Survives a restart | Restart one end (in a maintenance window): the tunnel comes back by itself, and the must-work test still passes. | Not done yet. |
| Backup after | A fresh config backup of both ends; snapshots too in a lab. | Both backups + `ipsec-done` snapshots. |
| Monitoring | Something alerts you when the tunnel drops: the firewall’s VPN alerts, a monitor on the peer’s tunnel address, or your monitoring system pinging a far inside address. | Gateway monitoring is off in the lab. |
| Policy doc | One row per allowed flow (intent, owner, rule names, the proof test), the values table, and where the key or certificates are stored (a vault, never the doc). | To do. |
| Tell | The other end’s admin and the people who asked for it: what works now, and what was tested. | — |

## When a check fails: the ladder

Every VPN fault sits on one rung of the same ladder. Start at the bottom, and climb only when the rung below is proven.

| Rung | Question | IPsec | WireGuard | OpenVPN |
| --- | --- | --- | --- | --- |
| 1 | Do the two ends reach each other? | WAN rules for UDP 500/4500 and ESP; a state from the peer on each end | The server’s UDP port open; the server sees the client’s packets | The server’s port and protocol open; the server log shows the attempt |
| 2 | Is the handshake up? | Phase 1 + the log on **both** ends: peer not responding · authentication failed · no proposal chosen | A “latest handshake” line on the server; none = keys, endpoint or port | The TLS handshake in the log; certificate errors point to the CA, the dates or the clock |
| 3 | Are the lanes and addresses there? | Phase 2 installed: networks (TS\_UNACCEPTABLE), phase 2 settings, start action | AllowedIPs on both ends | The client got a pool address and the pushed routes |
| 4 | Does traffic go in? | Phase 2 bytes on both ends; the route into the tunnel | Transfer counters; “Required key not available” = missing in AllowedIPs | The client’s route table; the server’s per-client bytes |
| 5 | Does the far side let it through and answer? | The IPsec tab rule at the far end; the server’s way back | The WireGuard interface rule; the way back | The OpenVPN interface rule; the way back |

**Habits that find the fault fastest:**

- **Read the log on both ends** for the same minute. One end often says what the other can’t, for example “answer sent” against “peer not responding”.
- **One measurement that halves the path:** byte counters, a state, a log line. Pick the cheapest one that splits what’s still unknown.
- **States hide retries.** After the first packet created a state, repeats ride on it without a log line. “No line” in the live log can still mean “passed”: check the states page.
- **When the addresses look right but nothing arrives, capture with MAC addresses** (`tcpdump -e`). It shows where a packet is really sent.
- **One change at a time**, then re-run the measurement that proved the fault.

## Same thing, different names

Every vendor builds IPsec from the same parts and names them differently. Learn the part; look up this vendor’s word for it.

| Part | Also called | OPNsense | pfSense | FortiGate | Sophos Firewall | Linux (strongSwan) |
| --- | --- | --- | --- | --- | --- | --- |
| Phase 1: the handshake | IKE SA | Connection (general settings + local and remote authentication) | Phase 1 entry | phase1-interface (route-based) or phase1 (policy-based) | IPsec profile, phase 1 part, used by an IPsec connection | a connection in swanctl.conf |
| Phase 2: the lane | child SA, IPsec SA | Child | Phase 2 entry | phase2-interface or phase2 | IPsec profile, phase 2 part | children |
| Networks in a policy-based phase 2 | traffic selectors, encryption domain, proxy ID | Child local and remote networks | Phase 2 local and remote network | Phase 2 selectors | Local and remote subnets | local\_ts and remote\_ts |
| Tunnel interface (route-based) | VTI | Virtual Tunnel Interface (ipsecN) | Phase 2 mode Routed (VTI) (ipsecN) | the IPsec interface that an interface-mode phase 1 creates | XFRM interface | VTI or XFRM interface |
| Rules for tunnel traffic | — | Firewall → Rules → IPsec | the IPsec rules tab | Firewall policies between the tunnel interface and the inside | A firewall rule (one can be created automatically) | nftables rules |
| Status | — | VPN → IPsec → Status Overview | Status → IPsec | the IPsec monitor | the IPsec connections list | `swanctl --list-sas` |

Sources: [OPNsense VPN docs](https://docs.opnsense.org/manual/vpnet.html) · [pfSense phase 2 settings](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/configure-p2.html) · [pfSense IPsec tunnel design](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/configure-design.html) · [pfSense: third-party devices and terms](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/compatibility.html) · [FortiGate phase1-interface CLI](https://docs.fortinet.com/document/fortigate/6.0.0/cli-reference/791036/vpn-ipsec-phase1-interface-phase1) · [FortiGate interface-based IPsec](https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-create-an-interface-based-IPsec-VPN/ta-p/192061) · [Sophos Firewall route-based VPN example](https://community.sophos.com/sophos-xg-firewall/f/recommended-reads/137729/sophos-firewall-establish-ipsec-rbvpn-connection-between-sophos-firewall-and-sonicwall)

WireGuard and OpenVPN mostly keep their own words on every product: a server or instance, and peers, clients or users.

## Sources

- [NIST SP 800-77 Rev. 1, Guide to IPsec VPNs (June 2020)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf): phases of a VPN project, IKEv2, authentication and algorithm recommendations, what to test.
- [OPNsense: Virtual Private Networking](https://docs.opnsense.org/manual/vpnet.html) and [IPsec route-based (VTI) PSK setup](https://docs.opnsense.org/manual/how-tos/ipsec-s2s-conn-route.html): one platform’s version of the IPsec steps.
- [pfSense: IPsec tunnel design](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/configure-design.html), [phase 2 settings](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/configure-p2.html), [third-party devices](https://docs.netgate.com/pfsense/en/latest/vpn/ipsec/compatibility.html).
- [FortiGate: vpn ipsec phase1-interface](https://docs.fortinet.com/document/fortigate/6.0.0/cli-reference/791036/vpn-ipsec-phase1-interface-phase1) and [interface-based IPsec VPN](https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-create-an-interface-based-IPsec-VPN/ta-p/192061).
- [Sophos Firewall: route-based IPsec example](https://community.sophos.com/sophos-xg-firewall/f/recommended-reads/137729/sophos-firewall-establish-ipsec-rbvpn-connection-between-sophos-firewall-and-sonicwall).
- [WireGuard quick start](https://wireguard.com/quickstart), [wg(8) manual](https://www.man7.org/linux/man-pages/man8/wg.8.html), [Ubuntu: troubleshooting WireGuard](https://ubuntu.com/server/docs/how-to/wireguard-vpn/troubleshooting/).
- [Ubuntu: install and use OpenVPN](https://ubuntu.com/server/docs/how-to/security/install-openvpn/), [OpenVPN 2.6 manual](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual/).
