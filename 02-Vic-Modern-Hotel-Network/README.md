# Vic Modern Hotel Network Design & Implementation

## Project Overview

This project demonstrates the design and implementation of an enterprise-style network infrastructure for Vic Modern Hotel using Cisco Packet Tracer.

The hotel consists of three floors, with each floor containing departmental VLANs. Three Cisco 2911 routers provide inter-floor connectivity, while switches, wireless access points, and end devices provide departmental network access.

The network uses VLAN segmentation, router-on-a-stick, OSPF dynamic routing, DHCP services, SSH remote administration, and switch port security to provide organized, scalable, and secure communication.

## Project Objectives

- Design a three-floor hotel network infrastructure.
- Separate departments using VLANs.
- Configure IPv4 addressing and subnetting.
- Implement inter-VLAN routing.
- Establish communication between floor routers using OSPF.
- Configure DHCP for automatic IP assignment.
- Provide wireless connectivity for hotel departments.
- Enable secure remote router administration using SSH.
- Implement switch port security.
- Verify end-to-end network connectivity.

## Network Topology and Hardware

| Device | Quantity | Purpose |
|---|---:|---|
| Cisco 2911 Routers | 3 | Inter-floor routing |
| Network Switches | 3 | Departmental connectivity and VLANs |
| Wireless Access Points | Multiple | Wireless client access |
| PCs | Multiple | Departmental workstations |
| Printers | Multiple | Departmental printing |
| Laptops and Phones | Multiple | Wireless connectivity |

## Router Connections

The three floor routers are interconnected using serial DCE links with HWIC-2T modules.

Point-to-point connections use `/30` subnets:

- `10.10.10.0/30`
- `10.10.10.4/30`
- `10.10.10.8/30`

## Floor and Department Architecture

### Floor 1 - F1 Router

| Department | VLAN ID | Network |
|---|---:|---|
| Reception | 80 | `192.168.8.0/24` |
| Store | 70 | `192.168.7.0/24` |
| Logistics | 60 | `192.168.6.0/24` |

### Floor 2 - F2 Router

| Department | VLAN ID | Network |
|---|---:|---|
| Finance | 50 | `192.168.5.0/24` |
| HR | 40 | `192.168.4.0/24` |
| Sales & Marketing | 30 | `192.168.3.0/24` |

### Floor 3 - F3 Router

| Department | VLAN ID | Network |
|---|---:|---|
| IT | 10 | `192.168.1.0/24` |
| Admin | 20 | `192.168.2.0/24` |

## Routing and Network Services

### VLAN Configuration

Each department is assigned a separate VLAN to provide logical network segmentation.

### Router-on-a-Stick

Router subinterfaces are configured with IEEE 802.1Q encapsulation to enable communication between VLANs on each floor.

### OSPF Dynamic Routing

Open Shortest Path First (OSPF) is configured on all three routers in area 0. OSPF advertises departmental networks and inter-router links to establish end-to-end connectivity across the hotel.

### DHCP Configuration

Each floor router provides DHCP services for its departmental VLANs. DHCP automatically assigns IP addresses, subnet masks, default gateways, and DNS server information.

### Wireless Networking

Wireless access points provide connectivity for laptops and mobile devices across the hotel floors. Wireless SSIDs and WPA/PSK security are configured for wireless access.

## Network Security

### SSH Remote Administration

Secure Shell (SSH) is configured on all three routers for encrypted remote administration.

Configuration includes:

- Router hostnames and domain names
- Local user authentication
- RSA key generation
- SSH version 2
- VTY line configuration
- Local login authentication

A dedicated test PC in the IT department is used to verify remote SSH access.

### Switch Port Security

Port security is implemented on the IT department switch to control device access.

The configuration includes:

- Maximum of one permitted MAC address
- Sticky MAC address learning
- Violation mode: shutdown

## Testing and Verification

| Test | Verification |
|---|---|
| DHCP | Confirm automatic IP assignment |
| VLANs | Verify VLAN membership |
| Trunking | Verify trunk interfaces |
| OSPF | Check neighbor relationships and routes |
| Inter-floor connectivity | Ping devices across floors |
| SSH | Test secure remote router login |
| Port security | Verify learned MAC addresses and security status |
| Wireless | Test wireless client connectivity |

Useful Cisco IOS verification commands:

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip ospf neighbor
show ip dhcp binding
show port-security
```

## Technologies and Skills Demonstrated

- Cisco Packet Tracer
- Cisco IOS CLI
- Enterprise network design
- IPv4 addressing and subnetting
- VLANs and trunking
- Router-on-a-stick
- OSPF dynamic routing
- DHCP services
- Wireless networking
- SSH remote administration
- Switch port security
- Network troubleshooting

## Project Structure

```text
02-Vic-Modern-Hotel-Network/
|
|-- README.md
|-- Vic-Modern-Hotel-Network.pkt
|
|-- screenshots/
|   |-- network-topology.png
|   |-- vlan-configuration.png
|   |-- ospf-routing.png
|   |-- dhcp-assignment.png
|   |-- ssh-verification.png
|   `-- port-security.png
|
`-- configurations/
    |-- F1-Router-config.txt
    |-- F2-Router-config.txt
    |-- F3-Router-config.txt
    |-- F1-Switch-config.txt
    |-- F2-Switch-config.txt
    `-- F3-Switch-config.txt
```

## Packet Tracer File

Place the uploaded `Vic-Modern-Hotel-Network.pkt` file in this directory to complete the project.

## Learning Outcomes

This project provides practical experience in designing multi-floor enterprise networks, configuring departmental VLANs, implementing dynamic routing, managing DHCP services, securing remote access, and controlling switch port access.

It also strengthens understanding of enterprise networking architecture and troubleshooting using Cisco Packet Tracer.

## Learning Reference

This project follows networking concepts demonstrated in:

**Hotel Management Network Design & Implementation Using Packet Tracer - GuruTech Networking Training**

**Author:** Adane Dessie
**Platform:** Cisco Packet Tracer
**Project Category:** Enterprise Networking
