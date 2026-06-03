# Enterprise Network Security Lab
### Simulated using Cisco Packet Tracer

A comprehensive network security simulation project covering VLAN segmentation, ACL configuration, ASA firewall deployment, OSPF dynamic routing, HTTP services, and security attack mitigation (MAC Flooding). Designed to replicate a real-world enterprise network environment.

---

## 🏢 Scenario

**Organisation:** Nexus Solutions Sdn. Bhd. (simulated)  
**Objective:** Design and secure a multi-department enterprise network with segmented VLANs, dynamic routing, firewall protection, and defences against common Layer 2 attacks.

---

## 🗂️ Network Topology

The network consists of 5 VLANs representing different departments, connected through a multilayer switch with inter-VLAN routing, protected by an ASA firewall at the network perimeter.

| VLAN ID | Name | Department | Subnet |
|--------|------|------------|--------|
| VLAN 10 | Management | IT Admin | 192.168.10.0/24 |
| VLAN 20 | Operations | Operations Team | 192.168.20.0/24 |
| VLAN 30 | Finance | Finance Department | 192.168.30.0/24 |
| VLAN 40 | HR | Human Resources | 192.168.40.0/24 |
| VLAN 50 | DMZ | Servers / HTTP | 192.168.50.0/24 |

---

## ⚙️ Configurations Implemented

### 1. VLAN Segmentation
- Created 5 VLANs on a Cisco multilayer switch
- Assigned access ports per department
- Configured trunk links between switches to carry all VLANs
- Enabled inter-VLAN routing via Switch Virtual Interfaces (SVIs)

### 2. OSPF Dynamic Routing
- Configured OSPF (Open Shortest Path First) on routers to enable dynamic route advertisement
- All networks advertised under a single OSPF Area 0
- Verified routing tables with `show ip route` and tested end-to-end reachability

### 3. ACL Configuration (Access Control Lists)
- Applied extended ACLs to restrict inter-VLAN traffic based on security policy:
  - Finance VLAN blocked from accessing HR VLAN
  - Only Management VLAN allowed SSH access to network devices
  - DMZ accessible from all internal VLANs (HTTP only)
- ACLs applied inbound on router interfaces for optimal performance

### 4. ASA Firewall Deployment
- Deployed Cisco ASA firewall at the network perimeter
- Configured security zones:
  - **Inside** (security level 100) — internal corporate network
  - **Outside** (security level 0) — simulated internet
  - **DMZ** (security level 50) — server zone
- Configured NAT/PAT for internal users accessing outside
- Applied inspection policies for HTTP and ICMP traffic
- SSH-only management access; Telnet disabled

### 5. HTTP Server Setup
- Configured a simulated HTTP server in the DMZ (VLAN 50)
- Verified web access from internal VLANs using Packet Tracer's web browser simulation
- ACL rules permit HTTP (port 80) from inside to DMZ only

### 6. MAC Flooding Attack Simulation & Mitigation
- Simulated a MAC flooding attack to demonstrate CAM table overflow vulnerability
- Implemented **Port Security** on access layer switches as mitigation:
  - Maximum of 2 MAC addresses per port
  - Violation mode set to **Shutdown** (port disabled on violation)
  - Sticky MAC address learning enabled
- Verified protection with `show port-security interface`

---

## 🔒 Security Policies Applied

| Policy | Implementation |
|--------|---------------|
| Network segmentation | 5 VLANs with no default inter-VLAN access |
| Least privilege access | Extended ACLs restrict traffic by department |
| Perimeter security | ASA firewall with inside/outside/DMZ zones |
| Remote access security | SSH only, Telnet disabled on all devices |
| Layer 2 attack mitigation | Port security against MAC flooding |
| Server isolation | HTTP server in DMZ, separated from internal network |

---

## 🛠️ Tools Used

- **Cisco Packet Tracer** — Network simulation
- **Cisco IOS CLI** — Switch and router configuration
- **Cisco ASA** — Firewall configuration

---

## 📋 Key Commands Reference

```bash
# VLAN Creation
vlan 10
name Management

# Trunk Port
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50

# Inter-VLAN Routing (SVI)
interface vlan 10
ip address 192.168.10.1 255.255.255.0

# OSPF
router ospf 1
network 192.168.0.0 0.0.255.255 area 0

# Extended ACL
ip access-list extended BLOCK_FINANCE_TO_HR
deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
permit ip any any

# Port Security (MAC Flood mitigation)
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation shutdown

# ASA Firewall Zone
interface GigabitEthernet0/0
nameif inside
security-level 100
ip address 192.168.1.1 255.255.255.0
```

---

## 📚 Concepts Demonstrated

- OSI Layer 2 & Layer 3 networking
- Dynamic routing protocols (OSPF)
- Network access control (ACLs)
- Firewall architecture and DMZ design
- Layer 2 security threats and mitigation
- Enterprise network segmentation best practices

---

## 👤 About

2nd year IT Cloud Engineering student at Asia Pacific University (APU), Kuala Lumpur.  
Cisco Networking Academy certified | Fortinet FCF certified
