# STP, EtherChannel & Port Security – CCNA Lab

## Project Overview
This project demonstrates practical implementation of Spanning Tree Protocol (STP), EtherChannel and Port Security using Cisco switches in EVE-NG.

## Lab Environment
- **Simulator:** EVE-NG
- **Devices:** Cisco IOSvL2 Switches
- **Terminal:** MobaXterm

## Technologies Covered

### 1. Spanning Tree Protocol (STP)
STP prevents Layer 2 switching loops by selecting a loop-free path and blocking redundant links.

**Configurations:**
- Root Bridge Election
- Root Bridge Priority
- PortFast
- BPDU Guard

### 2. EtherChannel
EtherChannel combines multiple physical links into one logical link to increase bandwidth and provide link redundancy.

**Configurations:**
- LACP
- PAgP
- Port-Channel
- Trunk EtherChannel

### 3. Port Security
Port Security restricts access to a switch port by controlling which MAC addresses are allowed to connect.

**Configurations:**
- Static MAC Address
- Sticky MAC Address
- Maximum MAC Addresses
- Violation Modes (Protect, Restrict, Shutdown)
