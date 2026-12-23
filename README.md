# Hotel Network – Cisco Packet Tracer

![Cisco Networking](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?style=for-the-badge&logo=cisco)
![Networking](https://img.shields.io/badge/Networking-Hotel-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview

This project demonstrates a hotel network designed and configured in **Cisco Packet Tracer**. It provides segmented departmental connectivity, wireless access, automatic IP addressing, and inter-network communication using Cisco routing and switching technologies.

## Project Objectives

- Design a functional hotel network.
- Segment departments using VLANs.
- Apply IPv4 addressing and subnetting.
- Configure DHCP for automatic address assignment.
- Implement router-on-a-stick inter-VLAN routing.
- Provide wireless connectivity.
- Test wired and wireless communication.

## Network Architecture

The network contains departmental VLANs, a switch trunk connection, and logical router subinterfaces for inter-VLAN routing.

| Component | Purpose |
|---|---|
| Cisco Router | DHCP, default gateways, and inter-VLAN routing |
| Cisco Switch | VLAN creation and traffic forwarding |
| Wireless Access Points | Wireless guest or departmental connectivity |
| End Devices | PCs, laptops, tablets, and phones |

## VLAN Configuration

Departmental networks are separated using VLANs and IEEE 802.1Q trunking.

| VLAN | Department | Purpose |
|---:|---|---|
| 10 | Admin / IT | Administrative and management devices |
| 20 | Finance / HR | Finance and human resources devices |
| 30 | Customer Service | Reception and customer service devices |

Access ports are assigned to the corresponding departmental VLAN, while the router-to-switch link carries tagged traffic from all VLANs.

## Router-on-a-Stick

The router provides inter-VLAN routing through logical subinterfaces. Each subinterface is assigned an IP address on its VLAN subnet and uses 802.1Q encapsulation.

## DHCP Configuration

The router or DHCP service assigns IP addresses automatically, including:

- Host IP address
- Subnet mask
- Default gateway
- DNS information when configured

This allows PCs and wireless clients to join the network without manual address configuration.

## Wireless Configuration

Wireless access points provide wireless connectivity for clients. Separate SSIDs and wireless security settings should be used according to departmental or guest network requirements.

## Testing and Verification

The implementation should be verified by:

- Checking DHCP address assignments.
- Confirming each device's default gateway.
- Testing communication within the same VLAN.
- Testing communication between VLANs.
- Testing wired-to-wireless connectivity.
- Checking VLAN, trunk, routing, and DHCP configurations.
- Troubleshooting failed `ping` tests.

## Packet Tracer File

Open [`Hotel_network.pkt`](Hotel_network.pkt) in Cisco Packet Tracer to view and test the complete topology.

## Technologies and Skills Demonstrated

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs and 802.1Q trunking
- IPv4 addressing and subnetting
- Router-on-a-stick
- DHCP
- Wireless networking
- Routing and switching
- Network troubleshooting

## Repository Structure

```text
Cisco-Networking-Projects/
├── README.md
├── Hotel_network.pkt
├── simple_office_network.pkt
└── Rourter as DHCP.pkt
```

## Getting Started

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `Hotel_network.pkt`.
4. Use simulation or real-time mode to test connectivity.

```bash
git clone https://github.com/Adane-19/Cisco-Networking-Projects.git
cd Cisco-Networking-Projects
```

## Author

**Adane Dessie**

- GitHub: [Adane-19](https://github.com/Adane-19)
- LinkedIn: [Adane Dessie](https://www.linkedin.com/in/adane-dessie-b22801372)

---

**Build. Configure. Connect. Troubleshoot.**
