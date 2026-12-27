# FCAI Campus Network (Cisco Packet Tracer)

A network design for the Faculty of Computers and Artificial Intelligence (FCAI) and its head office (HQ), built in Cisco Packet Tracer for my Computer Networks final project.

One `192.168.1.0/24` network split into eight VLANs, FLSM subnetting, DHCP from a dedicated server in the FCAI branch and from the HQ router, a DNS server, EIGRP between the two sites, inter-VLAN routing through multilayer switch SVIs and router-on-a-stick, and SSH for remote management.

![Network topology](topology.png)

## What is in this repo

| File | What it is |
|---|---|
| [`Final Project-Network.pkt`](Final%20Project-Network.pkt) | The Packet Tracer file: the full topology with every device configured. Open it in Cisco Packet Tracer. |
| [`FCAI_Network_Report.pdf`](FCAI_Network_Report.pdf) | The 7-page report: design strategy, hardware, VLAN and addressing plan, DHCP, DNS, EIGRP, inter-VLAN routing, multilayer switching and SSH. |
| [`computer network project.pdf`](computer%20network%20project.pdf) | The assignment brief the project was built against. |
| [`Search.pdf`](Search.pdf) | The three points the section asked us to be able to explain: assigning an IP to the multilayer switch, EIGRP, and remote access over SSH. |
| [`vlan-subnet-table.jpeg`](vlan-subnet-table.jpeg) | My subnet plan: the eight /27 ranges and the VLAN each one belongs to. |
| [`topology.png`](topology.png) | The topology diagram, taken from the report. |

## The design

The FCAI branch follows the three-tier hierarchical model: core, distribution and access. It has two floors. Floor 1 holds LAB3 (VLAN 10) and the Training Center (VLAN 20); floor 2 holds LAB1 (VLAN 30) and LAB2 (VLAN 40). Each lab and the training center has 30 computers on two access-layer switches, as the brief specifies.

The HQ is smaller, so it uses a two-tier design. The projects building has the IT department (VLAN 50) and HR (VLAN 60), two computers each on one access switch. The head office building has one access switch connected straight to the HQ router, with the project manager on VLAN 70 and the team leader on VLAN 80.

The two sites are joined router to router over a serial link (Cisco 2811 routers, serial DCE and DTE cables), and EIGRP carries the routes between them.

Devices used:

- Cisco 2811 routers for WAN communication and routing between FCAI and HQ
- Cisco 3560 multilayer switches for Layer 3 switching and inter-VLAN routing in the FCAI branch
- Cisco 2960 switches for access-layer connectivity
- A DHCP server and a DNS server
- PCs for the end users
- Copper straight-through cables inside the LAN, serial DCE/DTE between the routers

## VLANs and IP addressing

Fixed Length Subnet Mask (FLSM) on `192.168.1.0/24`: the network is cut into eight equal `/27` subnets, each with 30 usable host addresses. Every VLAN is its own broadcast domain.

| VLAN | Department | Subnet | Gateway |
|---|---|---|---|
| 10 | LAB3 | 192.168.1.0/27 | 192.168.1.1 |
| 20 | Training Center | 192.168.1.32/27 | 192.168.1.33 |
| 30 | LAB1 | 192.168.1.64/27 | 192.168.1.65 |
| 40 | LAB2 | 192.168.1.96/27 | 192.168.1.97 |
| 50 | IT Department | 192.168.1.128/27 | 192.168.1.129 |
| 60 | HR Department | 192.168.1.160/27 | 192.168.1.161 |
| 70 | Project Manager | 192.168.1.192/27 | 192.168.1.193 |
| 80 | Team Leader | 192.168.1.224/27 | 192.168.1.225 |

### A note on the base network

The brief asks for `192.168.1.0/29`. A `/29` gives six usable addresses, so it cannot carry eight VLANs of 30 hosts each. I subnetted `192.168.1.0/24` into eight `/27` subnets instead, and that is what the report and the `.pkt` file use.

## DHCP

- A dedicated DHCP server in the FCAI branch hands out addresses for VLAN 10, 20, 30 and 40.
- The HQ router runs DHCP for VLAN 50, 60, 70 and 80.
- Each scope delivers the address, subnet mask, default gateway and DNS server address, so nothing on the client side is typed by hand.

## DNS

A DNS server resolves hostnames to IP addresses, so users reach resources by name instead of by number: `www.fcai.com` and `mail.fcai.local` are the records used in the design.

## EIGRP

EIGRP runs on the routers of both sites, so each side learns the other's networks without static routes:

```
router eigrp 10
 network 192.168.1.0
 no auto-summary
```

Routes learned this way show up in the routing table with a `D`.

## Inter-VLAN routing

Two methods, both required by the brief:

**FCAI branch: multilayer switching.** The 3560 switches run `ip routing` and hold an SVI per VLAN, which acts as the default gateway for that VLAN.

```
ip routing
interface vlan 10
 ip address 192.168.1.1 255.255.255.224
 no shutdown
```

**HQ: router-on-a-stick.** The switch-to-router link is a trunk, and the router has a subinterface per VLAN with 802.1Q encapsulation.

```
interface fa0/0.70
 encapsulation dot1Q 70
 ip address 192.168.1.193 255.255.255.224
```

## SSH remote access

Routers and switches are managed over SSH rather than Telnet: set the hostname and domain name, create a local user, generate the RSA keys, and allow SSH on the VTY lines.

```
hostname R1
ip domain-name fcai.com
username admin secret 1234
crypto key generate rsa
```

## What is not in the report

The report shows representative configuration examples for each technology. It does not export the full running configuration of every device; the `.pkt` file holds the complete configuration that was actually built.

## Author

Mohamed Nady Mousa — Computer Networks final project, Faculty of Computers and Artificial Intelligence (FCAI), Beni-Suef National University.
