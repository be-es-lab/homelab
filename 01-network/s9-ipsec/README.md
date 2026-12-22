# Site-to-site IPsec: HQ ⇄ Site B

*Built 19 Dec 2026 · OPNsense 26.7.11p1 on both ends · the generic, vendor-neutral steps are in [vpn-build-guide.md](vpn-build-guide.md)*

## The problem

The OT engineer at HQ must reach the PLC at Site B, and nothing else should cross between the sites. The tunnel carries exactly one conversation: HQ jump host → Site B PLC, Modbus (TCP 502).

![Lab network](../lab-network.png)

## What was built

| Setting | FW-A (HQ) | FW-B (Site B) |
|---|---|---|
| Peer address (WAN) | 203.0.113.1 → 203.0.113.2 | 203.0.113.2 → 203.0.113.1 |
| IKE / authentication | IKEv2, pre-shared key, IDs = WAN addresses | mirror |
| Type | route-based (VTI, reqid 10), phase 2 selectors 0.0.0.0/0 ⇄ 0.0.0.0/0 | mirror |
| Start action | Start (the lane comes up with the service) | Start |
| Tunnel addresses | 10.255.0.1 | 10.255.0.2 |
| Gateway on the tunnel | 10.255.0.2, not upstream | 10.255.0.1, not upstream |
| Route | 10.20.0.0/16 → tunnel | 10.10.0.0/16 → tunnel |
| WAN rules | IKE (UDP 500/4500) + ESP from 203.0.113.2/32, logged | same from 203.0.113.1/32 |
| Rules for the traffic | SERVERS (sender's door): srv1 → 10.20.30.145:502, above "block other internal" · IPsec tab: block all, logged | IPsec tab: srv1 → 10.20.30.145:502, then block all, logged |

**Why one /16 route per site:** every Site B range starts with 10.20, so one line covers every room the site will ever get. The route only points the way; the two rule lists still decide what passes, so new rooms start closed.

**Why route-based:** a new network later means one route, not a new phase 2 on both ends.

## How it was proven

| Test | Result | Proof |
|---|---|---|
| srv1 → 10.20.30.145:502 | succeeded | FW-A SERVERS in "SRV: jump host → Site B PLC (Modbus)" · FW-B IPsec in "IPsec: HQ jump host → PLC (Modbus)", then OT out |
| Tunnel carrying traffic | bytes in and out | phase 2 counters rising on both firewalls |
| pc1 (HQ office) → 10.20.30.145:502 | timeout | not allowed by any list |
| b-pc1 (Site B office) → srv1:22 | blocked | Site B can't start anything toward HQ |

Two lists decide every knock through the tunnel: the **sender's door** at HQ and the **IPsec list** at Site B. The WAN rules and the key decide whether the tunnel itself comes up.

## Troubleshooting it took (19 Dec)

The first attempt came up half way. The full ladder is in [vpn-build-guide.md](vpn-build-guide.md#when-a-check-fails-the-ladder).

1. **Phase 1 up, phase 2 empty.** The lane never started: start action "Trap" waits for traffic that the route-based setup never sent ("trap not found, unable to acquire reqid 10"). → Start action **Start**.
2. **Then the handshake stopped completing.** FW-A's IPsec log: "peer not responding". FW-B's log: request received, answer sent, half-open timeout. So FW-B answered, but the answer never reached FW-A.
3. **Live View on FW-B was quiet** although retries kept coming: after the first packet, the retries matched an existing state and never reached the rule list, so nothing new was logged. → Looked at States and captured instead.
4. **The capture found it:** `tcpdump -eni vtnet0` on FW-B showed the answer leaving toward the **ISP router's MAC address**, not FW-A's. That is reply-to: OPNsense sends replies on a WAN with a gateway back through that gateway. In the lab both firewalls share one pretend-internet segment with the router, which dropped the packets.
5. **Fix:** disabled reply-to globally on both firewalls (the per-rule setting didn't take), deleted the stuck states, restarted IPsec → up, bytes both ways.

**Lab-only:** real sites sit on different ISP networks, where reply-to does what it should; production keeps it on.

## Breaking it on purpose (22 Dec)

Four faults planted one at a time in the working tunnel, each found from the evidence and undone before the next.

| Fault | Breaks at | Tunnel status | Test srv1 → PLC:502 | Line that names it | Fix |
|---|---|---|---|---|---|
| Wrong pre-shared key | phase 1, `IKE_AUTH` | down | fails | side that answered: `tried 1 shared key for … but MAC mismatched` | same key on both ends |
| Encryption settings differ | phase 1, `IKE_SA_INIT` | down | fails | side that answered: `received proposals` vs `configured proposals` | same settings on both ends |
| Route missing on FW-A | after the tunnel | **connected** | refused by the lab's ISP router (a real one would usually drop it: timeout) | live log on FW-A: out on **WAN**, not IPsec | restore the route |
| Allow rule off on FW-B | far side's rules | **connected** | timeout | live log on FW-B: `IPsec: block all` | restore the rule |

What it taught me:
- **Read the log of the side that answered.** The caller only learns "failed"; the reason stays with the other end.
- **"Connected" doesn't mean traffic uses the tunnel.** Check which interface it leaves by.
- **A missing route is also a leak:** the PLC traffic left on the internet side, unencrypted. Blocking private addresses from leaving on WAN would stop that.

## In a real company
- Certificates instead of a pre-shared key once there is more than one tunnel; a PSK, if used, is long, random and handed over out of band.
- Monitoring alerts when the tunnel drops or its bytes stop counting.
- The same firmware version on both ends; config backups after every change.
