# Online Gaming Company Network

A Computer Networks lab project that simulates the network of an online gaming company in Cisco Packet Tracer.

## Departments
| Department | Network |
|---|---|
| Development | 192.168.10.0/24 |
| QA | 192.168.20.0/24 |
| Support | 192.168.30.0/24 |
| Remote Office | 192.168.40.0/24 |
| Game Server | 192.168.50.0/24 |

## Features
- 5 routers connected through /30 links
- RIPv2, OSPF, EIGRP and static routing
- Route redistribution between routing protocols
- DHCP server with DHCP relay
- DNS and HTTP server hosting a gaming website (game.company.local)

## Network Topology
![Network Topology](Online%20Gaming%20Company%20Network.png)

## How to Run
1. Install Cisco Packet Tracer.
2. Download and open the `.pkt` file.
3. Wait for the links to come up.
4. On PC1, open the web browser and visit `game.company.local`.

## Author
Sheharyar Ahmed, Software Engineering student at SZABIST Islamabad
