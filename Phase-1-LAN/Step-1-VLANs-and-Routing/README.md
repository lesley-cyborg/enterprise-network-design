# Phase 1, Step 1: Office LAN - VLANs and Inter-VLAN Routing

## 🎯 Objective
To design and configure a segmented Local Area Network (LAN) for a corporate office. The network isolates traffic using VLANs and utilizes a "Router-on-a-Stick" topology to enable secure, routed communication between departments.

## 🏗️ Network Architecture
- **Core Layer:** Cisco 3560 Multilayer Switch acting as the distribution point.
- **Access Layer:** Two Cisco 2960 switches providing edge connectivity.
- **Routing:** Cisco 2911 Router utilizing 802.1Q subinterfaces (Router-on-a-Stick).

### VLAN Schema
| VLAN ID | Name | Subnet | Gateway | Purpose |
|---------|------|--------|---------|---------|
| 10 | Staff | 192.168.10.0/24 | .1 | General employee workstations |
| 20 | Finance | 192.168.20.0/24 | .1 | Financial department (Restricted) |
| 30 | Servers | 192.168.30.0/24 | .1 | Internal server farm |
| 40 | Guest | 192.168.40.0/24 | .1 | Visitor internet access |
| 99 | Management | 192.168.99.0/24 | .1 | Network device management |

## ⚙️ Configuration Highlights
- **Trunking:** 802.1Q encapsulation configured on all uplinks between the Core switch, Access switches, and the Router.
- **Access Ports:** Strictly assigned to specific VLANs to enforce Layer 2 segmentation.
- **Router Subinterfaces:** Physical interface `Gi0/0` is split into logical subinterfaces (e.g., `Gi0/0.10`), each acting as the default gateway for its respective VLAN.

## ✅ Verification & Testing
Inter-VLAN routing was successfully verified using ICMP (Ping) tests from a PC in VLAN 10 (Staff) to devices in VLAN 20 (Finance) and VLAN 30 (Servers).

*Note: The first ICMP packet experiences a timeout due to ARP resolution, which is expected behavior. Subsequent packets succeed, confirming successful Layer 3 routing.*

![Ping Verification](screenshots/ping-verification.png)