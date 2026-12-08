# Home Lab

A self-built virtualization and security lab I use to practice networking, firewalling, VPNs, and offensive/defensive security.

**Certifications:** CompTIA A+, Network+

## Hardware
- Proxmox VE 9.2 host (repurposed desktop PC)
- SSD for Proxmox and VMs, 2 TB USB drive for media storage
- TP-Link managed switch
- ## Hardware Build & Upgrades
-Installed 16GB (2x8GB) DDR4-2666 RAM to support running multiple VMs
- Replaced one broken cooling fan (87mm PLD09210S12HH) on an MSI GTX 1660 Super Ventus XS, restoring proper GPU cooling
- Installed an NVMe SSD as the primary drive for Proxmox and VM storage
- Created a bootable Proxmox VE USB installer and installed Proxmox onto an NVMe SSD as the host OS drive
- Repaired the GPU cooling (MSI GTX 1660 Super) after fan blade damage
  

## Services
| Service | Purpose |
|---|---|
| OPNsense | Firewall/router, VLANs, WireGuard VPN |
| Pi-hole | Network-wide DNS filtering |
| Wazuh | SIEM / security monitoring |
| Plex (LXC) | Media server |
| Metasploitable3, OWASP Juice Shop | Intentionally vulnerable practice targets |

## Network Design
- Segmented with VLANs; vulnerable machines isolated in their own VLAN
- WireGuard remote access to the lab and home LAN, with firewall rules and source NAT
```mermaid
flowchart TD
    Internet((Internet)) --> ISP[ISP Gateway<br/>Home LAN]
    ISP --> PH[Pi-hole LXC 101]
    ISP --> WG[Remote clients<br/>WireGuard VPN]
    ISP --> OPN

    subgraph Proxmox["Proxmox VE Host"]
        OPN[OPNsense VM 100<br/>Firewall / Router]
        OPN --> V10[VLAN 10<br/>Lab LAN]
        OPN --> V20[VLAN 20 Servers<br/>Wazuh VM 102<br/>Plex LXC 105]
        OPN --> V30[VLAN 30<br/>IoT]
        OPN --> V40[VLAN 40<br/>Isolated Lab]
        OPN --> V50[VLAN 50 Attack<br/>Kali VM 103]
        OPN --> V99[VLAN 99<br/>Management]
    end

    WG -.tunnel.-> OPN
    OPN --- SW[TP-Link TL-SG108E<br/>Managed Switch]
```


## Projects
- [ ] WireGuard remote access + key rotation
- [ ] VLAN segmentation for vulnerable targets
- [ ] OWASP Juice Shop DOM XSS
- [ ] Metasploitable3 with Vagrant

## Skills Demonstrated
Virtualization, firewall rules, NAT, VLANs, VPNs, DNS, SIEM, vulnerability assessment, troubleshooting
