# Lab 04 – Network Access Control and ACLs

Sales needed access to the HR web portal. The rest of the HR subnet had to stay off limits to Sales, and one HR workstation needed to ping both Sales PCs for diagnostics.

I applied a named extended IPv4 access control list (ACL) on R1. **SALES-A could [open the portal over HTTPS](./Verifications/SALES_HTTPS_PERMITTED.png) while [pings to the same address failed](./Verifications/SALES_HR_DENIED.png).** Getting the diagnostics to work required a second test in the opposite direction.

[Packet Tracer project](./Packet-Tracer/LAB04_Network_Access_Control_and_ACLs.pkt) · [Configuration guide](./Configurations/) · [Tests and packet captures](./Verifications/)

## Network topology

![R1 filters incoming Sales traffic on Gi0/0.10. SW1 and SW2 share an LACP EtherChannel. The HR web server connects to SW2 Fa0/4 in Office B.](./TOPOLOGY.png)

I kept the [Lab 03 router-on-a-stick design](../03-Inter-VLAN-Routing/) and connected HR-SVR01 to SW2 Fa0/4 in VLAN 30. Both offices use the same three gateways on R1.

| Department | VLAN | Subnet | Gateway | Office A PC | Office B PC |
| --- | --- | --- | --- | --- | --- |
| Sales | 10 | 192.168.10.0/26 | 192.168.10.1 | 192.168.10.2 | 192.168.10.3 |
| IT | 20 | 192.168.10.64/27 | 192.168.10.65 | 192.168.10.66 | 192.168.10.67 |
| HR | 30 | 192.168.10.96/28 | 192.168.10.97 | 192.168.10.98 | 192.168.10.99 |

## Access policy

I applied `SALES_IN` [inbound on Gi0/0.10](./Verifications/R1_ACL_DEPLOYMENT.png). R1 checks packets arriving from Sales against these rules in order and stops at the first match. Every row uses the Sales subnet `192.168.10.0/26` as its source.

| Destination | Traffic | Decision |
| --- | --- | --- |
| HR-SVR01 · 192.168.10.100 | TCP destination port 80 (HTTP) | Permit |
| HR-SVR01 · 192.168.10.100 | TCP destination port 443 (HTTPS) | Permit |
| HR-A · 192.168.10.98 | ICMP Echo Reply (type 0) | Permit |
| HR · 192.168.10.96/28 | All remaining IPv4 traffic to HR | Deny |
| Any other destination | Remaining IPv4 traffic from Sales | Permit |

The last permit preserves access to IT. Traffic between SALES-A and SALES-B stays in VLAN 10 and never reaches this ACL.

## Why the first policy blocked HR diagnostics

HR-A could send an Echo Request to SALES-A. The reply came back through the Sales interface, where the original HR subnet deny matched it. I added the Echo Reply exception above that deny and repeated the test from both HR workstations.

| Source | SALES-A | SALES-B | Total replies |
| --- | --- | --- | --- |
| [HR-A](./Verifications/HR_A_ICMP_PERMITTED.png) | 4/4 | 4/4 | **8/8** |
| [HR-B](./Verifications/HR_B_ICMP_DENIED.png) | 0/4 | 0/4 | **0/8** |

[Compare the two replies at R1](./Verifications/README.md#two-replies-at-r1) to see where the paths diverged. A [ping from SALES-A to HR-A](./Verifications/SALES_REFINED_CONNECTIVITY.png) still failed because an Echo Request is type 8.

**Scope of the exception.** The ACL is stateless. It permits any matching Echo Reply to HR-A without checking for an earlier request. It does not provide session tracking or control traffic that stays within a VLAN.

[Rebuild the lab](./Configurations/) · [Review the evidence](./Verifications/) · [Back to Networking Labs](../)
