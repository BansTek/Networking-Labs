### MAC Address Table Verification

The MAC address tables of both switches were examined using
the `show mac address-table` command after generating traffic
between workstations.

Both switches successfully learned the MAC addresses of all
six workstations across VLANs 10, 20, and 30.

Directly connected workstations were learned through their
respective FastEthernet access ports, while workstations located
in the opposite office were learned through the GigabitEthernet
trunk interface.

#### SW1 MAC Address Table

![SW1 MAC Address Table](SW1_MAC_ADDRESS_TABLE.png)

#### SW2 MAC Address Table

![SW2 MAC Address Table](SW2_MAC_ADDRESS_TABLEE.png)

### VLAN Isolation Testing

To verify VLAN isolation, I temporarily changed the VLAN
assignment of SALES-B while retaining its original IP address
and subnet mask.

Both workstations remained within the same IPv4 subnet
throughout the activity.

| Workstation | IP Address | Subnet Mask |
|-------------|------------|-------------|
| SALES-A | 192.168.10.2 | 255.255.255.192 |
| SALES-B | 192.168.10.3 | 255.255.255.192 |

#### Before VLAN Reassignment

Both workstations belonged to VLAN 10 and successfully
communicated across the trunk connection.

![Before VLAN Reassignment](VLAN_ISOLATION_BEFORE.png)

#### Temporary VLAN Reassignment

The access port of SALES-B on SW2 was temporarily reassigned
from VLAN 10 to VLAN 20.

![VLAN Reassignment](VLAN_ISOLATION_CHANGE.png)

#### Connectivity During VLAN Reassignment

Communication between SALES-A and SALES-B failed despite
both workstations having IP addresses within the same subnet.

![During VLAN Reassignment](VLAN_ISOLATION_DURING.png)

#### Connectivity After Restoration

The original VLAN assignment was restored, and connectivity
between both workstations was successfully re-established.

![Connectivity Restored](VLAN_ISOLATION_RESTORED.png)

#### Test Results

| Condition | SALES-A | SALES-B | Packet Loss |
|-----------|---------|---------|-------------|
| Before | VLAN 10 | VLAN 10 | 0% |
| During | VLAN 10 | VLAN 20 | 100% |
| Restored | VLAN 10 | VLAN 10 | 0% |

#### Observation

The results demonstrate that VLANs create separate Layer 2
broadcast domains. Workstations within the same IPv4 subnet
cannot communicate directly when assigned to different VLANs
in this topology.
