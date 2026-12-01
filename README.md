# VLAN Inter-VLAN Routing (Router-on-a-Stick)

Cisco Packet Tracer lab: three VLANs on one switch, routed through a single trunk link to a router using subinterfaces.

## Objective
Segment a small office into Sales, IT, and Guest VLANs and enable communication between them using router-on-a-stick.

## Topology
![Topology](screenshots/01-topology.png)

- 1x Cisco ISR4331 router (R1)
- 1x Cisco 2960-24TT switch (SW1)
- 3x PCs, one per VLAN

## Addressing

| VLAN | Name | Subnet | Gateway | PC | PC IP | Switch Port |
|---|---|---|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 | PC0 | 192.168.10.10 | Fa0/1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | PC1 | 192.168.20.10 | Fa0/2 |
| 30 | Guest | 192.168.30.0/24 | 192.168.30.1 | PC2 | 192.168.30.10 | Fa0/3 |

SW1 Gi0/1 (trunk) connects to R1 Gi0/0/0.

## How it works
- **Access ports** (Fa0/1-3) place each PC in one VLAN.
- **Trunk port** (SW1 Gi0/1) carries all VLANs to the router using 802.1Q tags.
- **Subinterfaces** on R1 (Gi0/0/0.10, .20, .30) each use `encapsulation dot1Q <VLAN>` to act as the default gateway for one VLAN.
- Inter-VLAN traffic goes up the trunk, gets routed on R1, and returns down the same link.

## Configs
- [SW1 running config](configs/SW1.txt)
- [R1 running config](configs/R1.txt)

## Verification

**VLANs and port assignments**

![show vlan brief](screenshots/02-show-vlan-brief.png)

**Trunk status (Gi0/1 trunking, VLANs 1/10/20/30 forwarding)**

![show interfaces trunk](screenshots/03-show-interfaces-trunk.png)

**Switch interface status**

![SW1 interfaces](screenshots/04-sw1-show-ip-interface-brief.png)

**Router subinterfaces up/up**

![R1 interfaces](screenshots/04b-r1-show-ip-interface-brief.png)

**PC0 (VLAN 10) pings its VLAN 30 gateway**

![ping gateway](screenshots/05-ping-pc0-to-vlan30-gateway.png)

**PC0 (VLAN 10) pings PC2 (VLAN 30)**

![ping PC2](screenshots/06-ping-pc0-to-pc2.png)

The first request times out while ARP resolves, then replies succeed. TTL=127 shows the packet crossed one router hop.

## Troubleshooting
**Problem:** PC0 could not ping its own gateway (192.168.10.1), even though `show vlan brief` and `show interfaces trunk` looked correct.

**Cause:** The access port for PC0 (Fa0/1) was physically down. A cable had been moved while fixing another link. VLAN membership still appears in `show vlan brief` when a port is down, so that output didn't reveal the problem. The log message `FastEthernet0/1 changed state to down` did.

**Fix:** Reconnected PC0, PC1, and PC2 to Fa0/1, Fa0/2, and Fa0/3, then confirmed the links with `show ip interface brief`.

**Earlier issue:** The router's Gi0/0/0 showed down because the router-to-switch cable wasn't registering. I deleted it and redrew it to Gi0/0/0 and Gi0/1.

**Takeaway:** Check physical link state (`show ip interface brief`, `show interfaces status`) before assuming a config problem.

## What I learned
- Access vs trunk ports and 802.1Q tagging
- Router subinterfaces and why `encapsulation dot1Q` must match the VLAN ID
- Layered troubleshooting: physical, then VLAN/trunk, then IP settings
- How TTL values show whether traffic was routed

## Tools
Cisco Packet Tracer, Cisco IOS CLI

## Files
- `lab.pkt`: Packet Tracer file
- `configs/`: device running configs
- `screenshots/`: verification output
