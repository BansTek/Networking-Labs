# Lab 01 – LAN Connectivity and VLANs

## Overview

This lab demonstrates how VLANs and trunking can be used to
separate departments within a small office network while allowing
employees from the same department to communicate across different
switches.

The network was designed and implemented using Cisco Packet Tracer
with two Cisco Catalyst 2960 switches and six workstations.

## Network Topology

![Lab 01 Network Topology](./LAB01_TOPOLOGY.png)

## Business Scenario

A small company operates across two offices, with employees from
Sales, IT, and Human Resources distributed between both locations.

Each department requires its own network segment while maintaining
connectivity with employees from the same department in the other
office.

Both offices are connected through a single physical link between
two switches.

## Network Requirements

- Assign a separate VLAN to each department.
- Allow communication between workstations belonging to the same VLAN.
- Maintain Layer 2 separation between departments.
- Use a single trunk connection between both switches.
- Allocate IPv4 addresses based on departmental requirements.
- Provide additional address capacity for future expansion.

## Tools and Equipment

| Equipment | Model | Quantity |
|-----------|-------|----------|
| Switch | Cisco Catalyst 2960-24TT | 2 |
| Workstation | PC-PT | 6 |

**Platform:** Cisco Packet Tracer

## Network Design

### VLAN and IPv4 Address Allocation

The network uses the 192.168.10.0/24 address block.

Variable Length Subnet Masking (VLSM) was applied to allocate
subnets according to the projected number of workstations in
each department.

| VLAN | Department | Projected Hosts | Network Address | Usable Hosts |
|------|------------|-----------------|-----------------|--------------|
| 10 | Sales | 50 | 192.168.10.0/26 | 62 |
| 20 | IT | 25 | 192.168.10.64/27 | 30 |
| 30 | HR | 10 | 192.168.10.96/28 | 14 |

### IP Addressing Plan

| Device | IP Address | Subnet Mask | VLAN |
|--------|------------|-------------|------|
| SALES-A | 192.168.10.2 | 255.255.255.192 | 10 |
| SALES-B | 192.168.10.3 | 255.255.255.192 | 10 |
| IT-A | 192.168.10.66 | 255.255.255.224 | 20 |
| IT-B | 192.168.10.67 | 255.255.255.224 | 20 |
| HR-A | 192.168.10.98 | 255.255.255.240 | 30 |
| HR-B | 192.168.10.99 | 255.255.255.240 | 30 |

The first usable address of each subnet is reserved for future
default gateway configuration.

### Switch Port Assignment

| Interface | SW1 | SW2 | Mode | VLAN |
|-----------|-----|-----|------|------|
| Fa0/1 | SALES-A | SALES-B | Access | 10 |
| Fa0/2 | IT-A | IT-B | Access | 20 |
| Fa0/3 | HR-A | HR-B | Access | 30 |
| Gi0/1 | SW2 | SW1 | Trunk | 10, 20, 30 |

## Implementation

Three VLANs were created on both switches to separate the
departmental broadcast domains.

Each workstation was connected to an access port assigned to
its corresponding VLAN.

The GigabitEthernet interfaces were configured as an IEEE 802.1Q
trunk, allowing VLANs 10, 20, and 30 to pass through a single
physical connection between both offices.

## Network Verification

### Connectivity Testing

Bidirectional ping tests were performed between workstations
belonging to the same department.

| Source | Destination | Expected Result | Actual Result |
|--------|-------------|-----------------|---------------|
| SALES-A | SALES-B | Successful | Successful |
| SALES-B | SALES-A | Successful | Successful |
| IT-A | IT-B | Successful | Successful |
| IT-B | IT-A | Successful | Successful |
| HR-A | HR-B | Successful | Successful |
| HR-B | HR-A | Successful | Successful |

### Verification Commands

| Command | Purpose |
|---------|---------|
| `show vlan brief` | Verify VLANs and access port assignments |
| `show interfaces trunk` | Verify trunk status and allowed VLANs |
| `show mac address-table` | Verify MAC address learning |
| `show running-config` | Review the active configuration |
| `ping` | Test workstation connectivity |
| `arp -a` | Check IPv4-to-MAC address mappings |

[View Network Verification](./Verifications/)

## Technologies Covered

- Ethernet LAN
- IPv4 Addressing
- Variable Length Subnet Masking (VLSM)
- VLAN Segmentation
- Access Port Configuration
- IEEE 802.1Q Trunking
- MAC Address Learning
- ARP and ICMP

## Scope and Limitations

This laboratory focuses on Layer 2 connectivity and VLAN
segmentation. Inter-VLAN routing and internet connectivity
are outside the scope of this implementation.

Each workstation represents a department within its respective
office. The addressing plan accommodates the projected number
of employees.

## Outcomes and Lessons Learned

All three departments successfully communicated with their
corresponding workstations across both offices through a single
trunk connection.

Using VLSM allowed me to allocate IPv4 addresses according to
the requirements of each department while preserving address
space for future expansion.

One of the tests I performed was temporarily assigning a Sales
workstation to a different VLAN without changing its IP address
or subnet mask. Communication between the two Sales workstations
failed and was restored after correcting the VLAN assignment.

Through this activity, I learned how to verify VLAN membership,
trunk connectivity, and MAC address learning when troubleshooting
Layer 2 connectivity issues.

I also observed how switches learn multiple remote MAC addresses
through a single trunk interface and how VLAN assignments affect
communication between workstations.

## Project Files

- [Network Topology](./LAB01_TOPOLOGY.png)
- [Cisco Packet Tracer Project](./Packet-Tracer/LAB01_LAN_Connectivity_and_VLANs.pkt)
- [Switch Configurations](./Configurations/)
- [Network Verification](./Verifications/)

---

[Back to Networking Labs](../)
