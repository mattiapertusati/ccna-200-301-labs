# CCNA 200-301 v1.1 — Hands-On Networking Labs

A structured portfolio of Cisco Packet Tracer laboratories, Cisco IOS configurations, and network automation exercises built to master the **Cisco CCNA 200-301 v1.1** exam blueprint.

Each laboratory focuses on real-world enterprise configuration, verification (`show` commands), and troubleshooting skills.

---

## Lab Index

| # | Laboratory | Key Technologies & Topics | Status |
| :---: | :--- | :--- | :---: |
| **01** | [01-Switching-VLAN-STP-EtherChannel](./01-Switching-VLAN-STP-EtherChannel) | VLANs, 802.1Q Trunking, Native VLAN, STP/RSTP, LACP EtherChannel | ✅ Completed |
| **02** | [02-Routing-Static-OSPF-EIGRP](./02-Routing-Static-OSPF-EIGRP) | Static & Default Routing, Floating Static Routes, OSPFv2, EIGRP, Inter-VLAN | ✅ Completed |
| **03** | [03-IPv6-HSRP-ACL](./03-IPv6-HSRP-ACL) | IPv6 Addressing & Routing, FHRP (HSRP), Standard & Extended ACLs | ✅ Completed |
| **04** | [04-Services-NAT-DHCP-L2-Security](./04-Services-NAT-DHCP-L2-Security) | NAT/PAT, DHCP Server & Relay, SSHv2, Port Security, DHCP Snooping, DAI | ✅ Completed |
| **05** | [05-Network-Automation-JSON-API](./05-Network-Automation-JSON-API) | SDN Concepts, REST APIs (CRUD), JSON Data Structures, Automation Basics | ✅ Completed |
| **06** | [06-Integrated-OSPF-PAT-ACL-PortSecurity](./06-Integrated-OSPF-PAT-ACL-PortSecurity) | Integrated PBQ Lab: OSPFv2 (Area 0 & Passive Interfaces), PAT Overload, Extended Named ACL, Port Security | ✅ Completed |

---

## Repository Structure

Each lab directory follows a consistent, self-contained format:

- `README.md` — Lab objectives, IP addressing table, configuration highlights, and verification outputs.
- `topology.png` — Visual diagram of the network topology.
- `*.pkt` — Working Cisco Packet Tracer project file with saved configurations.
- `running-configs.txt` *(or `configs/`)* — Full Cisco IOS `show running-config` exports for every device.

---

## Tools & Environment

- **Simulation:** Cisco Packet Tracer
- **Operating System:** Cisco IOS CLI
- **Automation & Data Formats:** JSON, REST APIs

---

## License

This repository is distributed under the [MIT License](./LICENSE).
