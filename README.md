# Homelab Security Lab

![Status](https://img.shields.io/badge/status-active-blue)
![Lab](https://img.shields.io/badge/lab-Proxmox-orange)
![Focus](https://img.shields.io/badge/focus-cybersecurity-green)

Small x86-based cybersecurity homelab running on a Lenovo ThinkCentre M720Q with Proxmox VE.

The goal of this lab is to learn practical networking, virtualization, firewalling, tunneling, service isolation, and basic infrastructure security using real systems.

## Documentation

- [Inventory](docs/inventory.md)
- [Network topology](docs/network-topology.md)
- [Security roadmap](docs/security-roadmap.md)
- [Isolated Hermes and local inference](docs/local-ai.md)

## Local AI project

I ran Hermes in an isolated Proxmox VM and connected it to a Windows inference workstation through a loopback-only model gateway over SSH. The [companion RTX 3080 project](https://github.com/extasyys/strata-rtx3080) documents the Strata source patch, profiling, and benchmarks. The released patch reached **221.18 tokens/s during decode on a completed response** and improved decode throughput **10.3%** in the matched benchmark. The RTX 3080 has since been sold, so the benchmark describes the previous deployment.


## Current setup

| Area | Technology |
|---|---|
| Hypervisor | Proxmox VE 9.1.1 |
| CPU | Intel Core i5-8400T, 6C/6T, 1.70–3.30 GHz, 35 W TDP |
| Host | Lenovo ThinkCentre M720Q |
| RAM | 16 GB |
| Storage | 240 GB SSD |
| Network | 1x onboard NIC + 1x USB-C to RJ45 adapter |
| Firewall / routing | OPNsense VM |
| Containers | LXC |
| Virtual machines | QEMU/KVM |
| Tunnel access | Cloudflare Tunnel |
| Game server relay | WireGuard VPN to external Lithuanian VPS |

## Current services

| Public name | Type | Purpose |
|---|---|---|
| `ct-cloudflared` | LXC | Cloudflare Tunnel connector for selected public web services |
| `ct-discordbot` | LXC | Lightweight Discord bot workload |
| `vm-ubuntu-server` | VM | Minecraft server with WireGuard VPS relay |
| `vm-opnsense-firewall` | VM | Main home firewall/router |
| `vm-security-lab` | VM | Security lab VM, sanitized public name |

## Network summary

The Proxmox host sits behind the main ASUS router and runs OPNsense as the real home firewall/router.

External exposure is handled without router port forwarding:

- Cloudflare Tunnel for selected websites
- WireGuard tunnel to a Lithuanian VPS for Minecraft server traffic

## What this repo documents

- Proxmox host inventory
- VM and container layout
- Network topology
- External access design
- Current hardening status
- Security improvement roadmap

## Security note

This repository does not include:

- real public IP addresses
- private IP addresses
- VPN credentials
- Cloudflare tokens
- exported firewall configs
- raw Proxmox screenshots
- SSH keys
- passwords
- sensitive service names
