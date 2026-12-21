# Spanning Tree Protocol (STP) – Study Lab

**Layer 2 Loop Prevention | Cisco Packet Tracer | CCNA Practical Lab**

---

## 1. Project Overview

This project is a hands-on study lab focused on understanding and implementing the Spanning Tree Protocol (STP) in a switched network environment using Cisco Packet Tracer.

In a Layer 2 network, redundant connections between switches can create switching loops. These loops may result in broadcast storms, duplicate frames, and MAC address table instability.

Spanning Tree Protocol (STP) prevents these issues by identifying redundant paths and placing selected ports into a blocking state while maintaining network redundancy.

The main purpose of this lab is to understand how STP elects a Root Bridge, determines port roles, and creates a loop-free logical topology.

## 2. Lab Objectives

The following concepts are explored in this lab:

- Understand the purpose and operation of STP.
- Understand Layer 2 switching loops and broadcast storms.
- Understand Root Bridge and Non-Root Bridge election.
- Analyze Bridge ID and Bridge Priority.
- Understand Root Port and Designated Port election.
- Identify blocked ports in a redundant topology.
- Understand STP port states.
- Configure Root Primary and Root Secondary.
- Verify STP operation using Cisco IOS commands.

## 3. Network Topology

The lab uses a redundant Layer 2 switching topology consisting of interconnected switches.

The topology demonstrates how STP identifies redundant paths and prevents Layer 2 loops.

### Topology Diagram
View the complete topology files and screenshots here:
📂 [View Network Topology](https://github.com/Lakpa510/Spanning-Tree-Protocol-Study-Lab/tree/main/topology)
  

## 4. Switch Information

| Switch | Bridge Priority | Bridge ID | Role |
|---|---:|---|---|
| SW1 | 32768 | 00D0:BC0C:208B | Non-Root |
| SW2 | 32768 | 0010:11A4:69CE | Root Bridge |
| SW3 | 32768 | 0030:A397:5A59 | Non-Root |
| SW4 | 32768 | 000C:8559:E168 | Non-Root |

**Observation:** SW2 is elected as the Root Bridge because it has the lowest Bridge ID among the switches with the same configured priority.

## 5. Technologies and Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- Spanning Tree Protocol (IEEE 802.1D)
- Layer 2 Switching
- CCNA Switching Concepts

## 6. STP Concepts Covered

### 6.1 Root Bridge Election

The Root Bridge is the central reference point for STP calculations.

STP elects the switch with the lowest Bridge ID.

Bridge ID consists of:

- Bridge Priority
- MAC Address

If multiple switches have the same priority, the switch with the lowest MAC address wins the election.

### 6.2 STP Port Roles

| Port Role | Description |
|---|---|
| Root Port (RP) | Best path towards the Root Bridge on a non-root switch. |
| Designated Port (DP) | Forwarding port selected for a network segment. |
| Alternate Port | Provides an alternative path and normally remains non-forwarding in classic STP. |

### 6.3 STP Port States

Classic STP (IEEE 802.1D) uses the following port states:

1. Disabled
2. Blocking
3. Listening
4. Learning
5. Forwarding

These states control how switches process and forward Ethernet frames during STP operation.

## 7. STP Verification Commands

The following Cisco IOS commands are useful for analyzing STP:

```bash
show spanning-tree
show spanning-tree root
show spanning-tree summary
show spanning-tree blockedports
show running-config
```

These commands help identify:

- Current Root Bridge
- Bridge Priority
- Root Port
- Designated Port
- Blocking Ports
- STP Mode and Configuration

## 8. Key Learning Outcomes

After completing this lab, I gained practical understanding of:

- How STP prevents Layer 2 switching loops.
- How Root Bridge election works.
- How Bridge Priority and MAC Address influence Root Bridge selection.
- How switches select Root Ports and Designated Ports.
- Why redundant links may be blocked by STP.
- How STP maintains a loop-free logical topology while preserving physical redundancy.
- How to verify STP behavior using Cisco IOS commands.

## 9. Future Learning Plans

The following topics will be explored in future labs:

- Rapid Spanning Tree Protocol (RSTP – IEEE 802.1w)
- Multiple Spanning Tree Protocol (MSTP – IEEE 802.1s)
- PortFast and BPDU Guard
- Root Guard
- STP Topology Change Simulation
- STP Convergence and Failover Testing

## 10. Repository

**GitHub:** [Spanning Tree Protocol – Study Lab](https://github.com/Lakpa510/Spanning-Tree-Protocol-Study-Lab)

---

*Learning by doing. Building practical networking knowledge one lab at a time.*
