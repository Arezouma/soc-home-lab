# soc-home-lab
Build a Blue Team SOC lab from scratch. Three VMs with proper network segmentation.
# Blue Team SOC Home Lab

A hands-on Security Operations Center (SOC) lab built for log collection, network visibility, threat detection, and incident response practice.

> **Sanitization Note:** This repository contains architecture notes, sanitized configurations, custom detection rules, and investigation write-ups only. No credentials, private keys, tokens, or sensitive internal identifiers are stored here.

## Lab Overview

* **Objective:** Practice ingesting host and network telemetry, tuning alerts, investigating simulated attacks, and documenting response workflows.
* **Hypervisor & Networking:** `<VirtualBox / VMware / Proxmox / Cloud VPC>` using isolated lab subnets and `<pfSense / OPNsense / internal switch>` for traffic segmentation.
* **Key Focus Areas:** `<SIEM log analysis, Active Directory telemetry, Zeek/Suricata network monitoring, PowerShell/Sysmon hunting>`

## Lab Architecture

| Component | OS / Platform | Role | Key Telemetry / Tools |
| :--- | :--- | :--- | :--- |
| **SIEM / Log Server** | `<Ubuntu Server>` | Central log ingestion, search, and alerting | `<Wazuh / Elastic Stack / Splunk>` |
| **Network Sensor** | `<Ubuntu Server>` | Packet capture, protocol logs, and IDS alerts | `<Zeek, Suricata, TShark>` |
| **Domain Controller** | `<Windows Server>` | Active Directory identity and auth logs | `<AD DS, DNS, Windows Event Logs>` |
| **Windows Endpoint** | `<Windows 10 / 11>` | Workstation activity and endpoint telemetry | `<Sysmon, Windows Security / PowerShell logs>` |
| **Linux Endpoint** | `<Ubuntu Desktop>` | Cross-platform host logs and service testing | `<Auditd, Syslog / SIEM agent>` |
| **Test / Attack VM** | `<Kali Linux / Atomic Red Team>` | Controlled traffic generation and adversary emulation | `<Atomic Red Team, Nmap, test scripts>` |

## Repository Structure

```text
.
├── architecture/       # Network topology diagrams, IP schemes, and VM design notes
├── detections/         # Custom SIEM, Sysmon, Suricata, and Zeek rules + tuning notes
│   ├── siem/
│   ├── suricata/
│   ├── sysmon/
│   └── zeek/
├── investigations/     # Alert triage notes, timelines, IOCs, and case write-ups
│   └── cases/
├── playbooks/          # Step-by-step response and containment runbooks
└── scripts/            # Sanitized helper scripts (no secrets or credentials)
