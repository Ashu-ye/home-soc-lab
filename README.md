# Home SOC Lab

A hands-on Blue Team / SOC Analyst home lab built to practice the full **attack → detect → investigate → document** workflow using free, open-source tooling.

Built as part of my ongoing preparation for a SOC Analyst / Blue Team role, alongside my [PGCP-ITISS](https://www.cdac.in) coursework in network defense, cyber forensics, and compliance auditing.

## Goal

Simulate realistic attacker behavior in an isolated environment, detect it using a real SIEM, and produce incident write-ups in the same format used in actual SOC workflows — building a portfolio that demonstrates practical detection and investigation skills, not just theory.

## Architecture

Three VirtualBox VMs on an isolated internal network (no external exposure):

```
┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
│   Kali Linux     │        │  Ubuntu Server   │        │  Ubuntu Desktop  │
│   (Attacker)     │───────▶│  (Victim/Target) │───────▶│  (Wazuh SIEM)    │
│                  │ attack │                  │  logs  │                  │
└─────────────────┘        └─────────────────┘        └─────────────────┘
```

<img width="2000" height="1240" alt="architecture" src="https://github.com/user-attachments/assets/2f148643-4d49-4773-9b35-f4f054e0e82d" />


| Role | OS | Purpose |
|---|---|---|
| Attacker | Kali Linux | Runs reconnaissance and attack tools (Nmap, Hydra, Metasploit) |
| Victim | Ubuntu | Target host running SSH; sends logs via Wazuh agent |
| SIEM | Ubuntu + Wazuh 4.9.2 | Ingests, correlates, and alerts on attack activity |

**Host:** 16GB RAM machine running VirtualBox with all three VMs on a NAT Network (isolated internal connectivity + shared internet access for updates).

## Tools Used

- **VirtualBox** — hypervisor
- **Wazuh 4.9.2** — SIEM (indexer + manager + dashboard, all-in-one install)
- **Kali Linux** — attack platform (Nmap, Hydra)
- **Ubuntu 24.04** — victim host and SIEM host

## Incident Write-Ups

Each exercise is documented as a standalone incident report, following a consistent format: summary, timeline, technical detail, root cause, remediation, and lessons learned.

| # | Title | Technique |
|---|---|---|
| [001](incidents/001-ssh-bruteforce.md) | SSH Brute-Force Detection | SSH brute-force via Hydra, PAM authentication failure detection |

More to come as the lab expands.

## Setup

- **[Installation Guide](setup/installation-guide.md)** — step-by-step instructions to build this lab from scratch (network setup, SIEM install, agent deployment, first attack exercise)
- **[Lab Notes](setup/lab-notes.md)** — troubleshooting log from building this lab, including real issues hit and how they were fixed (indexer timeouts, VM crashes, a Wazuh agent log-source gap)

## About Me

Building this as part of my transition into cybersecurity, focused on SOC Analyst / Blue Team roles. Also working on [CloudGuard AI](https://github.com/Ashu-ye/Cloud-Guard.git) — an AWS-based automated incident response project (GuardDuty → EventBridge → Lambda).
