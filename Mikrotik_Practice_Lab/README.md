# MikroTik RouterOS v7 — HQ and Branch

I adapted a guided IPv4 lab in GNS3 by adding a second switch and VLANs at both sites. Three CHR routers connect HQ and Branch through a simulated ISP. Each site has two VPCS clients and a CHR acting as a switch.

![HQ and Branch topology with the planned WireGuard tunnel](topology.png)

| Segment | VLAN | Subnet |
| --- | --- | --- |
| HQ Staff / Guest | 10 / 20 | `192.168.50.0/26` / `192.168.50.64/27` |
| Branch PC-BR / Sales | 20 / 10 | `192.168.51.0/26` / `192.168.51.64/27` |
| HQ–ISP / ISP–Branch | — | `10.1.1.0/30` / `10.2.1.0/30` |

The switches assign untagged client traffic to VLAN 10 or 20 and carry both VLANs over a tagged uplink. The site routers provide the gateways and DHCP pools. VLAN 99 carries switch management. The OSPF configuration assigns HQ to area 1 and Branch to area 2. Inter-area reachability still needs verification. WireGuard is planned.

**Reading the exports.** [Node-Initial](Node-Initial/) holds the starting files and [Node-After](Node-After/) holds the saved configurations. The two switch filenames appear reversed in the latter folder. `SW-BR.txt` matches the HQ ports and management network, while `SW-HQ.txt` matches Branch. The Branch router and switch also use different VLAN 99 masks. Check the device exports for addressing when using the [editable diagram](topology.drawio).

I used the [RouterOS bridge VLAN table guide](https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-vlan-table/) and the [GNS3 VPCS documentation](https://docs.gns3.com/docs/emulators/vpcs) while building this lab.
