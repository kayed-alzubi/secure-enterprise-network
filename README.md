# secure-enterprise-network
A hypothetical company consists of a headquarters (HQ) and two branches, featuring several departments (Administration, Finance, IT, and Guest Services). It includes internal servers, a DMZ, and internet connectivity. Your task is to design, operate, secure, monitor, and automate this infrastructure.

## Documentation
- [IP Addressing Plan](docs/01-ip-addressing-plan.md)
- [HQ switch configs](configs/HQ/)
- [Day 3: EtherChannel, HSRP, Inter-VLAN routing, DHCP](docs/02-day3-hq-routing-and-ha.md)
- [Day 2 screenshots](Screenshots/Day%202/)
- [Day 3 screenshots](Screenshots/Day%203/)

## Progress

- [x] Day 1: Planning, GitHub repository, IP addressing plan, initial topology
- [x] Day 2: HQ Layer 2 switching (VLANs, trunks, Rapid-PVST, management VLAN)
- [x] Day 3: EtherChannel, Inter-VLAN routing, HSRP, DHCP

## Known Limitations

- DHCP is currently hosted on Core-SW1 (single point of failure). Planned migration to a dedicated redundant DHCP server.
- On IOU images, shutting down one EtherChannel member caused a prolonged traffic loss, although LACP suspended the port. To be re-tested on IOSvL2 or real hardware. Details in [Day 3](docs/02-day3-hq-routing-and-ha.md).
- `switchport nonegotiate` is not supported by the IOU image; trunks are configured statically.
