# 🚦 Smart City Traffic Control System — IoT Network Design

A Cisco Packet Tracer-based Computer Networks project that models the network of a Smart City Traffic Control and Services Centre, finds the weak points in it, and proposes a safer, more reliable design that is ready for IoT devices like traffic signals, cameras and sensors.

## 📌 Project Overview

This project simulates one campus with six network areas:

- 🏢 Administration & Management Office
- 🛠️ IT & Technical Support Department (Server0)
- ☕ Café & Public Wi-Fi Area
- 🧾 Customer Service & Reception Area
- 🎮 Gaming & Entertainment Zone
- 🌍 Internet (DSL) Edge Segment

Three Cisco 2811 routers are connected one after another with serial links, and each router has two LANs behind it. Every zone uses its own switch (star topology), and the Café and Gaming zones also have wireless access points. Hosts get their IP settings dynamically through DHCP.

## 🏗️ Network Topology

```text
   Admin Office        IT Dept + Server0       Café + Public Wi-Fi
  192.168.6.0/24         192.168.4.0/24          192.168.2.0/24
       |                      |                        |
   [Switch4]              [Switch3]                [Switch5]
       |                      |                        |
   [Router1] ==Serial== [Router2] ==Serial== [Router3]
       |        12.0.0.0/8    |       11.0.0.0/8       |
   [Switch11]             [Switch2]               [Switch_4]
       |                      |                        |
 Internet / DSL         Gaming Zone            Customer Service
 192.168.5.0/24        192.168.3.0/24           192.168.1.0/24
```

## ⚙️ Main Components

| Device | Qty | Purpose |
| --- | --- | --- |
| Cisco 2811 Router | 3 | Inter-zone routing, DHCP, Cisco CME voice, OSPF |
| Catalyst 2960-24TT Switch | 6 | Access switching for each zone |
| Wireless Access Point | 2 | SSIDs `cafe` and `goody` |
| Server0 (192.168.4.10) | 1 | HTTP/HTTPS, SMTP/POP3, TFTP, Syslog |
| DSL Modem | 1 | Internet connection |
| Cisco 7960 IP Phone | 4 | VoIP through Cisco CME |
| PCs / Laptops / Printers | 9 / 12 / 3 | End devices |

## 🔢 IP Addressing

| Zone | Subnet | Gateway |
| --- | --- | --- |
| Customer Service & Reception | 192.168.1.0/24 | 192.168.1.1 |
| Café & Public Wi-Fi | 192.168.2.0/24 | 192.168.2.1 |
| Gaming & Entertainment | 192.168.3.0/24 | 192.168.3.1 |
| IT & Technical Support | 192.168.4.0/24 | 192.168.4.1 |
| Internet / DSL Edge | 192.168.5.0/24 | 192.168.5.1 |
| Administration & Management | 192.168.6.0/24 | 192.168.6.1 |
| WAN R1–R2 (as built) | 12.0.0.0/8 | – |
| WAN R2–R3 (as built) | 11.0.0.0/8 | – |

> The `/8` serial links waste addresses and use public ranges like private ones. The report recommends `/30` links (`10.0.0.0/30`, `10.0.0.4/30`, and `10.0.0.8/30` for a new ring link).

## 🧩 Proposed VLAN Plan

| VLAN | Name | Subnet |
| --- | --- | --- |
| 10 | CUSTOMER | 192.168.1.0/24 |
| 20 | PUBLIC-WIFI | 192.168.2.0/24 |
| 30 | GAMING | 192.168.3.0/24 |
| 40 | IT-SERVERS | 192.168.4.0/24 |
| 50 | INTERNETEDGE | 192.168.5.0/24 |
| 60 | ADMIN | 192.168.6.0/24 |
| 70 | IOT-TRAFFIC (new) | 192.168.7.0/24 |
| 99 | MGMT (new) | 192.168.99.0/24 |
| 100 | VOICE (new) | 192.168.100.0/24 |

Inter-VLAN routing is planned with 802.1Q trunks and router sub-interfaces (router-on-a-stick).

## 🛣️ Routing

The design uses **OSPF (process 1, area 0)** with router IDs `1.1.1.1`, `2.2.2.2` and `3.3.3.3`.

Issues found in the original Packet Tracer file:

* Router1 and Router3 advertise the wrong serial networks, so OSPF neighbours cannot form properly
* Connectivity works only because of static routes, which cannot react to link failures
* Leftover empty `router rip` blocks and unused OSPF network statements
* Router2 is a single point of failure because the routers are in a line

Recommended fixes: advertise the correct serial networks, make LAN interfaces passive, remove the static routes, inject a default route from Router1, enable OSPF MD5 authentication, and connect the unused serial ports to form a ring.

## 🔑 Key Features

* Six separate LAN zones with their own subnets
* DHCP-based dynamic IP addressing
* Wired and wireless connectivity
* VoIP with Cisco CME
* OSPF dynamic routing
* VLAN segmentation plan with a dedicated IoT VLAN
* Hierarchical design that can grow with the city

## 👨‍💻 Team Contribution

| Member | Contribution |
| --- | --- |
| **Sajal Rahman** | Packet Tracer lab implementation, network architecture design, topology diagram, configuration and simulation |
| **Redwan Kabir Rabbi** | Assignment writing, theoretical explanation, research and documentation |

## 🧪 Testing

Connectivity and configuration can be checked in Packet Tracer using:

```bash
ping <destination-ip>
show ip interface brief
show ip route
show ip ospf neighbor
show vlan brief
```

## 🔐 Security Considerations

Problems found in the existing setup:

* No enable secret and no vty passwords on routers and switches
* Everything is in VLAN 1 with no ACLs, so Café guests can reach the IT server
* Open DHCP and no IP phone security
* Plain-text HTTP and TFTP
* No firewall at the DSL edge

Recommended protections:

* VLAN segmentation with ACLs and firewall rules
* SSH v2, strong passwords and password encryption
* DHCP snooping, Dynamic ARP Inspection and port security
* WPA2/WPA3 with a separate guest SSID and client isolation
* OSPF authentication
* IPsec VPN between sites

## 🚀 Future Improvements

* Wi-Fi 6 access points with a wireless controller
* PoE switches for IP phones and access points
* Layer-3 core switch and Gigabit/fiber uplinks
* Next-generation firewall at the DSL edge
* Redundant servers with DNS, DHCP and NTP
* QoS for voice and IoT traffic
* Real IoT devices for traffic signals, cameras and sensors

## 🛠️ Technologies Used

* Cisco Packet Tracer
* Cisco 2811 Routers
* Catalyst 2960 Switches
* Wireless Access Points
* OSPF, DHCP, VLAN, TCP/IP
* HTTP/HTTPS, SMTP/POP3, TFTP, Syslog
* Cisco CME (VoIP)

## 📂 Project Files

```text
📁 Smart-City-Traffic-Control-Network
│
├── 📄 README.md
├── 📦 smart_City.pkt
└── 📄 Assignment_SmartCity_Updated_NEW.pdf
```

## 🎓 Academic Project

**Course:** CIS211 — Computer Networks
**Department:** Computing and Information System
**Faculty:** Science and Information Technology
**University:** Daffodil International University
**Section:** 23-C

## 👥 Team

**Team Members:**

* Sajal Rahman
* Redwan Kabir Rabbi

## 📜 License

This project was created for academic and educational purposes.
