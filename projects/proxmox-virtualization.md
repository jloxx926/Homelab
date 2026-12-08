# Proxmox Virtualization Host

## Goal
Turn a repurposed desktop into a hypervisor that runs my entire lab.

## Hardware
- Repurposed desktop, upgraded to 32 GB DDR4
- NVMe SSD for Proxmox VE and VM storage (installed from a bootable USB I created)
- 2 TB external drive for media storage
- GPU cooling repaired (replaced both fans)

## What It Runs
| ID | Type | Service | VLAN |
|---|---|---|---|
| 100 | VM | OPNsense (firewall/router) | All (VLAN gateway) |
| 101 | LXC | Pi-hole (DNS filtering) | Home LAN |
| 102 | VM | Wazuh SIEM | 20 Servers |
| 103 | VM | Kali Linux (attack box) | 50 Attack |
| 105 | LXC | Plex Media Server | 20 Servers |

## Administration
- Proxmox VE 9.2, managed from the Management VLAN
- Snapshots taken before major upgrades (for example, before upgrading Wazuh to 4.14.10) so I can roll back
- Wazuh packages pinned with `apt-mark hold` to prevent unplanned upgrades; unattended-upgrades handles OS security patches
- Remote administration over WireGuard VPN

## Skills
Virtualization, VMs vs. containers, Linux administration, patch management, snapshots and backups, storage
