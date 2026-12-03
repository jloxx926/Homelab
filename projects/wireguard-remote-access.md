# WireGuard Remote Access

## Goal
Securely reach my home lab and home LAN from anywhere.

## Setup
- WireGuard VPN on OPNsense with a dedicated tunnel subnet
- Dynamic DNS so the client can always find my home network
- Client config with split tunneling (only lab and home LAN traffic uses the VPN)
- Firewall rule allowing VPN clients to reach the home LAN
- Source NAT (Hybrid mode) so home LAN devices can reply to VPN clients

## Key Rotation
Generated a new key pair, updated the peer's public key on OPNsense, and replaced the client's private key. Verified with ping tests.

## Problems Solved
- Home LAN unreachable over VPN: fixed with a firewall rule plus outbound/source NAT
- Interface naming confusion (GUI name vs. config name)

## Skills
VPN, firewall rules, NAT, routing, DDNS, key management, troubleshooting
