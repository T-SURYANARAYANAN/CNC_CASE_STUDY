# CNC_CASE_STUDY
## Network Design and Topology Creation
## Overview

This project demonstrates a multi-router, multi-LAN IPv4 network created using Cisco Packet Tracer.
The topology consists of four routers, each connected to a separate LAN through a switch.
All networks are interconnected using serial links, allowing end-to-end communication across all LANs.

The network was successfully configured, and all devices are able to communicate using ICMP (ping).

## Topology Diagram

The network topology used in this project:

#### Image
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/f7fc848e-b57e-45a3-9e21-88774ae64ae2" />
<br>

## IP Addressing Scheme

### Router LAN Interfaces
```
Router	Interface	IP Address
Router0	192.168.1.1	LAN 1
Router1	192.168.2.1	LAN 2
Router2	192.168.3.1	LAN 3
Router3	192.168.4.1	LAN 4
```
## PC Addresses
### PC	IP Address
```
PC0	192.168.1.2
PC1	192.168.1.3
PC2	192.168.2.2
PC3	192.168.2.3
PC4	192.168.3.2
PC5	192.168.3.3
PC6	192.168.4.2
PC7	192.168.4.3
```
## Routing Configuration

Each router was configured using static routes (or dynamic routing if applied).
This enables full connectivity between all four LANs.

### Router0 (LAN = 192.168.1.0/24)

Connected to Router1 via 11.0.0.2 → 11.0.0.3
```
ip route 192.168.2.0 255.255.255.0 11.0.0.3
ip route 192.168.3.0 255.255.255.0 11.0.0.3
ip route 192.168.4.0 255.255.255.0 11.0.0.3

```
✔ Router0 sends all other LANs to Router1.

### Router1 (LAN = 192.168.2.0/24)
```
Left = Router0 (11.0.0.3 → 11.0.0.2)
Right = Router2 (12.0.0.2 → 12.0.0.3)
ip route 192.168.1.0 255.255.255.0 11.0.0.2
ip route 192.168.3.0 255.255.255.0 12.0.0.3
ip route 192.168.4.0 255.255.255.0 12.0.0.3
```

✔ Router1 knows LAN1 is to the left, LAN3 & LAN4 to the right.

### Router2 (LAN = 192.168.3.0/24)

Left = Router1 (12.0.0.3 → 12.0.0.2)
Right = Router3 (13.0.0.2 → 13.0.0.3)
```
ip route 192.168.1.0 255.255.255.0 12.0.0.2
ip route 192.168.2.0 255.255.255.0 12.0.0.2
ip route 192.168.4.0 255.255.255.0 13.0.0.3

```
✔ Router2 is the middle device, so it forwards left & right appropriately.

### Router3 (LAN = 192.168.4.0/24)

Connected to Router2 (13.0.0.3 → 13.0.0.2)
```
ip route 192.168.1.0 255.255.255.0 13.0.0.2
ip route 192.168.2.0 255.255.255.0 13.0.0.2
ip route 192.168.3.0 255.255.255.0 13.0.0.2
```

✔ Router3 sends all traffic to Router2.

## Connectivity Test (Ping Results)
Test: PC0 → PC7
```
C:\> ping 192.168.4.3
```
<img width="877" height="889" alt="image" src="https://github.com/user-attachments/assets/233ddf1e-6127-414f-84b3-27ddba60564e" />
<br>

Test: PC3 → PC5
```
C:\> ping 192.168.3.3
```
<img width="877" height="889" alt="image" src="https://github.com/user-attachments/assets/8b82c0da-0582-4f2d-8a2c-5d9409750e63" />
<br>

Test: PC6 → PC1
```
C:\> ping 192.168.1.3
```
<img width="877" height="889" alt="image" src="https://github.com/user-attachments/assets/7178dacf-8ceb-4c3c-8a11-800021115f8c" />
<br>

## Result

The topology was successfully built and configured in Cisco Packet Tracer.
All LANs communicate through the interconnected routers, and all ping tests show positive results.
This confirms that the addressing, routing, and physical topology are correctly implemented.
