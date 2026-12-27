# Homelab: firewalls and network security for a two-site company

The network of an invented small manufacturing company, built on my own hardware to practise what a firewall and network administrator does: segment the network, write rules with a reason and a proof, publish a server safely, lock down admin access, connect a second site over IPsec, and troubleshoot it when it breaks. The company, its people, suppliers and change numbers are made up.

![Lab network](01-network/lab-network.png)

*Editable source: [lab-network.drawio](01-network/lab-network.drawio). 203.0.113.0/24 is a documentation range (RFC 5737) standing in for the internet; 10.x are private lab ranges. Address pattern: 10.[site].[room].[device], .1 = the firewall.*

## What the lab runs on

| Part | What |
|---|---|
| Host | Ubuntu, KVM/libvirt, Open vSwitch for the VLAN trunk |
| Firewalls | 2 × OPNsense 26.7 (FW-A at HQ, FW-B at Site B), same version |
| HQ rooms | OFFICE, SERVERS (VLAN 20), OT (VLAN 30), DMZ (VLAN 40), MGMT (VLAN 99) |
| Site B rooms | OFFICE, MGMT, OT, each on its own firewall port |
| Machines | Debian VMs: office PCs, a jump host, a web server (nginx), PLC simulators (Modbus TCP 502), an outside test client |
| Between sites | IPsec IKEv2, route-based; carries exactly one conversation |

## What each folder shows

| Folder | What it shows |
|---|---|
| [Runbook: a user can't connect](01-network/runbook-user-cant-connect.md) | My step-by-step method, from the user's PC through the firewall to the server, with a worked example |
| [01-network/s4-policy](01-network/s4-policy) | Rule bases for both firewalls ([FW-A](01-network/s4-policy/policy-fw-a.md), [FW-B](01-network/s4-policy/policy-fw-b.md)): every rule tied to a business intent, an owner and a proof; findings and change logs. `policy.md` is the first version, kept as history |
| [01-network/s5-nat-dmz](01-network/s5-nat-dmz/README.md) | Publishing a webshop through a DMZ; the follow-the-packet troubleshooting method |
| [01-network/s6-tickets](01-network/s6-tickets/README.md) | Seven troubleshooting tickets closed as Step / Cause / Proof / Fix |
| [01-network/s7-mgmt](01-network/s7-mgmt/README.md) | Firewall admin access moved to a management VLAN; a side door found by scanning from the attacker's side |
| [01-network/s8-site-b](01-network/s8-site-b/README.md) | A second site built from my own recipe, written vendor-neutral (OPNsense, pfSense, FortiGate, Sophos) |
| [01-network/s9-ipsec](01-network/s9-ipsec/README.md) | The site-to-site tunnel, how it was proven, the reply-to fault found with a packet capture, and four faults planted on purpose with the log line that names each; plus a vendor-neutral [VPN build guide](01-network/s9-ipsec/vpn-build-guide.md) |
| [06-local-ai](06-local-ai/README.md) | Two local AI models tested on this network: what they got right, what one of them invented, and what happened when a log and a ticket contained instructions for the AI |

**Related:** [firewall-rule-auditor](https://github.com/be-es-lab/firewall-rule-auditor) reads FW-A's export and flags rules worth a second look. Its README shows what it found, what it missed and what it can't see.

Earlier work (fundamentals F1, F3 and F4, and the S1 IP plan) is in its own folders.

## How I work

- **Every rule has a reason.** No rule goes on a firewall without an intent, an owner and a proof in the policy document.
- **Predict, then test, then prove.** A block counts as proven only when the firewall's log names the rule that did it, not just because the test timed out.
- **Test what must break and what must still work** after every change.
- **Look from the attacker's side** at the end of every firewall section: scan every address of the firewall from the office, the servers and the internet.
- **Changes survive a reboot or they aren't done:** memory, config file and boot switch.
- **Close tickets in four labels:** Step, Cause, Proof, Fix.

## Lab shortcuts and what a company does instead

| Lab | Production |
|---|---|
| One admin PC with a leg in several networks | Admins only in the management network, or through a VPN / bastion |
| Site B: one firewall port per room | VLANs on managed switches at every site |
| Pre-shared key on the tunnel | Certificates once there is more than one tunnel |
| Reply-to disabled (test machines share the pretend internet) | Reply-to on; tests from a real outside point |
| Fake PLCs and a self-signed web certificate | Real devices; a real certificate |
| Backups and snapshots by hand | Automatic off-box config backups, change records, monitoring |
| No MFA on FW-B | MFA on every firewall (FW-A has it) |

## Not in this repository, on purpose

Config backups (they contain password hashes and keys), private SSH keys, the tunnel's pre-shared key, MFA seeds and any real public address.

## Next

WireGuard remote access for admins · Windows Server / Active Directory.
