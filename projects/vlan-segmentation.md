# Network Segmentation with VLANs

## Goal
Separate lab, server, IoT, and management traffic so a compromised device can't reach everything.

## Hardware
- OPNsense firewall/router (VLAN gateway and inter-VLAN firewall rules)
- TP-Link TL-SG108E managed switch (802.1Q VLAN tagging)

## VLAN Design
| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | Lab LAN | 10.10.10.0/24 | General lab devices |
| 20 | Servers | 10.10.20.0/24 | Wazuh, Plex |
| 30 | IoT | 10.10.30.0/24 | Untrusted smart devices |
| 40 | Isolated Lab | 10.10.40.0/24 | Reserved for vulnerable test VMs |
| 50 | Attack | 10.10.50.0/24 | Kali Linux |
| 99 | Management | 10.10.99.0/24 | Proxmox and network admin |

Each VLAN uses .1 as its gateway on OPNsense.

## Firewall Policy
- Management (VLAN 99) can reach all VLANs
- IoT (30) and Isolated Lab (40) are blocked from management interfaces and login pages
- Remote access to the lab is handled through WireGuard (see the WireGuard project)

## Skills
VLANs, 802.1Q tagging, subnetting, inter-VLAN routing, firewall rules, network segmentation
