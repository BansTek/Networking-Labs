# Lab 02 – Switch configurations

[Lab overview](../) · [Verification and failover tests](../Verifications/) · [Packet Tracer project](../Packet-Tracer/LAB02_Switching_Redundancy_and_EtherChannel.pkt)

## Final running configurations

| Switch | Location | PVST base priority for VLANs 10, 20 and 30 | Export |
| --- | --- | --- | --- |
| SW1 | Office A | 24576 | [SW1.txt](./SW1.txt) |
| SW2 | Office B | 28672 | [SW2.txt](./SW2.txt) |

The exports show the final `show running-config` output. The VLAN names are missing from those exports, so I included the VLAN creation commands below. The description `REDUNDANT_TRUNK` on Gi0/2 dates from the separate-trunk test. Both ports participate in the final bundle.

## Rebuild the lab

Use a fresh Packet Tracer workspace for both tests. To repeat only the EtherChannel test, open a copy of the saved project and [check the bundle](../Verifications/README.md#test-2-lacp-etherchannel) first.

### 1. Connect the offices

Use two Catalyst 2960-24TT switches. Connect each office's Sales, IT and HR PCs to Fa0/1, Fa0/2 and Fa0/3 respectively. Assign the [workstation addresses](../README.md#network-design) using masks 255.255.255.192 for Sales, 255.255.255.224 for IT and 255.255.255.240 for HR. Leave the default gateways blank.

Start with only Gi0/1 connected to Gi0/1. On each switch, enter `enable` and `configure terminal`, then set `hostname SW1` in Office A or `hostname SW2` in Office B. Run the following from global configuration mode on both switches.

```text
no ip domain-lookup
spanning-tree mode pvst
vlan 10
 name SALES
 exit
vlan 20
 name IT
 exit
vlan 30
 name HR
 exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 exit
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 exit
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 30
 exit
interface range GigabitEthernet0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
```

Check `show vlan brief`, `show interfaces trunk` and `show spanning-tree vlan 10`. Connect Gi0/2 to Gi0/2 and check the port roles again after STP settles.

### 2. Test the separate trunks

Run the [first failure and restoration test](../Verifications/README.md#test-1-separate-trunks) before adding EtherChannel. My original switches elected SW1 at the default priority. Fresh Packet Tracer switches can have different MAC addresses. If SW2 wins, apply the priorities below before testing to reproduce the same root placement.

### 3. Set the preferred root

I used a lower base priority on SW1 for all three VLANs. In VLAN 10 the switches display 24586 and 28682 because the extended system ID adds 10 to each base priority.

**SW1**

```text
configure terminal
spanning-tree vlan 10 priority 24576
spanning-tree vlan 20 priority 24576
spanning-tree vlan 30 priority 24576
end
```

**SW2**

```text
configure terminal
spanning-tree vlan 10 priority 28672
spanning-tree vlan 20 priority 28672
spanning-tree vlan 30 priority 28672
end
```

Run `show spanning-tree vlan 10` on both switches. SW1 should report `This bridge is the root`. On SW2, the Root ID should match SW1's Bridge ID. Repeat for VLANs 20 and 30.

### 4. Bundle both uplinks

Both links go down briefly during the change. Use the Packet Tracer switch consoles. Apply this block to **both switches** before bringing the links back up.

```text
configure terminal
interface range GigabitEthernet0/1 - 2
 shutdown
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 channel-group 1 mode active
 exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
```

Set the description on each logical trunk.

**SW1**

```text
configure terminal
interface Port-channel1
 description LACP_TRUNK_TO_SW2
end
```

**SW2**

```text
configure terminal
interface Port-channel1
 description LACP_TRUNK_TO_SW1
end
```

Enable the logical interface and its members on **both switches**.

```text
configure terminal
interface Port-channel1
 no shutdown
 exit
interface range GigabitEthernet0/1 - 2
 no shutdown
end
```

### 5. Verify and save

```text
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
```

Look for `Po1(SU)` with both members marked `(P)`. Wait until VLANs 10, 20 and 30 appear in the forwarding section of `show interfaces trunk`. During initial convergence, I saw an empty forwarding list while Po1 was still learning.

Run the [EtherChannel member failure test](../Verifications/README.md#test-2-lacp-etherchannel). After restoring Gi0/1 and checking that both members have rejoined, run `copy running-config startup-config` on each switch and save the Packet Tracer project.
