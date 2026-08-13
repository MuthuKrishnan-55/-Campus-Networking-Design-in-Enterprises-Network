# Albion University Campus Network

A two-campus enterprise network built in **Cisco Packet Tracer**, implementing a three-tier hierarchical design with VLAN segmentation, router-based DHCP, Router-on-a-Stick inter-VLAN routing, and RIPv2 WAN routing.

![Topology](images/topology.png)
*Full topology as built in Packet Tracer — Main Campus (Buildings A/B/C), Branch Campus (Faculty of Health & Sciences), and the externally hosted email server on the cloud.*

## Case Study

Albion University operates two campuses 20 miles apart.

- **Main Campus** — three buildings:
  - **Building A**: Administrative Staff, HR, Finance, Business
  - **Building B**: Engineering & Computing, Arts & Design
  - **Building C**: Student Labs, IT (also hosts the university's internal web and FTP servers)
- **Branch Campus** — Faculty of Health & Sciences, split into Staff and Student Lab departments
- An **email server** is hosted externally on the cloud

**Requirements:**
- Each department/faculty sits on its own VLAN and IP subnet
- Access switches enforce VLAN membership and port security
- RIPv2 provides routing between the Main and Branch routers; the external server segment is reachable via routing to the cloud
- Building A devices obtain addressing dynamically from a router-based DHCP server

## Network Design

The build follows the standard three-tier hierarchical model, with all inter-VLAN routing centralized at the Core.

| Layer | Hardware | Role |
|---|---|---|
| **Core** | Cisco 2911 Routers (×3: Main Campus, Branch Campus, Cloud) | Inter-campus/WAN transport, terminates all inter-VLAN routing |
| **Distribution** | Cisco 3650-24PS Multilayer Switches (×2: Main, Branch) | Aggregates access switches, trunks all VLANs up to the Core router |
| **Access** | Cisco 2960-24TT L2 Switches (one per department) | End-device connectivity, VLAN assignment, port security |

## VLAN & IP Addressing

| Campus | Department / Faculty | Building | VLAN | Subnet |
|---|---|---|---|---|
| Main | Administrative Staff | A | 10 | 192.168.1.0/24 |
| Main | Human Resources | A | 20 | 192.168.2.0/24 |
| Main | Finance | A | 30 | 192.168.3.0/24 |
| Main | Business | A | 40 | 192.168.4.0/24 |
| Main | Engineering & Computing | B | 50 | 192.168.5.0/24 |
| Main | Arts & Design | B | 60 | 192.168.6.0/24 |
| Main | Student Labs | C | 70 | 192.168.7.0/24 |
| Main | IT Department | C | 80 | 192.168.8.0/24 |
| Branch | Staff (Health & Sciences) | Branch Bldg | 90 | 192.168.9.0/24 |
| Branch | Student Lab (Health & Sciences) | Branch Bldg | 100 | 192.168.10.0/24 |

### WAN Links

| Link | Network | Notes |
|---|---|---|
| Main Campus Router ↔ Branch Campus Router | 10.10.10.0/30 | Serial, RIPv2 |
| Main Campus Router ↔ Cloud Router | 10.10.10.4/30 | Serial, clock rate 64000 on DCE end |
| Cloud Router ↔ Email Server | 20.0.0.0/30 | Server: 20.0.0.2, Gateway: 20.0.0.1 |

## Key Configuration

**VLAN + access port (per department switch):**
```
interface range fastEthernet 0/1 - 24
switchport mode access
switchport access vlan 10
```

**Trunk to Core router (Distribution switch uplink):**
```
interface gigabitEthernet 1/0/1
switchport trunk encapsulation dot1q
switchport mode trunk
```

**Inter-VLAN routing — sub-interface per VLAN (Core router):**
```
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.0
```

**DHCP pool (per department):**
```
service dhcp
ip dhcp pool admin_pool
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.1.1
```

**RIPv2 (Main Campus Router):**
```
router rip
version 2
network 192.168.1.0
network 192.168.2.0
...
network 192.168.8.0
network 10.10.10.0
network 10.10.10.4
```

**Serial link clock rate (DCE end):**
```
interface serial 0/1/1
clock rate 64000
```

> **Note:** The case study specifies a *static* route for the externally hosted email server. This build advertises the cloud segment via RIPv2 instead for simplicity — both achieve reachability, but a static route on the Main Campus Router pointing to 20.0.0.0/30 is the strict-compliance alternative.

## Verification

- [x] All interfaces up (`no shutdown`), links green after L3 switches powered and clock rates applied
- [x] DHCP leasing successful in every VLAN (e.g., a Branch Staff PC receives `192.168.9.2`)
- [x] Intra-campus inter-VLAN connectivity (e.g., VLAN 90 ↔ VLAN 100)
- [x] Inter-campus connectivity after RIPv2 (Branch host ↔ Main host)
- [x] External server reachable (Branch host → `20.0.0.2`)

## Repository Contents

```
.
├── README.md
├── images/
│   └── topology.png              # Network topology diagram
├── Albion_University_Campus_Network_Report.docx   # Full project report
└── Albion-University.pkt         # Packet Tracer file (add your .pkt export here)
```

## Requirements

- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) 8.x

## Getting Started

1. Clone the repository.
2. Open `Albion-University.pkt` in Packet Tracer.
3. Use simulation/realtime mode to test connectivity with `ping` from any end device.

## License

For educational use as part of an enterprise networking coursework project.
