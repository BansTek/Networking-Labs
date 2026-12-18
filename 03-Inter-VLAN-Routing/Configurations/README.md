# Lab 03 – Device configurations

[Lab overview](../) · [Verification results](../Verifications/) · [Packet Tracer project](../Packet-Tracer/LAB03_Inter_VLAN_Routing.pkt)

| Device | Role | Running configuration |
| --- | --- | --- |
| R1 · Cisco 2911 | Default gateway for Sales, IT and HR | [R1.txt](./R1.txt) |
| SW1 · Catalyst 2960-24TT | Office A access ports, router trunk and LACP uplinks | [SW1.txt](./SW1.txt) |
| SW2 · Catalyst 2960-24TT | Office B access ports and LACP uplinks | [SW2.txt](./SW2.txt) |

The text files capture the final running configurations. To inspect the finished network, open the Packet Tracer project and go straight to [verification](../Verifications/). To reproduce the before-and-after test, start with a copy of the [Lab 02 project](../../02-Switching-Redundancy-and-EtherChannel/Packet-Tracer/LAB02_Switching_Redundancy_and_EtherChannel.pkt).

## 1. Check the existing LAN

I kept the two switches, six PCs, VLANs and Port-channel1 from Lab 02. For a new workspace, the [Lab 02 switch guide](../../02-Switching-Redundancy-and-EtherChannel/Configurations/) includes VLAN creation, access ports, spanning-tree priorities and LACP. The switch exports here omit the VLAN creation commands.

On both switches, run these checks from privileged EXEC mode.

```text
show vlan brief
show etherchannel summary
show interfaces trunk
```

Look for VLANs 10, 20 and 30 on Fa0/1, Fa0/2 and Fa0/3 respectively. The EtherChannel summary should show `Po1(SU)` and both Gigabit Ethernet members marked `(P)`.

Before setting any gateways, open the command prompt on SALES-A and run the [baseline tests](../Verifications/BASE_CONNECTIVITY.png).

```text
ping 192.168.10.3
ping 192.168.10.67
ping 192.168.10.99
```

## 2. Configure the trunk on SW1

Connect SW1 Fa0/24 to R1 Gi0/0 with a copper straight-through cable. Keep the two existing links to SW2 in Po1.

```text
enable
configure terminal
interface FastEthernet0/24
 description TRUNK_TO_R1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
end
```

The router uses explicit 802.1Q tags, so I disabled Dynamic Trunking Protocol on Fa0/24. While R1 Gi0/0 is down, `show interfaces fa0/24 switchport` can show administrative mode `trunk` and operational mode `down`. Check the active trunks again after enabling R1.

## 3. Configure the gateways on R1

The physical interface carries the tagged frames. Each subinterface has its own IP address. The number in `encapsulation dot1Q` determines the VLAN.

```text
enable
configure terminal
hostname R1
no ip domain-lookup
interface GigabitEthernet0/0
 description TRUNK_TO_SW1
 no ip address
 no shutdown
 exit
interface GigabitEthernet0/0.10
 description SALES_DEFAULT_GATEWAY
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.192
 exit
interface GigabitEthernet0/0.20
 description IT_DEFAULT_GATEWAY
 encapsulation dot1Q 20
 ip address 192.168.10.65 255.255.255.224
 exit
interface GigabitEthernet0/0.30
 description HR_DEFAULT_GATEWAY
 encapsulation dot1Q 30
 ip address 192.168.10.97 255.255.255.240
end
```

On R1, use `show ip interface brief` and `show ip route`. Check for three `up/up` subinterfaces, three connected networks and three local /32 routes. On SW1, run `show interfaces trunk` again. Wait for Fa0/24 and Po1 to forward all three VLANs before testing the PCs.

## 4. Set the PC gateways

In Packet Tracer, open each PC and select **Desktop → IP Configuration**. For a Lab 02 copy, change only the default gateway.

| PC | IPv4 address | Subnet mask | Default gateway |
| --- | --- | --- | --- |
| SALES-A | 192.168.10.2 | 255.255.255.192 | 192.168.10.1 |
| SALES-B | 192.168.10.3 | 255.255.255.192 | 192.168.10.1 |
| IT-A | 192.168.10.66 | 255.255.255.224 | 192.168.10.65 |
| IT-B | 192.168.10.67 | 255.255.255.224 | 192.168.10.65 |
| HR-A | 192.168.10.98 | 255.255.255.240 | 192.168.10.97 |
| HR-B | 192.168.10.99 | 255.255.255.240 | 192.168.10.97 |

I configured the gateways in both offices so the destination PCs could send replies back to the source subnet. SW2 already carried all three VLANs over Po1, so it needed no routing changes.

## 5. Test and save

Repeat the [connectivity and link tests](../Verifications/). After restoring Gi0/1, check that both members show `(P)`. Run `copy running-config startup-config` on each device and save the project as `LAB03_Inter_VLAN_Routing.pkt`.

[Back to Lab 03](../)
