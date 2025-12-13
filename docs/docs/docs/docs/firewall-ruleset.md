# Firewall Ruleset Design

## Default Policy
Deny all inter-VLAN traffic unless explicitly permitted.

## Rules

### Home Network (VLAN 10)
- Allow HOME → WAN (Internet)
- Deny HOME → LAB (Log)

### Lab Network (VLAN 20)
- Allow LAB → WAN (Internet)
- Deny LAB → HOME (Log)

## Logging
All deny rules are logged to support monitoring and later SIEM ingestion.

## Rationale
This policy prevents lateral movement between networks and supports
zero-trust principles.
