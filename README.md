# Enterprise Multi-Site Network Topology

This project simulates a secure, multi-site enterprise network infrastructure using Cisco Packet Tracer. It features a robust WAN core utilizing OSPF routing, a centralized DHCP architecture using relay agents, and strict traffic isolation enforced by Extended Access Control Lists (ACLs). This topology is designed to demonstrate scalable routing, efficient IP address management, and zero-trust internal security principles.

Cisco Packet Tracer version: 8.2.2.400

## Network Architecture & Topology

The physical layout consists of four distinct sites connected via a redundant ring WAN topology. 

* **Core Hardware:** 4x Cisco ISR4331 Routers (equipped with NIM-2T serial modules) and 4x Cisco Catalyst 3560 Multilayer Switches.
* **WAN Connectivity:** Routers are linked via Serial DCE/DTE connections simulating leased lines, utilizing `/30` point-to-point subnets to conserve IP space.
* **LAN Connectivity:** End devices (PCs, laptops, printers, and a wireless access point) connect to local multilayer switches, which uplink to their respective site routers via Gigabit Ethernet.

## IP Addressing Scheme

### Local Area Networks (LANs)
| Site / Department | Router Gateway (Gi0/0/0) | Subnet | DHCP Pool Scope |
| :--- | :--- | :--- | :--- |
| **Documents Room** | `192.168.10.1` | `192.168.10.0/24` | `192.168.10.2` – `.254` |
| **DHCP Server Room** | `192.168.20.1` | `192.168.20.0/24` | `192.168.20.11` – `.254` |
| **Office** | `192.168.30.1` | `192.168.30.0/24` | `192.168.30.2` – `.254` |
| **Lobby** | `192.168.40.1` | `192.168.40.0/24` | `192.168.40.2` – `.254` |

*Note: The Centralized DHCP Server is statically assigned to `192.168.20.10`.*

### Wide Area Network (WAN) Links
| Link Path | Network Subnet | Interface Assignments |
| :--- | :--- | :--- |
| **Router0 ↔ Router1** | `10.1.1.0/30` | R0 (Se0/1/0): `.1` <br> R1 (Se0/1/0): `.2` |
| **Router1 ↔ Router3** | `10.1.1.4/30` | R1 (Se0/1/1): `.5` <br> R3 (Se0/1/0): `.6` |
| **Router3 ↔ Router2** | `10.1.1.8/30` | R3 (Se0/1/1): `.9` <br> R2 (Se0/1/0): `.10` |
| **Router2 ↔ Router0** | `10.1.1.12/30` | R2 (Se0/1/1): `.13` <br> R0 (Se0/1/1): `.14` |

## Protocols and Technologies Implemented

### 1. Open Shortest Path First (OSPF) Routing
Dynamic routing is handled via Single-Area OSPF (Area 0). All four routers advertise both their connected `/30` WAN links and their respective `/24` LAN subnets into the OSPF process. This ensures end-to-end reachability across the ring and allows the routing table to dynamically recalculate paths if a serial link fails.

### 2. Centralized DHCP via Relay Agents
To minimize management overhead, all IP allocation is handled by a single server (`192.168.20.10`) located in the Server Room. 
* **DHCP Relay:** Router0, Router2, and Router3 are configured with the `ip helper-address 192.168.20.10` command on their inbound LAN interfaces. 
* **Mechanics:** This intercepts local Layer 2 broadcast requests (`255.255.255.255`) from endpoints and forwards them as unicast packets to the central server, allowing the Lobby, Office, and Documents Room to automatically pull dynamic IPs.

### 3. Extended Access Control Lists (ACLs)
Strict internal isolation policies are enforced using Extended ACLs (List `100`) applied `inbound` on the LAN-facing gateway interfaces. This drops unauthorized traffic at the source, preserving router CPU processing and WAN bandwidth.
* **Policy:** The Lobby network (`192.168.40.0/24`) is strictly isolated for guest use. It is permitted to reach the Server Room (for DHCP/DNS) and external traffic, but is explicitly denied access to the internal Documents Room and Office networks.
* **Configuration:** `deny` rules block `40.0` to `10.0`/`30.0` (and vice versa), followed by a `permit ip any any` rule to allow essential network services to function.

## Verification and Testing Procedures

To validate the infrastructure is operating as designed, perform the following tests within Packet Tracer:

1. **Verify IP Allocation:** Open the Command Prompt on any end device (PC, Laptop, or Smartphone) and run `ipconfig`. The device should display a valid IPv4 address corresponding to its local subnet, alongside the correct Default Gateway.
2. **Verify Routing Adjacencies:** Run `show ip route` on any router's CLI. The routing table should display `O` (OSPF) routes for all remote LANs and non-directly connected serial links.
3. **Test Connectivity & Security Isolation:**
   * Execute a ping from a Lobby PC to the DHCP Server (`192.168.20.10`). *Expected Result: Success.*
   * Execute a ping from a Lobby PC to an Office PC. *Expected Result: Destination Host Unreachable (Blocked by R3 inbound ACL).*
   * Execute a ping from an Office PC to a Documents Room PC. *Expected Result: Success.*
   * Execute a ping from a Documents Room PC to a Lobby PC. *Expected Result: Destination Host Unreachable (Blocked by R0 inbound ACL).*

![Network Topology 1](pingtests/pingtest1.png)
![Network Topology 2](pingtests/pingtest2.png)
