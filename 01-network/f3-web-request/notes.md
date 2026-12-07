# F3: How a web request works (TCP, UDP, ports, TLS)

*Done Mon 7 Dec 2026. Lab: `client1` (192.168.122.252) on libvirt `default`, host (192.168.122.1) as the second machine, capture on `virbr0`. Capture saved: `f3-https.pcapng`.*

## The whole chain (typing https://www.debian.org → page)

```
DHCP (get an IP)  →  ARP (find the gateway's MAC)  →  DNS (name → IP, UDP 53)
   →  TCP handshake to port 443:  SYN → SYN-ACK → ACK
   →  TLS: Client Hello (carries the site name = SNI, in clear text) → keys agreed
   →  HTTP request + page, all as encrypted "Application Data"
   →  close: FIN / FIN (often followed by RSTs; normal noise)
```

That chain is a **cold start**. On a running PC, DHCP (lease), ARP (`ip neigh`) and DNS (TTL) answers are cached, so opening a site is often only TCP → TLS → HTTP. Wrong cached values (DNS after a server moved, ARP after a device swap) cause confusing faults; flushing the cache fixes them.

## Say it aloud (2 minutes)
1. **Address.** If my PC has just joined the network, it asks DHCP: Discover (broadcast, from 0.0.0.0), Offer, Request, ACK. Now I have an IP, a mask, a gateway and a DNS server. On a running PC, this is done.
2. **Gateway MAC.** The server isn't in my subnet, so everything goes to the gateway. I ARP "who has 192.168.122.1?" as a broadcast and it answers directly. Cached in `ip neigh`.
3. **Name to IP.** I ask the DNS server I got from DHCP, directly on UDP 53: "www.debian.org?" Answer: A record 130.89.148.77. Cached for the TTL.
4. **TCP.** Connection to 130.89.148.77 port 443: SYN, SYN-ACK, ACK. My source port is random (e.g. 38528). Each packet carries the server's IP but the gateway's MAC; on the way out NAT swaps my private IP for the router's public one.
5. **TLS.** My Client Hello names the site in clear text (SNI) so the server can pick the right certificate. Server Hello + certificate, keys agreed, everything after is encrypted.
6. **HTTP.** Inside TLS I send `GET /`; the page comes back as Application Data. Every chunk is ACKed.
7. **Close.** Each side sends FIN. A few RSTs afterwards are normal.

Someone watching sees the DNS name, the IP, port 443 and the SNI, not the page, the path or passwords. If it fails: refused = reached the server, nothing listening; timeout = dropped, check the firewall first.

## What I proved, packet by packet

| Test | What I saw | Meaning |
|---|---|---|
| TCP to open port (`nc -l 4444` on client1, `nc` from host) | SYN → SYN-ACK → ACK, then `hi` as PSH,ACK, then an ACK back | Handshake happens at connect time, before any data. Every piece of data gets ACKed |
| Source port | Host used **32786** → 4444; replies went back to 32786 | Client source port is random (Linux: 32768–60999). Rules are written on the **destination** port |
| Close (Ctrl+C) | FIN,ACK both ways, then ACK | Polite close: each side closes its own half |
| TCP to closed port (`nc -zv … 4445`) | SYN → **RST,ACK** (red), "Connection refused" | The packet reached the server; the kernel said "nothing here" |
| UDP to open port (`nc -u`) | Nothing when connecting; **one** packet when I typed `hi`; no reply | No handshake, no ACK. UDP just sends |
| UDP to closed port | ICMP **Destination unreachable (Port unreachable)** | UDP's version of "refused" (UDP has no RST) |
| HTTPS (`curl https://www.debian.org`) | DNS → handshake to **443** → Client Hello with **Server Name: www.debian.org** → TLSv1.3 Application Data | Site name visible (SNI), content not |

## Predictions vs results
- Packets before data: didn't know → **SYN, SYN-ACK, ACK**
- Source port: first guessed 80/443, revised to "random from 1024 up" ✅ (32786)
- Closed TCP port sends an error back ✅ (RST)
- UDP: no handshake, no ACK ✅
- Ctrl+C sends something that ends the session ✅ (FIN)
- HTTPS goes to 443 ✅ · content unreadable ✅
- "Site name only visible in DNS" ❌ → it's also in the TLS Client Hello (SNI), in clear text

## In my own words
1. Before the browser sends anything: DHCP (get an IP), ARP (find the gateway), DNS (get the server's IP). Only then the TCP handshake.
2. A TCP connection opens with SYN → SYN-ACK → ACK (synchronize, acknowledge).
3. The server knows which program the data is for from the **destination port**: 443 web, 22 SSH.
4. TCP confirms every received packet with an ACK; UDP doesn't confirm anything.
5. **Refused** = the packet reached the server but nothing is listening on that port. **Timeout** = nothing came back, so look at the firewall first (or it's UDP, where silence is normal).
6. With HTTPS, someone watching (or my firewall) sees the DNS query, destination IP and port, and the site name in the Client Hello (SNI). Not the page, the URL path, or passwords.

## TCP flags
SYN = synchronize (open) · ACK = acknowledge · PSH = push (data) · FIN = finish (polite close) · RST = reset (abrupt refusal)

## Why this matters on the job
- **Troubleshooting "user can't connect":** succeeded = path and service fine · refused = server/app problem · timeout = something dropped it, usually a firewall.
- **Writing rules:** match the destination port; replies come back to a random port, which is why stateful "allow established" exists (F4).
- **Listening check:** `ss -tln`. `0.0.0.0:port` = reachable from the network; `127.0.0.1:port` = local only, no firewall rule will fix that.
- **Web filtering:** firewalls read the SNI to block sites without decrypting.
- **UDP is harder to test:** no reply can mean open *or* dropped.
