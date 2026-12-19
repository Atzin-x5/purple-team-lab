# Week 0: Direct link between the analyst workstation and the lab server

**Date:** 2026-12-19
**Goal:** connect the Arch Linux workstation and the Proxmox server with one Ethernet cable, without a router.

## Setup
| Machine | Interface | Address |
|---|---|---|
| Arch Linux workstation | enp3s0 (NetworkManager profile `lab-link`, never-default) | 10.99.99.1/24 |
| Proxmox VE server | nic0, bridged as vmbr0 | 10.99.99.2/24 (temporary) |

## Result
- Link: 1000 Mb/s, full duplex, auto-negotiated directly between the two cards.
- Ping: 4/4 received, 0% loss in both directions (average 0.245 ms server → workstation, 0.876 ms workstation → server).

## Troubleshooting
- **Symptom:** the server showed `NO-CARRIER` with two different cables.
- **Isolation:** the home router was used as a known-good partner, changing one thing at a time. Windows on the same laptop did not detect the Ethernet card at all, so the problem was neither the cable nor the Linux driver.
- **Root cause:** the network card was stuck in a low-power state after dual-booting with Windows Fast Startup enabled.
- **Fix:** full power drain (battery disconnected, power button held).
- **Prevention:** Windows Fast Startup disabled, and the card's power-saving features (EEE, Green Ethernet, Power Saving Mode) turned off.

## Lessons
- Test one variable at a time, with a known-good partner.
- A physical link (layer 1) is not the same as working communication (layer 3), so check both.

## Next
Week 1: the workstation becomes the lab router, with NAT.
