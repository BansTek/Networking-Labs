# Networking Labs

## Introduction

This portfolio documents the networks I build and test in Cisco Packet Tracer. Each lab starts with a business requirement and includes the network design, addressing plan, project file and test results.

## Networking Lab Projects

| No. | Laboratory | What I tested |
| --- | --- | --- |
| 01 | [LAN Connectivity and VLANs](./01-LAN-Connectivity-and-VLANs/) | Can Sales, IT and HR each communicate across two offices while sharing a single trunk? |

## Lab 01 at a glance

I connected two Cisco Catalyst 2960 switches over one 802.1Q trunk. Each department has its own VLAN and IPv4 subnet. For each department, I verified that the PCs in Office A and Office B could ping each other.

To test VLAN isolation, I moved the SALES-B switch port from VLAN 10 to VLAN 20 without changing either PC’s IP address or subnet mask. Packet loss went from 0% to 100% and returned to 0% when I restored the port to VLAN 10.

| Resource | Contents |
| --- | --- |
| [Network topology](./01-LAN-Connectivity-and-VLANs/LAB01_TOPOLOGY.png) | Office layout, port assignments and VLANs |
| [Addressing plan](./01-LAN-Connectivity-and-VLANs/README.md#network-design) | VLSM subnet allocation, workstation addresses and reserved gateways |
| [Packet Tracer project](./01-LAN-Connectivity-and-VLANs/Packet-Tracer/LAB01_LAN_Connectivity_and_VLANs.pkt) | The two-switch network with six workstations |
| [Verification results](./01-LAN-Connectivity-and-VLANs/Verifications/) | Switch output, connectivity tests and the VLAN isolation experiment |

## Tools and Technologies

- Cisco Packet Tracer and Cisco IOS CLI
- IPv4 subnetting and VLSM
- VLANs, access ports and 802.1Q trunking
- MAC address learning, ARP and ICMP

## Author

**Vans Mcklyed S. Gonzales**  
Cisco Certified Network Associate (CCNA)  
BS Information Technology – University of Cebu – Main Campus

[GitHub](https://github.com/BansTek) | [LinkedIn](https://www.linkedin.com/in/vans-mcklyed-gonzales-04ba71451/)
