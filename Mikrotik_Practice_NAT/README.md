# MikroTik RouterOS v7 — Source NAT and firewall

I used this lab to trace a ping from PC-A through EDGE and back. The two WAN routers share a network with REMOTE. At this checkpoint, EDGE uses WAN-A as its default route.

![PC-A connected to EDGE through LAN-SW, with WAN-A and WAN-B leading to REMOTE and PC-B](topology.png)

| Link | Subnet or addresses |
| --- | --- |
| PC-A LAN / PC-B LAN | `10.10.10.0/24` / `30.10.10.0/24` (isolated lab) |
| EDGE–WAN-A / EDGE–WAN-B | `10.10.1.0/30` / `10.10.3.0/30` |
| Shared WAN | WAN-A `10.10.2.1`, WAN-B `10.10.2.2`, REMOTE `10.10.2.10–12`, all on `/24` |

**What I configured**

- EDGE has a masquerade rule for each WAN interface. On WAN-A, it translates PC-A’s source address from `10.10.10.10` to `10.10.1.1`. REMOTE has a return route to that transit subnet through `10.10.2.1`.
- EDGE’s input filter accepts established and related traffic, drops invalid traffic, permits LAN pings to EDGE, and drops other traffic addressed to the router.

**What the ping showed.** PC-A received replies from WAN-A at `10.10.1.2`. That ping passes through EDGE, so it uses the forward chain. EDGE’s input drop applies when EDGE itself is the destination. The saved export has no forward filter yet.

**Next exercise.** Allow PC-A to reach one REMOTE address and block another, then check which forward-rule counters increase. WAN failover and WireGuard are later exercises.

The [emulator topology](Ospf-Nat-Firewall-BackupFailover-VPN.unl) defines the nodes and links. [Initial](Initial/) contains the starting configurations and [After](After/) contains the saved checkpoint.
