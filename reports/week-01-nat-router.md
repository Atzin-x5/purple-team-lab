# Week 1: My workstation as the lab router

**Date:** December 23, 2026

This week I turned my Arch Linux workstation into the router for the lab. The Proxmox server now reaches the internet through it, using IP forwarding and NAT with nftables.

The lab can go out to the internet, but it can't reach my home network. I wanted that separation in place before running any attacks here.

Everything kept working after I restarted the workstation. I also captured the traffic with tcpdump on both sides of the router, and I could see NAT changing the source address of the packets.

## What I learned
- Forwarding and NAT do different jobs, and the lab needs both. If either one is missing, the server loses internet access, and from the server both problems look the same.
- DNS problems look different: IP addresses still answer, but names don't.
- Linux keeps a table of open connections (conntrack). That's how each reply gets back to the right machine.

## Next
OPNsense as a virtual firewall, with separate networks inside the lab.
