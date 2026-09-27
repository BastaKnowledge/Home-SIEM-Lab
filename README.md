# Home SOC LAB

A virtualized security operations lab built on a single workstation.
Wazuh SIEM collects logs from Windows and Linux endpoints, and I simulate
attacks from Kali Linux to test and improve detection.

**Status:**  In progress – Phase [1] of 6

## Architecture

![Lab diagram](architecture/lab-diagram.png)

| Host | OS | Role |
|---|---|---|
| wazuh-server | Ubuntu Server 24.04 | Wazuh manager, indexer, dashboard |
| win-client | Windows 11 | Endpoint with Wazuh agent + Sysmon |
| linux-client | Ubuntu Server 24.04 | Endpoint with Wazuh agent |
| dc01 | Windows Server 2022 | Active Directory domain controller |
| kali | Kali Linux | Attacker |

All VMs run on VMware Workstation Pro in an isolated NAT network (192.168.50.0/24).

## Tools

Wazuh · Sysmon · VMware Workstation · Kali Linux · Atomic Red Team · MITRE ATT&CK

## Detection Results

| ATT&CK ID | Technique | Detected? | Details |
|---|---|---|---|
| T1110 | SSH brute force | [✅ / ❌ / ⚠️ ] | [link to writeup] |
| T1136 | Local admin account created | [ ] | [ ] |
| T1059.001 | Encoded PowerShell | [ ] | [ ] |

## Custom Detection Rules

[Short description of each rule you wrote and why the default rules missed it.
Full rules: `configs/local_rules.xml`]

## Lessons Learned

- [Problem you ran into] → [how you found the cause] → [how you fixed it]

## Repository Structure

- `setup/`(.setup/) – step-by-step build guide
- `configs/` – agent config, Sysmon config, custom rules
- `detections/` – one writeup per tested technique
- `screenshots/` – dashboard evidence
