# 02: Wazuh server

One Ubuntu VM with the whole Wazuh stack (manager, indexer, dashboard),
reachable from my PC at `https://192.168.17.10`. Before this, the network
from [01](01-hypervisor-and-network.md) has to be in place.

## What I did

### Ubuntu Server ISO
The Ubuntu download page only offers the newest release (26.04). The 24.04
LTS images are at `releases.ubuntu.com/noble/`. I stayed on 24.04 because
Wazuh 4.x officially supports it.

```powershell
Get-FileHash .\ubuntu-24.04.3-live-server-amd64.iso
```
The hash matched the official `SHA256SUMS` file.

### The VM
Created in VMware with *New Virtual Machine* → *Custom*:

| Setting | Value |
|---|---|
| Name | wazuh-server |
| CPU | 4 cores |
| RAM | 12 GB |
| Disk | 80 GB, SCSI (LSI Logic), single file, not pre-allocated |
| Network | NAT (VMnet8) |
| Virtualize Intel VT-x/EPT | off |

### Ubuntu install
In the installer I set a static IPv4 on `ens33` (address `192.168.17.10`,
subnet `192.168.17.0/24`, gateway and DNS `192.168.17.2`), used the whole disk
without LVM so all 80 GB are usable, and enabled the OpenSSH server.

After the first boot:
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```
From then on I worked over SSH from Windows.

### Wazuh all-in-one
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
head -n 3 wazuh-install.sh        # must start with #!/bin/bash
sudo bash wazuh-install.sh -a
```
This installed Wazuh 4.14.12. The installer prints the `admin` password at the
end. I keep it in my password manager, not in this repo.

### The install files
`wazuh-install-files.tar` contains all generated passwords and certificates.
I left it on the server, readable only by root:
```bash
sudo mkdir -p /root/wazuh-secrets
sudo mv /home/<user>/wazuh-install-files.tar /root/wazuh-secrets/
sudo chmod 700 /root/wazuh-secrets
sudo chmod 600 /root/wazuh-secrets/wazuh-install-files.tar
```
`*.tar` is in `.gitignore` as well.

### Snapshot
I shut the VM down with `sudo poweroff` and took the snapshot `phase1-done`.
With the VM off, a snapshot takes seconds and doesn't store the 12 GB of RAM.

## Did it work?
```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager | grep -E "●|Active"
```
All three services are `active (running)`, and the dashboard opens at
`https://192.168.17.10` (with a certificate warning, since the certificate is
self-signed).

![Wazuh dashboard after first login, no agents registered yet](../screenshots/02-wazuh-dashboard.png)
![Manager, indexer and dashboard all active (running)](../screenshots/02-wazuh-services.png)

## Problems and fixes

The first install failed with `syntax error near unexpected token 'newline'`,
and line 1 of the script was `<?xml version="1.0"?>`. The old `4.x` URL now
returns an S3 `AccessDenied` error page, and `curl -s` saved it without
complaining. I checked which URLs return HTTP 200: the installer only exists
under versioned paths like `/4.14/`.

Later the VM froze. The console showed `rcu: INFO: rcu_preempt detected stalls
on CPUs` and `kthread starved for 180005 jiffies`, and then nothing responded.
The guest had gotten no CPU time for about three minutes. My best guess is
VMware running on top of Hyper-V, together with the VM being suspended while
it was running. I hard reset it, went from 6 to 4 vCPUs, turned off nested
virtualization (VT-x) and now shut VMs down instead of suspending them.

A smaller one: I couldn't type `~` in the VMware console. On a German layout
it needs AltGr (Ctrl+Alt), and VMware uses Ctrl+Alt to release the mouse. I
now work over SSH from Windows, or write `$HOME` instead.

## Next
03: Agents and Sysmon (phase 2)
