# Homelab inventory

**Observed 17 December 2026.** This snapshot groups private guests by function. Counts include stopped guests. Running state alone says little about application health.

## Host and capacity

| Component | Observed configuration |
|---|---|
| Platform | Lenovo ThinkCentre M720q running Proxmox VE 9 on bare metal |
| Processor | Intel Core i5-8400T, 6 cores and 6 threads |
| Memory | 24 GB DDR4 at 2666 MT/s, with 16 GB and 8 GB modules |
| Storage | 256 GB NVMe SSD and 240 GB SATA SSD |
| Networking | Onboard Ethernet and a USB Ethernet adapter, each backing a Linux bridge |

The previous inventory listed 16 GB, a single SSD, three VMs and two containers. The host now has **8 VMs and 4 LXC containers**. Eight guests were running during the review.

## Guest inventory

| Workload group | Type | Configured | Running |
|---|---|---:|---:|
| OPNsense firewall and router | VM | 1 | 1 |
| Application and test workloads | VM | 4 | 3 |
| Windows lab | VM | 1 | 0 |
| Restricted AI lab | VM | 1 | 0 |
| Debian VM running Hermes in Docker | VM | 1 | 1 |
| Cloudflare Tunnel | LXC | 1 | 1 |
| Bot service | LXC | 1 | 1 |
| Monitoring and dashboards | LXC | 1 | 1 |
| On-demand application | LXC | 1 | 0 |
| **Total** | | **12** | **8** |

The running guests had **20.5 GiB** of configured memory. Starting the whole inventory at once would bring the configured total to **49.25 GiB** on a 24 GB machine. These figures describe guest settings. Actual usage varies, and Proxmox also needs memory. I check headroom before bringing up the larger labs.

## Storage

| Backing drive | Thin pool size | Data allocated | Metadata allocated | Examples |
|---|---:|---:|---:|---|
| NVMe | 155.23 GiB | 81.84% | 4.03% | Firewall disk and LXC root filesystems |
| SATA | 222.18 GiB | 68.07% | 27.31% | Windows and Hermes system disks |

The host also uses directory storage on NVMe. Multiple storage definitions can share the same underlying filesystem, so I count physical drives and thin pools separately. The [storage incident report](storage-recovery.md) explains why the guest view alone can be misleading.

## What I verified

I compared Proxmox guest and storage listings with the physical disk inventory, LVM reports, guest device assignments and live bridge membership. I checked the tunnel service, the monitoring containers and the running Hermes process separately. I kept all guest identifiers, addresses, configuration exports and service endpoints private.

[Network topology](network-topology.md) · [Security roadmap](security-roadmap.md) · [Lab overview](../README.md)
