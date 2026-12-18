# Lab 03 – Inter-VLAN Routing

In [Lab 02](../02-Switching-Redundancy-and-EtherChannel/), Sales could reach the other office over two switches. Reaching IT was a different problem. SALES-A and IT-B were on separate subnets, and there was no router between them.

I added a Cisco 2911 and used the gateway addresses I had reserved in [Lab 01](../01-LAN-Connectivity-and-VLANs/README.md#network-design). **SALES-A went from [0 out of 4 replies](./Verifications/BASE_CONNECTIVITY.png) to [4 out of 4 replies](./Verifications/SALES_INTERVLAN_CONNECTIVITY.png) from IT-B.** The PCs kept their original IP addresses and subnet masks.

[Packet Tracer project](./Packet-Tracer/LAB03_Inter_VLAN_Routing.pkt) · [Configuration guide](./Configurations/) · [Tests and packet captures](./Verifications/)

## Network topology

![R1 connects to SW1 over an 802.1Q trunk. Two Gigabit Ethernet links form Po1 between SW1 in Office A and SW2 in Office B. Each office has a Sales, IT and HR workstation.](./TOPOLOGY.png)

Both Gigabit Ethernet ports on SW1 were already part of the link to SW2. I used Fa0/24 for the connection to R1. One physical connection carries all three VLANs, with a separate router subinterface for each gateway. This setup is called **router-on-a-stick**.

## Network design

| Department | VLAN | Subnet | Gateway on R1 | Office A | Office B |
| --- | --- | --- | --- | --- | --- |
| Sales | 10 | 192.168.10.0/26 | 192.168.10.1 | 192.168.10.2 | 192.168.10.3 |
| IT | 20 | 192.168.10.64/27 | 192.168.10.65 | 192.168.10.66 | 192.168.10.67 |
| HR | 30 | 192.168.10.96/28 | 192.168.10.97 | 192.168.10.98 | 192.168.10.99 |

The two Catalyst 2960-24TT switches use the same access port assignments. Fa0/1 connects Sales, Fa0/2 connects IT and Fa0/3 connects HR. Port-channel1 (Po1) bundles Gi0/1 and Gi0/2 with LACP.

## Implementation

1. I tested SALES-A against all three Office B PCs before adding the gateways. The same-VLAN ping to SALES-B gave me a working connection to compare against.
2. I configured SW1 Fa0/24 as an 802.1Q trunk to R1 Gi0/0. I allowed VLANs 10, 20 and 30 and disabled trunk negotiation on that port.
3. On R1, I assigned each gateway address to a tagged subinterface. All three networks appeared as directly connected routes.
4. I set each PC's default gateway, repeated the pings and followed one ICMP Echo Request through R1 in Simulation Mode.

## What changed at the router?

When SALES-A pinged IT-B, the ARP table on SALES-A had an entry for its gateway and none for IT-B. I checked the same packet at R1 to see how it reached the other department.

![Packet Tracer shows R1 receiving and sending the same ICMP request through Gi0/0. The MAC addresses change while the source and destination IP addresses stay the same.](./Verifications/R1_INTERVLAN_PDU_ANALYSIS.png)

R1 received the frame on VLAN 10, looked up 192.168.10.67 and sent a new frame back to SW1 on VLAN 20. SW1 then forwarded it across Po1 to SW2. The [inbound and outbound headers](./Verifications/README.md#one-packet-through-r1) show the VLAN change and the one-hop drop in TTL.

## Link failure and recovery

I kept a ping running from SALES-A to IT-B and disabled SW1 Gi0/1. [Replies continued over Gi0/2](./Verifications/INTERVLAN_LACP_FAILOVER.png). When I restored Gi0/1, I observed five consecutive timeouts before replies resumed. Both links then appeared as bundled again. I could verify the recovery, but I couldn't determine what caused the interruption.

## Design limits

- The two links protect the path between switches. R1 and its single connection to SW1 remain points of failure for inter-VLAN traffic.
- The router trunk uses a 100 Mbps Fast Ethernet port. All three departments share that capacity for routed traffic. I did not benchmark throughput.
- The VLANs keep broadcasts separate. R1 routes between all three subnets without an access list, so the lab allows interdepartmental traffic.

[View the verification steps](./Verifications/) · [Back to Networking Labs](../)
