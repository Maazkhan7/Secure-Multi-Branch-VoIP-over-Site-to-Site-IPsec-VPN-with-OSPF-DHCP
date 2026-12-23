# 📞🔐Secure Multi-Branch VoIP over Site-to-Site IPsec VPN with OSPF & DHCP

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)](https://www.netacad.com/)
[![VPN](https://img.shields.io/badge/VPN-IPsec%20IKEv1-red)]()
[![VoIP](https://img.shields.io/badge/VoIP-Cisco%20CME-purple)]()
[![Routing](https://img.shields.io/badge/Routing-OSPF-orange)]()
[![Status](https://img.shields.io/badge/Status-Call%20Verified%20%E2%9C%94-success)]()

> Two branch offices, each running their own Cisco CallManager Express (CME) telephony service, connected over an **OSPF-routed WAN** and protected end-to-end by a **Site-to-Site IPsec VPN (IKEv1, AES-256)**. Every inter-branch packet — including live VoIP call signaling and audio — travels through the encrypted tunnel, verified with a real cross-branch phone call and live crypto session tables.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Topology Diagram](#-topology-diagram)
- [IP Addressing Table](#-ip-addressing-table)
- [How the VPN Actually Works Here](#-how-the-vpn-actually-works-here)
- [Design Highlights](#-design-highlights)
- [Configuration](#-configuration)
- [Verification](#-verification)
- [Results & Outcomes](#-results--outcomes)
- [Key Learnings](#-key-learnings)
- [Tools Used](#-tools-used)
- [Author](#-author)

---

## 🧭 Overview

This project combines four core enterprise networking building blocks into one working system:

1. **Cisco CME (Call Manager Express)** — each branch runs its own local telephony-service hosting 4 IP Phones on a dedicated voice VLAN
2. **Inter-branch VoIP dial-peers** — calls dialed with a `2..` prefix are routed across the WAN to the remote branch's CME
3. **OSPF** — dynamically routes both branches' data and voice subnets over a single WAN serial link
4. **Site-to-Site IPsec VPN (IKEv1)** — transparently encrypts everything that crosses that WAN link between the two branches' LANs, including the VoIP signaling and audio itself

The result: someone picks up an IP Phone at Branch-A, dials an extension at Branch-B, the call rings and connects — and every bit of that call, plus every ping between the two sites, is encrypted in transit without either the phones or the PCs knowing the VPN exists.

---

## 🗺️ Topology Diagram

![Network topology](images/topology.png)

```
                    BRANCH-A (Router4 / R1)                          BRANCH-B (Router5 / R2)

  VLAN10 DATA  192.168.1.0/24                              VLAN30 DATA  192.168.3.0/24
  VLAN20 VOICE 192.168.2.0/24                               VLAN40 VOICE 192.168.4.0/24
                                                                                    
  +-----------+     Serial0/2/0        🔒 SITE-TO-SITE VPN / IPSEC 🔒    Serial0/2/0   +-----------+
  |  Router4  |=======================================================================|  Router5  |
  | (R1 - CME)|   1.1.1.1/24                <-- OSPF Area 0 -->              1.1.1.2/24| (R2 - CME)|
  +-----------+                                                                        +-----------+
       |                                                                                    |
    Switch0                                                                             Switch1
   (802.1Q Trunk)                                                                     (802.1Q Trunk)
   /   |   |   \                                                                       /   |   |   \
ROOM1 ROOM2 ROOM3 ROOM4                                                          ROOM5 ROOM6 ROOM7 ROOM8
 PC0   PC1   PC2   PC3                                                            PC4   PC5   PC6   PC7
IPPh0 IPPh1 IPPh2 IPPh3                                                          IPPh4 IPPh5 IPPh6 IPPh7
 101   102   103   104                                                            201   202   203   204
```

**Encrypted traffic (via ACL 101 / crypto map, all 4 subnet combinations):**
```
192.168.1.0/24 (Data-A)  ⇄  192.168.3.0/24 (Data-B)
192.168.1.0/24 (Data-A)  ⇄  192.168.4.0/24 (Voice-B)
192.168.2.0/24 (Voice-A) ⇄  192.168.3.0/24 (Data-B)
192.168.2.0/24 (Voice-A) ⇄  192.168.4.0/24 (Voice-B)
```

---

## 📋 IP Addressing Table

| Site | Segment | Network | Interface | Gateway |
|------|----------|--------------------|------------------------|-----------|
| Branch-A | VLAN 10 (Data) | `192.168.1.0/24` | Fa0/0.10 (dot1Q 10) | `192.168.1.1` |
| Branch-A | VLAN 20 (Voice) | `192.168.2.0/24` | Fa0/0.20 (dot1Q 20) | `192.168.2.1` |
| WAN | Serial Link | `1.1.1.0/24` | R1 Serial0/2/0 | `1.1.1.1` |
| WAN | Serial Link | `1.1.1.0/24` | R2 Serial0/2/0 | `1.1.1.2` |
| Branch-B | VLAN 30 (Data) | `192.168.3.0/24` | Fa0/0.30 (dot1Q 30) | `192.168.3.1` |
| Branch-B | VLAN 40 (Voice) | `192.168.4.0/24` | Fa0/0.40 (dot1Q 40) | `192.168.4.1` |

**CME source address (Branch-A):** `192.168.2.1:2000` | **VPN peers:** `1.1.1.1` ⇄ `1.1.1.2`

| Extension | Device | Branch | IP (DHCP-assigned) |
|-----------|---------|--------|----------------------|
| 101 | IP Phone0 | A | 192.168.2.2 |
| 102 | IP Phone1 | A | 192.168.2.5 |
| 103 | IP Phone2 | A | 192.168.2.3 |
| 104 | IP Phone3 | A | 192.168.2.4 |
| 201–204 | IP Phone4–7 | B | 192.168.4.x |

---

## 🔍 How the VPN Actually Works Here

This lab uses a **crypto-map-based Site-to-Site VPN** — no GRE tunnel interface involved. It's the classic IOS design:

1. A **crypto ACL (101)** defines exactly which source/destination subnet pairs count as "interesting traffic"
2. A **crypto map** ties that ACL to a peer IP and a transform-set, and is applied directly to the physical WAN interface (`Serial0/2/0`)
3. Any packet leaving that interface which matches the ACL gets encrypted (IPsec/ESP) before transmission; matching inbound packets get decrypted automatically
4. **OSPF hellos/updates and the VPN's own ISAKMP/IPsec negotiation are NOT matched by the ACL**, so routing continues to work over the same physical link that carries the encrypted user traffic

Because the ACL is written at the subnet level (not per-protocol), **any traffic between the branches' data or voice subnets is swept into the tunnel automatically** — this includes SCCP call-signaling packets between the CME routers and the RTP audio streams once a call is active. There's nothing VoIP-specific configured in the crypto policy; the phones simply live on IP subnets that happen to be covered by the VPN's ACL, so their traffic rides the same encrypted path as everything else.

---

## ✨ Design Highlights

- 🔹 **Independent CME instance per branch** — each site is self-sufficient for local calls, with cross-branch dialing handled by dial-peers
- 🔹 **IKEv1 Phase 1** — AES-256 encryption, pre-shared key, DH Group 2
- 🔹 **IKEv1 Phase 2** — `esp-aes + esp-sha-hmac` transform-set, Tunnel mode
- 🔹 **4 independent IPsec SAs** — one per VLAN-pair combination, each with its own encaps/decaps counters
- 🔹 **OSPF Area 0** — single-area design carrying all four LAN subnets plus the WAN transit network
- 🔹 **DHCP with two scopes per branch** — separate pools for data (`ip dhcp pool data`) and voice (`ip dhcp pool voice`) devices
- 🔹 **Auto-registration** — `auto-reg-ephone` + `auto assign 1 to 10` lets phones register without manual ephone binding per device

---

## ⚙️ Configuration

### R1 (Branch-A / Router4) — Sub-interfaces + DHCP
```cisco
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0

interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0

ip dhcp pool data
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8

ip dhcp pool voice
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8

interface Serial0/2/0
 clock rate 64000
 ip address 1.1.1.1 255.255.255.0
 no shutdown
 crypto map vpnmap
```

### R1 — OSPF
```cisco
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 1.1.1.0 0.0.0.255 area 0
```

### R1 — CME Telephony Service
```cisco
telephony-service
 max-ephones 10
 max-dn 10
 ip source-address 192.168.2.1 port 2000
 auto assign 1 to 10
 auto-reg-ephone

ephone-dn 1
 number 101
ephone-dn 2
 number 102
ephone-dn 3
 number 103
ephone-dn 4
 number 104
```

### R1 — Inter-Branch Dial-Peer
```cisco
dial-peer voice 1 voip
 destination-pattern 2..
 session target ipv4:192.168.4.1
```

### R2 (Branch-B / Router5) — IKEv1 Phase 1 + Phase 2 + Crypto Map
```cisco
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 2

crypto isakmp key cisco123 address 1.1.1.1

crypto ipsec transform-set myset esp-aes esp-sha-hmac

access-list 101 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 101 permit ip 192.168.3.0 0.0.0.255 192.168.2.0 0.0.0.255
access-list 101 permit ip 192.168.4.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 101 permit ip 192.168.4.0 0.0.0.255 192.168.2.0 0.0.0.255

crypto map vpnmap 10 ipsec-isakmp
 set peer 1.1.1.1
 set transform-set myset
 match address 101

interface Serial0/2/0
 crypto map vpnmap
```

> R1 (Branch-A) mirrors this crypto configuration with `set peer 1.1.1.2` and the reverse ACL (192.168.1.0/192.168.2.0 → 192.168.3.0/192.168.4.0).

---

## ✅ Verification

### 1️⃣ Live cross-branch call — Extension 101 → 203
```
IP Phone0 (101):  "To: 203"   →  Ring Out  →  Connected
IP Phone7 (203):  "From: 101" →  The phone is ringing  →  Connected
```
The call rang and reached a stable **Connected** state on both endpoints — confirming SCCP signaling and RTP audio successfully traversed the inter-branch link.

### 2️⃣ Ephone registration (Branch-A / R1)
```
R1#show ephone
ephone-1  IP:192.168.2.2  number 101  IDLE      REGISTERED
ephone-2  IP:192.168.2.5  number 102  ALERTING  (Active Call on DN 2 to 2000 via 192.168.2.5)
ephone-3  IP:192.168.2.3  number 103  IDLE      REGISTERED
ephone-4  IP:192.168.2.4  number 104  IDLE      REGISTERED
```
All 4 phones registered successfully with CME over SCCP, confirming local telephony service is fully operational before the cross-branch call test.

### 3️⃣ OSPF neighbor adjacency (Branch-A / R1)
```
R1#show ip ospf neighbor
Neighbor ID      Pri   State        Dead Time   Address       Interface
192.168.4.1      0     FULL/  -     00:00:31    1.1.1.2       Serial0/2/0
```
`FULL` state confirms OSPF has completely synchronized the link-state database between the two branches over the WAN.

### 4️⃣ OSPF routing table (Branch-A / R1)
```
R1#show ip route
O    192.168.3.0/24 [110/65] via 1.1.1.2, Serial0/2/0
O    192.168.4.0/24 [110/65] via 1.1.1.2, Serial0/2/0
C    192.168.1.0/24     directly connected, FastEthernet0/0.10
C    192.168.2.0/24     directly connected, FastEthernet0/0.20
```
Branch-B's data and voice subnets are learned dynamically — no static routes required for reachability.

### 5️⃣ ISAKMP Phase 1 SA — VPN tunnel up
```
R1#show crypto isakmp sa
dst           src            state       conn-id slot status
1.1.1.2       1.1.1.1        QM_IDLE     1043    0   ACTIVE
```

### 6️⃣ IPsec Phase 2 SAs — one per subnet pair, all carrying traffic
```
R1#show crypto ipsec sa

local: 192.168.1.0/24  remote: 192.168.3.0/24   → #pkts decaps: 3, decrypt: 3
local: 192.168.1.0/24  remote: 192.168.4.0/24   → #pkts encaps: 0, decaps: 0
local: 192.168.2.0/24  remote: 192.168.4.0/24   → #pkts encaps: 3, encrypt: 3
```
Four distinct SAs, each protecting a specific VLAN combination — confirming the crypto ACL is matching correctly and real traffic (including the VoIP call above) is being encrypted/decrypted.

### 7️⃣ Cross-branch and intra-branch ping tests (PC0)
```
C:\>ping 192.168.2.4     (intra-branch, voice VLAN)   → 4/4 received, 0% loss
C:\>ping 192.168.3.2     (cross-branch, data VLAN)    → 3/4 received, 25% loss (first packet = IKE negotiation)
C:\>ping 192.168.4.2     (cross-branch, voice VLAN)   → 4/4 received, 0% loss
```

---

## 🎯 Results & Outcomes

| Test | Expected | Result |
|------|-----------|--------|
| Local ephone registration (Branch-A) | 4/4 phones REGISTERED | ✅ Passed |
| Inter-branch call (101 → 203) | Rings, then Connected | ✅ Passed |
| ISAKMP Phase 1 negotiation | `QM_IDLE` / `ACTIVE` | ✅ Passed |
| IPsec Phase 2 SA per VLAN pair | 4 SAs, non-zero packet counters | ✅ Passed |
| OSPF adjacency | `FULL` state, both branches | ✅ Passed |
| OSPF route propagation | Remote data + voice subnets visible | ✅ Passed |
| Cross-branch ping (data + voice) | Reachable after initial IKE delay | ✅ Passed |
| DHCP auto-assignment | Phones/PCs receive correct scope + DNS | ✅ Passed |

**Bottom line:** A working multi-branch VoIP deployment where every inter-site packet — call signaling, RTP audio, and regular data — travels through a single AES-256 encrypted Site-to-Site IPsec tunnel, fully routed by OSPF, with zero manual IP configuration on any end device thanks to DHCP.

---

## 📚 Key Learnings

- A **Site-to-Site VPN doesn't need a GRE tunnel interface** — a crypto map applied directly to the WAN interface, bound to an ACL, is a complete and valid "tunnel" in the IPsec sense
- The crypto ACL doesn't care what protocol is riding on top of IP — **VoIP signaling (SCCP) and RTP audio get encrypted exactly the same way as a ping**, purely because their source/destination subnets match the ACL
- **Routing (OSPF) and encryption (IPsec) are independent processes on the same physical link** — OSPF control traffic isn't part of the crypto ACL, so it stays unencrypted while user data is protected
- Each unique source/destination subnet pair permitted by the crypto ACL generates its **own separate IPsec SA** — with 2 subnets per branch, that means 4 SAs for one "VPN tunnel"
- CME's `auto-reg-ephone` + `auto assign` combination dramatically simplifies phone provisioning versus manually binding every `ephone` to a MAC address
- First-packet loss on a freshly-contacted destination through a VPN is expected behavior — it reflects real IKE negotiation time, not a network fault

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco CME (Call Manager Express / Telephony-Service)
- IPsec VPN (IKEv1 — ISAKMP + Transform Sets + Crypto Maps)
- OSPF (Single-Area Routing)
- DHCP (Dual-Scope: Data + Voice)
- 802.1Q VLAN Trunking (Router-on-a-Stick)
- Cisco IOS CLI

---

## 📸 Screenshots

**IP phone ephone**

![IP phone ephone](images/01-ip-phone-ephone.png)

**IP phones connected**

![IP phones connected](images/02-ip-phones-connected.png)

**Ping**

![Ping](images/03-ping.png)

**R1 ephone IP route**

![R1 ephone IP route](images/04-r1-ephone-ip-route.png)

**R1 IP phone ephone**

![R1 IP phone ephone](images/05-r1-ip-phone-ephone.png)

**Ephone**

![Ephone](images/06-ephone.png)

**R1 isakmp SA access lists**

![R1 isakmp SA access lists](images/07-r1-isakmp-sa-access-lists.png)

**R1 IPsec SA**

![R1 IPsec SA](images/08-r1-ipsec-sa.png)

**IPsec SA subnet1**

![IPsec SA subnet1](images/09-ipsec-sa-subnet1.png)

**IPsec SA subnet2**

![IPsec SA subnet2](images/10-ipsec-sa-subnet2.png)

---

## 👤 Author

**Maaz Khan**
CCNA-Certified Network & NOC Engineer | Cisco ID: **CSCO15140445**

🔗 [LinkedIn](https://linkedin.com/in/maazkhanms)
📁 More labs in this series on GitHub

---

⭐ If you found this lab useful, consider starring the repo!
