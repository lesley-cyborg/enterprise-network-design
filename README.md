# Enterprise Network Design & Implementation: LAN, WAN, and MAN

## 📖 Project Overview
This repository documents the end-to-end design, configuration, security, and troubleshooting of a multi-site enterprise network. The project is built in iterative phases, starting from a single-site Local Area Network (LAN) and scaling up to a Wide Area Network (WAN) and Metropolitan Area Network (MAN).

## 🚀 Project Roadmap
- [x] **Phase 1: Office LAN** - VLANs, Trunking, Router-on-a-Stick, Inter-VLAN Routing.
- [ ] **Phase 2: Services & Security** - DHCP, DNS, NAT/PAT, ACLs, Port Security.
- [ ] **Phase 3: WAN Implementation** - Multi-site connectivity (Gaborone, Francistown, Maun), OSPF, DHCP Relay.
- [ ] **Phase 4: Metro Ethernet (MAN)** - Redundancy, EtherChannel, STP.
- [ ] **Phase 5: Troubleshooting & Optimization** - Packet analysis, intentional fault injection, and resolution.

## 🛠️ Tech Stack & Tools
- **Simulation:** Cisco Packet Tracer, GNS3 (Future phases)
- **Routing/Switching:** Cisco IOS (2911 Router, 3560 Multilayer Switch, 2960 Access Switches)
- **Protocols:** 802.1Q, OSPF, DHCP, DNS, NAT, ACLs, TCP/IP, ICMP

## 📂 Repository Structure
Each phase is broken down into modular steps. Inside each step folder, you will find:
- `README.md`: Detailed documentation, IP schemas, and design decisions.
- `configs/`: Exported Cisco IOS running-configurations.
- `topology/`: The `.pkt` (Packet Tracer) files.
- `screenshots/`: Visual verification of the topology and successful ping tests.