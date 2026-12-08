# Phase 2, Part 2: Network Security and ACL Implementation

## 🎯 Objective
To enforce a strict corporate security policy using Extended Access Control Lists (ACLs), ensuring network segmentation and protecting sensitive departmental data.

## 📋 Security Policy Enforced
1. **Guest Isolation (VLAN 40):** Guests are permitted internet access but are strictly blocked from accessing any internal private networks (192.168.0.0/16).
2. **Finance Protection (VLAN 20):** The Finance VLAN is highly restricted. Only the Management VLAN (99) is permitted to initiate connections to Finance. All other VLANs (Staff, Guest, Servers) are denied.
3. **Implicit Deny:** All other traffic not explicitly permitted is dropped by the router.

## 🏗️ Architecture & Design Decisions
- **ACL Placement Best Practice:** Extended ACLs were applied **inbound** on the source interfaces (Staff and Guest VLANs) rather than outbound on the destination (Finance). 
- **Why?** Placing ACLs close to the source prevents unauthorized traffic from consuming router CPU and network bandwidth by traversing the network only to be dropped at the destination.

## ✅ Verification
- **Positive Test:** Management (VLAN 99) successfully pinged Finance (VLAN 20).
- **Negative Test:** Staff (VLAN 10) failed to ping Finance, confirming the ACL is dropping unauthorized traffic.
- **Internet Access:** Guest (VLAN 40) successfully pinged external public IPs while being blocked from internal subnets.