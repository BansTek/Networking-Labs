# Lab 02 – Switching Redundancy and EtherChannel

In [Lab 01](../01-LAN-Connectivity-and-VLANs/), one trunk carried traffic between Office A and Office B. If that cable went down, all three departments lost their connection to the other office. I added a second link and tested what happened to an active ping when I disabled the first one.

**The Sales ping showed five timeouts with separate trunks. With LACP EtherChannel, the capture showed replies throughout the visible interval.** The difference was which port Spanning Tree used to reach SW1.

[Packet Tracer project](./Packet-Tracer/LAB02_Switching_Redundancy_and_EtherChannel.pkt) · [Configuration steps](./Configurations/) · [Test results and screenshots](./Verifications/)

## Network topology

![Office A and Office B each have a Catalyst 2960-24TT and three PCs. Gi0/1 and Gi0/2 connect the switches. The SW2 end of Gi0/2 is amber.](./REDUNDANT_TOPOLOGY.png)

*Before EtherChannel, SW2 blocked Gi0/2 for VLAN 10. The [final bundle](./Verifications/LACP_ETHERCHANNEL_SW2.png) uses both cables as members of Port-channel1.*

## Network design

I kept the six workstations, access ports and IPv4 subnets from Lab 01 so I could change the uplinks without changing the PCs. Each office has one workstation per department.

| Department | VLAN | Access port on both switches | Subnet | Office A · SW1 | Office B · SW2 |
| --- | --- | --- | --- | --- | --- |
| Sales | 10 | Fa0/1 | 192.168.10.0/26 | 192.168.10.2 | 192.168.10.3 |
| IT | 20 | Fa0/2 | 192.168.10.64/27 | 192.168.10.66 | 192.168.10.67 |
| HR | 30 | Fa0/3 | 192.168.10.96/28 | 192.168.10.98 | 192.168.10.99 |

Both uplinks carry VLANs 10, 20 and 30 using 802.1Q. The lab stays at Layer 2. Each workstation communicates with its peer in the same VLAN.

## Implementation

1. **Separate trunks.** I connected Gi0/1 to Gi0/1 and Gi0/2 to Gi0/2. With Per-VLAN Spanning Tree (PVST) enabled, SW2 used Gi0/1 as its root port for VLAN 10 and kept Gi0/2 as the alternate. I disabled the active link, watched the ping recover and restored the link.
2. **Root bridge selection.** Both switches initially used the default base priority. SW1 won the election by MAC address. I set SW1 to 24576 and SW2 to 28672 for all three VLANs so SW1 would stay the preferred root.
3. **EtherChannel.** I configured Link Aggregation Control Protocol (LACP) in active mode on both switches and bundled the same two links into `Po1`. I repeated the link failure with the Sales ping running.

The [configuration guide](./Configurations/README.md) includes the IOS commands, VLAN definitions and final running configurations for [SW1](./Configurations/SW1.txt) and [SW2](./Configurations/SW2.txt).

## Failover results

I ran `ping -t 192.168.10.3` from SALES-A and checked the VLAN 10 root port on SW2 during each test.

| Observation on SW2 | Two separate trunks | LACP EtherChannel |
| --- | --- | --- |
| Before the failure | Gi0/1 forwarding, Gi0/2 blocking | Po1 forwarding with two members |
| After Gi0/1 went down | Gi0/2 became the root port and entered learning | Po1 kept forwarding through Gi0/2 |
| Root path cost before → during | 4 → 4 | 3 → 4 |
| Timeouts visible in the capture | [5 timeouts, then replies resumed](./Verifications/STP_FAILOVER_CONVERGENCE.png) | [0 visible timeouts](./Verifications/LACP_FAILOVER_PING.png) |
| After restoration | [Gi0/1 returned to root forwarding](./Verifications/STP_RESTORED_SW2.png) | [Gi0/1 rejoined Po1](./Verifications/LACP_RESTORED_SW2.png) |

## What I learned

The most useful check was comparing `show spanning-tree vlan 10` with `show etherchannel summary`. During the second test, I could see `Gi0/1(D)` and `Po1(SU)` at the same time. The cable was down, but the logical path to SW1 was still available. The higher path cost showed that the bundle had lost a member.

These Packet Tracer captures cover a single uplink failure on the Sales path. They show the replies visible during each test. I did not measure throughput, exact convergence time or packet loss over the full run. Both offices still depend on their local switch.

[Review the test sequence](./Verifications/) · [Back to Networking Labs](../)
