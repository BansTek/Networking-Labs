# Lab 03 – Inter-VLAN routing verification

[Lab overview](../) · [Device configurations](../Configurations/) · [Packet Tracer project](../Packet-Tracer/LAB03_Inter_VLAN_Routing.pkt)

## Before and after routing

I used SALES-A in Office A as the starting point. SALES-B and IT-B were both on SW2. Only SALES-B shared the source VLAN, which let me check the inter-switch path separately from routing.

| Destination from SALES-A | [Before routing](./BASE_CONNECTIVITY.png) | [After routing](./SALES_INTERVLAN_CONNECTIVITY.png) |
| --- | --- | --- |
| SALES-B · 192.168.10.3 | 4/4 replies | 4/4 replies, TTL 128 |
| IT-B · 192.168.10.67 | 0/4 replies | 4/4 replies, TTL 127 |
| HR-B · 192.168.10.99 | Timeouts visible | Reply visible, TTL 127 |

I repeated the test from IT and HR to cover the other department pairs.

| Source | Destination | Captured result |
| --- | --- | --- |
| [IT-A](./IT_INTERVLAN_CONNECTIVITY.png) | R1 · 192.168.10.65 | 4/4 replies, TTL 255 |
| [IT-A](./IT_INTERVLAN_CONNECTIVITY.png) | SALES-B · 192.168.10.3 | 4/4 replies, TTL 127 |
| [IT-A](./IT_INTERVLAN_CONNECTIVITY.png) | HR-B · 192.168.10.99 | Reply visible, TTL 127 |
| [HR-A](./HR_INTERVLAN_CONNECTIVITY.png) | SALES-B · 192.168.10.3 | 4/4 replies, TTL 127 |
| [HR-A](./HR_INTERVLAN_CONNECTIVITY.png) | IT-B · 192.168.10.67 | 4/4 replies, TTL 127 |

The HR-B tests fall at the bottom of the screenshots. I recorded the visible outcomes because the final ping totals are outside the frame.

## Trunks and routes

The [initial SW1 trunk capture](./SW1_TRUNK_VERIFICATION.png) shows only Po1, which already carried VLANs 10, 20 and 30. After enabling R1 Gi0/0, I ran `show interfaces trunk` again. The final SW1 output included both trunks.

```text
Port        Mode         Encapsulation  Status        Native vlan
Po1         on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      1

Port        Vlans in spanning tree forwarding state and not pruned
Po1         10,20,30
Fa0/24      10,20,30
```

On R1, [the physical link and all three subinterfaces were up/up](./R1_INTERFACE_STATUS.png). The [routing table](./R1_ROUTING_TABLE.png) showed a connected network and a local gateway address for each VLAN.

| Interface | Connected route (C) | Local route (L) |
| --- | --- | --- |
| Gi0/0.10 | 192.168.10.0/26 | 192.168.10.1/32 |
| Gi0/0.20 | 192.168.10.64/27 | 192.168.10.65/32 |
| Gi0/0.30 | 192.168.10.96/28 | 192.168.10.97/32 |

The connected route for 192.168.10.64/27 tells R1 where to forward packets for IT-B. The local route for 192.168.10.65/32 tells R1 to handle packets addressed to the IT gateway itself. All three networks are directly connected, so this test needs no default route.

## One packet through R1

I ran `ping 192.168.10.67` on SALES-A and compared the ARP tables.

- [SALES-A · arp -a](./SALES_ARP_TABLE.png) showed the MAC addresses of SALES-B and the Sales gateway. IT-B was outside the local /26, so SALES-A sent its frame to the gateway.
- [R1 · show ip arp](./R1_ARP_TABLE.png) showed all six PCs. The entry for 192.168.10.67 mapped IT-B to `00D0.BAA6.2D5A` on Gi0/0.20.

In Packet Tracer **Simulation** mode, I filtered for ARP and ICMP and stepped through the traffic with **Capture/Forward**. At R1 I opened the [OSI Model view](./R1_INTERVLAN_PDU_ANALYSIS.png) and compared the two headers for ICMP Echo Request sequence 29.

| Field | [Inbound at R1](./R1_INBOUND_DETAILS.png) | [Outbound at R1](./R1_OUTBOUND_DETAILS.png) |
| --- | --- | --- |
| 802.1Q tag control information | `0x000A` · VLAN 10 | `0x0014` · VLAN 20 |
| Ethernet source | `0001.977E.2BE7` · SALES-A | `0060.3ECC.5301` · R1 |
| Ethernet destination | `0060.3ECC.5301` · R1 | `00D0.BAA6.2D5A` · IT-B |
| IPv4 source | 192.168.10.2 | 192.168.10.2 |
| IPv4 destination | 192.168.10.67 | 192.168.10.67 |
| IPv4 TTL | 128 | 127 |
| ICMP type and sequence | Echo Request (8), 29 | Echo Request (8), 29 |

The same request crossed Gi0/0 twice. On the way in, the destination MAC belonged to R1. On the way out, it belonged to IT-B. R1 changed the Ethernet header and reduced the TTL by one while keeping both IP addresses intact.

## EtherChannel failure and restoration

In Realtime mode I ran `ping -t 192.168.10.67` on SALES-A. This path crosses both the router trunk and the inter-switch EtherChannel.

### Taking Gi0/1 down

On SW1 I disabled one member while leaving Gi0/2 connected.

```text
configure terminal
interface GigabitEthernet0/1
 shutdown
end
show etherchannel summary
```

![SALES-A receives replies from IT-B while SW1 shows Po1 in use with Gi0/1 down and Gi0/2 bundled.](./INTERVLAN_LACP_FAILOVER.png)

SW1 showed `Po1(SU)`, `Gig0/1(D)` and `Gig0/2(P)`. Replies continued with TTL 127 during the interval shown.

### Bringing Gi0/1 back up

```text
configure terminal
interface GigabitEthernet0/1
 no shutdown
end
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 20
```

I observed **five consecutive ping timeouts during restoration**. Replies then resumed. The final SW1 summary confirmed that both members had rejoined.

```text
Group  Port-channel  Protocol    Ports
1      Po1(SU)       LACP        Gig0/1(P) Gig0/2(P)
```

Po1 was forwarding at cost 3 for VLANs 10 and 20. The checks confirmed recovery. They did not establish the cause of the timeouts or the exact outage duration.

[Back to Lab 03](../) · [Back to Networking Labs](../../)
