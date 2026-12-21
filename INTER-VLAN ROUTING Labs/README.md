# Inter-VLAN Routing Lab – ROAS, SVI & Legacy Method

## Project Overview

This project demonstrates three different methods of implementing Inter-VLAN Routing in a Cisco network environment using EVE-NG.

Inter-VLAN Routing allows devices belonging to different VLANs to communicate with each other through a Layer 3 device.

This practical lab covers Router-on-a-Stick (ROAS), Switch Virtual Interface (SVI), and Legacy Inter-VLAN Routing methods.

## Lab Environment

- **Simulator:** EVE-NG
- **Routers:** Cisco IOSv
- **Switches:** Cisco IOSvL2
- **Terminal Emulator:** MobaXterm

## Technologies & Concepts Covered

1. VLAN Configuration
2. Access Port Configuration
3. Trunk Port Configuration
4. Inter-VLAN Routing
5. 802.1Q Encapsulation
6. Router Subinterfaces
7. Switch Virtual Interfaces (SVI)
8. Layer 3 Switching

## 1. Router-on-a-Stick (ROAS) Method

**Description:**

Router-on-a-Stick is an Inter-VLAN Routing method where a single physical router interface is divided into multiple logical subinterfaces to route traffic between different VLANs.

**Key Configurations:**
- VLAN creation on the switch.
- Trunk configuration between router and switch.
- Router subinterface configuration.
- 802.1Q VLAN encapsulation.
- IP address assignment to each subinterface.

## 2. Switch Virtual Interface (SVI) Method

**Description:**

SVI is an Inter-VLAN Routing method where a Layer 3 switch uses virtual interfaces to route traffic between different VLANs.

**Key Configurations:**
- VLAN creation.
- SVI configuration for each VLAN.
- IP address assignment to SVIs.
- Enable IP routing on the Layer 3 switch.
- Access and trunk port configuration.

## 3. Legacy Inter-VLAN Routing Method

**Description:**

Legacy Inter-VLAN Routing uses multiple physical router interfaces, with each interface connected to a separate VLAN through a switch access port.

**Key Configurations:**
- VLAN creation on the switch.
- Separate physical router interface for each VLAN.
- Access port configuration.
- IP address assignment to router interfaces.
- Inter-VLAN connectivity verification.

## Network Topology

The repository contains topology diagrams for all three Inter-VLAN Routing methods.

### Router-on-a-Stick (ROAS)
![ROAS Topology](Topology/ROAS.png)

### Switch Virtual Interface (SVI)
![SVI Topology](Topology/SVI.png)

### Legacy Inter-VLAN Routing
![Legacy Topology](Topology/Legacy.png)

## Verification & Testing

The following commands are used to verify the configurations:

**Switch Verification:**
```bash
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
```

**Router Verification:**
```bash
show ip interface brief
show ip route
show running-config
```

**Layer 3 Switch Verification:**
```bash
show ip interface brief
show ip route
show vlan brief
```

**Connectivity Testing:**
```bash
ping <destination-ip>
traceroute <destination-ip>
```

## Learning Objectives

- Understand different Inter-VLAN Routing methods.
- Configure VLANs and trunk links.
- Implement routing between multiple VLANs.
- Understand the difference between Layer 2 and Layer 3 switching.
- Troubleshoot VLAN and Inter-VLAN connectivity issues.

**Project Type:** CCNA Practical Networking Lab
