# Day 5: eBGP with the ISP

**Goal:** replace the static default routes with eBGP between every site and the ISP. Each site announces its own public block, the ISP sends back a default route only, and every session is protected with prefix filtering, a maximum-prefix limit and TCP MD5 authentication.

## 1. Design

| Router | AS | BGP router ID | Public block | Loopback100 | Link to ISP |
|--------|----|---------------|--------------|-------------|-------------|
| ISP-R | 65000 | 8.8.8.8 | none | none | - |
| HQ-R1 | 65010 | 10.255.0.1 | 198.51.100.0/24 | 198.51.100.1/24 | 203.0.113.1 <-> .2 |
| BR1-R1 | 65020 | 10.255.0.2 | 192.0.2.0/25 | 192.0.2.1/25 | 203.0.113.5 <-> .6 |
| BR2-R1 | 65030 | 10.255.0.3 | 192.0.2.128/25 | 192.0.2.129/25 | 203.0.113.9 <-> .10 |

Design rules:

- **Private AS numbers** (64512-65534), because this is a lab.
- **Public blocks from RFC 5737** (TEST-NET-1/2/3), so no real Internet address is used. The block sits on `Loopback100` so that the route exists in the RIB, which the BGP `network` command requires, and never goes down.
- **10.x networks never enter BGP.** They are RFC 1918 and stay inside the company.
- **The ISP sends a default route only**, and each customer accepts a default route only.
- **The ISP accepts from each customer its own block only** (strict inbound prefix filtering). This blocks prefix hijacking and route leaks.
- **Filtering on both sides:** each site also filters what it sends (`*-OUT`) and what it accepts (`DEFAULT-IN`).
- **`maximum-prefix 5`** on every session, and **TCP MD5** with a different key per customer.
- **Router IDs are set manually.** Without them, IOS would pick the highest loopback address, and `198.51.100.1` on Loopback100 would replace `10.255.0.1`.
- `no synchronization` and `no auto-summary` are set because IOS 12.4 still enables both by default.

## 2. Configuration summary

ISP-R (one block per customer):

```
ip prefix-list CUST-HQ  seq 5 permit 198.51.100.0/24
ip prefix-list CUST-BR1 seq 5 permit 192.0.2.0/25
ip prefix-list CUST-BR2 seq 5 permit 192.0.2.128/25
!
router bgp 65000
 bgp router-id 8.8.8.8
 neighbor 203.0.113.1 remote-as 65010
 neighbor 203.0.113.1 password <REMOVED>
 neighbor 203.0.113.1 prefix-list CUST-HQ in
 neighbor 203.0.113.1 maximum-prefix 5
 neighbor 203.0.113.1 default-originate
```

HQ-R1 (branches use the same pattern):

```
ip prefix-list HQ-OUT     seq 5 permit 198.51.100.0/24
ip prefix-list DEFAULT-IN seq 5 permit 0.0.0.0/0
!
router bgp 65010
 bgp router-id 10.255.0.1
 network 198.51.100.0 mask 255.255.255.0
 neighbor 203.0.113.2 remote-as 65000
 neighbor 203.0.113.2 password <REMOVED>
 neighbor 203.0.113.2 prefix-list HQ-OUT out
 neighbor 203.0.113.2 prefix-list DEFAULT-IN in
 neighbor 203.0.113.2 maximum-prefix 5
!
no ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

The static default routes were removed only after each site had received the BGP default. A static route has AD 1 and eBGP has AD 20, so while the static route existed the BGP default showed as `r` (RIB-failure). After removal it is installed as `B* 0.0.0.0/0 [20/0]`.

On HQ-R1, `default-information originate` keeps working with the BGP default, so both core switches still learn `O*E2 0.0.0.0/0`.

Full configs: [HQ-R1](../configs/HQ/HQ-R1.txt), [BR1-R1](../configs/Branch1/BR1-R1.txt), [BR2-R1](../configs/Branch2/BR2-R1.txt), [ISP-R](../configs/ISP/ISP-R.txt). MD5 keys are removed from the published configs (`<REMOVED>`), as with the other secrets in this repository. Each customer uses a different key.

## 3. Build results

Screenshots are in [Screenshots/Day 5](../Screenshots/Day%205/). The file `00_index.txt` describes each one.

| Check | Result | Evidence |
|-------|--------|----------|
| Public blocks before BGP | ISP-R cannot ping 198.51.100.1, 192.0.2.1 or 192.0.2.129 (0/5) | `04` |
| Sessions | 3 eBGP sessions Established, each customer sends exactly 1 prefix | `12` |
| ISP routing table | `B 198.51.100.0/24`, `B 192.0.2.0/25`, `B 192.0.2.128/25` | `12` |
| Public blocks after BGP | ISP-R pings all three blocks (5/5) | `11`, `12` |
| Default route | `B* 0.0.0.0/0 [20/0]` on all three sites after removing the static route | `13`-`15` |
| Internet access | PC1 (HQ), PC5 (BR1) and PC7 (BR2) reach 8.8.8.8 through BGP | `16a`-`16c` |

## 4. Security and failure tests

### 4.1 Prefix hijack: BR1 announces the HQ block

BR1-R1 created `Loopback200 198.51.100.1/24` and added `network 198.51.100.0 mask 255.255.255.0`.

| Layer | Test | Result | Evidence |
|-------|------|--------|----------|
| BR1 table | Is the hijacked route in BR1's BGP table? | Yes, `*> 198.51.100.0` | `17` |
| Layer 1: customer outbound filter | `show ip bgp neighbors 203.0.113.6 advertised-routes` | Only `192.0.2.0/25` is sent (1 prefix). `BR1-OUT` blocks the hijack | `18` |
| Layer 2: ISP inbound filter | `BR1-OUT` opened on purpose (`seq 10`), `clear ip bgp 203.0.113.6 soft out`. BR1 now sends 2 prefixes | ISP still shows `PfxRcd 1` from BR1. `show ip bgp 198.51.100.0` has 1 path, from AS 65010 only | `19a`, `19b` |

The test was then removed (prefix-list line, `network` statement and Loopback200) and the config saved (`20`).

**Conclusion:** each filter stops the hijack on its own. Without the ISP filter, the ISP would have two paths to the HQ block, and part of the HQ traffic could be sent to BR1.

### 4.2 MD5 authentication

The key on BR2-R1 was changed to a wrong value and the session was reset.

| Phase | Result | Evidence |
|-------|--------|----------|
| Wrong key | Session stuck in `Active`. BR2 logs `%TCP-6-BADAUTH: Invalid MD5 digest`. The BGP default disappears, so BR2 loses Internet access | `21` |
| Key restored | Session comes back on its own after about one minute, default route restored | `23` |

Two different messages were seen during the day:

- `No MD5 digest` (Day 5, step 2): the other side had no password configured yet.
- `Invalid MD5 digest` (this test): the other side had a password, but a different one.

### 4.3 HQ uplink failure

`shutdown` on HQ-R1 Fa1/0.

| Device | Result | Evidence |
|--------|--------|----------|
| HQ-R1 | Session `Idle`, `% Network not in table` for 0.0.0.0 | `25a` |
| Core-SW1 | `O*E2` default removed, `Gateway of last resort is not set` | `25b` |
| PC1 | Immediate `Destination host unreachable` from 10.10.10.2 (Core-SW1) | `25c` |
| ISP-R | Session dropped with `hold time expired`, HQ block removed | `25d` |
| PC5 (BR1) | Internet still works | `25e` |

After `no shutdown`, the session, the core default route, the ISP routes and PC1 Internet access all came back (`26a`-`26d`).

## 5. Problems found

### 5.1 Loopback100 lost after a lab restart

- **Symptom:** after reopening the lab, Loopback100 was missing on all three site routers.
- **Cause:** the configuration had not been saved before closing GNS3.
- **Fix:** Loopback100 recreated, then `copy running-config startup-config`. From then on, every change was saved before moving to the next step.

### 5.2 BADAUTH messages after restoring the MD5 key

- **Symptom:** after the correct key was restored and the session was up again, `%TCP-6-BADAUTH` messages kept appearing every ~10 seconds on both BR2-R1 and ISP-R. All of them used the same old source port (23844).
- **Analysis:** the working session used a different port (BR2 44487 -> ISP 179). `show tcp brief` on both routers showed only the established sessions, with no stuck connection. The messages belonged to the old connection attempt made while the key was wrong.
- **Result:** the messages stopped on their own after about seven minutes. The working session was never affected.
- **Lesson:** a BADAUTH message does not always mean that the current session is broken. Compare the port numbers with `show tcp brief` before changing anything. `show tcp brief all` or a hard reset of the session are the next steps if this happens again.

### 5.3 Slow failure detection on the ISP side

- **Symptom:** HQ-R1 detected the uplink failure immediately, but ISP-R kept the session and the HQ route until the hold timer expired (`hold time expired`, about 3 minutes).
- **Cause:** shutting down one side of an emulated link does not bring the other side down, so ISP-R had to wait for the BGP hold time (180 s by default).
- **Impact:** during that time, Internet traffic to 198.51.100.0/24 was sent to a dead link (temporary black hole).
- **Possible fixes:** shorter BGP timers (for example `neighbor ... timers 10 30`) or BFD.

## 6. Known limitations

- **Single ISP and single uplink per site.** An uplink failure cuts the whole site off the Internet. Planned improvement: a second ISP with local preference (dual-homed BGP).
- **Slow failure detection** with default BGP timers when the link stays up on the far side (see 5.3).
- **Branch blocks are /25.** Most providers do not accept IPv4 prefixes longer than /24, so in a real network each branch would need its own /24 or would reach the Internet through HQ.
- **NAT still uses the link address** (`203.0.113.x`), not the public block. Planned improvement: a NAT pool from 198.51.100.0/24 for users, and static addresses from the block for the DMZ servers (Day 8).
- **The BGP session is now the only default route.** If the session is down, the site has no Internet access.

## 7. Interview notes

- **Why BGP and not a static route to the ISP?** With BGP the ISP learns which public block belongs to the customer, so return traffic from the Internet can reach it. The default route also disappears when the session fails, instead of staying in the table.
- **Why must the network exist in the RIB?** The BGP `network` command only announces a prefix that is already in the routing table with exactly the same mask.
- **Why filter on both sides?** The customer filter protects the company from its own mistakes (for example leaking 10.x). The ISP filter protects the Internet from a wrong or compromised customer.
- **What does `r` mean in `show ip bgp`?** RIB-failure: the route is valid in BGP but another source with a lower AD is installed. Here the static default (AD 1) won over eBGP (AD 20).
- **What does MD5 protect against?** Forged TCP segments, for example a spoofed RST that would tear down the session. Packets without the correct signature are dropped before they reach BGP.
- **What did the link failure test show?** The site and the ISP did not detect the failure at the same time. Measuring detection time is as important as checking that failover happens.
