# CCNA Lab 03 – Floating Static Routing

## 1. Overview
This lab demonstrates Floating Static Routing using five Cisco routers in Cisco Packet Tracer.

## 2. Requirements
- Cisco Packet Tracer
- 5 Routers (R1, R2, R3, R4, R5)
- 2 Switches
- 4 PCs
- IP Addressing and Subnetting

## 3. Network Topology
The network contains two LANs connected through five routers.

- LAN 1: 192.168.1.0/24
- LAN 2: 172.16.1.0/24

### Router-to-Router Networks
- R1 – R2: 10.1.1.0/30
- R2 – R3: 10.1.1.4/30
- R3 – R5: 10.1.1.8/30
- R1 – R4: 10.1.1.12/30
- R4 – R5: 10.1.1.16/30

## 4. Objectives
1. Assign IP addresses to all router interfaces.
2. Configure Floating Static Routing.
3. Configure the primary path through R1 → R2 → R3 → R5.
4. Configure the backup path through R1 → R4 → R5.
5. Verify communication between both LANs.

## 5. Verification Commands
- show ip route
- show ip interface brief
- ping
- traceroute

## 6. Files Included
- Floating_Static_Routing.pkt – Packet Tracer project file.
- Screenshots – Network topology and configuration verification.

## 7. Learning Outcome
Learned how Floating Static Routing provides an alternate route when the primary route becomes unavailable.
