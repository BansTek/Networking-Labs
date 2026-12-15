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
