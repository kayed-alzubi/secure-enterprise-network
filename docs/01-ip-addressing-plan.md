# IP Addressing Plan 

**project:** Design, Implementation & Hardening of a Multi-Site Enterprise Network 
**Version:** 1.0

## 1. Purpose 
  
This document defines the IP addressing scheme for the whole network: sites,
VLANs, WAN links, and router loopbacks. Every later phase (routing, security,
monitoring, automation) is built on top of it.
## 2. Design Rules

- Each site gets its own '/16' block, and the **second octet identifies the site**.
- **VLAN ID = third octet**, so VLAN 20 is always 'x.x.20.0/24'.
- The default gateway of every VLAN is the **'.1'** address.
- Point-to-point WAN links use '/30'; router loopbacks use '/32' .
- Unused switch ports go into VLAN 999 and are shut down. 
- Trunk native VLAN is 998 (unused, carries no traffic).


## 3.Sites

| Site | Location | Block | Role |
|------|----------|-------|------|
| HQ | Main office | 10.10.0.0/16 | core site: all department, servers, DMZ |
| Branch 1 | Amman | 10.20.0.0/16 | Branch: staff and network management |
| Branch 2 | Irbid | 10.30.0.0/16 | Branch: staff and network management |

## 4. HQ VLANs 

| VLAN | Name | Network | Gateway | Purpose |
|------|------|---------|---------|---------|
| 10 | Management-staff | 10.10.10.0/24 | 10.10.10.1 | Management staff users | 
| 20 | Finance | 10.10.20.0/24 | 10.10.20.1 | Finance department (restricted access) |
| 30 | IT | 10.10.30.0/24 | 10.10.30.1 | IT team |
| 40 | Servers | 10.10.40.0/24 | 10.10.40.1 | Internal servers |
| 50 | Guest | 10.10.50.0/24 | 10.10.50.1 | Guests: internet only |
| 99 | Network-Mgmt | 10.10.99.0/24 | 10.10.99.1 | Management of network devices |
| 100 | DMZ | 10.10.100.0/24 | 10.10.100.1 | Servers exposed to the internet |
| 998 | Native | none | none | Trunk native VLAN (unused, carries no traffic) |
| 999 | Blackhole | none | none | Unused ports (shutdown) |

## 5. Branch VLANs
 
| Site | VLAN | Name | Network | Gateway |
|------|------|------|---------|---------|
| Branch 1 | 10 | Staff | 10.20.10.0/24 | 10.20.10.1 |
| Branch 1 | 20 | Finance | 10.20.20.0/24 | 10.20.20.1 |
| Branch 1 | 99 | Network-Mgmt | 10.20.99.0/24 | 10.20.99.1 |
| Branch 2 | 10 | Staff | 10.30.10.0/24 | 10.30.10.1 |
| Branch 2 | 20 | Finance | 10.30.20.0/24 | 10.30.20.1 |
| Branch 2 | 99 | Network-Mgmt | 10.30.99.0/24 | 10.30.99.1 |

## 6. WAN Links 

| Link | Network | Our router | ISP side |
|------|---------|------------|----------|
| HQ - ISP | 203.0.113.0/30 | 203.0.113.1 | 203.0.113.2 |
| Branch 1 - ISP | 203.0.113.4/30 | 203.0.113.5 | 203.0.113.6 |
| Branch 2 - ISP | 203.0.113.8/30 | 203.0.113.9 | 203.0.113.10 |

## 6.1 HQ Internal Links (Core ↔ HQ-R1)

| Link | Network | Core side | HQ-R1 side | Core interface |
|------|---------|-----------|------------|----------------|
| Core-SW1 - HQ-R1 | 10.10.0.0/30 | 10.10.0.1 | 10.10.0.2 | Ethernet1/0 |
| Core-SW2 - HQ-R1 | 10.10.0.4/30 | 10.10.0.5 | 10.10.0.6 | Ethernet1/0 |

`10.10.0.0/24` is reserved for HQ point-to-point links (no VLAN uses it).

## 6.2 Public Blocks and BGP (Day 5)

Simulated public blocks use the RFC 5737 documentation ranges. Each block is configured on `Loopback100` of the site router and announced to the ISP with eBGP.

| Site | Router | AS | Public block | Loopback100 |
|------|--------|----|--------------|-------------|
| ISP | ISP-R | 65000 | none | none |
| HQ | HQ-R1 | 65010 | 198.51.100.0/24 | 198.51.100.1/24 |
| Branch 1 | BR1-R1 | 65020 | 192.0.2.0/25 | 192.0.2.1/25 |
| Branch 2 | BR2-R1 | 65030 | 192.0.2.128/25 | 192.0.2.129/25 |

Private 10.x networks are never announced in BGP. Design details: [Day 5](04-day5-ebgp-isp.md).

## 7. Router Loopbacks

| Router | Loopback | Used for |
|--------|----------|----------|
| HQ-R1 | 10.255.0.1/32 | Router ID (OSPF/BGP) |
| BR1-R1 | 10.255.0.2/32 | Router ID (OSPF/BGP) |
| BR2-R1 | 10.255.0.3/32 | Router ID (OSPF/BGP) |
| Core-SW1 | 10.255.0.4/32 | Router ID (OSPF) |
| Core-SW2 | 10.255.0.5/32 | Router ID (OSPF) |
| ISP-R | 8.8.8.8/32 | Simulated Internet, BGP router ID (lab only) |


## HQ Switch Management Addresses (VLAN 99)

| Device | Interface | IP Address |
|--------|-----------|------------|
| Core-SW1 | Vlan99 | 10.10.99.11/24 |
| Access-SW1 | Vlan99 | 10.10.99.12/24 |
| Access-SW2 | Vlan99 | 10.10.99.13/24 |
| Core-SW2 | Vlan99 | 10.10.99.14/24 |


## Branch Switch Management Addresses (VLAN 99)

| Device | Interface | IP Address | Default Gateway |
|--------|-----------|------------|-----------------|
| BR1-SW | Vlan99 | 10.20.99.2/24 | 10.20.99.1 |
| BR2-SW | Vlan99 | 10.30.99.2/24 | 10.30.99.1 |

Branch DHCP runs on the branch router (VLANs 10 and 20, addresses .1-.10 excluded).

## HQ HSRP Gateways (HSRP v2, group number = VLAN ID)

| VLAN | Virtual IP (gateway) | Core-SW1 | Core-SW2 | Active router (priority 110) |
|------|----------------------|----------|----------|------------------------------|
| 10 | 10.10.10.1 | 10.10.10.2 | 10.10.10.3 | Core-SW1 |
| 20 | 10.10.20.1 | 10.10.20.2 | 10.10.20.3 | Core-SW2 |
| 30 | 10.10.30.1 | 10.10.30.2 | 10.10.30.3 | Core-SW1 |
| 40 | 10.10.40.1 | 10.10.40.2 | 10.10.40.3 | Core-SW2 |
| 50 | 10.10.50.1 | 10.10.50.2 | 10.10.50.3 | Core-SW1 |
| 99 | 10.10.99.1 | 10.10.99.11 | 10.10.99.14 | Core-SW1 |
| 100 | 10.10.100.1 | 10.10.100.2 | 10.10.100.3 | Core-SW2 |

Active roles are split between the two core switches (load balancing). Preempt is enabled everywhere.

## HQ DHCP

DHCP pools run on Core-SW1 for VLANs 10, 20, 30 and 50 (addresses .1-.10 excluded, DNS 8.8.8.8). VLAN 40 and VLAN 100 use static addresses. Example static host: PC4 (server) 10.10.40.10/24.
Planned: move DHCP to a dedicated server in VLAN 40 with `ip helper-address` on each SVI.

## 8. Notes

- 203.0.113.0/24 is a documentation range (TEST-NET-3), which is fine for a lab.
- Router names above are placeholders; rename them to match your GNS3 topology.
-  10.255.0.0/24 is reserved for loopbacks (/32 each). Allocated sequentially: .1-.3 routers, .4-.5 core switches.
- 10.10.0.0/24 is reserved for HQ point-to-point links (/30 each).
- ISP-R uses 8.8.8.8/32 on Loopback0 to simulate the Internet. Do not connect the lab to the real Internet with this address.
