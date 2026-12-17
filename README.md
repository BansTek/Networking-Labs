# Networking Labs

## Introduction

This portfolio documents the networks I build and test in Cisco Packet Tracer. Each lab starts with a business requirement and includes the network design, addressing plan, project file and test results.

## Networking Lab Projects

| No. | Laboratory | What I tested |
| --- | --- | --- |
| 01 | [LAN Connectivity and VLANs](./01-LAN-Connectivity-and-VLANs/) | Can Sales, IT and HR each communicate across two offices while sharing a single trunk? |
| 02 | [Switching Redundancy and EtherChannel](./02-Switching-Redundancy-and-EtherChannel/) | What happens to a Sales ping when one of two links between offices fails? |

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

## Tools and Technologies

- Cisco Packet Tracer and Cisco IOS CLI
- IPv4 subnetting and VLSM
- VLANs, access ports and 802.1Q trunking
- Per-VLAN Spanning Tree (PVST), root bridge selection and LACP EtherChannel
- MAC address learning, ARP and ICMP

## Author

**Vans Mcklyed S. Gonzales**  
Cisco Certified Network Associate (CCNA)  
BS Information Technology – University of Cebu – Main Campus

[GitHub](https://github.com/BansTek) | [LinkedIn](https://www.linkedin.com/in/vans-mcklyed-gonzales-04ba71451/)
