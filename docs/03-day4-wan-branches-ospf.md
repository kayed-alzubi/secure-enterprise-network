# Day 4: ISP, Branches, WAN, NAT and OSPF in HQ
 
**Goal:** connect HQ and both branches to a simulated ISP, give every site Internet access through NAT/PAT, and run OSPF inside HQ so the core switches learn the default route from the edge router. Branch-to-HQ connectivity is not in scope yet; it comes with IPsec VPN in a later phase.
 
## 1. What was built
 
| Item | Design |
|------|--------|
| ISP | `ISP-R` with three /30 links to HQ-R1, BR1-R1 and BR2-R1. `Loopback0 8.8.8.8/32` simulates the Internet. No routing protocol yet (BGP planned) |
| HQ edge | `HQ-R1`: static default route to the ISP (`203.0.113.2`), PAT on Fa1/0 for `10.0.0.0/8`, OSPF area 0 with `default-information originate` |
| HQ core uplinks | `Ethernet1/0` on each core converted to a routed port (`no switchport`): Core-SW1 `10.10.0.1/30`, Core-SW2 `10.10.0.5/30` |
| OSPF (HQ only) | Process 1, area 0, `passive-interface default`. Active on the core uplinks and on `Vlan99` between the two cores. All user VLAN SVIs are passive |
| Router IDs | Loopback0 on every routed device: HQ-R1 `10.255.0.1`, BR1-R1 `.2`, BR2-R1 `.3`, Core-SW1 `.4`, Core-SW2 `.5` |
| Branches | Router-on-a-stick: one trunk to the branch switch, subinterfaces for VLANs 10, 20, 99. Static default route to the ISP, PAT, DHCP on the router for VLANs 10 and 20 |
| Branch switches | VLANs 10, 20, 99, native 998, blackhole 999. PortFast + BPDU Guard on host ports. Management on `Vlan99` (`.2`), `no ip routing` |
 
Why OSPF only in HQ: each branch has a single router, so it has no OSPF neighbor yet. OSPF will be extended to the branches over the VPN tunnels.
 
Example (HQ-R1 OSPF):
 
```
router ospf 1
 router-id 10.255.0.1
 passive-interface default
 no passive-interface FastEthernet0/0
 no passive-interface FastEthernet0/1
 network 10.10.0.0 0.0.0.3 area 0
 network 10.10.0.4 0.0.0.3 area 0
 network 10.255.0.1 0.0.0.0 area 0
 default-information originate
```
 
Full configs: [configs/HQ](../configs/HQ/), [configs/Branch1](../configs/Branch1/), [configs/Branch2](../configs/Branch2/), [configs/ISP](../configs/ISP/). Addressing: [01-ip-addressing-plan.md](01-ip-addressing-plan.md).
 
## 2. Test results
 
Screenshots are in [Screenshots/Day 4](../Screenshots/Day%204/).
 
| Test | Result |
|------|--------|
| OSPF adjacencies | HQ-R1 has two `FULL` neighbors (10.255.0.4 on Fa0/0, 10.255.0.5 on Fa0/1) |
| Default route | Both cores learn `O*E2 0.0.0.0/0` from HQ-R1 |
| ECMP | HQ-R1 has two equal-cost paths (`110/11`) to every HQ VLAN, one through each core |
| HQ Internet access | PC3 (VLAN 30) pings 8.8.8.8 (`ttl=253`). `show ip nat translations` on HQ-R1 shows `10.10.30.11 -> 203.0.113.1` |
| Branch DHCP | PC5 `10.20.10.11`, PC6 `10.20.20.11`, PC7 `10.30.10.11`, PC8 `10.30.20.11` |
| Branch Internet access | All four branch PCs ping 8.8.8.8 through PAT (`203.0.113.5` and `203.0.113.9`) |
| Branch -> HQ | Fails as expected. The ISP answers `Destination host unreachable` because it has no route to `10.x`. Baseline for the VPN phase |
| OSPF failover | Continuous ping PC3 -> 8.8.8.8, then `shutdown` on Core-SW1 Et1/0: **3 packets lost**, traffic recovered through Core-SW2 |
 
Key evidence: `10_HQ-R1_ospf-neighbors-ECMP`, `12b_HQ-R1_nat-translations`, `16_BR1_PC5_dhcp_ping_HQ-fail-before-VPN`, `26b_failover_PC3_success`.
 
## 3. Problems found and fixed
 
### 3.1 HQ hosts could not ping the Internet (NAT + CEF)
 
- **Symptom:** PC3 ping to 8.8.8.8 timed out, but `trace 8.8.8.8` (UDP) reached the ISP.
- **Isolation:** `debug ip nat` on HQ-R1 showed the ICMP packets translated (`NAT*`, CEF path) but no return traffic. `debug ip icmp` and `show ip traffic` on ISP-R showed the packets never arrived (no checksum errors either).
- **Cause:** a bug in the emulated Dynamips router image. CEF-switched NAT drops translated ICMP. UDP was not affected.
- **Fix:** `no ip cef` on HQ-R1, BR1-R1 and BR2-R1. On real hardware CEF should stay enabled.
 
Evidence: `11a` to `11f`.
 
### 3.2 OSPF failover did not work (design gap)
 
- **Symptom:** after `shutdown` on Core-SW1 Et1/0, PC3 lost Internet access permanently. Core-SW1 replied `Destination host unreachable`.
- **Cause:** Core-SW1 lost its only OSPF neighbor and its default route (`% Network not in table`), but it stayed HSRP Active for VLAN 30. The two cores had no OSPF adjacency with each other because every SVI was passive, so Core-SW1 did not know about the path through Core-SW2.
- **Fix:** `no passive-interface Vlan99` on both cores. They now form an adjacency over the management VLAN (no user hosts there), and Core-SW1 learns the default route via Core-SW2 (`10.10.99.14`) when its uplink fails.
 
Evidence: `24a`, `24b` (before), `25a`, `25b` (fix), `26a`, `26b` (successful failover).
 
## 4. Known limitations
 
- **No branch-to-HQ connectivity** until IPsec VPN is deployed.
- **CEF disabled on the routers** because of the Dynamips NAT bug (see 3.1). Lab only.
- **NAT translates all traffic**, including traffic to other `10.x` sites. A NAT exemption will be required for the VPN.
- **HSRP does not track the uplink.** After an uplink failure, traffic takes an extra hop (Core-SW1 -> Core-SW2 -> HQ-R1). Planned: HSRP object tracking on Et1/0.
- **No OSPF authentication** on the Vlan99 adjacency. Planned for the hardening phase.
- `spanning-tree portfast edge` and `switchport nonegotiate` are not accepted by the IOU image. `spanning-tree portfast` is used instead, and trunks are static.
- The ISP uses `8.8.8.8` to simulate the Internet. The lab must not be bridged to the real Internet with this address.
 
## 5. Interview notes
 
- **Why NAT/PAT?** `10.0.0.0/8` is private (RFC 1918) and not routed on the Internet. PAT maps every inside host to one public address, using port numbers to tell sessions apart.
- **Why not run OSPF with the ISP?** OSPF is an IGP for one organisation. Between organisations you use static routing or BGP. Running OSPF on the ISP link would also leak internal routes and accept routes from outside.
- **Why advertise the loopbacks?** A loopback never goes down, so it is a stable Router ID and a stable management address reachable over any working path.
- **Why `passive-interface default`?** No OSPF hellos are sent to user VLANs, so a host cannot form an adjacency or inject routes. Adjacencies are enabled only where they are needed.
- **What did the failover test teach you?** OSPF and HSRP were each correct on their own, but together they left a gap. Only a real traffic test with a link failure showed it.
- **How did you isolate the NAT problem?** Traceroute, then a step-by-step ping, then `debug ip nat` on the edge and `debug ip icmp` on the ISP to see exactly where packets stopped, then one change at a time (`no ip cef`) to confirm the cause.
 
