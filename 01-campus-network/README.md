# Campus Network Lab: VLANs, Trunking, Inter-VLAN Routing and VTP
 
A hands-on Cisco lab built in Packet Tracer as part of my CCNA studies. It designs, builds, tests and troubleshoots a small multi-department campus network, then deliberately breaks it to show how a common VTP mistake causes an outage and how to prevent it.

## Objectives
 
By the end of this project the network should:
 
1. Be addressed efficiently by splitting one private block into right-sized subnets (VLSM).
2. Separate three departments and a management network into their own VLANs across two switches.
3. Allow hosts in different VLANs to communicate through a router.
4. Reach a simulated ISP using static routing, including a default route.
5. Use VTP to distribute the VLAN database, with DTP controlled on every trunk.
6. Include a documented failure scenario with a root-cause explanation and a fix.

# Planned devices:
- 1 router for inter-VLAN routing and the edge
- 1 router acting as the simulated ISP
- 2 switches linked by a trunk
- At least 2 PCs per department, spread across both switches

## Network requirements
 
| Network | VLAN ID | Hosts needed |
|---|---|---|
| Administration | 10 | 50 |
| Sales | 20 | 25 |
| IT | 30 | 10 |
| Management (switches and router) | 99 | 5 |
| Router-to-ISP link | none | point-to-point |
 
- Base block to subnet: `192.168.10.0/24`
- Unused native VLAN for trunks: 596
