# Three paused VMs and a full thin pool

**8 September 2026** · Proxmox VE · QEMU/KVM · LVM thin provisioning

Three virtual machines paused with `io-error`. The guests still reported free space. The missing capacity was one layer lower, in the physical pool backing their virtual disks.

## Diagnosis

I compared the guest filesystems, the Proxmox storage view and the LVM thin pools. The NVMe pool had allocated **100%** of its data space. The SATA pool was at **2.8%**. The NVMe volume group still held some unallocated extents outside the thin pool.

A thin disk can advertise more space than the pool has left. A guest may see room for a file while the host has nowhere to allocate the next block. Deleting a file inside one guest would also have required that guest to be able to write.

## Recovery decisions

| Step | Evidence | Action |
|---|---|---|
| Restore writes | The volume group had spare extents. | I extended the NVMe pool by 8 GiB, then added 6 GiB as queued writes consumed the first allocation. I resumed all three guests without restarting them. |
| Move active writes | SATA had capacity for two system disks. | I started live copies of the Windows and Hermes system disks. I kept the original volumes and the existing Windows snapshots during the move. |
| Handle a disconnect | Both copy supervisors reported a broken pipe. QEMU still had two active mirror jobs. | I checked each destination, size, block graph and synchronization state before deciding whether to retry. |
| Finish the switch | Both mirrors had reached the ready state. | I completed the existing jobs under the Proxmox configuration lock and saved the new disk mappings. I avoided starting duplicate copies. |

## How I checked recovery

- **Hypervisor** — All three guests returned to a running state. The live QEMU block paths and saved Proxmox configurations agreed on both new system disks. No mirror jobs remained.
- **Guest storage** — Small write, flush and readback probes passed on the Linux root filesystem and both Windows volumes tested. Windows marked both volumes clean. A separate EFI partition warning remained outside the scope of those checks.
- **Services** — The Hermes container was running. The third guest responded through its guest agent and a game server query succeeded.

Some QEMU output still carried older `nospace` labels. I checked current state and fresh writes before interpreting those labels as another failure. The checks established that the tested paths worked again. They could not prove the integrity of every file or replace a restore test.

## Capacity after the move

| Observation | NVMe pool allocated | SATA pool allocated |
|---|---:|---:|
| At the incident | 100% | 2.8% |
| At the end of recovery | 97.24% | 56.55% |
| 17 December inventory | 81.84% | 68.07% |

Keeping the original volumes preserved a rollback option and kept their blocks allocated. At the end of recovery, only **4.28 GiB** remained free in the NVMe pool. The December values reflect later changes over several months. I verified that both system disks still pointed to SATA in the saved guest configurations.

## What I would monitor

I now check physical pool usage alongside guest free space. These read-only commands show data allocation, metadata allocation and the reserve available to expand a pool.

```sh
pvesm status
lvs -o vg_name,lv_name,lv_size,data_percent,metadata_percent --select 'lv_attr=~^t'
vgs -o vg_name,vg_size,vg_free
```

I would alert on both data and metadata consumption, review growth before starting large writes and test the alert path. A retained source disk becomes stale after cutover. Before rolling back a snapshot, I would check which disks it references and how to preserve newer writes.

[Current inventory](inventory.md) · [Backup and restore plan](backup-plan.md) · [Lab overview](../README.md)
