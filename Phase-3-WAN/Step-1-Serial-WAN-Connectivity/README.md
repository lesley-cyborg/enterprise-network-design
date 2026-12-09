# Phase 3, Step 1: Multi-Site WAN Expansion and Serial Connectivity

## 🎯 Objective
To scale the single-site Gaborone LAN into a multi-site Wide Area Network (WAN) by connecting two remote branch offices (Francistown and Maun) to the Headquarters using enterprise-grade Serial leased-line connections.

## 🏗️ Network Architecture

```mermaid
graph LR
    %% HQ Site
    subgraph Gaborone HQ
        R1["R1 (Cisco 2911)<br/>HQ Gateway"]
        SW_CORE["SW-CORE<br/>(Cisco 3560)"]
        R1 ---|"Gi0/0<br/>Router-on-a-Stick"| SW_CORE
    end

    %% Branch 1
    subgraph Francistown Branch
        R_Fra["R-Francistown<br/>(Cisco 2911)"]
        SW_Fra["SW-Francistown<br/>(Cisco 2960)"]
        R_Fra ---|"Gi0/0<br/>192.168.50.1/24"| SW_Fra
    end

    %% Branch 2
    subgraph Maun Branch
        R_Mau["R-Maun<br/>(Cisco 2911)"]
        SW_Mau["SW-Maun<br/>(Cisco 2960)"]
        R_Mau ---|"Gi0/0<br/>192.168.60.1/24"| SW_Mau
    end

    %% ISP / Internet
    subgraph Internet Edge
        ISP_R1["ISP-R1<br/>(Cisco 2911)"]
        Server_ISP["Server-ISP<br/>8.8.8.8"]
        ISP_R1 ---|"Gi0/1<br/>8.8.8.1/24"| Server_ISP
    end

    %% WAN Links
    R1 ===|"S0/0/0 <-> S0/0/0<br/>10.1.1.0/30 (Serial)"| R_Fra
    R1 ===|"S0/0/1 <-> S0/0/0<br/>10.1.2.0/30 (Serial)"| R_Mau
    R1 ---|"Gi0/1 <-> Gi0/0<br/>203.0.113.0/30"| ISP_R1## 📍 IP Schema
| Location | Interface | IP Address | Subnet |
| :--- | :--- | :--- | :--- |
| **Gaborone (HQ)** | Serial0/0/0 (to Francistown) | 10.1.1.1 | /30 |
| **Gaborone (HQ)** | Serial0/0/1 (to Maun) | 10.1.2.1 | /30 |
| **Francistown** | Serial0/0/0 (to HQ) | 10.1.1.2 | /30 |
| **Francistown** | GigabitEthernet0/0 (LAN) | 192.168.50.1 | /24 |
| **Maun** | Serial0/0/0 (to HQ) | 10.1.2.2 | /30 |
| **Maun** | GigabitEthernet0/0 (LAN) | 192.168.60.1 | /24 |

## ✅ Verification
- Successfully established physical layer connectivity on Serial interfaces.
- Verified Layer 3 reachability between HQ and both branch offices via ICMP ping tests across the `/30` WAN subnets.