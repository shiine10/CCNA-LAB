# Cisco VLAN & DHCP Lab

**Abdullahi Nadir Mohamed**  
Master of Cybersecurity (2022–2024), Üsküdar University, Istanbul  
[LinkedIn](https://www.linkedin.com/in/abdullahi-nadir) | [GitHub](https://github.com/shiine10)

## Project overview

I built a small office network in Cisco Packet Tracer to practise VLANs, routing and automatic IP address assignment.

[Download the Packet Tracer lab](Network%20Configuration%20vlans%20and%20DHCP.pkt)

## 1. Network design

I used a Cisco 2911 router, a Cisco 2960 Layer 2 switch and six PCs. The router connects to switch port Fa0/24 through its GigabitEthernet0/0 interface.

```mermaid
flowchart TD
 R["Router – routing and DHCP"] ---|"802.1Q trunk"| S["Cisco 2960 switch"]
 S --- M["VLAN 10 – Management: PC1, PC2"]
 S --- T["VLAN 20 – Staff: PC3, PC4"]
 S --- G["VLAN 30 – Guests: PC5, PC6"]
```

| VLAN | Department | Network | Gateway | Access ports |
|---|---|---|---|---|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 | Fa0/1–2 |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 | Fa0/3–4 |
| 30 | Guests | 192.168.30.0/24 | 192.168.30.1 | Fa0/5–6 |

[View original topology and VLAN setup (PDF, page 2)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=2)

## 2. VLANs and switch ports

I created three VLANs and assigned two access ports to each department. During configuration, I entered `switch port mode access` incorrectly, then corrected it to `switchport mode access`.

[View VLAN creation (page 2)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=2) · [View switch port assignment (page 3)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=3)

## 3. Inter-VLAN routing

I configured router subinterfaces using 802.1Q tags and the gateway addresses above. The router-facing link requires a trunk; the original screenshots do not show the trunk command itself.

[View router subinterface configuration (page 4)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=4)

## 4. DHCP

I created separate DHCP pools for each VLAN and enabled DHCP on the client PCs.

[View DHCP pools (page 4)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=4) · [View client IP settings before DHCP (page 5)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=5)

### DHCP verification

| Client | VLAN | Assigned IP address | Default gateway |
|---|---|---|---|
| PC1 | 10 – Management | 192.168.10.11 | 192.168.10.1 |
| PC3 | 20 – Staff | 192.168.20.11 | 192.168.20.1 |
| PC6 | 30 – Guests | 192.168.30.3 | 192.168.30.1 |

All three screenshots show successful DHCP requests. DNS is not configured in this lab.

[Management and Staff clients (page 6)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=6) · [Guest client (page 7)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=7)

## 5. Verification

I checked representative client IP addresses using `ipconfig` to confirm that they belonged to the correct subnet.

[View IP address verification (page 8)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=8)

### Ping test

I tested communication between PC1 (Management, VLAN 10) and PC6 (Guests, VLAN 30). The first test from PC1 showed one lost packet out of four. I repeated the test and received all four replies. The reverse test from PC6 to PC1 also returned four replies (0% packet loss).

[View ping test (page 9)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=9)

### Packet Tracer Simulation Mode

I sent an ICMP packet from PC1 to PC5 and followed it through the switch and router. The simulation showed the packet travelling from PC1 through Switch0, Router0 and Switch0 again to PC5. The final ICMP status was Successful.

[View packet path (page 10)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=10) · [View successful simulation (page 11)](Netzwerkprojekt%20Abdullahi%20Nadir%20Mohamed.pdf#page=11)

## 6. What I learned

I practised switching, routing, DHCP and network troubleshooting. VLANs separate broadcast domains but do not automatically block routed traffic. A future improvement is to configure ACLs to restrict Guest access to internal networks.

This is a personal practice lab, not a production network or a claim of CCNA certification.
