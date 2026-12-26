# EWU Multi-Campus Network Design

An academic project developed using **Cisco Packet Tracer** as part of the CSE405 coursework at East West University.

## Project Overview

The EWU Multi-Campus Network Design is a computer networking project that demonstrates the design and implementation of a network infrastructure connecting six different campuses.

The network uses dynamic routing, centralized server services, and IP addressing to establish communication between multiple campuses. It also provides DHCP-based automatic IP configuration, DNS-based domain name resolution, and access to a centralized university web server.

## Academic Information

- **University:** East West University
- **Department:** Computer Science and Engineering (CSE)
- **Course Code:** CSE405
- **Course Title:** Computer Networks
- **Course Instructor:** Dr. Anisur Rahman
- **Designation:** Associate Professor, Department of CSE
- **Project Type:** Academic Course Project
- **Development Year:** 2026

## Technologies Used

- Cisco Packet Tracer
- OSPF (Open Shortest Path First)
- DHCP (Dynamic Host Configuration Protocol)
- DNS (Domain Name System)
- HTTP Web Server
- IPv4 Addressing and Subnetting
- HTML
- CSS

## Key Features

- Six-campus interconnected network topology
- Router-based campus connectivity
- Dynamic routing using OSPF
- Class C IPv4 addressing
- Centralized DHCP server configuration
- DNS configuration for domain name resolution
- Centralized university web server
- Inter-campus communication
- Network connectivity and troubleshooting tests

## Repository Structure

```text
EWU-Multi-Campus-Network-Design/
│
├── Packet-Tracer/
│   └── EWU_Network_Topology.pkt
│
├── Documentation/
│   └── CSE405_Project_Report.pdf
│
├── Screenshots/
│   ├── Network_Topology.png
│   ├── OSPF_Configuration.png
│   ├── DHCP_DNS_Configuration.png
│   ├── Connectivity_Test.png
│   └── Website.png
│
├── Website/
│   ├── index.html
│   └── ewu-campus.jpg
│
└── README.md
```

## Network Services

**OSPF Routing:** Implemented OSPF Process 1 in Area 0 to enable dynamic routing between the six campuses.

**DHCP Server:** Configured centralized DHCP services to provide automatic IP address allocation to campus devices.

**DNS Server:** Configured DNS to resolve `www.ewucampus.edu` to the university web server.

**Web Server:** Configured a centralized HTTP server hosting a custom university website.

## Testing and Verification

The network was tested through:

- Inter-campus connectivity using ping.
- Successful DHCP address allocation.
- DNS name resolution.
- Accessing the university website through `http://www.ewucampus.edu`.
- Connectivity verification between campus devices and centralized servers.

## Developer

**Irfanul Kader Ovi**

Computer Science and Engineering  
East West University

GitHub: [@Irfan-ovi](https://github.com/Irfan-ovi)

---

*Developed as an academic project for CSE405 – Computer Networks at East West University (2026).*
