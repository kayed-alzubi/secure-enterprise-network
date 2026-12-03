# Day 3: HQ Core - EtherChannel, Inter-VLAN Routing, HSRP, DHCP

**Goal:** turn the Layer 2 design from Day 2 into a redundant Layer 3 core. Two core switches share the gateway role (HSRP), are linked by an LACP EtherChannel, and Core-SW1 hands out DHCP leases.

## 1. What was built

| Item | Design |
|------|--------|
| Core interconnect | `Po1` (LACP, `mode active`) = Et0/1 + Et0/3 on Core-SW1 and Et0/0 + Et0/3 on Core-SW2, dot1q trunk |
| Routing | `ip routing` on both cores, one SVI per VLAN (10, 20, 30, 40, 50, 99, 100) |
| First-hop redundancy | HSRP v2, group number = VLAN ID, virtual IP = `.1`, preempt on |
| Load balancing | Core-SW1 Active for VLANs 10, 30, 50, 99. Core-SW2 Active for VLANs 20, 40, 100 (priority 110 on the Active side) |
| DHCP | Pools for VLANs 10, 20, 30, 50 on Core-SW1. VLAN 40 and 100 are static |
| Native VLAN | Changed from 999 to 998 on all trunks to match the addressing plan. VLAN 999 stays the blackhole for unused ports |
| Unused ports | Shut down and placed in VLAN 999 on both core switches |

Example SVI (Core-SW1, VLAN 10):

```
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
```

Full configs: [configs/HQ](../configs/HQ/). Addressing: [01-ip-addressing-plan.md](01-ip-addressing-plan.md).

## 2. Test results

Screenshots are in [Screenshots/Day 3](../Screenshots/Day%203/).

| Test | Result |
|------|--------|
| DHCP | PC1, PC2, PC3 leased 10.10.10.11, 10.10.20.11, 10.10.30.11 |
| Inter-VLAN routing | PC1 reached VLAN 20, 30 and 40 hosts. `ttl=63` shows one routed hop. The first packet or two time out while ARP resolves |
| STP | Core-SW1 is Root for VLANs 10-100. Core-SW2 is Root for none. All ports forwarding, none blocking |
| HSRP failover | `shutdown` on Vlan10 of Core-SW1: Core-SW2 became Active for VLAN 10. Continuous ping PC1 -> PC2 lost **2 packets** (seq 121-122). After `no shutdown`, Core-SW1 preempted and took VLAN 10 back |
| EtherChannel | Po1 is `SU` with both members bundled (`P`). With Et0/1 shut down, Po1 stayed up on Et0/3 and Core-SW2 suspended Et0/0 (`s`) |

Failover evidence: `Core-SW1_hsrp-before`, `Core-SW1_hsrp-vlan10-shutdown`, `Core-SW2_hsrp-vlan10-active`, `Core-SW1_hsrp-restored`.

## 3. Known limitations

- **DHCP is a single point of failure.** It is hosted on Core-SW1 only. Hosts that already hold a lease keep working if Core-SW1 fails, but new hosts get no address. Planned: dedicated, redundant DHCP server in VLAN 40 with `ip helper-address` on each SVI.
- **EtherChannel member failure on IOU.** In the lab, shutting down one Po1 member made traffic PC1 -> PC2 stop for well over a minute even though LACP suspended the member on the peer and Po1 stayed `SU`. During the outage Core-SW1 could still reach Core-SW2 and PC2, but Core-SW2 had no MAC entry for PC1 in VLAN 10 and could not reach it. Traffic recovered once the link was restored. The cause is not confirmed. A likely candidate is IOU not handling a failed port-channel member the way real hardware does, so this result should be re-tested on IOSvL2 or real switches.
- `switchport nonegotiate` is not accepted by this IOU image, so DTP is not disabled with that command. Trunks are configured statically (`switchport mode trunk`).

## 4. Interview notes

- **Why split the Active role between the two cores?** Both cores forward traffic for some VLANs, so neither is idle, and a failure only moves half of the gateways.
- **Why `preempt`?** After a failed core recovers, it takes its Active role back, so the design returns to its intended state.
- **Why a non-default native VLAN?** It reduces VLAN hopping risk: untagged traffic never lands in a VLAN that carries real data. The attack itself is tested in Phase 7.
- **Why LACP and not PAgP?** LACP is the open standard (802.3ad), so it works between vendors.
- **What does the EtherChannel result tell you?** A passing "link is up" check is not proof that traffic still flows. The test should include real traffic, not just the status commands.
