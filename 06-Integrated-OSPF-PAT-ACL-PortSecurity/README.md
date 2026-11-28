# Lab 06 — Integrated OSPFv2, PAT, Extended Named ACL & Port Security

## Overview
An integrated, PBQ-style Cisco Packet Tracer laboratory combining core **CCNA 200-301 v1.1** routing, IP services, and Layer 2/Layer 3 security tasks in a compact enterprise branch-to-ISP scenario.

---

## Topology
![Topology](./topology.png)

---

## IP Addressing Table

*(Update the interfaces and subnets below to match your saved `.pkt` topology)*

| Device | Interface | IP Address / Mask | Default Gateway / Role |
| :--- | :--- | :--- | :--- |
| **R1 (Branch)** | `GigabitEthernet0/0` | `192.168.10.1/24` | Inside LAN Gateway (`ip nat inside`) |
| **R1 (Branch)** | `GigabitEthernet0/1` | `203.0.113.1/30` | Outside WAN Link (`ip nat outside`) |
| **ISP** | `GigabitEthernet0/0` | `203.0.113.2/30` | WAN Link to R1 |
| **ISP** | `GigabitEthernet0/1` | `8.8.8.1/24` | Public Server Network |
| **SW1** | `GigabitEthernet0/1` | L2 Access (VLAN 10) | Port Security Enabled |
| **PC1** | `FastEthernet0` | `192.168.10.10/24` | `192.168.10.1` |
| **Web Server** | `FastEthernet0` | `8.8.8.8/24` | `8.8.8.1` |

---

## Implemented Technologies & Key Configurations

### 1. OSPFv2 (Single-Area)
- Enabled single-area **OSPFv2 (Area 0)** across transit links.
- Configured `passive-interface` on LAN-facing interfaces to suppress unnecessary Hello packets while still advertising internal networks.
- Propagated default routing where required (`default-information originate`).

```cisco
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/0
 network 192.168.10.0 0.0.0.255 area 0
 network 203.0.113.0 0.0.0.3 area 0
