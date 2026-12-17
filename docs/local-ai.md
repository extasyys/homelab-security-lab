# Isolated Hermes and local inference

In December 2026 I connected an agent in a Proxmox VM to a model running on a separate Windows workstation. The workstation's RTX 3080 ran inference. I later retired that GPU setup.

The [17 December inventory](inventory.md) showed two distinct guests. The restricted AI lab VM was stopped. A separate Debian VM was running Hermes in Docker. I verified the process there without sending a model request. The diagram below documents the earlier workstation experiment.

```mermaid
flowchart LR
    subgraph Lab["Proxmox homelab"]
        Hermes["Hermes in isolated VM"]
        Guest["VM loopback listener"]
        Hermes --> Guest
    end
    subgraph Workstation["Windows inference workstation"]
        Gate["Model gateway on host loopback"]
        Strata["Strata on host loopback"]
        Gate --> Strata
    end
    Guest -->|"SSH reverse forward"| Gate
```

## Boundaries and checks

- The workstation initiated an SSH reverse forward. The VM's loopback listener led to the workstation's loopback model gateway. This kept inference independent of the Cloudflare and WireGuard paths.
- The gateway forwards a narrow API surface for model metadata and text chat completions. It limits request size and accepts standard function-tool schemas. Tool execution remains the responsibility of the caller in the VM.
- Startup checks that the model endpoint answers through the tunnel and that selected home management endpoints are unreachable from the VM. Hermes starts after the checks pass. These probes test specific routes at startup. They cover only those routes.
- The validation suite used a local copy of the gateway with synthetic prompts, streamed responses, and mock tools. It included retrieval from a 126,051-token prompt. The 100-request endurance run exercised the serving and gateway path with synthetic traffic.

## Related engineering work

On the workstation I profiled intermittent Windows I/O stalls and changed Strata's per-layer embedding reader to split small reads and bulk reads across two SSDs. The released patch validates replica data and falls back to the primary file. The matched benchmark improved decode throughput from **160.84 to 177.45 tokens/s**, with total request time effectively flat. The fastest completed response reached **221.18 tokens/s during decode**. The highest experimental peak, **234.26 tokens/s**, reached a length cap before a final answer. The 100-request run averaged **181.43 tokens/s** including time between requests.

[Strata source and benchmark project](https://github.com/extasyys/strata-rtx3080) · [Peak and sustained results](https://github.com/extasyys/strata-rtx3080/blob/main/PERFORMANCE.md)

[Lab overview](../README.md)
