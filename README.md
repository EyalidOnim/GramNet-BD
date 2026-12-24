# GramNet-BD
A centralized multi-site networking infrastructure for rural public service institutions in Bangladesh, developed using Cisco Packet Tracer.

### A Secure and Centralized Networking Infrastructure for Union Parishad and Rural Public Service Institutions in Bangladesh

## Project Overview

**GramNet-BD** is a simulated centralized networking infrastructure designed to connect multiple rural public service institutions in Bangladesh through a central Head Office and a simulated ISP network.

The project was developed using **Cisco Packet Tracer** to demonstrate how a centralized network can support communication, resource sharing, and network services across geographically separated institutions.

The network connects four major locations:

- Head Office (HQ)
- Health Institution
- School Institution
- Agriculture Institution

A simulated ISP router provides WAN connectivity between these locations.

## Project Objectives

- Design a centralized multi-site network infrastructure.
- Establish communication between geographically separated institutions.
- Implement IPv4 addressing and subnetting.
- Configure VLANs for network segmentation at the Head Office.
- Enable inter-VLAN communication using Router-on-a-Stick.
- Implement dynamic routing using RIPv2.
- Configure centralized DNS, Web, FTP, and Email services.
- Provide wireless connectivity at the Head Office.
- Test connectivity and verify the functionality of network services.

## Technologies and Protocols

| Category | Technology |
|---|---|
| Network Simulation | Cisco Packet Tracer |
| Network Layer | IPv4 |
| Addressing | Subnetting and VLSM |
| Network Segmentation | VLAN |
| Inter-VLAN Routing | Router-on-a-Stick |
| Dynamic Routing | RIPv2 |
| WAN Connectivity | Serial Links |
| Name Resolution | DNS |
| Web Service | HTTP |
| File Transfer | FTP |
| Email Services | SMTP and POP3 |
| Wireless Networking | Wireless Access Point |

## Network Architecture

The network follows a centralized multi-site architecture.

The Head Office acts as the central location for network services. The Health, School, and Agriculture institutions connect to the simulated ISP router through separate WAN links.

### Connected Institutions

1. **Head Office (HQ):** Central network location containing servers, switches, wired devices, and wireless access.
2. **Health Institution:** A separate LAN for healthcare-related public service operations.
3. **School Institution:** A separate LAN for educational operations.
4. **Agriculture Institution:** A separate LAN for agricultural public service operations.
5. **Simulated ISP:** Provides WAN connectivity between the four institutional networks.

## VLAN Architecture at the Head Office

The Head Office network is divided into four VLANs:

| VLAN ID | VLAN Name | Network |
|---|---|---|
| 10 | WIRED | 192.168.10.0/28 |
| 20 | SERVERS | 192.168.10.16/29 |
| 30 | WIRELESS | 192.168.10.32/27 |
| 99 | MANAGEMENT | 192.168.10.64/29 |

Inter-VLAN routing is implemented using Router-on-a-Stick. Trunk links carry the required VLAN traffic between the Head Office router and switches.

## IP Addressing Plan

| Location | Network Address | Default Gateway |
|---|---|---|
| Head Office Wired | 192.168.10.0/28 | 192.168.10.1 |
| Head Office Servers | 192.168.10.16/29 | 192.168.10.17 |
| Head Office Wireless | 192.168.10.32/27 | 192.168.10.33 |
| Head Office Management | 192.168.10.64/29 | 192.168.10.65 |
| Health Institution | 192.168.20.0/24 | 192.168.20.1 |
| School Institution | 192.168.30.0/24 | 192.168.30.1 |
| Agriculture Institution | 192.168.40.0/24 | 192.168.40.1 |
| Simulated External Network | 192.168.50.0/29 | 192.168.50.1 |

Separate /30 subnets are used for the serial WAN links between the institutional routers and the simulated ISP router.

## Centralized Server Services

The Head Office hosts the main network services.

| Server | IP Address | Main Services |
|---|---|---|
| SRV1-DNS | 192.168.10.18 | DNS and HTTP |
| SRV2-WEB | 192.168.10.19 | HTTP |
| SRV3-FTP | 192.168.10.20 | FTP and HTTP |
| SRV4-EMAIL | 192.168.10.21 | SMTP, POP3, and HTTP |
| SRV5-EXTERNAL | 192.168.50.2 | HTTP |

The DNS server maintains domain records for the project's internal services, including:

- `www.gramnet.bd`
- `dns.gramnet.bd`
- `ftp.gramnet.bd`
- `mail.gramnet.bd`
- `external.gramnet.bd`

All institutional clients are configured to use the centralized DNS server.

## Routing Implementation

Dynamic routing is implemented using **RIPv2** across all five routers.

The configuration uses:

- RIPv2
- Disabled automatic summarization
- Network advertisements for the connected LAN and WAN networks

This allows the institutional networks to exchange routing information and communicate across the simulated WAN infrastructure.

## Network Testing and Results

The implemented network was tested to verify its main functionalities.

| Test | Result |
|---|---|
| Inter-institution connectivity | Successful |
| Inter-VLAN communication | Successful |
| Centralized DNS resolution | Successful |
| Web server accessibility | Successful |
| Website navigation links | Successful |
| FTP login and directory listing | Successful |
| FTP file upload | Successful |
| Email sending and receiving | Successful |
| Head Office wireless association | Successful |

The tests confirmed that the four institutional networks could communicate through the simulated WAN infrastructure and access the configured network services.

## Project Screenshots

Screenshots of the network topology, configurations, server services, and connectivity tests are available in the `Screenshots` directory.

### Network Topology

![GramNet-BD Network Topology](Screenshots/topology.png)

### VLAN Configuration

![VLAN Configuration](Screenshots/vlan-configuration.png)

### Server Configuration

![Server Configuration](Screenshots/server-configuration.png)

### Connectivity Testing

![Connectivity Testing](Screenshots/connectivity-tests.png)

## How to Open the Project

1. Download or clone this repository.
2. Install Cisco Packet Tracer.
3. Open the `GramNet-BD.pkt` file using Cisco Packet Tracer.
4. Explore the network topology, device configurations, and implemented services.

## Limitations and Future Improvements

This project is a simulated networking model developed for academic and educational purposes. The external network represents a simulated ISP environment and does not provide actual Internet connectivity.

Possible future improvements include:

- Implementing stronger network security and access control.
- Adding firewall and access control list (ACL) configurations.
- Introducing network monitoring and management.
- Expanding the architecture to support additional rural institutions.
- Exploring real-world deployment using appropriate networking equipment.

## Conclusion

GramNet-BD demonstrates the design and implementation of a centralized multi-site networking infrastructure for rural public service institutions in Bangladesh.

Through VLAN segmentation, dynamic routing, WAN connectivity, and centralized server services, the project provides a practical demonstration of enterprise networking concepts using Cisco Packet Tracer.

## Repository Structure

```text
GramNet-BD/
│
├── README.md
├── GramNet-BD.pkt
│
├── Documentation/
│   └── GramNet-BD-Lab-Report.pdf
│
└── Screenshots/
    ├── topology.png
    ├── vlan-configuration.png
    ├── server-configuration.png
    └── connectivity-tests.png
```

## Author

**Md. Eyalid Onim**  
B.Sc. in Computer Science and Engineering  
University of Creative Technology Chittagong (UCTC)

---

*Academic networking project developed using Cisco Packet Tracer.*
