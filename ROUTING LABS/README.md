# IGP Routing Lab – RIP, EIGRP & OSPF

## Project Overview
This project demonstrates the configuration of Interior Gateway Protocols (IGP) using Cisco routers in EVE-NG. It covers RIP, EIGRP and OSPF to enable dynamic routing and communication between multiple networks.

## Routing Protocols Covered

### 1. RIP (Routing Information Protocol)
A distance-vector routing protocol that uses hop count as its routing metric.

**Configurations:**
- RIP Version 2
- Network Advertisement
- Passive Interface
- Auto Summary Control

### 2. EIGRP (Enhanced Interior Gateway Routing Protocol)
An advanced distance-vector routing protocol that uses DUAL to calculate loop-free routes.

**Configurations:**
- EIGRP AS Configuration
- Network Advertisement
- Router ID
- Passive Interface
- Route Summarization
- EIGRP Authentication

### 3. OSPF (Open Shortest Path First)
A link-state routing protocol that uses the SPF algorithm to calculate the shortest path.

**Configurations:**
- OSPF Process Configuration
- Router ID
- Single-Area and Multi-Area OSPF
- Area Configuration
- Route Summarization
- OSPF Authentication

## Verification Commands

```bash
show ip route
show ip protocols
show ip interface brief
show ip ospf neighbor
show ip ospf database
show ip eigrp neighbors
show ip eigrp topology
show ip rip database
```

## Learning Objectives
- Understand dynamic routing protocols.
- Configure RIP, EIGRP and OSPF.
- Establish routing between multiple networks.
- Implement route summarization and authentication.
- Verify routing tables and neighbor relationships.
- Troubleshoot dynamic routing connectivity.
