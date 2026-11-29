<div align="center">

# A Workstation Managed in Git

**My architecture guide for a declarative NixOS workstation, reproducible development environments, and a Git-managed homelab.**

[Start with the architecture](https://github.com/nazmur96/workstation-architecture/blob/main/ARCHITECTURE.md) · [Workstation configuration](https://github.com/nazmur96/NixOS) · [Homelab configuration](https://github.com/nazmur96/homelab)

</div>

The aim is to make the machine rebuildable from version-controlled configuration, with one owner for each layer. NixOS owns the host; project environments own their tools; infrastructure and cluster state have their own declarative sources.

This repository contains **design documents and dated implementation checkpoints**. A planned component in the blueprint is not a claim that it is already running. Follow each document's status notes; older diagrams may retain earlier tool choices. Current catalog labs use Docker with DevPod.

## Read the guide

| Document | What it explains |
| :--- | :--- |
| [Architecture](https://github.com/nazmur96/workstation-architecture/blob/main/ARCHITECTURE.md) | Where components run, who owns each layer, development environments, hard rules and the workstation recovery test. |
| [Full blueprint](https://github.com/nazmur96/workstation-architecture/blob/main/gitops-workstation-blueprint.md) | The broader design: workstation, infrastructure, clusters, immutable artifacts, secrets and recovery. |
| [Tool inventory](https://github.com/nazmur96/workstation-architecture/blob/main/TOOLS.md) | Tool choices, adoption status, conflicts and lessons from the implementation. |
| [Infrastructure plan](https://github.com/nazmur96/workstation-architecture/blob/main/TIER2.md) | The next layer: infrastructure ownership, prerequisites and the phased plan. |
| [Proxmox host notes](https://github.com/nazmur96/workstation-architecture/blob/main/hypervisor-1/README.md) | Storage, networking, configuration files and operational lessons. |

## Related implementation

- [NixOS](https://github.com/nazmur96/NixOS) — the workstation flake, host modules and Home Manager configuration, based on Sly-Harvey's project.
- [Homelab](https://github.com/nazmur96/homelab) — management services, Compose stacks, identity blueprints and operating instructions.
- [DevOps / SRE projects](https://github.com/nazmur96/devops-sre-projects) — the hands-on learning catalog and existing lab write-ups.

This is documentation of my own environment, not a drop-in configuration for another machine. Read the design and adapt host-specific values before using examples. Workstation activation stays manual; publishing this guide does not apply any configuration.
