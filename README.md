# Computer Network_project
# National Disaster Emergency Communication & Coordination Network

> A Resilient Multi-City Network for Emergency Information, Communication and Coordination
>
> Academic Project — Cisco Packet Tracer Simulation

## Project Overview
During natural disasters, communication between cities and emergency centers is very important. This project is a simulated network that connects Islamabad, Lahore, Multan, Karachi and a Mobile Emergency Communication Unit, so that communication continues even if one link fails.

This is an academic simulation. It does not connect to real emergency agencies.

## Objectives
1. Design a multi-city network using Cisco Packet Tracer
2. Connect multiple locations through WAN
3. Implement dynamic routing using OSPF
4. Provide primary and backup emergency centers
5. Provide centralized DNS and web services
6. Implement security using ACLs
7. Provide wireless connectivity for mobile unit
8. Demonstrate redundancy during link failure

## Network Topology
Five-Router WAN Ring Topology

`Islamabad → Multan → Mobile Unit → Karachi → Lahore → Islamabad`

Each router is connected to two neighbours. If one link fails, OSPF selects another path.

## Network Architecture
| Location | Role | LAN Network |
| :--- | :--- | :--- |
| Islamabad | Primary Control Center | 192.168.10.0/24 |
| Lahore | Backup Coordination Center | 192.168.20.0/24 |
| Multan | Rescue and Relief Center | 192.168.30.0/24 |
| Karachi | Resource and Supply Center | 192.168.40.0/24 |
| Mobile Unit | Mobile Emergency Unit | 192.168.50.0/24 |

## Key Features
- **OSPF Routing:** Process ID 1, Area 0 on all 5 routers
- **Web Servers:** 4 HTTP servers for emergency information
- **DNS:** Centralized DNS in Islamabad
- **Security:** Enable Secret, Console Password, and ACL (BACKUP-PROTECT) on Lahore router
- **Wireless:** SSID `Emergency-Mobile`, WPA2-PSK, Channel 6
- **Failover:** When Islamabad-Multan link was disabled, communication continued via Lahore

## Technologies Used
WAN, LAN, Ring Topology, OSPF, DNS, HTTP, ACL, WPA2-PSK, Static IP Addressing, Router Authentication

## How to Run
1. Install Cisco Packet Tracer
2. Open the `.pkt` file from this repository
3. Wait for all devices to turn green
4. Open any PC > Command Prompt and test:

ping 192.168.30.10
ping 192.168.10.2

5. To test website, open PC > Web Browser > enter server IP
6. To test Failover, on Router0 (Islamabad):
enable
configure terminal
interface gigabitEthernet0/1
shutdown
Ping again - it will still work via Lahore. To restore:
no shutdown

## Testing Results
- PC to local gateway - Successful
- Cross-city PC communication - Successful
- PC to all servers - Successful
- DNS domain access - Successful
- Smartphone to server - Successful
- WAN link failure - Alternative route selected

## Project Files
- `.pkt` file - Cisco Packet Tracer simulation
- `.pdf` file - Full project documentation

## Team Members
**Department:** Information Technology (BSIT-3A)
**Supervisor:** Mr. Huzaifa Maqbool
**Session:** 2025-2029

| Name | Registration No. |
| :--- | :--- |
| Laiba Imran | INFT251101007 |
| Misbah Zafar | INFT251101051 |
| Aiman Fatima | INFT251101040 |
| Azka Sarwar | INFT251101049 |

## Conclusion
This project shows how OSPF, DNS, ACL and wireless communication can support emergency coordination with redundancy and resilience.
