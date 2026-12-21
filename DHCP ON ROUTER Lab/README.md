# DHCP Configuration on Cisco Router – CCNA Practical Lab

## Project Overview

This project demonstrates the configuration of a Dynamic Host Configuration Protocol (DHCP) server on a Cisco router using EVE-NG.

DHCP automatically assigns IP addresses and other network parameters to client devices, eliminating the need for manual IP configuration.

In this lab, a Cisco router is configured as a DHCP server to dynamically assign IP addresses to PCs connected to different network segments.

## Lab Environment

- **Simulator:** EVE-NG
- **Router:** Cisco IOSv
- **End Devices:** VPCS
- **Terminal Emulator:** MobaXterm

## Technologies & Concepts Covered

- DHCP Server Configuration
- DHCP Address Pool
- IP Address Exclusion
- Default Gateway Assignment
- DNS Server Assignment
- DHCP Lease Management
- DHCP Relay (IP Helper Address), if implemented
- DHCP Troubleshooting

## Network Topology

The lab topology demonstrates a Cisco router providing DHCP services to connected client devices.

![DHCP Topology](Topology/DHCP-Topology.png)

## DHCP Configuration

### 1. Exclude IP Addresses

Reserve specific IP addresses to prevent the DHCP server from assigning them to clients.

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.9
```

### 2. Create DHCP Pool

Create a DHCP pool for the client network.

```bash
ip dhcp pool LAN
```

### 3. Configure Network Address

Define the network from which client IP addresses will be assigned.

```bash
network 192.168.10.0 255.255.255.0
```

### 4. Configure Default Gateway

```bash
default-router 192.168.10.1
```

### 5. Configure DNS Server

```bash
dns-server 8.8.8.8
```

### 6. Configure DHCP Lease

```bash
lease 7
```

## Complete DHCP Configuration Example

```bash
enable
configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.9

ip dhcp pool LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 lease 7

end
write memory
```

## DHCP Verification Commands

Use the following commands to verify DHCP operation:

```bash
show ip dhcp pool
show ip dhcp binding
show ip dhcp server statistics
show running-config | section dhcp
```

## Client Testing

On VPCS devices, use:

```bash
ip dhcp
show ip
```

Verify that the client receives:
- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

Test network connectivity:

```bash
ping 192.168.10.1
```

## Expected Results

- DHCP clients automatically receive IP addresses.
- Excluded IP addresses are not assigned dynamically.
- Clients receive the correct subnet mask and default gateway.
- DHCP bindings are visible on the router.
- Client devices can communicate with their gateway.

## Troubleshooting

| Issue | Possible Solution |
|---|---|
| Client not receiving IP | Check DHCP pool configuration |
| Incorrect gateway | Verify default-router |
| DHCP pool exhausted | Check available addresses |
| DHCP not working across VLANs | Configure IP helper-address on the gateway interface |
| Client cannot ping gateway | Check VLAN, interface status and IP addressing |

## Learning Objectives

1. Understand DHCP operation and its purpose.
2. Configure a Cisco router as a DHCP server.
3. Create and manage DHCP address pools.
4. Configure excluded IP addresses.
5. Verify DHCP bindings and client assignments.
6. Troubleshoot DHCP connectivity issues.

**Platform:** EVE-NG

**Project Type:** CCNA Practical Networking Lab
