# Purple Team Home Lab

Building a small company network at home, attacking it, detecting the attacks and documenting everything, step by step.

## About
This repository will document my home lab as I build it: the infrastructure, the attacks I run against it and the detections that catch them. Each attack will be mapped to MITRE ATT&CK and documented as a technique card.

## Goal
Reach SOC Tier 1 level in defensive security (monitoring, detection, triage and incident response), using offensive practice to understand how attackers think.

## Lab machines
| Machine | Role |
|---|---|
| Arch Linux workstation | Analyst and attacker machine (Kali Linux in VMware) |
| Dell G15, 24 GB RAM, Proxmox VE | Lab server for the virtual network, servers and SOC tools |

## How each phase works
1. **Build** the infrastructure.
2. **Threat-model** it with STRIDE.
3. **Attack** it with techniques mapped to MITRE ATT&CK.
4. **Detect** the attacks with logs and detection rules.
5. **Compare** what the threat model predicted with what really happened, and write a report.

## Roadmap
| Phase | Focus | Status |
|---|---|---|
| 1 | Network: OPNsense, VLANs, routing, DHCP, DNS and firewall logs | Planned |
| 2 | Windows and Linux servers, Active Directory, PowerShell, Sysmon and CIS hardening | Planned |
| 3 | IDS/IPS with Suricata and Zeek | Planned |
| 4 | SOC with Splunk: SPL, Sigma and KQL detections, Velociraptor and incident response | Planned |
| 5 | Open-source SOC with Wazuh and a honeypot | Planned |
| 6 | AWS security | Planned |
| 7 | Azure and Microsoft Defender | Planned |
| 8 | Identity security: SAML, OAuth and OIDC | Planned |

## Repository structure
| Folder | Contents |
|---|---|
| `cards/` | One technique card per attack: ATT&CK ID, evidence and logs, detection idea and mitigation |
| `scripts/` | Python and PowerShell tools built in each phase |
| `stride/` | STRIDE threat models |
| `reports/` | Phase reports and incident reports |

## Status
Lab base setup started in December 2026. Progress is updated at the end of every week.

## Ethics
All attacks run only inside this isolated lab, against machines I own. No credentials or personal data are published here.

## Contact
LinkedIn: www.linkedin.com/in/atzin-santos-7837ab271
