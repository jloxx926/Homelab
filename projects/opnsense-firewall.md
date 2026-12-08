# OPNsense Firewall & Router

## Goal
Run a dedicated firewall in front of my lab to control routing, segmentation, and remote access.

## Setup
- OPNsense deployed [as a VM on Proxmox / on dedicated hardware]
- WAN sits behind my ISP gateway (double NAT), LAN side serves all lab VLANs
- Gateway for six VLANs (Lab, Servers, IoT, Isolated Lab, Attack, Management)

## Config
- **Inter-VLAN firewall rules:** least-privilege access between VLANs; Management can reach everything, IoT and Isolated Lab are blocked from admin interfaces
- **WireGuard VPN:** remote access to the lab and home LAN, with peer key rotation
- **Destination NAT (port forwarding):** exposed Plex through the ISP gateway and OPNsense for remote streaming
- **Source NAT (Hybrid mode):** let VPN clients reach devices on the home LAN

## Problems Solved
- Fixed pixelated Plex streaming caused by relay fallback by setting up a proper port forward
- Fixed hairpin NAT breaking after an ISP gateway port forward change
- Fixed VPN clients not reaching the home LAN by adding a firewall rule and source NAT

## Skills
Firewall administration, NAT, port forwarding, VPN, routing, VLANs, troubleshooting
