# Lab 01 — Network Segmentation & Firewall Deployment

## Objective
Design and deploy a segmented network using a dedicated firewall to isolate
the cybersecurity lab environment from the home network.

## Security Goals
- Prevent lateral movement between networks
- Enforce least privilege network access
- Provide full traffic visibility at the perimeter

## Assumptions
- Internet access provided by ISP modem
- Dedicated firewall between ISP and internal networks
- Separate network segments for home and lab systems

## Planned Network Segments
- WAN (Internet)
- LAN (Home)
- LAB (Cybersecurity lab)

## Success Criteria
- Home network maintains normal internet access
- Lab network is isolated by default
- Firewall rules explicitly control inter-network traffic
- Configuration is documented and reproducible

## Final Implementation Design

The lab uses a dedicated Netgate firewall running pfSense to enforce
network segmentation between home and cybersecurity lab environments.

### Firewall Platform
- Netgate appliance (pfSense Plus)

### VLAN Design
- VLAN 10: Home Network (192.168.10.0/24)
- VLAN 20: Cybersecurity Lab (192.168.20.0/24)

### Enforcement Model
All inter-VLAN traffic is denied by default. Internet access is permitted
for both networks. All deny events are logged.

### Firewall Hardware
- Netgate 1100 appliance
- pfSense Plus (factory image)

### Interface Strategy
- WAN: ISP modem
- LAN: 802.1Q VLAN trunk to managed switch

