# Networking Home Lab – VLANs, Inter-VLAN Routing and DHCP

**Abdullahi Nadir Mohamed**  
Master of Cybersecurity (2022–2024), Üsküdar University, Istanbul  
[LinkedIn](https://www.linkedin.com/in/abdullahi-nadir) | [GitHub](https://github.com/shiine10)

## Project overview

I built a small office network in Cisco Packet Tracer to practise VLANs, routing and automatic IP address assignment.

[Download the Packet Tracer lab](Network%20Configuration%20vlans%20and%20DHCP.pkt)

## 1. Network design

I used one router, one Cisco 2960 Layer 2 switch and six PCs.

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

## 2. VLANs and switch ports

I created three VLANs and assigned two access ports to each department.

## 3. Inter-VLAN routing

I configured router subinterfaces using 802.1Q tags and the gateway addresses above. The router-facing link requires a trunk; the original screenshots do not show the trunk command itself.

## 4. DHCP

I created separate DHCP pools for each VLAN and enabled DHCP on the client PCs.

## 5. Verification

I checked representative client IP addresses using ipconfig and tested communication between PC1 and PC6 using ping. I also followed an ICMP packet from PC1 to PC5 in Simulation Mode. Both tests showed successful communication.

## 6. What I learned

I practised switching, routing, DHCP and network troubleshooting. VLANs separate broadcast domains but do not automatically block routed traffic. A future improvement is to configure ACLs to restrict Guest access to internal networks.

This is a personal practice lab.
