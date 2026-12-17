# Lab 02 – Link failure and recovery

[Lab overview](../) · [Switch configuration](../Configurations/) · [Packet Tracer project](../Packet-Tracer/LAB02_Switching_Redundancy_and_EtherChannel.pkt)

I used the same Sales PCs for both tests. On SALES-A (192.168.10.2), I started a continuous ping to SALES-B in Office B and watched SW2's VLAN 10 root port.

```text
ping -t 192.168.10.3
```

| What changed when Gi0/1 went down? | Separate trunks | LACP EtherChannel |
| --- | --- | --- |
| SW2 root port | Gi0/1 → Gi0/2 | Po1 → Po1 |
| SW2 root path cost | 4 → 4 | 3 → 4 |
| Visible ping timeouts | 5 | 0 |
| How the path recovered | Gi0/2 took over after STP convergence | Gi0/2 remained bundled and Po1 kept forwarding |

The counts cover the visible lines in each screenshot. A continuous ping samples one path, so these observations cannot establish a full-run loss rate or how traffic was distributed between members.

## Test 1. Separate trunks

### Before the failure

| Stage | What I checked | Evidence |
| --- | --- | --- |
| Single link | SW1 was the root. SW2 reached it through Gi0/1 at cost 4. | [SW1](./STP_BASELINE_SW1.png) · [SW2](./STP_BASELINE_SW2.png) |
| Second link connected | SW1 forwarded on both links. SW2 kept Gi0/1 as `Root FWD` and placed Gi0/2 in `Altn BLK` for VLAN 10. | [SW1](./STP_REDUNDANCY_SW1.png) · [SW2](./STP_REDUNDANCY_SW2.png) |

### During the failure

SW2 selected Gi0/2 as the new root port. The screenshot caught it in `Root LRN`, the learning state. Five ping requests timed out before replies resumed.

![SALES-A shows five timeouts followed by replies. SW2 reports Gi0/1 down and Gi0/2 learning as the root port.](./STP_FAILOVER_CONVERGENCE.png)

### After restoration

[SW2 returned to Gi0/1 as its root port](./STP_RESTORED_SW2.png) and Gi0/2 went back to alternate blocking. I then [lowered SW1's base priority to 24576](./STP_ROOT_PRIMARY_SW1.png) and set SW2 to 28672. The [SW2 VLAN 10 output](./STP_ETHERCHANNEL_SW2.png) shows both resulting bridge priorities.

## Test 2. LACP EtherChannel

### Before the failure

Both [SW1](./LACP_ETHERCHANNEL_SW1.png) and [SW2](./LACP_ETHERCHANNEL_SW2.png) reported `Po1(SU)` with `Gi0/1(P)` and `Gi0/2(P)`. The logical interface was a Layer 2 channel in use, and both ports were bundled. [SW2 showed Po1 as the VLAN 10 root port](./STP_ETHERCHANNEL_SW2.png) with cost 3.

### During the failure

I [shut down Gi0/1 on SW1 and checked SW2](./LACP_FAILOVER_SW2.png). The [EtherChannel summary](./STP_LACP_FAILOVER_SW2.png) showed Gi0/1 down and Gi0/2 still bundled. Po1 stayed in `Root FWD` with cost 4. The Sales ping continued to receive replies.

![Sales ping replies beside SW2 showing Po1 forwarding at cost 4, Gi0/1 down and Gi0/2 bundled.](./LACP_FAILOVER_PING.png)

### After restoration

[Gi0/1 came back up and rejoined Po1](./LACP_RESTORED_SW2.png). Both ports showed `(P)` again and SW2 confirmed the configuration save with `[OK]`.

## Repeat either test

Use a copy of the lab at the appropriate [configuration stage](../Configurations/). For separate trunks, confirm that Gi0/1 is the forwarding path on SW2. For EtherChannel, confirm both ports are bundled. Wait for steady Sales ping replies before each test.

**1. Disable only Gi0/1 on SW1** to take the same physical link down in each test. Keep Gi0/2 connected.

```text
configure terminal
interface GigabitEthernet0/1
 shutdown
end
```

**2. Check SW2** while the ping runs. Repeat the STP command to see any state changes. Use the last command during the EtherChannel test.

```text
show spanning-tree vlan 10
show interfaces trunk
show etherchannel summary
```

**3. Restore Gi0/1 on SW1** and repeat the checks on SW2.

```text
configure terminal
interface GigabitEthernet0/1
 no shutdown
end
```

Stop the ping with `Ctrl+C` and record the sent, received and lost counts if you need totals for the entire run.

## Final checks to repeat

On each switch, verify that Po1 carries VLANs 10, 20 and 30 in the forwarding list and that both members show `(P)`. Then check each pair from Office A.

| Source | Destination | Test | Expected result |
| --- | --- | --- | --- |
| SALES-A | SALES-B | `ping 192.168.10.3` | Replies on VLAN 10 |
| IT-A | IT-B | `ping 192.168.10.67` | Replies on VLAN 20 |
| HR-A | HR-B | `ping 192.168.10.99` | Replies on VLAN 30 |

[Back to Lab 02](../)
