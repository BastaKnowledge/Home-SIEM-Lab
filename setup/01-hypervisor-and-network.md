# 01 – Hypervisor and Network

## Goal
Run the whole lab as virtual machines on one Windows workstation, in a shared
virtual network where the VMs can reach each other and the internet, but are
not reachable from outside.

## Host

| | |
|---|---|
| CPU | Intel i7-12700K (12 cores / 20 threads) |
| RAM | 64 GB |
| OS | Windows 11 |
| Hypervisor | VMware Workstation Pro 26.0 (free for personal use) |

Hyper-V is enabled on the host because WSL 2 and Docker Desktop need it.
VMware then runs on top of the Windows Hypervisor Platform. This works, but it
is slower than native VMware and caused one VM hang (see *Problems & Fixes*).

## Steps

### 1. Install VMware Workstation Pro
Free for personal use since 2024, no license key needed.

### 2. Choose the lab network
The plan was a dedicated NAT network `192.168.50.0/24` on a new adapter
(VMnet2). VMware Workstation on Windows only supports **one** NAT network,
and that is the default VMnet8. A new VMnet can only be host-only, which has
no internet access, and the Wazuh installer needs to download packages.

Decision: the lab uses the default NAT network **VMnet8** and the unused
VMnet2 was removed again in the Virtual Network Editor.

| Setting | Value |
|---|---|
| Network | VMnet8 (NAT) |
| Subnet | 192.168.17.0/24 |
| Host adapter | 192.168.17.1 |
| Gateway / DNS | 192.168.17.2 |
| DHCP range | 192.168.17.128 – .254 |

![Virtual Network Editor with VMnet8 as NAT network on 192.168.17.0/24](../screenshots/01-vmware-network.png)

### 3. Address plan
All lab machines get a static IP below the DHCP range, so they never collide
with DHCP leases.

| Host | IP |
|---|---|
| dc01 | 192.168.17.5 |
| wazuh-server | 192.168.17.10 |
| win-client | 192.168.17.20 |
| linux-client | 192.168.17.30 |
| kali | 192.168.17.40 |

### 4. Resource plan

| VM | vCPU | RAM | Disk | Runs |
|---|---|---|---|---|
| wazuh-server | 4 | 12 GB | 80 GB | always |
| win-client | 4 | 8 GB | 60 GB | always |
| linux-client | 2 | 2 GB | 20 GB | always |
| kali | 4 | 8 GB | 50 GB | during tests |
| dc01 | 2 | 4 GB | 60 GB | from phase 5 |

34 GB RAM in total, which leaves about 30 GB for the host. Disks are thin
provisioned (not pre-allocated).

## Verification
- The Wazuh server downloads packages through the NAT gateway (apt, installer).
- `ssh <user>@192.168.17.10` from the Windows host works.

## Problems & Fixes
- **Only one NAT network:** Selecting NAT for a new VMnet is not possible on
  Windows hosts → VMware limitation → lab moved to the default VMnet8.

## Next
[02 – Wazuh Server](02-wazuh-server.md)
