# Phase 5, Step 1: Network Security Hardening

## 🎯 Objective
To transition the network from a functional state to a production-ready, secure environment by implementing Layer 2 port security, securing the management plane, and minimizing the attack surface.

## 🛡️ Security Controls Implemented

### 1. Layer 2 Port Security (SW-A1)
- **Mechanism:** Configured `switchport port-security` on all access ports (VLAN 10).
- **Sticky MAC:** Used the `sticky` keyword to dynamically learn and bind the MAC addresses of authorized devices.
- **Violation Mode:** Set to `shutdown`. If an unauthorized device (rogue laptop, unapproved Wi-Fi AP) is plugged in, the switch immediately places the port in an `err-disabled` state, cutting off access.

### 2. Secure Management Plane (R1)
- **SSH Implementation:** Disabled insecure Telnet access by generating RSA crypto keys and configuring VTY lines to `transport input ssh`.
- **AAA Local Auth:** Created a privileged local user (`admin`) with a strong secret password for authentication.
- **Domain Name:** Configured `ip domain-name` to satisfy the RSA key generation requirement.

### 3. Attack Surface Reduction (SW-CORE)
- **Unused Ports:** Administratively shut down all unused FastEthernet ports on the core switch to prevent unauthorized physical access to the network backbone.

## ✅ Verification
- **SSH Test:** Successfully established an encrypted SSH session from PC0 to the R1 management IP (`192.168.99.1`).
- **Port Security Test:** Swapped the authorized PC with an unauthorized device on a secured port. The port immediately transitioned to `err-disabled`, blocking the rogue device.