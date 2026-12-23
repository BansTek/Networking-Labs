# Lab 04 – ACL verification and packet analysis

[Lab overview](../) · [Configuration guide](../Configurations/) · [Packet Tracer project](../Packet-Tracer/LAB04_Network_Access_Control_and_ACLs.pkt)

I tested the same server with three protocols, then changed which workstation initiated the ping. That second test exposed a problem with the return path.

## Portal access from Sales

I used SALES-A (192.168.10.2) for all three tests against HR-SVR01 (192.168.10.100). I kept the server and its gateway unchanged while applying the [initial four rules](./R1_NACL.png) [inbound on R1 Gi0/0.10](./R1_ACL_DEPLOYMENT.png).

| Test from SALES-A | Before the ACL | With the initial ACL |
| --- | --- | --- |
| Ping the server | [3/4 replies, first probe timed out](./BASELINE_HR_SERVER_PING.png) | [0/4 replies, gateway reported host unreachable](./SALES_HR_DENIED.png) |
| Open `http://192.168.10.100` | [Page loaded](./BASELINE_HR_SERVER_HTTP.png) | [Page loaded](./SALES_HTTP_PERMITTED.png) |
| Open `https://192.168.10.100` | [Page loaded](./BASELINE_HR_SERVER_HTTPS.png) | [Page loaded](./SALES_HTTPS_PERMITTED.png) |

The [Sales connectivity check](./SALES_PERMITTED_CONNECTIVITY.png) shows four replies from SALES-B and replies from both IT workstations. The Sales-to-Sales test stayed within VLAN 10. The IT tests exercised the last permit on R1.

The [initial ACL counters](./R1_ACL_HIT_COUNTERS.png) showed 5 HTTP matches, 5 HTTPS matches, 12 HR denies and 8 matches on the final permit. These are packet counts. A single browser visit can match a rule several times.

## Why HR-A timed out

From HR-A I ran the following tests before adding the ICMP exception.

```text
ping 192.168.10.2
ping 192.168.10.3
ping 192.168.10.67
```

[Both Sales PCs timed out, while IT-B replied](./HR_REVERSE_CONNECTIVITY_TEST.png). HR-A's requests entered R1 from VLAN 30. The Sales replies entered from VLAN 10, where the destination fell inside the blocked HR subnet.

| Checkpoint in the reverse test | HR deny count | Change |
| --- | --- | --- |
| [Before the test](./R1_STATELESS_ACL_COUNTERS_BEFORE.png) | No matches shown | — |
| [After the first run](./R1_STATELESS_ACL_COUNTERS_AFTER.png) | 6 | +6 |
| [After repeating both Sales pings](./R1_STATELESS_ACL_COUNTERS_RETEST.png) | 14 | +8 |

The second run added eight denies for eight probes. The first run alone does not establish why only six matches appeared.

## After the exception

I [inserted a permit for ICMP Echo Replies to HR-A](./R1_REFINED_ACL.png) before the HR deny. I repeated the first two pings from both HR PCs and checked that Sales still faced the original restrictions.

| Source | Destination | Observed result |
| --- | --- | --- |
| [HR-A](./HR_A_ICMP_PERMITTED.png) | SALES-A and SALES-B | 4/4 replies from each, TTL 127 |
| [HR-B](./HR_B_ICMP_DENIED.png) | SALES-A and SALES-B | 0/4 replies from each |
| [SALES-A](./SALES_REFINED_CONNECTIVITY.png) | HR-A and HR-SVR01 | 0/4 replies from each |
| [SALES-A](./SALES_REFINED_CONNECTIVITY.png) | IT-B | A reply is visible, TTL 127 |

The [updated counters](./R1_REFINED_ACL_COUNTERS.png) show eight matches on the Echo Reply permit. The HR deny rose from 14 to 34 during the wider test run. The [sequence number comparison](../Configurations/README.md#3-permit-echo-replies-to-hr-a) maps these screenshots to the final CLI output.

## Two replies at R1

In **Simulation** mode I filtered for ICMP. I pinged SALES-A from HR-A, then from HR-B. For each test I used **Capture/Forward** to follow the returning packet to R1 and selected **OSI Model → In Layers → Layer 3**. The IP header identifies the reply even when the window title shows the PC that started the ping.

| Reply to HR-A · permitted | Reply to HR-B · denied |
| --- | --- |
| ![R1 permits the Echo Reply to 192.168.10.98 and looks up the destination in CEF.](./R1_ICMP_ECHO_REPLY_PERMITTED.png) | ![R1 drops the Echo Reply to 192.168.10.99 under the HR subnet deny. The outbound column is empty.](./R1_ICMP_ECHO_REPLY_DENIED.png) |
| 192.168.10.2 → 192.168.10.98 | 192.168.10.2 → 192.168.10.99 |
| ICMP type 0 matches the HR-A exception. R1 performs a route lookup. | ICMP type 0 misses the host exception. R1 drops the packet under the subnet rule. |

Both replies came from SALES-A. Changing only the destination host changed the ACL decision. The exception also explains why SALES-A still cannot ping HR-A. Its initial request is ICMP type 8 and falls through to the deny.

## HTTPS connection attempt

I filtered for TCP in Simulation mode and opened `https://192.168.10.100` on SALES-A. At R1, I compared the [inbound packet details](./R1_HTTPS_INBOUND_PDU.png) with the [ACL decision](./R1_HTTPS_ACL_PERMITTED.png).

| Field | Captured value |
| --- | --- |
| 802.1Q tag control information | `0x000A` · Sales VLAN 10 |
| Ethernet destination | `0060.3ECC.5301` · R1 |
| IPv4 endpoints | 192.168.10.2 → 192.168.10.100 |
| TCP ports | 1027 → 443 |
| TCP flags | `0b00000010` · SYN |
| R1 decision | Permit under the TCP destination port 443 rule |

The SYN shows the start of the connection. R1 permitted it before reaching the HR subnet deny. The [HTTPS browser test](./SALES_HTTPS_PERMITTED.png) separately shows the page loading under the initial policy.

[Back to Lab 04](../) · [Back to Networking Labs](../../)
