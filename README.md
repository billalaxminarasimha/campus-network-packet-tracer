# campus-network-packet-tracer
Multi-zone campus network designed in Cisco Packet Tracer with VLANs, OSPF, DHCP, NAT, port security and ACLs.


## Network Zones
- Department Block (Floors 1–4)
- Data Center
- Admin Block (Floors 1–3)
- Conference Room

## Features Implemented
- VLANs and trunking
- Port security (MAC-based)
- OSPF (Area 0) dynamic routing
- DHCP with ip helper-address and a central DHCP server
- NAT to an ISP router
- Access Control Lists (ACLs)

## Network Topology
![Network topology](topology.png)
  
## IP Addressing

**Department Block**
- Reception: 10.0.0.0/8
- Admin: 11.0.0.0/8
- CS Students: 12.0.0.0/8
- CS Teachers: 13.0.0.0/8
- CS Research Lab: 14.0.0.0/8
- ES Students: 15.0.0.0/8
- ES Teachers: 16.0.0.0/8
- ES Research Lab: 17.0.0.0/8
- Principal: 18.0.0.0/8
- Office Staff: 19.0.0.0/8

**Admin Block**
- Teachers Common Room: 20.0.0.0/8
- Exam Department: 21.0.0.0/8
- Logistics: 22.0.0.0/8

**Conference Room**
- Management: 23.0.0.0/8
- Teachers: 24.0.0.0/8

**Data Center**
- Teachers Server: 192.168.10.0/24
- Student Server: 192.168.20.0/24
- Admin Server: 192.168.30.0/24
- Exam Server: 192.168.40.0/24

## Access Conditions

**Teachers Server** can be accessed only by:
- CS Teachers, ES Teachers and Principal
- Teachers Common Room

**Student Server** can be accessed only by:
- CS Students and ES Students

**Admin Server** can be accessed only by:
- Reception, Admin, Principal and Office Staff
- CS Research Lab and ES Research Lab
- Logistics

**Exam Server** can be accessed only by:
- Principal
- Exam Department

**ISP Router**
- All departments, including the Conference Room, can reach it.
- The Data Center cannot.

## How to Test
Open a PC, go to Desktop, then Command Prompt, and ping a server. It should reply only if that department is listed above. For example, a CS Student can reach the Student Server but not the Exam Server.
## Project Files

- [Download Packet Tracer Project](./College%20Project.pkt)
- [View Project Documentation](./College%20Project%20Documentation.docx)

## How to Run
Open the `.pkt` file in Cisco Packet Tracer 9.x.

## Author
Billa Laxminarasimha – [www.linkedin.com/in/billa-laxminarasimha-b95297317]
