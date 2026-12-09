# Phase 3, Step 2: Multi-Site WAN Expansion and OSPF Dynamic Routing

## 🎯 Objective
To scale the single-site Gaborone LAN into a fully routed, multi-site Wide Area Network (WAN) connecting Headquarters (Gaborone) with two remote branch offices (Francistown and Maun). The network utilizes OSPF (Open Shortest Path First) to dynamically exchange routing tables, enabling seamless cross-country communication.

## 🏗️ Network Architecture

```mermaid
graph LR
    %% HQ Site
    subgraph Gaborone HQ
        R1["R1 (Cisco 2911)<br/>HQ Gateway & OSPF ABR"]
        SW_CORE["SW-CORE<br/>(Cisco 3560)"]
        R1 ---|"Gi0/0<br/>Router-on-a-Stick"| SW_CORE
    end

    %% Branch 1
    subgraph Francistown Branch
        R_Fra["R-Francistown<br/>(Cisco 2911)"]
        SW_Fra["SW-Francistown<br/>(Cisco 2960)"]
        PC_Fra["PC-Francistown<br/>192.168.50.2"]
        R_Fra ---|"Gi0/1<br/>192.168.50.1/24"| SW_Fra
        SW_Fra ---|"Fa0/1<br/>VLAN 50"| PC_Fra
    end

    %% Branch 2
    subgraph Maun Branch
        R_Mau["R-Maun<br/>(Cisco 2911)"]
        SW_Mau["SW-Maun<br/>(Cisco 2960)"]
        PC_Mau["PC-Maun<br/>192.168.60.2"]
        R_Mau ---|"Gi0/1<br/>192.168.60.1/24"| SW_Mau
        SW_Mau ---|"Fa0/1<br/>VLAN 60"| PC_Mau
    end

    %% WAN Links
    R1 ===|"Serial0/0/0 <-> S0/0/0<br/>10.1.1.0/30 (Leased Line)"| R_Fra
    R1 ===|"Serial0/0/1 <-> S0/0/0<br/>10.1.2.0/30 (Leased Line)"| R_Mau📍 IP Schema & Design Decisions
WAN Connectivity
Serial Leased Lines: Utilized Cisco HWIC-2T modules to provide Serial interfaces (Serial0/0/0, Serial0/0/1). This accurately simulates real-world T1/E1 leased lines used for long-distance branch connectivity.
IP Addressing Efficiency: Implemented /30 subnets (255.255.255.252) for the point-to-point WAN links. A /30 provides exactly two usable host IPs, preventing IP waste on router-to-router links.
DCE/DTE Timing: Configured the clock rate 64000 on the DCE side of the Serial cables to provide the necessary physical layer timing.
Dynamic Routing (OSPF)
Protocol: OSPFv2 (Area 0 Backbone).
Router IDs: Manually assigned static Router IDs (1.1.1.1, 2.2.2.2, 3.3.3.3) to ensure stable OSPF neighbor adjacencies and prevent routing loops if physical interfaces flap.
Wildcard Masks: Used inverse masks (e.g., 0.0.0.3 for /30 subnets) to precisely advertise networks into the OSPF domain.
Location
Interface
IP Address
Subnet
Purpose
Gaborone (HQ)
Serial0/0/0
10.1.1.1
/30
WAN Link to Francistown
Gaborone (HQ)
Serial0/0/1
10.1.2.1
/30
WAN Link to Maun
Francistown
Serial0/0/0
10.1.1.2
/30
WAN Link to HQ
Francistown
GigabitEthernet0/1
192.168.50.1
/24
Branch LAN Gateway
Maun
Serial0/0/0
10.1.2.2
/30
WAN Link to HQ
Maun
GigabitEthernet0/1
192.168.60.1
/24
Branch LAN Gateway
🛠️ Troubleshooting & Lessons Learned
Divide and Conquer Methodology: During end-to-end ping testing, cross-site pings failed. I isolated the issue by testing Layer 3 first (ping between routers, checking show ip ospf neighbor), which succeeded. This proved the WAN and OSPF were healthy.
Layer 2 Isolation: The failure was isolated to the branch LANs (PC to Gateway ping failed). I discovered the branch access switches had not been configured with the correct VLANs for the PCs and router uplinks. After configuring switchport access vlan 50/60 on the specific ports, Layer 2 connectivity was restored, and OSPF seamlessly routed the traffic across the WAN.
✅ Verification
OSPF Adjacency: Verified FULL neighbor state between HQ and both branches using show ip ospf neighbor.
Routing Table: Confirmed dynamic routes marked with O (OSPF) for remote subnets in the routing table.
End-to-End Connectivity: Successfully pinged the HQ Server (192.168.30.10) and the Maun PC (192.168.60.2) from a PC in Francistown, proving full mesh dynamic routing.