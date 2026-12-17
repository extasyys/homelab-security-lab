# Network topology

**17 December 2026** · Logical view of the host and guest network connections

```mermaid
flowchart TB
    A["Onboard Ethernet"] --- S["Shared Linux bridge"]
    B["USB Ethernet"] --- R["Second Linux bridge"]
    S --- F["OPNsense VM"]
    R --- F
    S --- H["Proxmox management"]
    S --- M["Monitoring LXC"]
    S --- C["Tunnel LXC"]
    S --- G["Application and lab guests"]
    C -->|"Outbound tunnel"| E["Cloudflare"]
```

The lines show interface attachments. Only the tunnel arrow indicates a connection direction. I checked the bridge ports, the running guest interfaces and the saved guest configurations. The diagram leaves out internal firewall bridges and groups several workloads together.

## Where the boundaries are

- **Routing.** [OPNsense](opnsense-notes.md) is the only VM attached to both physical network paths. Traffic between guests on the shared bridge can stay on that bridge, so the router alone cannot enforce every guest boundary.
- **Guest isolation.** Selected guests use Proxmox firewall rules on their virtual interfaces. The restricted AI lab has default-deny policies for both directions and specific exceptions. It was stopped during the inventory, so the review covered its saved configuration.
- **Service access.** An unprivileged LXC runs the Cloudflare Tunnel connector. I checked the service state without publishing endpoints or testing every public route.
- **Monitoring.** A separate unprivileged LXC hosts Uptime Kuma, Beszel and a dashboard in Docker. A local monitor can lose visibility when the host itself goes down. An independent check would cover that failure mode.

## Earlier deployments

I previously relayed game traffic through a VPS over WireGuard. The [Hermes inference experiment](local-ai.md) used a separate SSH reverse forward between loopback listeners. Both designs have their own scope. The current bridge review did not test either historical path.

[Inventory](inventory.md) · [Security roadmap](security-roadmap.md) · [Lab overview](../README.md)
