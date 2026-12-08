# Phase 1, Step 2: DHCP, DNS, and Centralized Services

## 🎯 Objective
To automate IP address management and implement name resolution across the enterprise LAN, eliminating the need for manual static IP assignments on end-user devices.

## 🏗️ Architecture & Design Decisions
- **Centralized Server:** Server0 (VLAN 30) acts as the single source of truth for DHCP and DNS.
- **DHCP Relay (IP Helper):** Because routers block Layer 2 broadcasts by default, Router R1 is configured as a DHCP Relay Agent. It intercepts DHCPDISCOVER broadcasts from client VLANs and forwards them as unicast packets directly to Server0.
- **Static vs. Dynamic:** Critical infrastructure (Servers, Management interfaces) retains static IPs for stability and security. End-user devices (Staff, Finance, Guest) utilize DHCP pools.

## ⚙️ Configuration Highlights
- **DHCP Pools:** Created distinct scopes for VLAN 10, 20, and 40, excluding the gateway (.1) and server (.10) IPs.
- **DNS:** Configured an A-Record (`www.devopsbyninja.local` -> `192.168.30.10`).
- **Router Subinterfaces:** Applied `ip helper-address 192.168.30.10` to all client-facing subinterfaces on R1.

## ✅ Verification
- Successfully obtained dynamic IP addresses via DHCP on PCs across multiple VLANs.
- Successfully resolved `www.devopsbyninja.local` to `192.168.30.10` and loaded the hosted HTTP page via the web browser.