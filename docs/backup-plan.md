# Backup and restore plan

On 17 December 2026 I checked the configured Proxmox storage targets and backup job list. I found one local LXC archive dated 4 November and no scheduled Proxmox backup jobs. This review covered Proxmox-managed backups. Other copies or external jobs would need separate verification.

The [September storage recovery](storage-recovery.md) resumed live guests and moved two virtual disks. It did not exercise a restore from backup.

## Recovery priorities

| Workload | What to preserve | How I would verify recovery |
|---|---|---|
| OPNsense | Protected configuration export and VM backup | Boot with isolated interfaces, check assignments and exercise representative firewall rules. |
| Tunnel and application services | Guest backups, service configuration and protected credentials | Start without external access and verify local health with test dependencies. |
| Monitoring | Service definitions, persistent data and alert configuration | Recover monitors and route a test alert to a safe destination. |
| Lab guests | Irreplaceable project data and reproducible setup notes | Rebuild a guest and compare a sample of restored data. |

## First restore drill

1. Select a low-impact container. Record the archive date, checksum, expected files and expected service state.
2. Verify sufficient data and metadata headroom on the destination. Keep an independent backup copy outside the host.
3. Restore under a new guest identifier with networking disconnected. Keep the original guest intact.
4. Attach only an isolated test network. Prevent duplicate tunnel connections, external notifications and production writes.
5. Check file contents, permissions, service startup and a local health request. Record elapsed time, the age of recovered data and any manual steps.
6. Review the result before scheduling the next drill. Keep secrets and raw restore logs out of the public record.

The drill is planned. I have yet to measure recovery time or confirm a recovery point from this archive.

[Inventory](inventory.md) · [Security roadmap](security-roadmap.md) · [Lab overview](../README.md)
