## F1 extension: two VMs on one switch (5 Dec)

1. No DHCP on lab-office → both VMs gave themselves 169.254.x.x (fallback when nobody answers DHCP).
2. 10.10.10.5 and 10.10.10.6 /24 could ping each other with no router: same switch, same subnet.
3. First packet was an ARP request "who has 10.10.10.6?", broadcast to every device, because client1 needed the MAC before sending the ping.
4. client1 could still reach 10.10.20.6 (different subnet) because its routing table had
   `default dev enp1s0 scope link`: "send anything else directly on this wire", no gateway.
   client2 could reply because it also had a 169.254 address.
5. After deleting that default line: "Network is unreachable" and nothing in Wireshark.
   No line in the routing table matched, so client1 didn't know which way to send it.
6. Lesson: different subnets on the same switch can still reach each other.
   To really separate office and production you need VLANs (+ a firewall between them).

Two tables: routing table (`ip route`) = address ranges → which way.
ARP table (`ip neigh`) = neighbours I know: IP → MAC.
