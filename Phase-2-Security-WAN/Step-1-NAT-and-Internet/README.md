# Phase 2, Part 1: WAN Edge, NAT/PAT, and Internet Connectivity

## 🎯 Objective
To simulate a connection to an external Internet Service Provider (ISP) and enable internal private networks (`192.168.x.x`) to access external public resources using Network Address Translation (PAT).

## 🏗️ Architecture & Design Decisions
- **WAN Edge:** Added an ISP Router (`ISP-R1`) and an external Web Server (`Server-ISP`) to simulate the public internet.
- **Public IP Subnet:** Utilized a `/30` subnet (`203.0.113.0/30`) for the point-to-point WAN link between the office router and the ISP, which is the industry standard for conserving public IP space.
- **NAT Overload (PAT):** Configured Port Address Translation on Router R1. This allows all internal devices across multiple VLANs to share the single public IP (`203.0.113.1`) when communicating externally.

## ⚙️ Configuration Highlights
- **Interesting Traffic:** Created `access-list 10` to identify the internal `192.168.0.0/16` private space for translation.
- **Inside/Outside Interfaces:** Applied `ip nat inside` to the Router-on-a-Stick subinterfaces and `ip nat outside` to the WAN-facing `GigabitEthernet0/1` interface.
- **Routing:** Configured a default static route (`0.0.0.0/0`) on R1 pointing to the ISP next-hop.

## 🛠️ Troubleshooting & Lessons Learned
- **Return Path Verification:** Confirmed that NAT successfully translates outbound traffic using `show ip nat translations`. 
- **Static Route Syntax:** Resolved a Cisco IOS performance warning regarding static routes. Learned that specifying an exit-interface on a multi-access Ethernet segment causes per-packet ARP overhead. The best practice is to specify the **next-hop IP address** or rely on directly connected routes when applicable.

## ✅ Verification
- Verified successful HTTP access from internal VLANs to the external public server (`8.8.8.8`).
- Confirmed active NAT translation mappings in the router's translation table.