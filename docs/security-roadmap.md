# Security and operations roadmap

**Reviewed 17 December 2026.** I separate what I saw in the configuration, what I tested and what I still need to validate.

| Area | Evidence from the review | Next check |
|---|---|---|
| Management | I connected with an SSH key and verified the host identity against the saved host key. | Review account privileges, MFA coverage and recovery access. |
| Guest policies | The Proxmox firewall was running. Selected guests had enabled policies with an inbound default of deny. | Test allowed and blocked paths from each guest in an isolated maintenance window. |
| Network layout | OPNsense uses two physical network paths. Several workloads share a bridge. | Define a service access matrix before changing segmentation. |
| Service monitoring | Uptime Kuma, Beszel and a dashboard were running together in a dedicated container. | Test alert delivery for a failed service and for loss of the host itself. |
| Storage | Both thin pools reported data and metadata consumption. | Validate warnings for low headroom and unexpected growth on both pools. |
| Recovery | I found a local guest archive and reviewed the Proxmox job list. | Establish off-host coverage and complete a timed, isolated restore. |

## Priorities

1. **Prove recovery.** Start with a low-impact container, verify its files and service behavior and record the time taken. Then exercise the firewall recovery procedure without connecting a second router to the live network.
2. **Verify the alerts.** Use a controlled test event and check that it reaches an operator. Avoid filling a live thin pool to test capacity warnings.
3. **Test access boundaries.** Document required flows, confirm both expected successes and expected failures, then decide which guests need separate segments.

The public record omits identity details, network addresses, secret material, exact access rules and configuration exports. The [storage incident](storage-recovery.md) and [backup plan](backup-plan.md) explain the recovery priorities.

[Lab overview](../README.md)
