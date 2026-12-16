# Switch Configurations

This directory contains the Cisco IOS configuration commands
used to implement VLAN segmentation and trunking between
Office A and Office B.

## Configuration Files

| Device | Location | Model | Configuration |
|--------|----------|-------|---------------|
| SW1 | Office A | Cisco Catalyst 2960-24TT | [SW1.txt](./SW1.txt) |
| SW2 | Office B | Cisco Catalyst 2960-24TT | [SW2.txt](./SW2.txt) |

## VLAN Configuration

| VLAN ID | Department | SW1 Interface | SW2 Interface |
|---------|------------|---------------|---------------|
| 10 | SALES | Fa0/1 | Fa0/1 |
| 20 | IT | Fa0/2 | Fa0/2 |
| 30 | HR | Fa0/3 | Fa0/3 |

## Trunk Configuration

| Parameter | SW1 | SW2 |
|-----------|-----|-----|
| Interface | Gi0/1 | Gi0/1 |
| Mode | Trunk | Trunk |
| Encapsulation | IEEE 802.1Q | IEEE 802.1Q |
| Native VLAN | 1 | 1 |
| Allowed VLANs | 10, 20, 30 | 10, 20, 30 |

## Configuration Scope

- Device hostname configuration
- DNS lookup configuration
- VLAN creation and naming
- Access port assignment
- Interface descriptions
- Trunk configuration
- Allowed VLAN restriction

## How to Use

1. Create the network topology in Cisco Packet Tracer.
2. Open the CLI of the corresponding switch.
3. Apply the commands from its configuration file.
4. Save the running configuration.
5. Verify VLAN assignments and trunk connectivity.

## Verification Commands

- `show vlan brief`
- `show interfaces trunk`
- `show mac address-table`
- `show running-config`

[View Network Verification](../Verifications/)

[Back to Lab 01](../)