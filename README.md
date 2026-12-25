# Advanced Network Project

**Enterprise Network Design & Implementation — Cisco Packet Tracer**

A multi-building enterprise network designed to provide structured connectivity, VLAN-based segmentation, inter-VLAN routing, centralized network services, access control, NAT, and high availability.

> **Author:** Mohamed Ibrahim Eldesouky

---

## Table of Contents

- [Project Overview](#project-overview)
- [Network Scope](#network-scope)
- [Design Goals](#design-goals)
- [IP Addressing Plan](#ip-addressing-plan)
- [VLAN Assignment](#vlan-assignment)
- [Network Configuration](#network-configuration)
  - [DHCP](#dhcp)
  - [Inter-VLAN Routing and Static Routes](#inter-vlan-routing-and-static-routes)
  - [Access Control Lists](#access-control-lists)
  - [Port Security](#port-security)
  - [NAT/PAT](#natpat)
- [Servers and Network Services](#servers-and-network-services)
- [Redundancy and High Availability](#redundancy-and-high-availability)
- [Verification](#verification)
- [Project Summary](#project-summary)

---

## Project Overview

This project involves designing and implementing an enterprise network spanning **three buildings**, each containing **three floors**. Each floor is assigned its own subnet and VLAN to organize traffic and support network segmentation.

The design provides connectivity across buildings and floors, automated IP address assignment, access to shared network services, traffic filtering, and redundant network paths.

## Network Scope

| Component | Quantity | Role |
|---|---:|---|
| Buildings | 3 | Separate building networks |
| Floors | 9 | Three floors per building |
| Multilayer switches | 6 | Inter-VLAN routing and aggregation |
| Access switches | 9 | End-device connectivity; one per floor |
| Edge routers | 3 | WAN/Internet connectivity and NAT; one per building |
| VLANs | 9 | One VLAN per floor |
| Servers | Multiple per building | DHCP, DNS, FTP, HTTP, and file sharing |

## Design Goals

- **High availability:** redundant links and gateway redundancy using HSRP/VRRP.
- **Network security:** VLAN segmentation, extended ACLs, and switch port security.
- **Scalability:** structured IP addressing for each building and floor.
- **Service availability:** DHCP, DNS, FTP, HTTP, and file-sharing services in all buildings.

## IP Addressing Plan

Each floor uses a dedicated `/28` subnet (`255.255.255.240`). The table below follows the addressing plan in the project documentation.

| Building | Floor | Network | Subnet Mask | Gateway | DNS Server |
|---|---|---|---|---|---|
| Building 1 | Floor 1 | `192.168.15.0/28` | `255.255.255.240` | `192.168.15.1` | `192.168.15.10` |
| Building 1 | Floor 2 | `192.168.16.0/28` | `255.255.255.240` | `192.168.16.1` | `192.168.16.10` |
| Building 1 | Floor 3 | `192.168.17.0/28` | `255.255.255.240` | `192.168.17.1` | `192.168.17.10` |
| Building 2 | Floor 1 | `192.168.18.0/28` | `255.255.255.240` | `192.168.18.1` | `192.168.18.10` |
| Building 2 | Floor 2 | `192.168.19.0/28` | `255.255.255.240` | `192.168.19.1` | `192.168.19.10` |
| Building 2 | Floor 3 | `192.168.20.0/28` | `255.255.255.240` | `192.168.20.1` | `192.168.20.10` |
| Building 3 | Floor 1 | `192.168.21.0/28` | `255.255.255.240` | `192.168.21.1` | `192.168.21.10` |
| Building 3 | Floor 2 | `192.168.22.0/28` | `255.255.255.240` | `192.168.22.1` | `192.168.22.10` |
| Building 3 | Floor 3 | `192.168.23.0/28` | `255.255.255.240` | `192.168.23.1` | `192.168.23.10` |

## VLAN Assignment

A separate VLAN is assigned to every floor.

| VLAN ID | VLAN Name | Assigned Location | Network |
|---:|---|---|---|
| 10 | `Building1_Floor1` | Building 1 – Floor 1 | `192.168.15.0/28` |
| 20 | `Building1_Floor2` | Building 1 – Floor 2 | `192.168.16.0/28` |
| 30 | `Building1_Floor3` | Building 1 – Floor 3 | `192.168.17.0/28` |
| 40 | `Building2_Floor1` | Building 2 – Floor 1 | `192.168.18.0/28` |
| 50 | `Building2_Floor2` | Building 2 – Floor 2 | `192.168.19.0/28` |
| 60 | `Building2_Floor3` | Building 2 – Floor 3 | `192.168.20.0/28` |
| 70 | `Building3_Floor1` | Building 3 – Floor 1 | `192.168.21.0/28` |
| 80 | `Building3_Floor2` | Building 3 – Floor 2 | `192.168.22.0/28` |
| 90 | `Building3_Floor3` | Building 3 – Floor 3 | `192.168.23.0/28` |

Inter-VLAN routing is performed by the multilayer switches.

## Network Configuration

The following are configuration examples from the project documentation. They illustrate the main configurations and are not intended to be complete configurations for every device.

### DHCP

DHCP pools provide automatic IP address assignment. Each floor has its own pool, subnet, default gateway, and DNS server.

```cisco
ip dhcp pool Building1_Floor1
 network 192.168.15.0 255.255.255.240
 default-router 192.168.15.1
 dns-server 192.168.15.10

ip dhcp pool Building1_Floor2
 network 192.168.16.0 255.255.255.240
 default-router 192.168.16.1
 dns-server 192.168.16.10

ip dhcp pool Building1_Floor3
 network 192.168.17.0 255.255.255.240
 default-router 192.168.17.1
 dns-server 192.168.17.10
```

The documentation describes DHCP servers distributed across all three buildings, with dedicated pools for the floors.

### Inter-VLAN Routing and Static Routes

Static routes are documented on the multilayer switches to provide connectivity between the floor networks.

```cisco
! Building 1 – inter-floor static routes
ip route 192.168.15.0 255.255.255.240 192.168.15.1
ip route 192.168.16.0 255.255.255.240 192.168.16.1
ip route 192.168.17.0 255.255.255.240 192.168.17.1

! Building 2 – inter-floor static routes
ip route 192.168.18.0 255.255.255.240 192.168.18.1
ip route 192.168.19.0 255.255.255.240 192.168.19.1
ip route 192.168.20.0 255.255.255.240 192.168.20.1

! Building 3 – inter-floor static routes
ip route 192.168.21.0 255.255.255.240 192.168.21.1
ip route 192.168.22.0 255.255.255.240 192.168.22.1
ip route 192.168.23.0 255.255.255.240 192.168.23.1
```

### Access Control Lists

An extended ACL example controls FTP access to the server `192.168.15.100`:

- Host `192.168.15.2` is permitted to access FTP.
- Host `192.168.15.3` is denied FTP access.
- Other IP traffic is permitted by the final rule shown.

```cisco
! ACL 101 – FTP access control
access-list 101 permit tcp host 192.168.15.2 host 192.168.15.100 eq ftp
access-list 101 deny   tcp host 192.168.15.3 host 192.168.15.100 eq ftp
access-list 101 permit ip any any

! Apply the ACL inbound on interface GigabitEthernet 0/0
interface GigabitEthernet 0/0
 ip access-group 101 in
```

### Port Security

Port security is applied to access switch ports to limit the MAC addresses allowed to connect. Sticky MAC learning dynamically learns and saves MAC addresses.

```cisco
interface FastEthernet 0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
```

| Setting | Value | Purpose |
|---|---|---|
| Maximum MAC addresses | `2` | Allows up to two MAC addresses on the port |
| Violation mode | `restrict` | Drops violating frames and logs a warning while the port stays up |
| Sticky MAC | Enabled | Dynamically learns and saves MAC addresses to the running configuration |

### NAT/PAT

NAT is configured on the edge routers to allow internal devices to access external networks using a shared public IP address. The following is the Building 1 example from the documentation.

```cisco
! Define inside and outside interfaces
interface GigabitEthernet 0/0
 ip nat inside
 ip address 192.168.15.1 255.255.255.240

interface GigabitEthernet 0/1
 ip nat outside
 ip address <public-ip> 255.255.255.0

! Define the ACL for NAT
access-list 1 permit 192.168.15.0 0.0.0.15
access-list 1 permit 192.168.16.0 0.0.0.15
access-list 1 permit 192.168.17.0 0.0.0.15

! Enable PAT (NAT overload)
ip nat inside source list 1 interface GigabitEthernet 0/1 overload
```

Replace `<public-ip>` with the actual public-facing interface address when adapting this example. The documentation states that NAT is configured on all three edge routers.

## Servers and Network Services

Servers are distributed across all three buildings. The documented services are:

| Service | Protocol / Port | Purpose | Availability |
|---|---|---|---|
| DHCP | UDP 67/68 | Automatic IP address assignment | All buildings |
| DNS | UDP/TCP 53 | Domain-name-to-IP resolution | All buildings |
| FTP | TCP 21 | File transfer between devices and servers | All buildings |
| HTTP | TCP 80 | Internal and external web hosting | All buildings |
| File Sharing | SMB/CIFS | Shared network drives and resource access | All buildings |

## Redundancy and High Availability

The design includes redundancy at physical, data-link, network, and application levels.

### Physical Redundancy

- Redundant uplinks between access switches and multilayer switches.
- Dual connections from multilayer switches to edge routers.
- Spanning Tree Protocol (STP) prevents switching loops while retaining redundant paths.

### Gateway Redundancy — HSRP/VRRP

HSRP or VRRP provides a virtual gateway IP for each VLAN. If the active gateway fails, the standby multilayer switch can take over.

Example HSRP configuration for VLAN 10:

```cisco
! Active multilayer switch – VLAN 10
interface Vlan10
 ip address 192.168.15.2 255.255.255.240
 standby 10 ip 192.168.15.1
 standby 10 priority 110
 standby 10 preempt

! Standby multilayer switch – VLAN 10
interface Vlan10
 ip address 192.168.15.3 255.255.255.240
 standby 10 ip 192.168.15.1
 standby 10 priority 100
 standby 10 preempt
```

| Mechanism | Layer | Benefit |
|---|---|---|
| Redundant links | Physical / Data Link | A single link failure should not isolate a floor or building |
| STP | Data Link | Prevents loops and supports an alternate path |
| HSRP/VRRP | Network | Provides a virtual gateway for end devices |
| Distributed servers | Application | Avoids dependence on one server for all services |

## Verification

The project documentation includes Packet Tracer screenshots showing the network topology and connectivity tests. The documented checks include:

- ICMP ping tests between network devices and subnets.
- Access to the FTP service.
- Connectivity to network services.
- Network-wide connectivity across the topology.

For a fresh deployment or reproduction, verify the following on the relevant devices:

```cisco
show ip interface brief
show vlan brief
show ip route
show access-lists
show port-security
show standby brief
show ip nat translations
```

These are suggested verification commands for reviewing the configurations described in the project.

## Project Summary

| Area | Implementation |
|---|---|
| Infrastructure | 6 multilayer switches, 9 access switches, and 3 edge routers across 3 buildings |
| IP addressing | Nine `/28` floor subnets (`192.168.15.0`–`192.168.23.0`) |
| DHCP | Distributed DHCP services with per-floor pools |
| VLAN segmentation | Nine VLANs (10–90), one per floor |
| Routing | Inter-VLAN routing and documented static routes |
| ACL | Extended ACLs controlling host access to services such as FTP |
| Port security | Sticky MAC, maximum of two addresses, restrict violation mode |
| NAT | PAT (overload) on edge routers |
| Services | DHCP, DNS, FTP, HTTP, and file sharing |
| Redundancy | Redundant links, STP, and HSRP/VRRP |

---

## Notes

- This README is a Markdown conversion of the supplied **Advanced Network Project Technical Documentation**.
- Configuration snippets are examples included in the source document; they are not full device configurations.
- The NAT example contains the placeholder `<public-ip>`, which must be replaced with the actual address in a real configuration.
- The original document includes Packet Tracer topology and connectivity screenshots. Add the relevant `.pkt` project file and screenshots to this repository if you want visitors to reproduce and inspect the implementation.

## Repository Contents

A suggested GitHub repository structure:

```text
Advanced-Network-Project/
├── README.md
├── packet-tracer/
│   └── advanced-network-project.pkt
└── screenshots/
    ├── network-topology.png
    └── connectivity-tests.png
```

*The `.pkt` file and screenshots above are suggested repository assets; include them only if you have them.*
