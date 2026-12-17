# Proxmox security homelab

I run my home firewall, application servers and test environments on a Lenovo ThinkCentre M720q. The most useful lessons have come from keeping the network running while I change the lab.

**17 December 2026** · 8 virtual machines · 4 LXC containers · 24 GB RAM · NVMe and SATA storage

[Network diagram](docs/network-topology.md) · [Inventory](docs/inventory.md) · [Security roadmap](docs/security-roadmap.md) · [Recovery plan](docs/backup-plan.md)

## When three VMs stopped writing

Three guests paused with I/O errors even though their filesystems still showed free space. The NVMe thin pool had reached **100% allocation**. I added 14 GiB from the volume group reserve, resumed all three VMs without a reboot and moved two active system disks to SATA.

The connection supervising the copies dropped. I checked QEMU's block jobs and found that both mirrors were already synchronized. I finished the existing jobs and verified writes inside the guests.

**[Read the incident report and verification steps →](docs/storage-recovery.md)**

## How the lab fits together

| Area | Design | What I checked |
|---|---|---|
| Routing | [OPNsense](docs/opnsense-notes.md) runs in a VM with two network interfaces. | Each interface connects to a different physical uplink through a Linux bridge. |
| Access | Cloudflare Tunnel publishes selected web services. | The connector was active in an unprivileged container. |
| Monitoring | A dedicated LXC runs Docker with Uptime Kuma, Beszel and a dashboard. | All three containers were running. Uptime Kuma reported healthy. |
| Isolation | Selected guests have individual Proxmox firewall policies. | The lab VM's policy restricts both inbound and outbound traffic. |
| Capacity | Workloads share two LVM thin pools. | Five VMs and three containers were running. Their configured memory totaled 20.5 GiB. |

## Local AI across two machines

I connected Hermes in a Proxmox VM to a Windows inference workstation over a reverse SSH tunnel. The model endpoint stayed on loopback. On the workstation I profiled storage stalls and patched Strata's C++ reader. Qwen4 35B decode throughput rose **10.3%** in matched tests on a 10 GB RTX 3080. Total request time stayed about the same.

[Gateway design and checks](docs/local-ai.md) · [Strata source and benchmarks](https://github.com/extasyys/strata-rtx3080)

## What I’m working on next

My next recovery test is to restore a guest onto an isolated network and verify its data before connecting it to any services. The [backup plan](docs/backup-plan.md) separates existing archives from tested recovery.

This is a dated, sanitized record. I group private workloads by role and omit addresses, access details, raw configurations and logs.
