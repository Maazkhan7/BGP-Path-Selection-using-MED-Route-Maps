<div align="center">

# 🌐 BGP Path Selection using MED & Route-Maps
### Per-Prefix Inbound Traffic Engineering between AS 10 and AS 20

![BGP](https://img.shields.io/badge/Protocol-BGP-blue?style=for-the-badge&logo=cisco&logoColor=white)
![Attribute](https://img.shields.io/badge/Attribute-MED%20(Metric)-orange?style=for-the-badge)
![Route-Map](https://img.shields.io/badge/Policy-Route--Map%20%2B%20ACL-green?style=for-the-badge)
![OSPF](https://img.shields.io/badge/IGP-OSPF%20Area%200-red?style=for-the-badge)
![Cisco IOS](https://img.shields.io/badge/Platform-Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate%20→%20Advanced-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified%20✔-brightgreen?style=for-the-badge)

**Two links. Five prefixes. One policy: _"Use this path for these networks, that path for the others."_**

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Lab Objectives](#-lab-objectives)
3. [Topology](#-topology)
4. [IP Addressing](#-ip-addressing)
5. [Traffic-Engineering Design](#-traffic-engineering-design)
6. [How MED Works (Quick Theory)](#-how-med-works-quick-theory)
7. [Configuration](#-configuration)
8. [Stage-by-Stage Verification](#-stage-by-stage-verification)
9. [Troubleshooting Log](#-troubleshooting-log--mistakes-i-fixed)
10. [Key Takeaways](#-key-takeaways)
11. [Skills Demonstrated](#-skills-demonstrated)
12. [Try It Next](#-try-it-next)
13. [Repository Structure](#-repository-structure)
14. [Author](#-author)

---

## 📖 Overview

In this lab **AS 10 (R1)** is connected to **AS 20** through **two different eBGP links**:

- **R1 ↔ R2** (`1.1.1.0/24`)
- **R1 ↔ R4** (`4.1.1.0/24`)

Instead of letting BGP pick a path on its own, **R1 tells AS 20 which entry point it prefers for every prefix**.
This is done with the **MED (Multi-Exit Discriminator, shown as `Metric` in BGP table)** attribute, which is set
using **standard ACLs + outbound route-maps** per neighbor.

> 🎯 **Result:** `192.1.17.0`, `192.1.18.0`, `192.168.1.0` enter AS 20 through **R2**, while
> `192.1.19.0` and `192.1.20.0` enter AS 20 through **R4**. R3 (inside AS 20) follows the **lowest MED** for every prefix.

---

## 🎯 Lab Objectives

- ✅ Advertise multiple prefixes from AS 10 using `network` and `redistribute static`
- ✅ Classify prefixes into groups using **standard ACLs**
- ✅ Build **route-maps with two sequences** (`permit 10` / `permit 20`) that `set metric`
- ✅ Attach different route-maps to **different eBGP neighbors** in the **outbound** direction
- ✅ Run **iBGP inside AS 20** with an **OSPF underlay** for next-hop reachability
- ✅ Prove **lowest-MED-wins** using `show ip bgp`, `show ip route` and `traceroute`
- ✅ Understand **RIB-failure (`r`)**, `!H` in traceroute, and `Policy routing matches: 0` output

---

## 🗺️ Topology

![Topology](screenshots/two_path_selection_in_bgp_through_route-map.png)

```
                        AS 10                                   AS 20
              ┌───────────────────┐        ┌───────────────────────────────────────────┐
              │                   │        │                                           │
              │      192.168.1.0  │        │                                           │
              │          │        │  4.1.1.0/24                                        │
              │      ┌───┴───┐ e1/1──────────────── e1/1 ┌──────┐ e1/0                 │
              │      │  R1   │    │        │            │  R4  │──────┐ 3.1.1.0/24     │
              │      └───┬───┘    │        │            └──────┘      │                │
              │        e1/0       │        │                       e1/0                │
              └──────────┼────────┘        │                      ┌───┴──┐             │
                         │ 1.1.1.0/24      │                      │  R3  │             │
                       e1/0                │                      └───┬──┘             │
                      ┌──┴───┐ e1/1────────┼───── 2.1.1.0/24 ──── e1/1 ┘                │
                      │  R2  │             │                                           │
                      └──────┘             └───────────────────────────────────────────┘
```

> 📝 **Note:** Device names in this README follow the **router console hostnames** (R1–R4).
> The diagram image uses different labels for some routers (e.g. *Router3 = R2*, *Router4 = R3*, *Router2 = R4*).

| Router | AS | Role |
|:---:|:---:|---|
| **R1** | 10 | Originates all prefixes, applies **MED policy** with route-maps |
| **R2** | 20 | eBGP edge toward R1 (`1.1.1.0/24`), iBGP with R3 |
| **R4** | 20 | eBGP edge toward R1 (`4.1.1.0/24`), iBGP with R3 |
| **R3** | 20 | Internal router, receives **both** paths and runs best-path selection |

---

## 🔢 IP Addressing

| Device | Interface | IP Address | Connected To |
|:---:|:---:|:---:|:---:|
| R1 | e1/0 | `1.1.1.1/24` | R2 |
| R1 | e1/1 | `4.1.1.1/24` | R4 |
| R1 | Loopback / LAN | `192.168.1.0/24` | Advertised with `network` |
| R2 | e1/0 | `1.1.1.2/24` | R1 |
| R2 | e1/1 | `2.1.1.1/24` | R3 |
| R3 | e1/1 | `2.1.1.2/24` | R2 |
| R3 | e1/0 | `3.1.1.1/24` | R4 |
| R4 | e1/0 | `3.1.1.2/24` | R3 |
| R4 | e1/1 | `4.1.1.2/24` | R1 |

**Prefixes originated by R1 (AS 10)**

| Prefix | How it is advertised | BGP Origin code |
|:---:|:---:|:---:|
| `192.1.17.0/24` | `ip route … Null0` + `redistribute static` | `?` (incomplete) |
| `192.1.18.0/24` | `ip route … Null0` + `redistribute static` | `?` (incomplete) |
| `192.1.19.0/24` | `ip route … Null0` + `redistribute static` | `?` (incomplete) |
| `192.1.20.0/24` | `ip route … Null0` + `redistribute static` | `?` (incomplete) |
| `192.168.1.0/24` | `network 192.168.1.0` | `i` (IGP) |

---

## 🧭 Traffic-Engineering Design

| Prefix Group | ACL | Prefixes | MED via **R1→R2** | MED via **R1→R4** | 🏆 Preferred Entry |
|:---:|:---:|---|:---:|:---:|:---:|
| **Group 1** | `ACL 1` | 192.1.17.0, 192.1.18.0, 192.168.1.0 | **50** | 100 | **R2** (`1.1.1.1`) |
| **Group 2** | `ACL 2` | 192.1.19.0, 192.1.20.0 | 100 | **50** | **R4** (`4.1.1.1`) |

> 💡 **Lower MED = more preferred.** Each group gets a *low* MED on one link and a *high* MED on the other,
> so each link becomes the **primary** for one group and the **backup** for the other.

---

## 📚 How MED Works (Quick Theory)

| Property | Detail |
|---|---|
| **Full name** | Multi-Exit Discriminator (attribute type 4) |
| **Shown in IOS as** | `Metric` column in `show ip bgp` |
| **Rule** | **Lowest MED wins** |
| **Purpose** | Lets one AS **suggest** to a neighbor AS which entry point to use for its traffic (**inbound** traffic engineering) |
| **Scope** | **Non-transitive**: sent to the neighbor AS, shared with iBGP peers inside it, **not** passed on to other ASes |
| **Comparison rule** | By default compared **only between paths received from the same neighboring AS** (here both paths come from AS 10 ✔) |
| **Default value** | `0` (missing MED treated as 0 by default) |

**BGP best-path order (simplified):** Weight → Local Preference → Locally originated → AS-Path length → Origin → **MED** → eBGP over iBGP → lowest IGP metric to next hop → oldest / lowest router-ID.

In this lab Weight, Local Pref (100), AS-Path (`10`) and Origin are **identical** for both paths of each prefix,
so the decision falls to **MED**.

---

## ⚙️ Configuration

### 🔹 R1 (AS 10) — the policy router

```cisco
! ---------- Prefixes to advertise ----------
ip route 192.1.17.0 255.255.255.0 Null0
ip route 192.1.18.0 255.255.255.0 Null0
ip route 192.1.19.0 255.255.255.0 Null0
ip route 192.1.20.0 255.255.255.0 Null0

! ---------- ACL 1 : Group 1 ----------
access-list 1 permit 192.1.17.0 0.0.0.255
access-list 1 permit 192.1.18.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255

! ---------- ACL 2 : Group 2 ----------
access-list 2 permit 192.1.19.0 0.0.0.255
access-list 2 permit 192.1.20.0 0.0.0.255

! ---------- Route-map toward R2 ----------
route-map R1R2 permit 10
 match ip address 1
 set metric 50
route-map R1R2 permit 20
 match ip address 2
 set metric 100

! ---------- Route-map toward R4 ----------
route-map R1R4 permit 10
 match ip address 1
 set metric 100
route-map R1R4 permit 20
 match ip address 2
 set metric 50

! ---------- BGP ----------
router bgp 10
 bgp log-neighbor-changes
 network 192.168.1.0
 redistribute static
 neighbor 1.1.1.2 remote-as 20
 neighbor 1.1.1.2 route-map R1R2 out
 neighbor 4.1.1.2 remote-as 20
 neighbor 4.1.1.2 route-map R1R4 out
```

### 🔹 AS 20 — relevant BGP lines (OSPF Area 0 provides the underlay)

```cisco
! ---------- R2 ----------
router bgp 20
 neighbor 1.1.1.1 remote-as 10      ! eBGP to R1
 neighbor 2.1.1.2 remote-as 20      ! iBGP to R3

! ---------- R4 ----------
router bgp 20
 neighbor 4.1.1.1 remote-as 10      ! eBGP to R1
 neighbor 3.1.1.1 remote-as 20      ! iBGP to R3

! ---------- R3 ----------
router bgp 20
 neighbor 2.1.1.1 remote-as 20      ! iBGP to R2
 neighbor 3.1.1.2 remote-as 20      ! iBGP to R4
```

> ℹ️ OSPF runs across the whole lab, so R3 can reach the eBGP next hops **`1.1.1.1`** and **`4.1.1.1`** without `next-hop-self`.

### 🧩 Why two sequences in each route-map?

| Sequence | Matches | Action |
|:---:|---|---|
| `permit 10` | ACL 1 prefixes | `set metric` for Group 1 |
| `permit 20` | ACL 2 prefixes | `set metric` for Group 2 |
| *(end)* | Anything else | **Implicit deny** → not advertised |

> ⚠️ Because of the implicit deny, **every prefix you want advertised must match some sequence**.
> That is why the ACLs must be **perfectly accurate** (see the troubleshooting section).

---

## ✅ Stage-by-Stage Verification

### 🔸 Stage 1 — Building the route-map on R1

![Route-map creation](screenshots/Screenshot_2026-11-15_230309.png)

`route-map R1R4` was created with two sequences: `permit 10` (match ACL 1 → `set metric 100`) and `permit 20` (match ACL 2 → `set metric 50`). Saved with `do wr`.

---

### 🔸 Stage 2 — Verify the ACLs on R1

![ACLs](screenshots/Screenshot_2026-11-15_235325.png)

```
R1# show access-lists
Standard IP access list 1
    10 permit 192.1.17.0,  wildcard bits 0.0.0.255 (2 matches)   ◄ Group 1
    20 permit 192.1.18.0,  wildcard bits 0.0.0.255 (2 matches)   ◄ Group 1
    30 permit 192.168.1.0, wildcard bits 0.0.0.255 (2 matches)   ◄ Group 1
Standard IP access list 2
    10 permit 192.1.19.0,  wildcard bits 0.0.0.255 (2 matches)   ◄ Group 2
    20 permit 192.1.20.0,  wildcard bits 0.0.0.255 (2 matches)   ◄ Group 2
```

| Observation | Meaning |
|---|---|
| **`(2 matches)` on every line** | Each prefix was evaluated **twice**: once by `R1R2` and once by `R1R4` → both route-maps are really using the ACLs ✔ |
| Third octet order `192.1.19.0` | Matches the real static routes (an earlier typo `192.19.1.0` matched nothing) |

---

### 🔸 Stage 3 — Verify the route-maps on R1

![Route-maps](screenshots/Screenshot_2026-11-15_235300.png)

```
R1# show route-map
route-map R1R2, permit, sequence 10
  Match clauses:  ip address (access-lists): 1
  Set clauses:    metric 50                      ◄ Group 1 preferred via R2
  Policy routing matches: 0 packets, 0 bytes
route-map R1R2, permit, sequence 20
  Match clauses:  ip address (access-lists): 2
  Set clauses:    metric 100                     ◄ Group 2 less preferred via R2
route-map R1R4, permit, sequence 10
  Match clauses:  ip address (access-lists): 1
  Set clauses:    metric 100                     ◄ Group 1 less preferred via R4
route-map R1R4, permit, sequence 20
  Match clauses:  ip address (access-lists): 2
  Set clauses:    metric 50                      ◄ Group 2 preferred via R4
```

> 💡 **`Policy routing matches: 0 packets, 0 bytes` is NORMAL here.**
> That counter belongs to **PBR** (`ip policy route-map`). These route-maps are used as **BGP outbound policy**,
> so the proof of success is in the **BGP table**, not in this counter.

---

### 🔸 Stage 4 — Verify route-map binding to neighbors

![BGP config](screenshots/Screenshot_2026-11-15_235411.png)

```
R1# show running-config | section bgp
router bgp 10
 bgp log-neighbor-changes
 network 192.168.1.0
 redistribute static
 neighbor 1.1.1.2 remote-as 20
 neighbor 1.1.1.2 route-map R1R2 out        ◄ R2 gets MED 50 / 100 (Group 1 / Group 2)
 neighbor 4.1.1.2 remote-as 20
 neighbor 4.1.1.2 route-map R1R4 out        ◄ R4 gets MED 100 / 50 (Group 1 / Group 2)
```

---

### 🔸 Stage 5 — R3 BGP table (the most important proof)

![R3 BGP table](screenshots/Screenshot_2026-11-15_233632.png)

```
R3# show ip bgp
     Network          Next Hop     Metric LocPrf Weight Path
 * i 192.1.17.0       4.1.1.1         100    100      0 10 ?
 *>i                  1.1.1.1          50    100      0 10 ?     ◄ BEST (MED 50 via R2)
 * i 192.1.18.0       4.1.1.1         100    100      0 10 ?
 *>i                  1.1.1.1          50    100      0 10 ?     ◄ BEST (MED 50 via R2)
 *>i 192.1.19.0       4.1.1.1          50    100      0 10 ?     ◄ BEST (MED 50 via R4)
 * i                  1.1.1.1         100    100      0 10 ?
 *>i 192.1.20.0       4.1.1.1          50    100      0 10 ?     ◄ BEST (MED 50 via R4)
 * i                  1.1.1.1         100    100      0 10 ?
 r i 192.168.1.0      4.1.1.1         100    100      0 10 i
 r>i                  1.1.1.1          50    100      0 10 i     ◄ BEST (MED 50 via R2)
```

| Prefix | via `1.1.1.1` (R2 path) | via `4.1.1.1` (R4 path) | ✅ Best |
|:---:|:---:|:---:|:---:|
| 192.1.17.0 | **50** | 100 | `1.1.1.1` |
| 192.1.18.0 | **50** | 100 | `1.1.1.1` |
| 192.1.19.0 | 100 | **50** | `4.1.1.1` |
| 192.1.20.0 | 100 | **50** | `4.1.1.1` |
| 192.168.1.0 | **50** | 100 | `1.1.1.1` |

**Reading the output**

| Field | Meaning in this lab |
|---|---|
| `*` | Path is valid (next hop is reachable through OSPF) |
| `>` | Selected as best path |
| `i` | Learned from an **iBGP** peer |
| `r` | **RIB-failure**: BGP chose it, but a better-AD route already sits in the routing table (see Stage 6) |
| `Metric` | The **MED** set by R1's route-maps |
| `LocPrf 100` / `Weight 0` | Identical on both paths → MED is the deciding factor |
| `Path 10 ?` / `10 i` | AS-Path from AS 10; `?` = redistributed static, `i` = `network` statement |

---

### 🔸 Stage 6 — R3 routing table

![R3 routing table](screenshots/Screenshot_2026-11-15_233713.png)

```
R3# show ip route
O     1.1.1.0/24   [110/20] via 2.1.1.1, Ethernet1/1
O     4.1.1.0/24   [110/20] via 3.1.1.2, Ethernet1/0
B     192.1.17.0/24 [200/50] via 1.1.1.1      ◄ Route-map R1R2 (R2 path)
B     192.1.18.0/24 [200/50] via 1.1.1.1      ◄ Route-map R1R2 (R2 path)
B     192.1.19.0/24 [200/50] via 4.1.1.1      ◄ Route-map R1R4 (R4 path)
B     192.1.20.0/24 [200/50] via 4.1.1.1      ◄ Route-map R1R4 (R4 path)
O     192.168.1.0/24 [110/30] via 3.1.1.2, Ethernet1/0
                     [110/30] via 2.1.1.1, Ethernet1/1
```

| Observation | Explanation |
|---|---|
| `B … [200/50]` | **200** = iBGP Administrative Distance, **50** = MED copied into the route metric |
| Next hops `1.1.1.1` / `4.1.1.1` | Resolved recursively through the **OSPF** routes `1.1.1.0/24` and `4.1.1.0/24` |
| `192.168.1.0/24` is **`O`**, not `B` | OSPF AD **110** beats iBGP AD **200**, so BGP's best path is **not installed** → that is the `r` (RIB-failure) flag in Stage 5. **Expected behavior**, not an error |
| Two OSPF paths for `192.168.1.0` | Equal-cost multipath (ECMP) through R2 and R4 |

---

### 🔸 Stage 7 — Traceroute proves the real forwarding path

![Traceroute](screenshots/Screenshot_2026-11-15_234232.png)

```
R3# traceroute 192.1.17.1                 ◄ Group 1 → R1R2 path
  1  2.1.1.1   16 msec 16 msec 20 msec    ◄ R2
  2  1.1.1.1   44 msec 36 msec 20 msec    ◄ R1 (via 1.1.1.0/24 link)
  3  1.1.1.1   !H  !H  *                  ◄ R1 drops it: static route to Null0

R3# traceroute 192.1.19.1                 ◄ Group 2 → R1R4 path
  1  3.1.1.2    8 msec  8 msec 12 msec    ◄ R4
  2  4.1.1.1   24 msec 32 msec 32 msec    ◄ R1 (via 4.1.1.0/24 link)
  3  4.1.1.1   !H  !H  *                  ◄ R1 drops it: static route to Null0
```

| Destination | Path taken | Why |
|---|---|---|
| `192.1.17.1` | **R3 → R2 → R1** | MED 50 via R2 |
| `192.1.19.1` | **R3 → R4 → R1** | MED 50 via R4 |

> 💡 **`!H` (host unreachable) is expected.** The prefixes are static routes to `Null0`, so there is no real host behind them.
> The packet reached R1 through the **correct** link, and that is all this test needs to prove.

---

## 🛠️ Troubleshooting Log — Mistakes I Fixed

| # | Symptom | Root Cause | Fix |
|:---:|---|---|---|
| 1 | `show route-map` / BGP table did not show the expected MED split | Route-map was pointing to the **wrong ACL number** | Re-checked with `show route-map`, matched `match ip address` to the real ACL numbers |
| 2 | `192.1.19.0` and `192.1.20.0` never matched **ACL 2** | ACL 2 had **transposed octets**: `192.19.1.0` / `192.20.1.0` instead of `192.1.19.0` / `192.1.20.0` | Removed ACL 2 and recreated it with the correct networks → `(2 matches)` appeared |
| 3 | R3 had **only one path** per prefix | iBGP session **R2 ↔ R3 stuck in `Idle`** (`MsgRcvd 0`, `Up/Down never`) | R2 had typed neighbor **`2.1.1.22`** instead of R3's **`2.1.1.2`**. Corrected the neighbor IP → session `Established` |
| 4 | `%IP-4-DUPADDR: Duplicate address` log message | Another device on the segment was using the same IP | Compared `show ip interface brief` on all routers, always clear this warning before trusting any BGP/OSPF result |
| 5 | Traceroute last hop shows `!H` | Destination prefixes are static routes to `Null0` | Expected, not a fault |
| 6 | `Policy routing matches: 0 packets` | Counter belongs to PBR, route-map here is **BGP policy** | Verify with `show ip bgp` instead |
| 7 | `192.168.1.0` flagged `r` (RIB-failure) | OSPF (AD 110) beats iBGP (AD 200) | Expected, optionally `distance` can be tuned to prefer BGP |

### 🧪 Useful debug / check commands

```cisco
show access-lists
show route-map
show running-config | section bgp
show ip bgp summary
show ip bgp
show ip bgp 192.1.19.0
show ip route
traceroute 192.1.17.1
clear ip bgp * soft out          ! re-send updates after changing a route-map
```

---

## 🧠 Key Takeaways

1. **MED is an *inbound* traffic-engineering tool**: it lets AS 10 influence **how AS 20 enters** AS 10.
2. **Lowest MED wins**, but only after Weight, Local-Pref, AS-Path length and Origin are tied.
3. **Route-maps + ACLs give per-prefix control**: different prefixes can get different MEDs on the **same** neighbor.
4. **Apply route-maps per neighbor in the right direction** (`out` on R1) to shape what each peer receives.
5. **Opposite MEDs on two links = automatic primary/backup per prefix group** (each link backs up the other).
6. **A typo in an ACL fails silently**: always verify with `show access-lists` (match counters) and `show route-map`.
7. **MED is non-transitive**: AS 20 uses it internally, but it is not forwarded to other ASes.
8. **iBGP session health decides what the best-path algorithm even sees**: if a neighbor is `Idle`, its path simply does not exist.
9. **`r` (RIB-failure) is not an error**: it simply means another protocol with a better AD owns the route.
10. **`!H` with `Null0` statics is normal** in labs where prefixes have no real hosts.

---

## 🧰 Skills Demonstrated

`BGP` · `eBGP / iBGP` · `MED (Metric)` · `Route-Maps` · `Standard ACLs` · `Traffic Engineering` · `Path Selection` · `OSPF Underlay` · `Static Routes / Null0` · `Route Redistribution` · `RIB-Failure Analysis` · `Traceroute Analysis` · `Systematic Troubleshooting` · `Technical Documentation`

---

## 🚀 Try It Next

| Experiment | What to observe |
|---|---|
| `shutdown` the R1–R2 link (`e1/0` on R1) | All prefixes should move to R4 (backup path via higher MED) and come back when the link is restored |
| Add `bgp always-compare-med` / `bgp deterministic-med` on R3 | Effect on MED comparison across different neighbor ASes and ordering |
| Set `bgp default local-preference` on R2 or R4 | **Local Preference beats MED**, so the MED policy gets overridden |
| Add `neighbor … next-hop-self` on R2 / R4 | R3 sees `2.1.1.1` / `3.1.1.2` as next hops instead of `1.1.1.1` / `4.1.1.1` |
| Use `set metric` with `route-map … permit 30` for all remaining prefixes | Remove the implicit-deny effect |

---

## 📁 Repository Structure

```
📦 BGP-MED-Path-Selection-Route-Map
 ┣ 📜 README.md
 ┗ 📂 screenshots
    ┣ 🖼️ two_path_selection_in_bgp_through_route-map.png   ← Topology
    ┣ 🖼️ Screenshot_2026-11-15_230309.png                   ← Route-map creation
    ┣ 🖼️ Screenshot_2026-11-15_235325.png                   ← show access-lists
    ┣ 🖼️ Screenshot_2026-11-15_235300.png                   ← show route-map
    ┣ 🖼️ Screenshot_2026-11-15_235411.png                   ← BGP config on R1
    ┣ 🖼️ Screenshot_2026-11-15_233632.png                   ← R3 show ip bgp
    ┣ 🖼️ Screenshot_2026-11-15_233713.png                   ← R3 show ip route
    ┗ 🖼️ Screenshot_2026-11-15_234232.png                   ← Traceroute proof
```

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)

⭐ If this lab helped you, please **star the repository** and share it with someone preparing for CCNA / CCNP!

`#BGP` `#MED` `#RouteMap` `#TrafficEngineering` `#CCNA` `#CCNP` `#NetworkEngineer` `#NOC`

</div>
