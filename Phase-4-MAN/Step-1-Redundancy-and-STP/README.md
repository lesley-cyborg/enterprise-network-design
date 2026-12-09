# Phase 4, Step 1: Metropolitan Area Network (MAN) & Layer 2 Redundancy

## 🎯 Objective
To design a high-availability Metro Ethernet ring connecting two core distribution switches. The implementation utilizes LACP EtherChannel for link aggregation and Rapid-PVST+ (Spanning Tree Protocol) to prevent Layer 2 loops while ensuring sub-second failover during link failures.

## 🏗️ Network Architecture

```mermaid
graph TD
    %% Router
    R1["R1 (Cisco 2911)<br/>HQ Gateway"]

    %% Core Layer
    subgraph Core Distribution Layer
        SW_CORE["SW-CORE<br/>(3560-24PS)<br/>STP Root Primary"]
        SW_CORE_2["SW-CORE-2<br/>(3560-24PS)<br/>STP Root Secondary"]
    end

    %% Access Layer
    subgraph Access Layer
        SW_A1["SW-A1<br/>(2960-24TT)"]
        SW_A2["SW-A2<br/>(2960-24TT)"]
    end

    %% Connections
    R1 ---|"Gi0/0 <-> Gi0/1<br/>Router-on-a-Stick"| SW_CORE
    
    SW_CORE ===|"Fa0/1 <-> Fa0/1<br/>Fa0/2 <-> Fa0/2<br/>EtherChannel (LACP)"| SW_CORE_2
    
    SW_A1 ---|"Gi0/1 <-> Fa0/23<br/>Primary Uplink"| SW_CORE
    SW_A1 ---|"Gi0/2 <-> Gi0/1<br/>Dual-Home (STP Block)"| SW_CORE_2
    
    SW_A2 ---|"Gi0/1 <-> Fa0/24<br/>Single Uplink"| SW_CORE   🏗️ Architecture & Design Decisions
Hardware Constraints & Adaptation: The 3560-24PS switches only possess two Gigabit ports each. To maintain a resilient core without upgrading hardware, I built the inter-core EtherChannel using two FastEthernet members (Fa0/1, Fa0/2). This is a real-world capacity trade-off that prioritizes redundancy over raw bandwidth.
LACP EtherChannel: Configured channel-group 1 mode active to dynamically negotiate the bundle. Physical and logical (Port-Channel) interfaces were meticulously matched in encapsulation (dot1q) and allowed VLANs to prevent LACP suspension.
STP Root Manipulation: Manually configured spanning-tree vlan ... root primary on SW-CORE and root secondary on SW-CORE-2 to ensure predictable traffic flow and deterministic convergence times.
🧪 Redundancy Verification (Failover Tests)
EtherChannel Link Failover: Severed one member link of the Port-Channel mid-ping. Result: ≤1 packet loss. The logical interface remained SU (Switched-Up) as the second link instantly absorbed the traffic.
STP Path Failover: Severed the primary STP Forwarding uplink from SW-A1. Result: STP recalculated, unblocked the secondary dual-home link to SW-CORE-2, and traffic seamlessly resumed via the Metro ring.