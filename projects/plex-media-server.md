# Plex Media Server (Proxmox LXC)

## Goal
Host a self-managed media server with persistent storage and secure remote access.

## Setup
- Plex running in an LXC container on Proxmox, on the Servers VLAN
- 2 TB external drive (ext4) mounted on the Proxmox host by UUID in /etc/fstab with `nofail`, so it mounts automatically on boot
- Drive passed into the container with a bind mount point
- Media transferred from Windows to the server with `scp`

## Remote Access
- Port forwarding through the ISP gateway and OPNsense (double NAT)
- Plex remote access configured with a manually specified public port

## Problems Solved
- Media drive missing after reboot: fixed with a persistent fstab entry by UUID
- Pixelated streaming: traced it to Plex Relay fallback, then fixed it by disabling Relay and setting up proper NAT

## Skills
Linux containers, storage and mounts, fstab, NAT, port forwarding, SSH/SCP, troubleshooting
