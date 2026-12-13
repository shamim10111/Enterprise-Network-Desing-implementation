# Enterprise Network with OSPF, DHCP, NAT, ACL, and Inter-VLAN Routing

## Project Overview
This project is a Cisco Packet Tracer enterprise network that simulates a small multi-department organization with centralized services, VLAN segmentation, dynamic routing, internal access control, inter-VLAN routing, and internet connectivity.


## Topology
![Network Topology](TopologyDiagram.png)

## Files Included
- `Enterprise-Network-with-OSPF-DHCP-NAT-ACL.pkt` → Packet Tracer file
- `TopologyDiagram.png` → network topology image
- `README.md` → project documentation

The topology includes:

- Finance Department
- Server Room
- Sales Department
- Marketing Department
- Human Resources Department
- Edge Router connected to the ISP/Cloud

This lab was built to demonstrate practical networking skills in routing, switching, DHCP relay, NAT, ACLs, and enterprise-style subnet segmentation.

---

## Network Segmentation

| Department / Segment | Network | VLAN |
|---|---|---:|
| Finance | `192.168.10.0/24` | 10 |
| Server Room | `192.168.20.0/24` | 20 |
| Sales | `192.168.30.0/24` | 30 |
| Human Resources | `192.168.40.0/24` | 40 |
| Marketing | `192.168.50.0/24` | 50 |
| Switch Management (Sales/Marketing switch) | `192.168.60.0/24` | 60 |

### Transit Networks
- `10.10.11.0` → Main Router to Edge Router
- `10.10.10.0` → Router1 to Edge Router

---

## Core Services
The Server Room network is `192.168.20.0/24`, and the main server is configured with the static IP:

- **Server1:** `192.168.20.10`

The server provides the following services:

- **DHCP**
- **DNS**
- **HTTP**
- **HTTPS**

A centralized DHCP design was used, where the server distributes IP addresses to the other departments through configured DHCP pools.

Because the DHCP server is located in a separate subnet, **`ip helper-address`** was configured on the router interfaces facing the client networks.

---

## VLAN and Switching Design
Each department was placed in its own VLAN to provide logical segmentation and cleaner traffic separation.

Switch management IP addresses were also configured. For most switches, the management IP uses the second usable address in the subnet, for example:

- Finance switch management IP: `192.168.10.2`
- Server Room switch management IP: `192.168.20.2`
- Human Resources switch management IP: `192.168.40.2`

For the shared Sales/Marketing switch, a separate management subnet was created:

- **Management VLAN:** 60
- **Management Network:** `192.168.60.0`
- **Default Gateway:** `192.168.60.1`
- **Switch Management IP:** `192.168.60.2`

This keeps switch management traffic separate from user VLAN traffic.

---

## Inter-VLAN Routing
Inter-VLAN routing was implemented between **Sales** and **Marketing** using **Router-on-a-Stick**.

This was done by:

- placing Sales in VLAN 30
- placing Marketing in VLAN 50
- configuring a trunk link between the switch and the router
- using router subinterfaces for VLAN-based routing

This allows controlled communication between the two VLANs while preserving logical separation.

---

## Dynamic Routing
OSPF was configured on the routers to provide dynamic route exchange between the internal networks.

Using OSPF makes the topology more scalable and more realistic than relying only on static routes.

---

## Access Control
ACLs were implemented to protect sensitive departments.

### Human Resources protection
On the router interface leading to **Human Resources**, an outbound ACL was configured so that:

- no internal network can access HR
- **except the Server Room**

### Finance protection
On the router interface leading to **Finance**, an outbound ACL was configured so that:

- no internal network can access Finance
- **except the Server Room**

This simulates department-level access restriction while still allowing infrastructure access from the server subnet.

---

## NAT and Internet Connectivity
An edge router was added to simulate internet access.

- internal-facing interfaces were configured with `ip nat inside`
- the internet-facing interface was configured with `ip nat outside`

The edge router’s external interface obtains its IP address dynamically from the ISP using:
ip address dhcp

For internal client networks, NAT overload (PAT) was configured so multiple private hosts can access external networks by sharing the public IP assigned to the edge router by the ISP.



### Static NAT for the Web Server
Because the internal server hosts **HTTP** and **HTTPS** services, a static NAT mapping was configured so it can be reached externally:

- **Inside Local:** `192.168.20.10`
- **Inside Global:** `203.0.113.10`

This allows outside users to access the internal web server through a public IP, while the rest of the internal hosts use PAT/overload through the edge router’s ISP-assigned address.

---

## Key Features Implemented
- VLAN-based departmental segmentation
- Centralized DHCP server
- DHCP relay with `ip helper-address`
- Centralized DNS service
- HTTP/HTTPS web server hosting
- OSPF dynamic routing
- Router-on-a-Stick inter-VLAN routing
- Switch management IP addressing
- ACL-based internal access restriction
- NAT/PAT for internet access
- Static NAT for public-facing server access

---

## Skills Demonstrated
This project demonstrates hands-on experience with:

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- VLAN configuration
- Switch management design
- Inter-VLAN routing
- OSPF
- DHCP and DHCP relay
- DNS and web services
- ACL implementation
- NAT and Static NAT
- Basic enterprise network design

---

## Author
Built as a networking portfolio project to demonstrate practical enterprise routing, switching, segmentation, centralized services, and edge connectivity skills.
```
