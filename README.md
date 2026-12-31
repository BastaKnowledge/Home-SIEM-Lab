# Home SOC Lab

A virtualized security operations lab built on a single workstation.
Wazuh SIEM collects logs from Windows and Linux endpoints, and I simulate
attacks from Kali Linux to test and improve detection.

**Status:** In progress – phase 1 of 6 done

## Progress

| Phase | Content | Status |
|---|---|---|
| 1 | Hypervisor, network, Wazuh server | ✅ done |
| 2 | Windows and Linux endpoints, Sysmon | ⏳ next |
| 3 | Attack simulation and detection writeups | – |
| 4 | Custom rules, alerting, index retention | – |
| 5 | Active Directory (dc01, lab.local) | – |
| 6 | Network layer (pfSense + Suricata, optional) | – |

## Architecture

![Lab diagram](architecture/lab-diagram.png)

| Host | OS | IP | Role |
|---|---|---|---|
| wazuh-server | Ubuntu Server 24.04 | 192.168.17.10 | Wazuh 4.14 manager, indexer, dashboard |
| win-client | Windows 11 | 192.168.17.20 | Endpoint with Wazuh agent + Sysmon |
| linux-client | Ubuntu Server 24.04 | 192.168.17.30 | Endpoint with Wazuh agent |
| dc01 | Windows Server 2022 | 192.168.17.5 | Active Directory domain controller |
| kali | Kali Linux | 192.168.17.40 | Attacker |

All VMs run on VMware Workstation Pro in a NAT network (VMnet8, 192.168.17.0/24).

## Tools

Wazuh · Sysmon · VMware Workstation · Kali Linux · Atomic Red Team · MITRE ATT&CK

## Detection Results

Filled in during phase 3.

| ATT&CK ID | Technique | Detected? | Details |
|---|---|---|---|
| T1110 | SSH brute force | – | – |
| T1136 | Local admin account created | – | – |
| T1059.001 | Encoded PowerShell | – | – |

## Custom Detection Rules

Written in phase 4, based on the gaps found in phase 3.
Full rules: `configs/local_rules.xml`

## Lessons Learned

- **VMware allows only one NAT network on Windows** → a new VMnet could only be
  host-only, without internet → the lab uses the default NAT network VMnet8.
- **The Wazuh installer downloaded as an XML error page** → the generic `4.x`
  URL returns `AccessDenied` → the installer is only available under versioned
  paths like `/4.14/`. Checking the first line of a downloaded script before
  running it with `sudo` would have caught this immediately.
- **The Wazuh VM froze with RCU stall messages** → the guest got no CPU time
  for about three minutes (likely VMware on top of Hyper-V and a suspend while
  running) → fewer vCPUs, nested virtualization off, shut down VMs instead of
  suspending them.

Details in the *Problems & Fixes* section of each [setup](setup/) file.

## Repository Structure

- [`setup/`](setup/) – step-by-step build guide
- `configs/` – agent config, Sysmon config, custom rules (from phase 2)
- `detections/` – one writeup per tested technique (from phase 3)
- `screenshots/` – dashboard evidence
