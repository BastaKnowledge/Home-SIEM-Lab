# 02 – Wazuh Server

## Goal
One Ubuntu VM running the complete Wazuh stack (manager, indexer, dashboard),
reachable from the host at `https://192.168.17.10`.

## Prerequisites
- [01 – Hypervisor and Network](01-hypervisor-and-network.md) completed

## Steps

### 1. Download and verify Ubuntu Server
The Ubuntu download page only offers the newest release (26.04). The 24.04 LTS
images are at `releases.ubuntu.com/noble/`. I stayed on 24.04 because it is
officially supported by Wazuh 4.x.

```powershell
Get-FileHash .\ubuntu-24.04.3-live-server-amd64.iso
```
The hash matched the official `SHA256SUMS` file.

### 2. Create the VM
VMware → *New Virtual Machine* → *Custom*:

| Setting | Value |
|---|---|
| Name | wazuh-server |
| CPU | 4 cores |
| RAM | 12 GB |
| Disk | 80 GB, SCSI (LSI Logic), single file, not pre-allocated |
| Network | NAT (VMnet8) |
| Virtualize Intel VT-x/EPT | off |

### 3. Install Ubuntu Server 24.04
- Static IPv4 on `ens33`: address `192.168.17.10`, subnet `192.168.17.0/24`,
  gateway and DNS `192.168.17.2`
- Whole disk, **without LVM**, so the full 80 GB is usable
- OpenSSH server enabled

After the first boot:
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```
From here on everything is done over SSH from the Windows host.

### 4. Install Wazuh (all-in-one)
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
head -n 3 wazuh-install.sh        # must start with #!/bin/bash
sudo bash wazuh-install.sh -a
```
Installed version: **Wazuh 4.14.12**. The installer prints the `admin`
password at the end. It is stored in a password manager, not in this repo.

### 5. Protect the install files
`wazuh-install-files.tar` contains all generated passwords and certificates.
It stays on the server, readable only by root:
```bash
sudo mkdir -p /root/wazuh-secrets
sudo mv /home/<user>/wazuh-install-files.tar /root/wazuh-secrets/
sudo chmod 700 /root/wazuh-secrets
sudo chmod 600 /root/wazuh-secrets/wazuh-install-files.tar
```
`*.tar` is also excluded in `.gitignore`.

### 6. Snapshot
VM shut down with `sudo poweroff`, then snapshot `phase1-done`. Snapshots of a
powered-off VM take seconds and do not store the 12 GB of RAM.

## Verification
```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager | grep -E "●|Active"
```
All three services are `active (running)`. The dashboard is reachable at
`https://192.168.17.10` (self-signed certificate warning is expected).

![Wazuh dashboard after first login, no agents registered yet](../screenshots/02-wazuh-dashboard.png)
![Manager, indexer and dashboard all active (running)](../screenshots/02-wazuh-services.png)

## Problems & Fixes
- **Installer is an XML file:** `bash wazuh-install.sh` failed with
  `syntax error near unexpected token 'newline'`, line 1 was
  `<?xml version="1.0"?>`. The old `4.x` URL now returns an S3
  `AccessDenied` error page, and `curl -s` saved it silently → checked which
  URLs return HTTP 200 → the installer is only available under versioned paths
  like `/4.14/`.
- **VM froze:** The console showed `rcu: INFO: rcu_preempt detected stalls on
  CPUs` and `kthread starved for 180005 jiffies`, then nothing responded. The
  guest got no CPU time for about three minutes. Likely causes are VMware
  running on top of Hyper-V and the VM being suspended while running → hard
  reset, vCPUs reduced from 6 to 4, nested virtualization (VT-x) disabled,
  VMs are now shut down instead of suspended.
- **Typing `~` in the VMware console:** On a German layout `~` needs
  AltGr (= Ctrl+Alt), but VMware uses Ctrl+Alt to release the mouse → work
  over SSH from Windows instead of the VMware console, or use `$HOME`.

## Next
03 – Agents and Sysmon (phase 2)
