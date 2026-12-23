# Lab 04 – Device configurations

[Lab overview](../) · [Verification results](../Verifications/) · [Packet Tracer project](../Packet-Tracer/LAB04_Network_Access_Control_and_ACLs.pkt)

To inspect the final policy, open the Lab 04 project and run the [verification tests](../Verifications/). To reproduce the changes below, start with a **copy of the [Lab 03 project](../../03-Inter-VLAN-Routing/Packet-Tracer/LAB03_Inter_VLAN_Routing.pkt)**. It already has the VLANs, PC gateways, router subinterfaces and LACP trunk.

| Device | Role in this lab | Configuration reference |
| --- | --- | --- |
| R1 · Cisco 2911 | Filters traffic entering from Sales | [R1.txt](./R1.txt) |
| SW1 · Catalyst 2960-24TT | Carries the three VLANs between R1 and the office switches | [SW1.txt](./SW1.txt) |
| SW2 · Catalyst 2960-24TT | Connects the HR server to VLAN 30 | [SW2.txt](./SW2.txt) |

The R1 reference combines the Lab 03 configuration with Lab 04 interface and ACL output. The last VTY lines in the SW2 reference come from Lab 03. Both files identify these sections in comments.

## 1. Add the HR portal

Connect the server's Ethernet port to SW2 Fa0/4. On SW2, configure the server-facing access port.

```text
enable
configure terminal
interface FastEthernet0/4
 description HR-SVR01
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
end
show vlan brief
```

Check that VLAN 30 contains Fa0/3 (HR-B) and Fa0/4 (HR-SVR01). SW1 needs no changes. Its Fa0/24 trunk to R1 and Port-channel1 to SW2 already carry VLANs 10, 20 and 30.

On HR-SVR01, open **Desktop → IP Configuration** and select **Static**.

| IPv4 address | Subnet mask | Default gateway |
| --- | --- | --- |
| 192.168.10.100 | 255.255.255.240 | 192.168.10.97 |

Under **Services → HTTP**, enable HTTP and HTTPS. From SALES-A, ping `192.168.10.100` and load both `http://192.168.10.100` and `https://192.168.10.100` in the browser. Record the [baseline](../Verifications/README.md#portal-access-from-sales) before applying the ACL.

## 2. Apply the initial policy on R1

The wildcard `0.0.0.63` covers Sales (.0–.63) and `0.0.0.15` with network address `192.168.10.96` covers HR (.96–.111). The two web permits must precede the HR subnet deny. The last line allows other destinations for packets sourced from Sales.

```text
enable
configure terminal
ip access-list extended SALES_IN
 10 permit tcp 192.168.10.0 0.0.0.63 host 192.168.10.100 eq www
 20 permit tcp 192.168.10.0 0.0.0.63 host 192.168.10.100 eq 443
 30 deny ip 192.168.10.0 0.0.0.63 192.168.10.96 0.0.0.15
 40 permit ip 192.168.10.0 0.0.0.63 any
 exit
interface GigabitEthernet0/0.10
 ip access-group SALES_IN in
end
show ip interface GigabitEthernet0/0.10
show access-lists
```

Confirm that the interface is up/up and reports `Inbound access list is SALES_IN`. Repeat the web and ping tests from SALES-A. Then ping both Sales PCs from HR-A and [compare the deny counter](../Verifications/README.md#why-hr-a-timed-out) before and after.

## 3. Permit Echo Replies to HR-A

With the four rules above in place, insert the exception between the HTTPS permit and the HR deny. Only the reply crosses Gi0/0.10 in the inbound direction during a ping from HR-A.

```text
configure terminal
ip access-list extended SALES_IN
 25 permit icmp 192.168.10.0 0.0.0.63 host 192.168.10.98 echo-reply
end
show access-lists
```

The [capture immediately after insertion](../Verifications/R1_REFINED_ACL.png) and the final CLI check show different sequence numbers. Compare the order and match conditions when checking the finished project.

| Rule | At insertion | Final CLI check |
| --- | --- | --- |
| HTTP to HR-SVR01 | 10 | 10 |
| HTTPS to HR-SVR01 | 20 | 20 |
| Echo Reply to HR-A | 25 | 30 |
| Deny remaining Sales traffic to HR | 30 | 40 |
| Permit remaining Sales traffic | 40 | 50 |

## 4. Verify and save

Repeat the [workstation tests](../Verifications/README.md#after-the-exception) and inspect the [two Echo Replies at R1](../Verifications/README.md#two-replies-at-r1). Check the counter changes with `show access-lists`. Once the tests pass, run `copy running-config startup-config` on R1 and SW2, then save the project as `LAB04_Network_Access_Control_and_ACLs.pkt`.

[Back to Lab 04](../) · [Back to Networking Labs](../../)
