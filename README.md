# Networking Labs

## Introduction

This portfolio documents the networks I build and test in Cisco Packet Tracer. Each lab starts with a business requirement and includes the network design, addressing plan, project file and test results.

## Networking Lab Projects

| No. | Laboratory | What I tested |
| --- | --- | --- |
| 01 | [LAN Connectivity and VLANs](./01-LAN-Connectivity-and-VLANs/) | Can Sales, IT and HR each communicate across two offices while sharing a single trunk? |
| 02 | [Switching Redundancy and EtherChannel](./02-Switching-Redundancy-and-EtherChannel/) | What happens to a Sales ping when one of two links between offices fails? |
| 03 | [Inter-VLAN Routing](./03-Inter-VLAN-Routing/) | How does a packet get from Sales to IT when both VLANs share one router interface? |
| 04 | [Network Access Control and ACLs](./04-Network-Access-Control-and-ACLs/) | Can Sales use the HR web portal while only one HR workstation can ping Sales? |

## Lab 01 at a glance

I connected two Cisco Catalyst 2960 switches over one 802.1Q trunk. Each department has its own VLAN and IPv4 subnet. For each department, I verified that the PCs in Office A and Office B could ping each other.

To test VLAN isolation, I moved the SALES-B switch port from VLAN 10 to VLAN 20 without changing either PC’s IP address or subnet mask. Packet loss went from 0% to 100% and returned to 0% when I restored the port to VLAN 10.

| Resource | Contents |
| --- | --- |
| [Network topology](./01-LAN-Connectivity-and-VLANs/LAB01_TOPOLOGY.png) | Office layout, port assignments and VLANs |
| [Addressing plan](./01-LAN-Connectivity-and-VLANs/README.md#network-design) | VLSM subnet allocation, workstation addresses and reserved gateways |
| [Packet Tracer project](./01-LAN-Connectivity-and-VLANs/Packet-Tracer/LAB01_LAN_Connectivity_and_VLANs.pkt) | The two-switch network with six workstations |
| [Verification results](./01-LAN-Connectivity-and-VLANs/Verifications/) | Switch output, connectivity tests and the VLAN isolation experiment |

## Lab 02 at a glance

I added a second Gigabit Ethernet link between the same two offices. I shut down one link while pinging SALES-B from SALES-A, first with two separate trunks and then with both links in an LACP EtherChannel.

The first capture shows five timeouts while SW2 changed root ports. In the second capture, Port-channel1 kept forwarding over the remaining link and no timeouts were visible.

[Network topology](./02-Switching-Redundancy-and-EtherChannel/README.md#network-topology) · [Switch configuration](./02-Switching-Redundancy-and-EtherChannel/Configurations/) · [Failover tests and screenshots](./02-Switching-Redundancy-and-EtherChannel/Verifications/) · [Packet Tracer project](./02-Switching-Redundancy-and-EtherChannel/Packet-Tracer/LAB02_Switching_Redundancy_and_EtherChannel.pkt)

## Lab 03 at a glance

I added a Cisco 2911 router to the two-office network. Before routing, SALES-A received no replies from IT-B in four attempts. After I configured the gateways, all four replies came back.

I followed one request through R1 in Packet Tracer. It entered on VLAN 10 and left on VLAN 20. Both IP addresses stayed the same, the Ethernet addresses changed and the TTL dropped from 128 to 127.

[Network topology](./03-Inter-VLAN-Routing/README.md#network-topology) · [Device configurations](./03-Inter-VLAN-Routing/Configurations/) · [Packet analysis](./03-Inter-VLAN-Routing/Verifications/README.md#one-packet-through-r1) · [Packet Tracer project](./03-Inter-VLAN-Routing/Packet-Tracer/LAB03_Inter_VLAN_Routing.pkt)

## Lab 04 at a glance

I applied an extended IPv4 access list to the Sales gateway. SALES-A could open the HR portal over HTTP and HTTPS, but its pings to the same server failed.

The first policy also blocked replies to pings that HR initiated. I added an exception for Echo Replies to HR-A. Across both Sales PCs, HR-A received 8 of 8 replies and HR-B received 0 of 8. I compared the two decisions at R1 in Packet Tracer.

[Network topology](./04-Network-Access-Control-and-ACLs/README.md#network-topology) · [Configuration guide](./04-Network-Access-Control-and-ACLs/Configurations/) · [Packet comparison](./04-Network-Access-Control-and-ACLs/Verifications/README.md#two-replies-at-r1) · [Packet Tracer project](./04-Network-Access-Control-and-ACLs/Packet-Tracer/LAB04_Network_Access_Control_and_ACLs.pkt)

## Tools and Technologies

- Cisco Packet Tracer and Cisco IOS CLI
- IPv4 subnetting and VLSM
- VLANs, access ports and 802.1Q trunking
- Per-VLAN Spanning Tree (PVST), root bridge selection and LACP EtherChannel
- MAC address learning, ARP and ICMP
- Inter-VLAN routing, router subinterfaces and packet analysis in Simulation Mode
- Extended IPv4 ACLs, wildcard masks, rule ordering and TCP port filtering

## Author

**Vans Mcklyed S. Gonzales**  
Cisco Certified Network Associate (CCNA)  
BS Information Technology – University of Cebu – Main Campus

[GitHub](https://github.com/BansTek) | [LinkedIn](https://www.linkedin.com/in/vans-mcklyed-gonzales-04ba71451/)
