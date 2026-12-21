# ACL on Router-on-a-Stick (ROAS) – CCNA Lab

## Project Overview
This project demonstrates the implementation of Access Control Lists (ACLs) on a Router-on-a-Stick (ROAS) network using Cisco routers and switches in CPT.

ACLs are used to permit or deny network traffic based on defined security rules, controlling communication between different VLANs.

## Technologies & Concepts Covered
- VLAN Configuration
- Router-on-a-Stick (ROAS)
- 802.1Q Encapsulation
- Router Subinterfaces
- Standard ACL
- Extended ACL
- Inbound and Outbound ACL
- Inter-VLAN Traffic Filtering

## ACL Configuration

### 1. Standard ACL
Filters traffic based on the source IP address.

### 2. Extended ACL
Filters traffic based on source IP, destination IP, protocol and port numbers.

### 3. ACL Application
ACLs are applied to router subinterfaces to control traffic between VLANs.

**Example:**
```bash
access-list 101 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 101 permit ip any any

interface GigabitEthernet0/0.10
 ip access-group 101 in
```

## Verification Commands

```bash
show access-lists
show ip interface
show ip interface brief
show running-config
```

## Testing & Verification
- Verify communication between VLANs.
- Test permitted traffic using ping.
- Verify denied traffic between VLANs.
- Check ACL match counters.
- Confirm ACL direction and interface application.

## Learning Objectives
- Understand Standard and Extended ACLs.
- Implement traffic filtering on ROAS.
- Control communication between VLANs.
- Apply inbound and outbound ACLs.
- Troubleshoot ACL-related connectivity issues.
