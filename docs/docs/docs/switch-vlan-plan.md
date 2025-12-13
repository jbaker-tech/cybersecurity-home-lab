# Managed Switch VLAN Configuration Plan

## Switch Model
TP-Link TL-SG108E

## Objective
Configure VLANs to enforce separation between the home network and the
cybersecurity lab network using a trunked firewall connection.

## VLAN Definitions
- VLAN 10 (HOME): 192.168.10.0/24
- VLAN 20 (LAB): 192.168.20.0/24

## Port Assignments
- Port 1: Trunk (Tagged VLAN 10, Tagged VLAN 20)
- Ports 2–4: Home network (Untagged VLAN 10)
- Ports 5–7: Lab network (Untagged VLAN 20)
- Port 8: Unassigned / spare

## Notes
The firewall will provide inter-VLAN routing and policy enforcement.
The switch enforces Layer 2 separation.
