# Lab setup

*Last updated: Week 0 (December 2026).*

## Hardware
| Role | Machine | Specs | OS |
|---|---|---|---|
| Analyst / attacker workstation | Desktop PC | AMD Ryzen 7 PRO 4750G, 16 GB RAM | Arch Linux (Hyprland), Kali Linux in VMware |
| Lab server | Dell G15 5530 laptop | Intel Core i5-13450HX, 24 GB RAM, 1 TB NVMe | Proxmox VE 9.2 (node `pve01`) |

The laptop's second disk holds a personal Windows 11 install (dual boot). It is not part of the lab.

## Network (current)
~~~mermaid
flowchart LR
    HR[Home router] -.->|Wi-Fi, internet only| WS
    WS["Arch workstation<br/>enp3s0: 10.99.99.1/24"] ---|Direct cable, 1 Gbps| PVE["Proxmox VE (pve01)<br/>nic0 / vmbr0: 10.99.99.2/24"]
~~~

| Segment | Network | Notes |
|---|---|---|
| Lab link | 10.99.99.0/24 | Workstation `.1`, server `.2` |
| Home network | Not published | Gives the workstation internet access over Wi-Fi only |

## How it was set up

### 1. Lab server
- Proxmox VE is installed on its own NVMe disk and managed from the workstation's browser (web UI, port 8006).
- **Lesson:** anyone with physical access can reset the root password from the boot menu. Planned hardening for Phase 2: GRUB and BIOS passwords.

### 2. Direct link: workstation
Equivalent NetworkManager command:
~~~bash
nmcli con add type ethernet ifname enp3s0 con-name lab-link \
  ipv4.method manual ipv4.addresses 10.99.99.1/24 ipv4.never-default yes
nmcli con up lab-link
~~~
`never-default` keeps internet traffic on Wi-Fi, so the cable carries lab traffic only.

### 3. Direct link: server (temporary until Week 1)
~~~bash
ip addr add 10.99.99.2/24 dev vmbr0
~~~

### 4. Verification
~~~bash
ethtool nic0 | grep -E 'Speed|Link detected'   # 1000Mb/s, yes
ping -c 4 10.99.99.1                            # 0% packet loss
~~~

### 5. Dual-boot fix (Windows side)
Windows Fast Startup was disabled and the network card's power-saving options were turned off, after the card got stuck in a low-power state. Details: [Week 0 report](../reports/week-00-direct-link.md).

## Security notes
- The lab link has no internet access yet: the workstation does not forward traffic between Wi-Fi and the lab. That changes in Week 1, with NAT and firewall rules.
- The Proxmox web UI is not exposed to the internet.
- Keys, VPN files, traffic captures and logs are excluded by `.gitignore`. Only lab and documentation IP ranges are published.

## Next
Week 1: the workstation becomes the lab router (NAT), and the server's lab address becomes permanent.
