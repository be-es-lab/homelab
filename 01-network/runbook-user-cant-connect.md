# Runbook: "a user can't connect"

*Version 1 · 22 Dec 2026 · Simon · for any firewall brand; commands for Linux and Windows clients*

The idea: find the **first place where the packet stops**, with evidence, before changing anything.

```
1 before the first command  →  2 six steps on the user's PC  →  3 the firewall  →  the server  →  4 fix and close
```

## 1. Before the first command

1. **Read the ticket for clues.** Every sentence is one: the exact symptom, since when, what still works.
2. **How bad is it?** One user, a group, or everyone? Production stopped, or signs of an attack → tell the IT lead now.
3. **Draw the path and every box on it, there and back:** `from → to : port`. Compare it with what the ticket says.
4. **If it's unclear what the user did, ask** for the exact steps. "The shared folder is fine" needs a server name and a port.
5. **Replicate the user's exact path:** the same PC (or the same network), the same address, the same port.
6. **"It works for me" → did they take the same path?** A test from the server's own subnet never uses the gateway, so it says nothing about the route back to the office.
7. **What changed?** Compare when it last worked with when it stopped: logs, service start times, change records. Ask the person in charge.

## 2. Six steps on the user's PC

Stop at the first step that fails.

| # | Question | Linux | Windows | Good | If it's bad |
|---|---|---|---|---|---|
| 1 Address | Does the PC have a proper address? | `ip a` | `ipconfig /all` | an address from this office's range | 169.254.x.x = no answer from DHCP → cable, switch port and VLAN, then the DHCP server |
| 2 Gateway | Does it know the way out? | `ip r` | `ipconfig /all` | `default via` this office's firewall | wrong or missing → nothing leaves the subnet. The **receiver** needs a correct one too, or answers can't come back |
| 3 Other side by IP | Can it get out of its own subnet? | `ping <ip>` | `ping <ip>` | replies | route or firewall beyond the gateway. Firewalls often block ping: no reply alone proves nothing |
| 4 Names | Does the name turn into the right address? | `nslookup <name>` | `nslookup <name>` | the right address | the number works and the name doesn't = DNS. Which server does the PC ask (`/etc/resolv.conf`, `ipconfig /all`)? |
| 5 Port | Does the service answer? | `nc -zv -w3 <ip> <port>` | `Test-NetConnection <ip> -Port <port>` | succeeded | see below |
| 6 App | The network works. What does the app say? | browser, `curl` | browser | the user can work | login or permissions, certificate, error 500/502, or only this PC. Get the exact error text and the time |

### Step 5: read the answer

| Result | Meaning | Look next |
|---|---|---|
| **Succeeded** | The port is open and the answer came back: both directions work. The network is done | Step 6, the app |
| **Refused** | Something alive said no: nothing is listening, or a firewall rejects | On the server: `ss -tln`, `systemctl status`. If the server is fine: who sent the "no"? A firewall on the way can do it too (`tcpdump … or icmp`) |
| **Timeout** | Nobody answered: blocked silently, the answer can't find its way back, the server is off, or the address is wrong | The firewall's live log, then the server: `nft list ruleset`, `ip r` |

`Test-NetConnection` only says true or false: a quick false is usually a refusal, a slow one a timeout.

## 3. The firewall, then the server

### Firewall: does the knock pass, and where does it leave?

Filter the live log on the user's address and repeat the test.

| You see | It means |
|---|---|
| Block | Read the rule's name. Is the block intended? |
| Pass, leaving by the right interface | The firewall did its part → go to the server |
| Pass, leaving by the **wrong** interface | A route is missing: the rule says a packet *may* go, the route says *where* |
| Nothing | It never arrived, **or the matching rule doesn't log.** Turn logging on for that rule and repeat |

### Server: does it arrive, and does an answer leave?

| Question | Command | Points to |
|---|---|---|
| Does the knock arrive? Does an answer leave? | `tcpdump -ni <card> host <user's ip> and tcp port <port>` | only `[S]` = it arrives and nobody answers · `[S.]` = the server answers |
| Is anything listening? | `ss -tln` | port missing = service down → refused |
| Is the service running, since when, and will it start after a reboot? | `systemctl status <service>` | the start time shows what changed |
| What does it complain about? | `journalctl -u <service> -n 20 --no-pager` | file and line of an error |
| Does the server's own firewall drop it? | `nft list ruleset` (as root) | timeout |
| Does the server know the way back? | `ip r` | wrong or missing `default via` = timeout for everyone outside its subnet |

## 4. Fix and close

**Before the change**
- Back up what you're about to change.
- Working over SSH? Make sure the change can't cut you off, and know your other way in (console).

**The change**
- One change at a time. Fix it **where it runs now (memory) and in the file it loads at boot.** One without the other is half a fix.

**Before closing the ticket**
- [ ] Tested from the user's own path, and the user confirms it works
- [ ] Nothing else broke: test what worked before
- [ ] It survives a reboot
- [ ] Temporary changes undone (extra logging, test rules)
- [ ] IT lead and the owner of the system told; a comment left where the change was made
- [ ] Written down: **Step** (exact path and where it died) · **Cause** · **Proof** · **Fix**

## Example: "Nobody in accounting can open the ERP"

An exercise from 22 Dec 2026, worked through on paper: [T-2212](s6-tickets/README.md#t-2212-nobody-in-accounting-can-open-the-erp).

| Part | What happened |
|---|---|
| Before | ERP timeout since this morning, worked yesterday at 16:00. IT opened it from the jump host. Path: pc1 → FW-A → erp1:443, and back |
| Step 5 | `nc` from pc1 → timeout |
| Firewall | Live log empty: the rule didn't log. Logging on → pass, leaving toward the servers |
| Server | `tcpdump`: only `[S]`. Listening, running, no local firewall rules. `ip r`: gateway 10.10.20.254 instead of 10.10.20.1 |
| What changed | The service started at 21:14: a vendor's update the evening before, tested only from the jump host, in the same subnet |
| Fix | Route corrected in memory and in the file; the capture then showed `[S.]` |

For tunnels between sites, see [the VPN ladder and break-fix table](s9-ipsec/README.md#breaking-it-on-purpose-22-dec).
