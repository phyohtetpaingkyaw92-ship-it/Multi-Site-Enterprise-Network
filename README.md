# Multi-Site Redundant Enterprise Network (HSRP & OSPF)

## 1. Executive Summary & Project Goals
This project simulates a resilient, dual-site enterprise network connecting a **Headquarters (Building 1)** and a **Branch Office (Building 2)** over a point-to-point Serial WAN link in **Cisco Packet Tracer**. The design achieves three core engineering objectives:
1. **Departmental Isolation:** Separate HR, Sales, and Finance traffic at Layer 2 using VLANs and `802.1Q` trunking.
2. **High Availability:** Eliminate single points of failure at the distribution layer by pairing Cisco 3560 multilayer switches with **HSRP** and dual-homed access uplinks.
3. **Scalable Dynamic Routing:** Enable automatic route exchange and failover between sites using single-area **OSPF**.

---

## 2. Network Topology & Hardware Inventory

![Full Network Topology](images/topology-overview.png)

### Site Close-Ups

| Building 1 — Headquarters (`R1`, `DSW1`–`DSW2`) | Building 2 — Branch Office (`R2`, `DSW3`–`DSW4`) |
| :---: | :---: |
| ![Building 1 HQ](images/Building1-hq.png) | ![Building 2 Branch](images/Building2-branch.png) |

### Hardware Breakdown
* **WAN Edge Layer:** 2x Cisco 2911 ISR Routers (`R1` at HQ, `R2` at Branch) connected via `Serial0/0/0` (`10.10.10.0/30`, DCE clock rate `64000`).
* **Distribution / Core Layer (Layer 3):** 4x Cisco 3560-24PS Multilayer Switches (`DSW1`, `DSW2` at HQ; `DSW3`, `DSW4` at Branch) handling inter-VLAN routing via Switch Virtual Interfaces (SVIs).
* **Access Layer (Layer 2):** 6x Cisco 2960-24TT Switches (`ASW1`–`ASW3` at HQ; `ASW4`–`ASW6` at Branch), each cross-connected to both local distribution switches.
* **End Devices:** 12 workstations (`PC1`–`PC12`, 2 per department) and 6 network printers (`Printer0`–`Printer5`, 1 per department).

---

## 3. IP Addressing & VLAN Plan

### 3.1 Departmental VLANs & HSRP Gateway Assignments

| Site | VLAN ID | Department | Network Subnet | HSRP Group | Virtual Gateway IP | Primary Switch (`Priority 110`) | Standby Switch (`Priority 100`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Building 1 (HQ)** | VLAN 10 | HR | `192.168.10.0/24` | Group 10 | `192.168.10.1` | `DSW1` (`192.168.10.2`) | `DSW2` (`192.168.10.3`) |
| **Building 1 (HQ)** | VLAN 20 | Sales | `192.168.20.0/24` | Group 20 | `192.168.20.1` | `DSW1` (`192.168.20.2`) | `DSW2` (`192.168.20.3`) |
| **Building 1 (HQ)** | VLAN 30 | Finance | `192.168.30.0/24` | Group 30 | `192.168.30.1` | `DSW1` (`192.168.30.2`) | `DSW2` (`192.168.30.3`) |
| **Building 2 (Branch)** | VLAN 40 | HR | `192.168.40.0/24` | Group 40 | `192.168.40.1` | `DSW3` (`192.168.40.2`) | `DSW4` (`192.168.40.3`) |
| **Building 2 (Branch)** | VLAN 50 | Sales | `192.168.50.0/24` | Group 50 | `192.168.50.1` | `DSW3` (`192.168.50.2`) | `DSW4` (`192.168.50.3`) |
| **Building 2 (Branch)** | VLAN 60 | Finance | `192.168.60.0/24` | Group 60 | `192.168.60.1` | `DSW3` (`192.168.60.2`) | `DSW4` (`192.168.60.3`) |

### 3.2 Point-to-Point Layer 3 Infrastructure Links (`/30`)

| Link Description | Subnet | Device A & Interface | IP Address A | Device B & Interface | IP Address B |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HQ Core Uplink 1** | `10.10.1.0/30` | `R1` (`Gig0/1`) | `10.10.1.1` | `DSW1` (`Gig0/1`) | `10.10.1.2` |
| **HQ Core Uplink 2** | `10.10.1.4/30` | `R1` (`Gig0/0`) | `10.10.1.5` | `DSW2` (`Gig0/1`) | `10.10.1.6` |
| **HQ–Branch Serial WAN** | `10.10.10.0/30` | `R1` (`Ser0/0/0`) | `10.10.10.1` | `R2` (`Ser0/0/0`) | `10.10.10.2` |
| **Branch Core Uplink 1** | `10.10.2.0/30` | `R2` (`Gig0/1`) | `10.10.2.1` | `DSW3` (`Gig0/1`) | `10.10.2.2` |
| **Branch Core Uplink 2** | `10.10.2.4/30` | `R2` (`Gig0/0`) | `10.10.2.5` | `DSW4` (`Gig0/1`) | `10.10.2.6` |

---

## 4. Key Configuration Details

### 4.1 Layer 2 Switching & Trunking
* **802.1Q Trunks:** Configured `switchport trunk encapsulation dot1q` and `switchport mode trunk` on all distribution-to-access uplinks (`Fa0/1`–`Fa0/3`) and inter-switch links (`Gig0/2`).
* **VLAN Pruning:** Restricted allowed VLANs on trunks to `10,20,30` at Building 1 and `40,50,60` at Building 2 to reduce unnecessary broadcast traffic.
* **Spanning Tree:** Enabled Per-VLAN Spanning Tree (`spanning-tree mode pvst`) across redundant Layer 2 links to prevent switching loops.

### 4.2 Layer 3 Multilayer Switching & HSRP
* Enabled Layer 3 routing (`ip routing`) on `DSW1`–`DSW4` and configured router uplinks (`Gig0/1`) as routed ports (`no switchport`).
* Configured HSRP per VLAN group so `DSW1` (Building 1) and `DSW3` (Building 2) serve as Active gateways (`priority 110`) with preemption enabled (`standby <group> preempt`), ensuring automatic failback after recovery.

### 4.3 OSPF Routing Design
* Deployed **OSPF Process 1 (Area 0)** across `R1`, `R2`, and `DSW1`–`DSW4`.
* Applied `passive-interface` on all user VLAN SVIs (`Vlan10`–`Vlan60`) so OSPF neighbor adjacencies form exclusively over point-to-point infrastructure links while advertising all departmental subnets.

---

## 5. Verification & Failover Testing

### 5.1 HSRP Active/Standby Verification (`show standby brief`)
Confirmed `DSW1` and `DSW3` hold the `Active` state with `P` (Preempt) enabled across all 6 VLAN groups, while `DSW2` and `DSW4` remain in `Standby`.

| `DSW1` (HQ Active) | `DSW2` (HQ Standby) |
| :---: | :---: |
| ![HSRP DSW1](images/verification-hsrp-DSW1.png) | ![HSRP DSW2](images/verification-hsrp-DSW2.png) |

| `DSW3` (Branch Active) | `DSW4` (Branch Standby) |
| :---: | :---: |
| ![HSRP DSW3](images/verification-hsrp-DSW3.png) | ![HSRP DSW4](images/verification-hsrp-DSW4.png) |

### 5.2 OSPF Neighbor Adjacencies (`show ip ospf neighbor`)
Verified `FULL` neighbor relationships across all `/30` point-to-point links on both edge routers (`R1`, `R2`) and all four distribution switches (`DSW1`–`DSW4`).

| `R1` (HQ Edge Router) | `R2` (Branch Edge Router) |
| :---: | :---: |
| ![OSPF R1](images/verification-ospf-R1.png) | ![OSPF R2](images/verification-ospf-R2.png) |

| `DSW1` (HQ Distribution 1) | `DSW2` (HQ Distribution 2) |
| :---: | :---: |
| ![OSPF DSW1](images/verification-ospf-DSW1.png) | ![OSPF DSW2](images/verification-ospf-DSW2.png) |

| `DSW3` (Branch Distribution 1) | `DSW4` (Branch Distribution 2) |
| :---: | :---: |
| ![OSPF DSW3](images/verification-ospf-DSW3.png) | ![OSPF DSW4](images/verification-ospf-DSW4.png) |

### 5.3 Cross-Site Reachability & Failover (`ping` & `tracert`)
Validated cross-building traffic across departments and confirmed automatic failover when primary distribution uplinks are shut down.

| Cross-Site Ping Test 1 | Cross-Site Ping Test 2 |
| :---: | :---: |
| ![Ping Test 1](images/verification-ping.png) | ![Ping Test 2](images/verification-ping2.png) |

| End-to-End Traceroute Path |
| :---: |
| ![Traceroute Verification](images/verification-traceroute.png) |

---

## 6. Repository Structure
* `Multi-Site Redundant Enterprise Network Architecture.pkt` — Complete Cisco Packet Tracer lab file
* `images/` — Topology diagrams and CLI/PC verification screenshots
* `configs/` — Plain-text `show running-config` backups (`R1.txt`, `R2.txt`, `DSW1.txt`–`DSW4.txt`)
