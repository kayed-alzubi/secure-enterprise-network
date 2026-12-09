# secure-enterprise-network
A hypothetical company consists of a headquarters (HQ) and two branches, featuring several departments (Administration, Finance, IT, and Guest Services). It includes internal servers, a DMZ, and internet connectivity. Your task is to design, operate, secure, monitor, and automate this infrastructure.

## Documentation
- [IP Addressing Plan](docs/01-ip-addressing-plan.md)
- [Day 3: EtherChannel, HSRP, Inter-VLAN routing, DHCP](docs/02-day3-hq-routing-and-ha.md)
- [Day 4: ISP, branches, NAT, OSPF in HQ](docs/03-day4-wan-branches-ospf.md)
- [Day 5: eBGP with the ISP, prefix filtering, MD5](docs/04-day5-ebgp-isp.md)

### Configs
- [HQ](configs/HQ/) (HQ-R1, Core-SW1, Core-SW2, Access-SW1, Access-SW2)
- [Branch 1](configs/Branch1/) (BR1-R1, BR1-SW)
- [Branch 2](configs/Branch2/) (BR2-R1, BR2-SW)
- [ISP](configs/ISP/) (ISP-R)

### Screenshots
- [Day 2](Screenshots/Day%202/)
- [Day 3](Screenshots/Day%203/)
- [Day 4](Screenshots/Day%204/)
- [Day 5](Screenshots/Day%205/)

## Progress

- [x] Day 1: Planning, GitHub repository, IP addressing plan, initial topology
- [x] Day 2: HQ Layer 2 switching (VLANs, trunks, Rapid-PVST, management VLAN)
- [x] Day 3: EtherChannel, Inter-VLAN routing, HSRP, DHCP
- [x] Day 4: ISP, branches (Router-on-a-stick, DHCP), NAT/PAT, OSPF area 0 in HQ, default routing
- [x] Day 5: eBGP with the ISP (3 sites), strict prefix filtering, maximum-prefix, MD5 authentication, default route via BGP. Tested prefix hijack, wrong MD5 key and uplink failure

## Known Limitations

- Branches have no connectivity to HQ until IPsec VPN is deployed (Phase 2).
- DHCP is currently hosted on Core-SW1 (single point of failure). Planned migration to a dedicated redundant DHCP server.
- On IOU images, shutting down one EtherChannel member caused a prolonged traffic loss, although LACP suspended the port. To be re-tested on IOSvL2 or real hardware. Details in [Day 3](docs/02-day3-hq-routing-and-ha.md).
- `switchport nonegotiate` and `spanning-tree portfast edge` are not supported by the IOU image; trunks are configured statically and `spanning-tree portfast` is used on host ports.
- **NAT + CEF bug (lab only):** On the emulated Dynamips router image, CEF-switched NAT dropped translated ICMP packets (UDP was not affected). Fixed by disabling CEF on HQ-R1, BR1-R1 and BR2-R1 (`no ip cef`). On real hardware CEF should stay enabled. Details in [Day 4](docs/03-day4-wan-branches-ospf.md).
- HSRP does not yet track the core uplinks. After an uplink failure, traffic takes an extra hop through the other core (Core-SW1 -> Core-SW2 -> HQ-R1).
- OSPF adjacencies are not authenticated yet. Planned for the hardening phase.
- **Single ISP and single uplink per site.** An uplink failure cuts the site off the Internet. Planned: dual-homed BGP with a second ISP.
- **Slow BGP failure detection** (default hold time 180 s) when the far side of the link stays up. Planned: shorter timers or BFD. Details in [Day 5](docs/04-day5-ebgp-isp.md).
- Branch public blocks are /25, which most real providers would filter (minimum /24). Lab simplification.
- NAT still uses the ISP link address, not the company public block. Planned: NAT pool from 198.51.100.0/24.
