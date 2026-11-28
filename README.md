# Network Segmentation & Routing Lab

**Abdullahi Nadir Mohamed**  
Master of Cybersecurity (2022–2024), Üsküdar University, Istanbul  
[LinkedIn](https://www.linkedin.com/in/abdullahi-nadir) | [GitHub](https://github.com/shiine10)

## Project overview

I built a small office network in Cisco Packet Tracer to practise network segmentation, inter-VLAN routing and automatic IP address assignment. I also tested connectivity and followed packets through the network.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI, ping, ipconfig and Simulation Mode.

[Download the Packet Tracer lab](Network%20Configuration%20vlans%20and%20DHCP.pkt)

## 1. Network topology and IP plan

I used a Cisco 2911 router, a Cisco 2960 Layer 2 switch and six PCs. The router's G0/0 interface connects to switch port Fa0/24.

| VLAN | Department | Network | Gateway | Access ports |
|---|---|---|---|---|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 | Fa0/1–2 |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 | Fa0/3–4 |
| 30 | Guests | 192.168.30.0/24 | 192.168.30.1 | Fa0/5–6 |

![Network topology in Cisco Packet Tracer](screenshots/01-network-topology.jpg)

*Figure 01 — Network topology in Cisco Packet Tracer.*

## 2. Create VLANs and assign switch ports

I created VLANs 10, 20 and 30 on the switch to separate the three departments.

![Creating the Management, Staff and Guests VLANs](screenshots/02-vlan-creation.jpg)

*Figure 02 — Creating the Management, Staff and Guests VLANs.*

Next, I assigned two access ports to each VLAN. I corrected an invalid command from `switch port mode access` to `switchport mode access` and continued the configuration.

![Assigning FastEthernet access ports to each VLAN](screenshots/03-switch-port-assignment.jpg)

*Figure 03 — Assigning FastEthernet access ports to each VLAN.*

## 3. Configure inter-VLAN routing

I configured router subinterfaces G0/0.10, G0/0.20 and G0/0.30 with 802.1Q tags and their gateway addresses. I enabled the physical G0/0 interface with `no shutdown`. The switch-to-router link requires a trunk; the screenshots do not show the switch trunk command itself.

![Router-on-a-Stick subinterface configuration](screenshots/04-router-configuration.jpg)

*Figure 04 — Router-on-a-Stick subinterface configuration.*

## 4. Configure DHCP

I created a DHCP pool for each VLAN on the router so clients could receive an IP address and default gateway automatically.

![Configuring DHCP pools on the router](screenshots/05-dhcp-configuration.jpg)

*Figure 05 — Configuring DHCP pools on the router.*

I opened Desktop > IP Configuration on PC1 and selected DHCP instead of entering an address manually.

![Client IP configuration before requesting a DHCP address](screenshots/06-client-ip-configuration.jpg)

*Figure 06 — Client IP configuration before requesting a DHCP address.*

## 5. Verify DHCP address assignment

| Client | VLAN | Assigned IP | Gateway |
|---|---|---|---|
| PC1 | 10 | 192.168.10.11 | 192.168.10.1 |
| PC3 | 20 | 192.168.20.11 | 192.168.20.1 |
| PC6 | 30 | 192.168.30.3 | 192.168.30.1 |

All three clients shown received addresses from the correct subnet, with mask 255.255.255.0. DNS was not configured for these clients.

![PC1 successfully receives its Management VLAN address](screenshots/07-management-dhcp.jpg)

*Figure 07 — PC1 successfully receives its Management VLAN address.*

![PC3 successfully receives its Staff VLAN address](screenshots/08-staff-dhcp.jpg)

*Figure 08 — PC3 successfully receives its Staff VLAN address.*

![PC6 successfully receives its Guest VLAN address](screenshots/09-guest-dhcp.jpg)

*Figure 09 — PC6 successfully receives its Guest VLAN address.*

## 6. Verify IP settings and connectivity

I ran `ipconfig` on PC1 and PC6 to check their addresses, subnet masks and gateways.

![Comparing IP settings on PC1 and PC6](screenshots/10-ip-verification.jpg)

*Figure 10 — Comparing IP settings on PC1 and PC6.*

I then tested communication in both directions. The first ping from PC1 lost one of four packets. After repeating the test, all four replies were received. The reverse test also achieved 0% packet loss.

![Successful inter-VLAN ping tests in both directions](screenshots/11-ping-test.jpg)

*Figure 11 — Successful inter-VLAN ping tests in both directions.*

## 7. Track packets in Simulation Mode

I sent an ICMP packet from PC1 to PC5. The event list showed it travelling through Switch0, Router0 and Switch0 again before reaching PC5.

![Tracking the ICMP packet through the switch and router](screenshots/12-packet-simulation.jpg)

*Figure 12 — Tracking the ICMP packet through the switch and router.*

![Successful ICMP simulation result from PC1 to PC5](screenshots/13-simulation-result.jpg)

*Figure 13 — Successful ICMP simulation result from PC1 to PC5.*

## 8. Results and lessons learned

- Created three VLANs and assigned access ports.
- Configured router subinterfaces and DHCP pools.
- Verified automatic IP addresses and gateway settings.
- Corrected a CLI syntax error and tested connectivity.
- Followed ICMP traffic in Simulation Mode.

I learned how switching, routing and IP addressing work together. VLANs separate broadcast domains but do not automatically block routed traffic. My next improvement would be to configure access control lists (ACLs) to restrict Guest access to internal networks.

This is a personal practice lab.
