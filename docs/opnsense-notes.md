# OPNsense on a single Proxmox host

I run the home firewall as a virtual machine with two virtual CPUs, 4 GiB of RAM and a 32 GiB system disk. Its two network interfaces connect to separate Linux bridges backed by the onboard Ethernet port and a USB adapter.

## Operating trade-offs

| Decision | Consequence | Check |
|---|---|---|
| Run the router on the same host as the lab | Host maintenance can interrupt routing and remote management together. | Check local console access and the recovery plan before disruptive work. |
| Start the router automatically | Routing can recover after a host restart. | Verify connectivity after the VM starts. The power state alone cannot establish that routing works. |
| Share one bridge among multiple workloads | Some traffic can stay on the same layer 2 network. | Review guest firewall policies and test which destinations each workload can reach. |

## Review scope

On 17 December 2026 I checked the VM state, startup setting, bridge configuration and interface membership from Proxmox. I did not perform a WAN exposure test, audit the internal OPNsense ruleset or interrupt traffic for a failover test.

[Network diagram](network-topology.md) · [Recovery plan](backup-plan.md) · [Lab overview](../README.md)
