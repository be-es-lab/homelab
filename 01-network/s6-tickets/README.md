# Troubleshooting tickets

Fault tickets worked on the lab, closed in four labels: **Step** (which check failed, where, and what was already proven working) · **Cause** · **Proof** (compared with something that works) · **Fix** (survives a reboot? who was told?).

Two kinds of exercise:
- **Live:** a real fault in the lab, found and fixed at the terminal.
- **Tabletop ("Wheel of Misfortune", from the Google SRE book):** the fault exists only on paper; before each output, I state what I want to know, on which box, and what I expect, then a partner gives me the output.

The method behind all of them: reproduce with the user's exact test → read the symptom (succeeded / refused / timeout) → check the middle (firewall live log) → go to the half where it dies → prove the suspect by comparing it with something that works → fix one thing → make it survive a reboot → tell the owner.

| Ticket | Symptom | Cause | Kind | Help |
|---|---|---|---|---|
| [L2-1](#l2-1-the-webshop-doesnt-open) | refused | nginx config line broken by a change | live | 3 nudges |
| [L2-2](#l2-2-the-webshop-just-spins) | timeout | rule in the server's own firewall (memory only) | live | solo, 1 direction hint |
| [L2-3](#l2-3-the-plc-doesnt-answer-after-a-restart) | refused | PLC program was hand-started, gone after a restart | live | 4 direction hints |
| [L2-4](#l2-4-sales-cant-open-the-webshop-from-the-office) | timeout | not a fault: an admin-page block, business need | live | solo, 1 hint |
| [T-2012](#t-2012-jump-host-cant-reach-the-site-b-plc) | timeout through a VPN tunnel | PLC's own firewall dropping the jump host | tabletop | guided |
| [T-2112](#t-2112-office-user-cant-log-in-to-the-jump-host) | timeout | a contractor's change on the jump host's own firewall | tabletop | half-guided, 0 hints |
| [T-2212](#t-2212-nobody-in-accounting-can-open-the-erp) | timeout | wrong gateway on the server after a vendor's change | tabletop | solo, 1 hint |

---

## L2-1 "The webshop doesn't open"

Customer (client2) → https://203.0.113.1 → connection refused.

- **Step:** 5 (port). The knock passes FW-A (Live View: Destination NAT + "WAN: webshop (HTTPS) to web1") and gets an instant refusal, so something alive on web1's side said no.
- **Cause:** nginx was down. A change had added `/etc/nginx/conf.d/zz-cache.conf` with a missing `;`; after fixing it, nginx also failed because `/var/cache/nginx` didn't exist.
- **Proof:** `ss -tln` on web1: no :443 (22 listening, for comparison). `systemctl status nginx` = failed; `journalctl -u nginx -n 20 --no-pager` named the file and line.
- **Fix:** fixed the broken line instead of deleting someone's change; `mkdir -p /var/cache/nginx`; `nginx -t` before starting; started nginx; retested from client2 → page. Told the change owner.

## L2-2 "The webshop just spins"

Customer (client2) → https://203.0.113.1 → hangs, then times out.

- **Step:** 5 (port). Timeout = nobody answered. FW-A's Live View shows the knock passed and was handed to the DMZ, so it died on web1.
- **Cause:** a rule typed by hand into web1's own firewall (nftables), dropping `tcp dport 443`. It lived only in memory; the boot file was unchanged.
- **Proof:** `nft list ruleset` on web1 (as root) showed the extra table; the rule file and `systemctl status nftables` showed it was not persistent.
- **Fix:** deleted the table from memory → client2 → page again. Nothing to change in the file. A rule that exists only in memory was typed by hand: find out who and why.

## L2-3 "The PLC doesn't answer after a restart"

OT engineer, jump host srv1 → PLC 10.10.30.145:502 → connection refused (it worked before the weekend).

- **Step:** 5 (port). FW-A passes it ("SRV: jump host to OT"); the refusal is instant, so the PLC itself answered.
- **Cause:** the PLC program had been started by hand. The lab restarted, memory was wiped, and the program was gone.
- **Proof:** `ss -tln` on plc1: no :502. `systemctl status` showed no service for it; `uptime` showed the restart (the "what changed").
- **Fix:** started it now so the engineer could work; then made it a service: a unit file in `/etc/systemd/system`, `daemon-reload`, `enable --now`. Proved all three layers (Loaded: …; enabled · Active: running · `ss -tlnp` shows :502) → rebooted plc1 → the engineer's test from srv1 succeeded. Told the owner: "it had no autostart".

**Rule taken from it:** a program the business needs is an enabled service, never a hand-started process.

## L2-4 "Sales can't open the webshop from the office"

Sales PC (pc1) → https://203.0.113.1 → timeout.

- **Step:** the knock never left the office: Live View showed "OFFICE: block firewall admin pages". From inside, 203.0.113.1 is FW-A itself, and its admin pages are blocked on purpose.
- **Cause:** not a fault. A business need nobody had asked about (finding F5).
- **Proof:** the rule name in Live View; the same test from outside works.
- **Fix:** asked the owner → one rule for the Sales PC only: HOST_SALES → web1's inside address 10.10.40.10:443, logged, above "block other internal". Proved it isn't too wide: a non-Sales address → timeout; srv1 → timeout ("SRV: block other internal"). Policy row I12.

## T-2012 "Jump host can't reach the Site B PLC"

OT engineer, srv1 → 10.20.30.145:502 through the IPsec tunnel → timeout since this morning.

- **Step:** 5 (port) across the tunnel. FW-A passes it ("SRV: jump host → Site B PLC"); the tunnel's phase 2 shows bytes going out but none coming back; FW-B's IPsec list passes it to OT. It dies on the PLC.
- **Cause:** a rule table typed into the PLC's own firewall, dropping the jump host's address on TCP 502.
- **Proof:** the drop rule's counter went 14 → 17 on one test (SYN + two retries).
- **Fix:** deleted the table live. Not by rebooting the PLC: an OT reboot needs the owner and a maintenance window. The boot switch was disabled, so nothing reloads it. Told the IT lead and asked who added it.

What I got wrong in the guided walk: I first tested from the wrong machine (always reproduce with the user's exact knock), and I expected the knock on FW-B's WAN list (the WAN list judges the tunnel itself; the IPsec list judges the traffic inside it).

## T-2112 "Office user can't log in to the jump host"

Jana (pc1) → SSH to srv1 → "connection timed out" since this morning. The admin PC in the same room still gets in.

- **Step:** 5 (port). pc1 → srv1:22 times out. FW-A passes it ("OFFICE: SSH to jump host", three times = SYN + retries), so it dies inside srv1. The admin PC from the same subnet works, so sshd is listening and the route back is fine.
- **Cause:** srv1's own firewall. Change CHG-1221 (this morning) allowed SSH only from the admin PC 10.10.10.50 and dropped everyone else. It was in memory and in `/etc/nftables.conf`, enabled at boot.
- **Proof:** the drop counter stayed at 12 when the admin PC connected and went 12 → 15 when Jana's PC tried.
- **Fix:** backed up the ruleset, removed the drop in memory → Jana ✅, admin ✅. Still owed (graded down): the same change in the file, or it returns at the next reboot; and the change owner + IT lead decide the scope, because CHG-1221 conflicts with policy I2 (the office may use the jump host). Redo as a proper change, tested from one PC that must keep access and one that must lose it.

**Rule taken from it:** "survives a reboot" means memory, file and boot switch; and someone's approved change is rolled back and reported, not silently deleted.

## T-2212 "Nobody in accounting can open the ERP"

Accounting (pc1) → 10.10.20.20:443 → timeout since this morning. File shares work. An IT colleague opens the ERP from the jump host without a problem.

- **Step:** 5 (port), on the way back. FW-A passes the knock and it reaches erp1, which listens on 443 but sends no answer.
- **Cause:** a vendor's change the evening before (CHG-1230) set erp1's gateway to 10.10.20.254 instead of 10.10.20.1, so answers couldn't leave the subnet.
- **Proof:** `tcpdump` on erp1 showed only `[S]`; after changing just the route it showed `[S.]`. The jump host always worked because it sits in the same subnet and never uses the gateway.
- **Fix:** backed up the config, corrected the route in the file and in memory (`ip route replace`), so it survives a reboot. Accounting confirmed. IT lead and vendor told: test a change from a user's PC, not from the server's own subnet.

What I got wrong on the way: I saw the wrong gateway early and dropped it, because "IT could connect". And I first corrected only the file, while the running route was still wrong.

**Rule taken from it:** before trusting a test, ask which path it took.
