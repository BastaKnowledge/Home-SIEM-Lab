# 01: Hypervisor and network

The goal for this step: all lab machines run as VMs on my Windows PC, in one
virtual network where they can see each other and reach the internet, but
nothing outside can reach them.

## Host

| | |
|---|---|
| CPU | Intel i7-12700K (12 cores / 20 threads) |
| RAM | 64 GB |
| OS | Windows 11 |
| Hypervisor | VMware Workstation Pro 26.0 (free for personal use) |

Hyper-V stays on, because I use WSL 2 and Docker Desktop. VMware then runs on
top of the Windows Hypervisor Platform. That works, but it's slower than plain
VMware, and it probably caused the VM freeze described in
[02](02-wazuh-server.md).

## What I did

### VMware Workstation Pro
It's been free for personal use since 2024, so I didn't need a license key.

### The lab network
I wanted a separate NAT network `192.168.50.0/24` on a new adapter (VMnet2).
That doesn't work: on Windows, VMware Workstation supports only one NAT
network, and that's the default VMnet8. A new VMnet can only be host-only,
which has no internet, and the Wazuh installer needs to download packages.

So the lab uses VMnet8, and I removed VMnet2 again in the Virtual Network
Editor.

| Setting | Value |
|---|---|
| Network | VMnet8 (NAT) |
| Subnet | 192.168.17.0/24 |
| Host adapter | 192.168.17.1 |
| Gateway / DNS | 192.168.17.2 |
| DHCP range | 192.168.17.128 to .254 |

![Virtual Network Editor with VMnet8 as NAT network on 192.168.17.0/24](../screenshots/01-vmware-network.png)

### IP addresses
Every lab machine gets a static IP below the DHCP range, so nothing collides
with a DHCP lease.

| Host | IP |
|---|---|
| dc01 | 192.168.17.5 |
| wazuh-server | 192.168.17.10 |
| win-client | 192.168.17.20 |
| linux-client | 192.168.17.30 |
| kali | 192.168.17.40 |

### Resources

| VM | vCPU | RAM | Disk | Runs |
|---|---|---|---|---|
| wazuh-server | 4 | 12 GB | 80 GB | always |
| win-client | 4 | 8 GB | 60 GB | always |
| linux-client | 2 | 2 GB | 20 GB | always |
| kali | 4 | 8 GB | 50 GB | during tests |
| dc01 | 2 | 4 GB | 60 GB | from phase 5 |

That's 34 GB of RAM in total, which leaves about 30 GB for the host. The disks
grow as needed instead of being allocated up front.

## Did it work?
The Wazuh server downloads packages through the NAT gateway (apt and the
installer both worked), and I can reach it with `ssh <user>@192.168.17.10`
from Windows.

## Problems and fixes
The NAT option was not available for a new VMnet. This is a VMware limitation
on Windows hosts, so I moved the lab to the default VMnet8.

## Next
[02: Wazuh server](02-wazuh-server.md)
