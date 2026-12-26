# Campus Network Design & Implementation

## Overview

This project demonstrates an enterprise campus network design for two locations connected over a WAN:

- Main campus
- Branch campus

The implementation uses a hierarchical network model based on Cisco core, distribution, and access layer concepts. It is built and tested in Cisco Packet Tracer.

## Learning Objectives

- Design a two-campus hierarchical network.
- Segment departments using VLANs.
- Configure Layer 2 access and trunk links.
- Implement inter-VLAN routing.
- Provide IP addressing through router-based DHCP.
- Connect the campuses using serial WAN links.
- Configure RIPv2 for dynamic route exchange.
- Verify end-to-end connectivity between departments and network services.

## Campus Architecture

### Main Campus

The main campus contains Buildings A, B, and C.

| Building | Departments or Services |
|---|---|
| Building A | Administration, Human Resources, Finance, and Business |
| Building B | Faculty of Engineering and Computing, and Faculty of Arts and Design |
| Building C | Student Labs and IT Department |

The IT Department hosts the university web server and FTP server.

An external email service is connected through a cloud router.

### Branch Campus

The branch campus represents the Faculty of Health and Sciences.

| Department | VLAN |
|---|---:|
| Staff | 90 |
| Student Lab | 100 |

The two campuses are approximately 20 miles apart and are connected through a serial WAN link.

## VLAN and IP Address Plan

The following VLAN and subnet assignments are used in Building A:

| Department | VLAN | Network |
|---|---:|---|
| Administration | 10 | `192.168.1.0/24` |
| Human Resources | 20 | `192.168.2.0/24` |
| Finance | 30 | `192.168.3.0/24` |
| Business | 40 | `192.168.4.0/24` |

Additional VLAN and subnet information for Buildings B and C, as well as VLAN 90 and VLAN 100, should be recorded here when added to the Packet Tracer file.

## Network Devices

The topology is expected to include:

- Modular Cisco routers
- Core or routing switches
- Distribution switches
- Access switches
- PCs and laptops
- Printers or end-user services
- Web and FTP servers
- Email server and cloud router

HWIC-2T serial interface modules are used on routers that provide WAN connectivity.

## Switching Configuration

- Departmental access ports are assigned to the appropriate VLAN.
- Distribution and routing-layer ports use IEEE 802.1Q trunk encapsulation.
- Native and allowed VLAN configuration is verified across trunk links.
- Unneeded interfaces are left or placed in an inactive state according to the switch design.

Useful verification commands:

```text
show vlan brief
show interfaces trunk
show spanning-tree
show mac address-table
```

## Inter-VLAN Routing

Router subinterfaces are configured using dot1Q encapsulation. Each subinterface provides the default gateway for a departmental VLAN.

Example format:

```text
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address <gateway-address> 255.255.255.0
```

The configured gateway should match the router-based DHCP default gateway for the corresponding VLAN.

## DHCP Configuration

Router-based DHCP pools assign the following values to end devices:

- IP address
- Subnet mask
- Default gateway
- DNS server

Excluded addresses should be reserved for gateways, servers, network devices, and static assignments.

Useful verification commands:

```text
show ip dhcp pool
show ip dhcp binding
show ip interface brief
```

## Routing Configuration

RIPv2 is configured across the campus and WAN networks so routers can exchange reachable routes.

Routing configuration includes:

- RIPv2 routing process
- Internal and departmental network advertisements
- Serial WAN link networks
- Route verification and neighbor reachability
- End-to-end ping tests

Useful verification commands:

```text
show ip route
show ip protocols
show ip rip database
show interfaces
```

## WAN and Serial Links

Routers connecting the two campuses use serial DCE/DTE interfaces.

The DCE end provides the clock rate, for example:

```text
interface Serial0/0/0
 clock rate 64000
 no shutdown
```

Both serial interfaces must use matching encapsulation and a valid point-to-point address scheme.

## Server and External Services

### Main Campus Services

- Web server
- FTP server
- Departmental network services

### External Email Service

The email server is connected through an external cloud router to represent the campus internet or service-provider edge.

## Testing and Verification

| Test | Expected Result |
|---|---|
| VLAN assignment | PCs belong to the correct VLAN |
| Trunk configuration | 802.1Q trunks carry the required VLANs |
| DHCP | Devices receive addresses automatically |
| Inter-VLAN routing | Departments communicate through routed gateways |
| Branch connectivity | Main and branch campus devices communicate |
| RIPv2 | Routes appear in router routing tables |
| Server access | Web, FTP, and email services are reachable |
| Ping test | End-to-end traffic succeeds |

## Project Structure

```text
06-Campus-Network-Design/
├── README.md
├── campus-network-design.pkt
├── screenshots/
│   ├── 01-network-topology-overview.png
│   ├── 03-admin-vlan-switch-config.png
│   ├── 08-main-campus-router-subinterfaces.png
│   ├── 11-ripv2-routing-config.png
│   ├── 12-end-to-end-ping-test.png
│   └── 17-complete-campus-topology.png
└── configurations/
```

## Screenshots

The complete screenshot set is stored in [`screenshots/`](screenshots/).

| Area | Evidence |
|---|---|
| Network topology | [Overview 1](screenshots/01-network-topology-overview.png), [Overview 2](screenshots/02-network-topology-overview.png), [Complete topology](screenshots/17-complete-campus-topology.png) |
| VLAN and switch configuration | [Admin VLAN](screenshots/03-admin-vlan-switch-config.png), [IT department VLAN](screenshots/04-it-department-vlan-config.png), [Main campus L3 switch](screenshots/05-main-campus-l3-switch-config.png), [Branch campus L3 switch](screenshots/06-branch-campus-l3-switch-config.png) |
| Routing and addressing | [Branch router and PC](screenshots/07-branch-router-dhcp-and-pc.png), [Main campus subinterfaces](screenshots/08-main-campus-router-subinterfaces.png), [Main campus DHCP pools](screenshots/09-main-campus-router-dhcp-pools.png), [DHCP client verification](screenshots/10-dhcp-end-device-verification.png), [RIPv2 configuration](screenshots/11-ripv2-routing-config.png) |
| Connectivity testing | [End-to-end ping](screenshots/12-end-to-end-ping-test.png), [Inter-VLAN ping](screenshots/13-inter-vlan-ping-test.png), [Department connectivity](screenshots/14-department-connectivity-test.png), [Main-to-branch ping](screenshots/15-main-to-branch-ping-test.png), [Branch connectivity](screenshots/16-branch-connectivity-test.png) |

## Packet Tracer File

Place the uploaded `campus-network-design.pkt` file in this directory.

Configuration exports and topology screenshots can be stored in the `configurations/` and `screenshots/` directories.

## Technologies and Skills Demonstrated

- Cisco Packet Tracer
- Cisco IOS CLI
- Hierarchical network design
- VLANs and IEEE 802.1Q trunking
- Inter-VLAN routing
- Router-on-a-stick
- Router-based DHCP
- Serial WAN connectivity
- RIPv2 dynamic routing
- Server and external service connectivity
- Network testing and troubleshooting

## Learning Reference

This project follows networking concepts demonstrated in the [Campus Network Design & Implementation Cisco Packet Tracer video tutorial](https://www.youtube.com/watch?v=qIbhkmTB8Q8&list=PLvUOx2WG6R7PMM8UhMWevH75QzGyXOv4g&index=5).
