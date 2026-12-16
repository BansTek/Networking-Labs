# Network Verification

This section documents the verification procedures and connectivity
tests performed after configuring VLANs and trunking on both switches.

## 1. VLAN Assignment Verification

The `show vlan brief` command was used to verify that the
departmental VLANs were created and assigned to their respective
access ports on both switches.

| VLAN ID | Department | SW1 | SW2 | Status |
|---------|------------|-----|-----|--------|
| 10 | SALES | Fa0/1 | Fa0/1 | Active |
| 20 | IT | Fa0/2 | Fa0/2 | Active |
| 30 | HR | Fa0/3 | Fa0/3 | Active |

### SW1 VLAN Assignment

![SW1 VLAN Assignment](SW1_VLAN_ASSIGNMENT.png)

### SW2 VLAN Assignment

![SW2 VLAN Assignment](SW2_VLAN_ASSIGNMENT.png)

## 2. Trunk Verification

The `show interfaces trunk` command was used to verify the
operational status of the trunk connection between SW1 and SW2.

Both switches were configured to allow VLANs 10, 20, and 30
through GigabitEthernet0/1 using IEEE 802.1Q encapsulation.

| Parameter | SW1 | SW2 |
|-----------|-----|-----|
| Interface | Gi0/1 | Gi0/1 |
| Status | Trunking | Trunking |
| Encapsulation | 802.1Q | 802.1Q |
| Native VLAN | 1 | 1 |
| Allowed VLANs | 10, 20, 30 | 10, 20, 30 |
| Forwarding VLANs | 10, 20, 30 | 10, 20, 30 |

### SW1 Trunk Status

![SW1 Trunk Status](SW1_TRUNK_STATUS.png)

### SW2 Trunk Status

![SW2 Trunk Status](SW2_TRUNK_STATUS.png)

## 3. Same-VLAN Connectivity Testing

Ping tests were performed in both directions between workstations
belonging to the same department across Office A and Office B.

All three departments successfully established connectivity
with zero packet loss during the recorded tests.

| Source | Destination | VLAN | Packet Loss | Result |
|--------|-------------|------|-------------|--------|
| SALES-A | SALES-B | 10 | 0% | Successful |
| SALES-B | SALES-A | 10 | 0% | Successful |
| IT-A | IT-B | 20 | 0% | Successful |
| IT-B | IT-A | 20 | 0% | Successful |
| HR-A | HR-B | 30 | 0% | Successful |
| HR-B | HR-A | 30 | 0% | Successful |

### Sales Department

![Sales Connectivity](SALES_PING_CONNECTIVITY.png)

### IT Department

![IT Connectivity](IT_PING_CONNECTIVITY.png)

### HR Department

![HR Connectivity](HR_PING_CONNECTIVITY.png)

## 4. Cross-VLAN Connectivity Testing

Additional ping tests were performed between workstations
belonging to different departments.

Since each department belongs to a separate VLAN and IPv4
subnet, communication between departments was unsuccessful
as expected without inter-VLAN routing.

| Source | Destination | Expected | Actual |
|--------|-------------|----------|--------|
| SALES-A | IT-B | Failed | Failed |
| SALES-A | HR-B | Failed | Failed |
| IT-A | SALES-B | Failed | Failed |
| IT-A | HR-B | Failed | Failed |
| HR-A | SALES-B | Failed | Failed |
| HR-A | IT-B | Failed | Failed |

### Sales Department

![Sales Cross-VLAN Test](SALES_INTER_VLAN_TEST.png)

### IT Department

![IT Cross-VLAN Test](IT_INTER_VLAN_TEST.png)

### HR Department

![HR Cross-VLAN Test](HR_INTER_VLAN_TEST.png)

## 5. MAC Address Table Verification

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

![SW2 MAC Address Table](SW2_MAC_ADDRESS_TABLE.png)

## 6. Controlled VLAN Isolation Testing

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

---

[View Switch Configurations](../Configurations/)

[Back to Lab 01](../)