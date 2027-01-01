# Home SOC Lab

I'm building a small company network on my own PC to learn how detection
works in practice. A Wazuh SIEM collects logs from Windows and Linux machines,
I attack them from Kali Linux, and then I write down what Wazuh caught and
what it missed.

Status: in progress, phase 1 of 6 done.

## Progress

| Phase | Content | Status |
|---|---|---|
| 1 | Hypervisor, network, Wazuh server | ✅ done |
| 2 | Windows and Linux endpoints, Sysmon | ⏳ next |
| 3 | Attack simulation and detection writeups | not started |
| 4 | Custom rules, alerting, index retention | not started |
| 5 | Active Directory (dc01, lab.local) | not started |
| 6 | Network layer with pfSense and Suricata (optional) | not started |

## Architecture

![Lab diagram](architecture/lab-diagram.png)

| Host | OS | IP | Role |
|---|---|---|---|
| wazuh-server | Ubuntu Server 24.04 | 192.168.17.10 | Wazuh 4.14 manager, indexer, dashboard |
| win-client | Windows 11 | 192.168.17.20 | Endpoint with Wazuh agent + Sysmon |
| linux-client | Ubuntu Server 24.04 | 192.168.17.30 | Endpoint with Wazuh agent |
| dc01 | Windows Server 2022 | 192.168.17.5 | Active Directory domain controller |
| kali | Kali Linux | 192.168.17.40 | Attacker |

Everything runs on VMware Workstation Pro in one NAT network (VMnet8, 192.168.17.0/24).

## Tools

Wazuh · Sysmon · VMware Workstation · Kali Linux · Atomic Red Team · MITRE ATT&CK

## Detection results

I'll fill this in during phase 3.

| ATT&CK ID | Technique | Detected? | Details |
|---|---|---|---|
| T1110 | SSH brute force | | |
| T1136 | Local admin account created | | |
| T1059.001 | Encoded PowerShell | | |

## Custom detection rules

These come in phase 4, written for whatever the default rules miss in phase 3.
They will live in `configs/local_rules.xml`.

## Lessons learned

My first plan was a separate NAT network for the lab. VMware on Windows only
allows one NAT network, so any new VMnet can only be host-only, which has no
internet. The lab now runs on the default NAT network, VMnet8.

The Wazuh installer I downloaded turned out to be an XML error page. The
generic `4.x` URL returns `AccessDenied`, and the script is now only available
under versioned paths like `/4.14/`. If I had looked at the first line of the
file before running it with `sudo`, I would have seen it right away.

The Wazuh VM also froze once with RCU stall messages. The guest got no CPU
time for about three minutes, most likely because VMware runs on top of
Hyper-V and the VM had been suspended while running. I cut the vCPUs, turned
off nested virtualization and now shut VMs down instead of suspending them.

More detail is in the "Problems and fixes" part of each [setup](setup/) file.

## Repository structure

- [`setup/`](setup/): how I built each part
- `configs/`: agent config, Sysmon config, custom rules (from phase 2)
- `detections/`: one writeup per tested technique (from phase 3)
- `screenshots/`: dashboard evidence
