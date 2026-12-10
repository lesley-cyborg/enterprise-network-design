# Enterprise Network Design & Implementation: LAN, WAN, and MAN

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Simulation-Packet_Tracer-00BCEB?style=for-the-badge&logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPFv2-009739?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-NAT/ACLs/SSH-FF5722?style=for-the-badge)
![Layer2](https://img.shields.io/badge/Layer2-STP/EtherChannel-673AB7?style=for-the-badge)

## 📖 Project Overview
This repository documents the end-to-end design, configuration, security, and troubleshooting of a multi-site enterprise network. Built iteratively from the ground up, this project scales from a single-site Local Area Network (LAN) to a fully routed Wide Area Network (WAN) and a high-availability Metropolitan Area Network (MAN), culminating in a security hardening and troubleshooting capstone.


## 🚀 Project Roadmap (Completed)
    - [x] **Phase 1: Office LAN** - VLAN segmentation, 802.1Q Trunking, Router-on-a-Stick, and Inter-VLAN Routing.
    - [x] **Phase 2: Services & Edge Security** - Centralized DHCP/DNS, NAT/PAT for internet access, and Extended ACLs for departmental segmentation.
    - [x] **Phase 3: WAN Implementation** - Multi-site connectivity (Gaborone HQ, Francistown, Maun) using Serial leased lines and OSPF dynamic routing.
    - [x] **Phase 4: Metro Ethernet (MAN)** - Core redundancy using LACP EtherChannel and Rapid-PVST  +, validated by live cable-cut failover tests.
    - [x] **Phase 5: Hardening & Capstone** - Port Security, SSH management plane security, and systematic troubleshooting of simulated enterprise outages.

## 🏆 Key Achievements
    - **High Availability:** Designed a Layer-2 Metro Ring that self-heals during link failures, achieving sub-second failover via EtherChannel and STP.
    - **Security First:** Enforced strict network segmentation (Guest isolation, Finance protection) and secured the management plane against unauthorized access.
    - **Real-World Troubleshooting:** Diagnosed and resolved complex Layer 2/3 outages (DHCP failures, ACL misconfigurations, routing blackholes) using a "divide and conquer" methodology.

## 🛠️ Tech Stack & Tools
    - **Simulation:** Cisco Packet Tracer
    - **Hardware Models:** Cisco 2911 (Routers), Cisco 3560 Multilayer (Core), Cisco 2960 (Access)
    - **Routing/Switching:** Cisco IOS, OSPFv2, 802.1Q, EtherChannel (LACP), Rapid-PVST+
    - **Security & Services:** NAT/PAT, Extended ACLs, Port Security, SSH, DHCP, DNS

## 📂 Repository Structure
    Each phase is broken down into modular steps. Inside each step folder, you will find:
    - `README.md`: Detailed documentation, IP schemas, Mermaid topology diagrams, and design decisions.
    - `configs/`: Exported, annotated Cisco IOS running-configurations.
    - `topology/`: The `.pkt` (Packet Tracer) files.
    - `screenshots/`: Visual verification of the topology, routing tables, and successful ping/failover tests.

---
*Built as a comprehensive portfolio project to demonstrate enterprise-grade networking competencies.


## 🗺️ Overall Network Topology

```mermaid
graph TD
    %% ISP Edge
    subgraph ISP Edge (Internet)
        ISP_R1["ISP-R1<br/>(Public Edge)"]
        Server_ISP["Server-ISP<br/>8.8.8.8"]
        ISP_R1 ---|"Gi0/1<br/>8.8.8.0/24"| Server_ISP
    end

    %% HQ Gaborone
    subgraph Gaborone HQ (Metro Ethernet)
        R1["R1<br/>(Cisco 2911)<br/>Router-on-a-Stick<br/>NAT/ACLs/OSPF"]
        
        subgraph Core Layer (MAN Ring)
            SW_CORE["SW-CORE<br/>(3560)<br/>STP Root Primary"]
            SW_CORE_2["SW-CORE-2<br/>(3560)<br/>STP Root Secondary"]
        end
        
        subgraph Access Layer
            SW_A1["SW-A1<br/>(2960)<br/>Dual-Homed"]
            SW_A2["SW-A2<br/>(2960)"]
        end

        R1 ---|"Gi0/0<br/>802.1Q Trunk<br/>VLANs 10,20,30,40,99"| SW_CORE
        SW_CORE ===|"Fa0/1, Fa0/2<br/>EtherChannel (LACP)"| SW_CORE_2
        SW_A1 ---|"Gi0/1<br/>Primary Uplink"| SW_CORE
        SW_A1 ---|"Gi0/2<br/>STP Blocked Uplink"| SW_CORE_2
        SW_A2 ---|"Gi0/1<br/>Uplink"| SW_CORE
    end

    %% WAN Branches
    subgraph Francistown Branch
        R_Fra["R-Francistown<br/>(Cisco 2911)<br/>OSPF"]
        SW_Fra["SW-Francistown<br/>(2960)"]
        PC_Fra["PCs / Servers<br/>VLAN 50"]
        R_Fra ---|"Gi0/1<br/>192.168.50.0/24"| SW_Fra
        SW_Fra --- PC_Fra
    end

    subgraph Maun Branch
        R_Mau["R-Maun<br/>(Cisco 2911)<br/>OSPF"]
        SW_Mau["SW-Maun<br/>(2960)"]
        PC_Mau["PCs / Servers<br/>VLAN 60"]
        R_Mau ---|"Gi0/1<br/>192.168.60.0/24"| SW_Mau
        SW_Mau --- PC_Mau
    end

    %% WAN Connections
    R1 ===|"Serial0/0/0<br/>10.1.1.0/30<br/>OSPF Area 0"| R_Fra
    R1 ===|"Serial0/0/1<br/>10.1.2.0/30<br/>OSPF Area 0"| R_Mau
    R1 ---|"Gi0/1<br/>203.0.113.0/30<br/>NAT/PAT"| ISP_R1