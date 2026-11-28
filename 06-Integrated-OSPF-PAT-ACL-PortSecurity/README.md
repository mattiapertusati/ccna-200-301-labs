# Lab 06 — Integrated Enterprise PBQ (OSPFv2, PAT, Extended Named ACL & Port Security)

## Scenario & Objectives
Design, configure, and verify a compact 5-device enterprise topology (`PC1`, `SW1`, `R1`, `R2`, and an external `Web Server`) combining the core CCNA PBQ requirements: dynamic routing via OSPFv2, Port Address Translation (PAT / NAT Overload), selective Layer 4 traffic filtering with an Extended Named ACL, and Layer 2 access hardening through Switch Port Security.

## Network Topology
![Topology](./topology.png)

## IP Addressing Table

| Device | Interface | IP Address / Mask | Role |
| :--- | :--- | :--- | :--- |
| **PC1** | `FastEthernet0` | `192.168.10.10/24` | Internal LAN Host (GW: `192.168.10.1`) |
| **SW1** | `Fa0/1` | `Access (VLAN 10)` | Port Security Enabled (`PC1`) |
| **SW1** | `Gig0/1` | `Access (VLAN 10)` | Uplink to `R1` |
| **R1 (Edge)** | `Gig0/0` | `192.168.10.1/24` | LAN Gateway (`ip nat inside`) |
| **R1 (Edge)** | `Gig0/1` | `203.0.113.1/30` | WAN Link to `R2` (`ip nat outside`) |
| **R2 (ISP)** | `Gig0/0` | `203.0.113.2/30` | WAN Link to `R1` |
| **R2 (ISP)** | `Gig0/1` | `198.51.100.1/24` | External Server Network Gateway |
| **Web Server** | `FastEthernet0` | `198.51.100.10/24` | Simulated External HTTP/ICMP Server |

## Key Technologies Implemented
- **OSPFv2 Single-Area (Area 0):** Enabled OSPFv2 between `R1` and `R2` with manual Router-IDs, `passive-interface` on non-OSPF links, and verified `FULL` neighbor adjacency and dynamic route exchange.
- **PAT (NAT Overload):** Configured a standard ACL matching the internal LAN (`192.168.10.0 0.0.0.255`), assigned `ip nat inside` / `ip nat outside` on `R1` interfaces, and enabled interface-based overload (`ip nat inside source list 1 interface Gig0/1 overload`) to translate internal traffic to the WAN IP using Layer 4 ports.
- **Extended Named ACL:** Created an extended named ACL (`ip access-list extended WEB-FILTER`) applied inbound on `R1 Gig0/0` to deny HTTP (`TCP/80`) toward the external server while permitting all other IP traffic (`permit ip any any`, e.g., ICMP/HTTPS), avoiding the implicit deny pitfall.
- **Layer 2 Port Security & Recovery:** Hardened `SW1` access port with `switchport port-security`, `maximum 1`, `mac-address sticky`, and `violation shutdown`. Verified `err-disabled` behavior on unauthorized MAC connection and full recovery procedure (`shutdown` → `no shutdown`).

## Verification Commands Used
- `show ip ospf neighbor`
- `show ip route`
- `show ip nat translations` / `show ip nat statistics`
- `show access-lists`
- `show port-security interface Fa0/1` / `show interfaces status err-disabled`
- `ping` & HTTP browser test from `PC1` (confirming ICMP permitted and TCP/80 blocked)

## Configuration Files
- [R1 Running Config](./R1_config.txt)
- [R2 Running Config](./R2_config.txt)
- [SW1 Running Config](./SW1_config.txt)
