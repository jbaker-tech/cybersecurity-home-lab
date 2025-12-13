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
