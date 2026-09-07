# Workstation architecture — the whole picture

Companion to `gitops-workstation-blueprint.md`. The blueprint states the
design; this file states **where things physically run and who owns what**,
including decisions made after the blueprint was written.

---

## 1. The stack, end to end

```
                        GitHub  ── source of truth
                          │
        ┌─────────────────┼──────────────────────┐
        │                 │                      │
   NixOS flake       project repos           infra repo
   (~/NixOS)      devcontainer.json +      terraform +
                       mise.toml           argo manifests
        │                 │                      │
        ▼                 ▼                      ▼
┌───────────────────────────────────────────────────────────┐
│ LAPTOP  (NixOS, fully declarative)                        │
│                                                           │
│  Layer 1 — host                                           │
│    kernel · drivers · desktop · zsh · git · direnv         │
│    VS Code (UI ONLY) · ssh client + keys · browser         │
│    mise (binary) · devpod (binary) · podman (fallback)     │
│    ✗ NO terraform, kubectl, helm, python, node, LSPs       │
│                                                           │
│  Layer 2 — placement, chosen PER WORKSPACE                 │
│    devpod --provider docker  →  local podman               │
│    devpod --provider ssh     →  Proxmox devbox  (default)  │
└───────────────────────────────────────────────────────────┘
                          │ ssh tunnel (devpod-managed)
                          ▼
┌───────────────────────────────────────────────────────────┐
│ PROXMOX  (hypervisor — owns VMs only, never containers)   │
│                                                           │
│   devbox VM ── podman + sshd. Nothing else.                │
│     └── dev container  ← Layer 3                           │
│           devcontainer.json → userland (OS, system libs)   │
│           mise.toml         → tool versions inside it      │
│           vscode-server     → installed by devpod          │
│           workspace extensions (python, terraform)         │
│           the source code                                  │
│                                                           │
│   talos VMs ── Kubernetes nodes                            │
└───────────────────────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────┐
│ KUBERNETES  (Talos nodes)                                 │
│   Argo CD    → owns in-cluster state                       │
│   SOPS + age → secrets                                     │
│   GHCR       → images                                      │
│   Prom/Loki/Grafana → observability                        │
└───────────────────────────────────────────────────────────┘
```

---

## 2. The editor — the only component that spans two layers

It is **two programs**, not one:

| Half | Runs | Contains | Must not contain |
|---|---|---|---|
| **Client** | laptop | UI, theme, keybindings, GitLens | language servers, project tools |
| **Server** | dev container | LSPs, formatters, debuggers, toolchain | your personal keybindings |

VS Code installs the server into the container automatically and routes over
SSH. Extensions declare which side they run on, so UI extensions stay local
and workspace extensions land in the container. Declare workspace extensions
in `devcontainer.json` → `customizations.vscode.extensions`; hand-installed
ones die with the container.

**Why the client stays local:** keystroke latency is the one thing that
cannot be moved over a network. Everything else is throughput work.

**Why the server is remote:** it must see the project's Python and Terraform,
not the host's. A host-side LSP will autocomplete against the wrong version
and you will not find out until runtime.

> DevPod supports vscode, the JetBrains family, zed, openvscode, and `none` —
> **not neovim**. Neovim users use `--ide none` and `ssh <workspace>.devpod`.

---

## 3. Choosing tools per repo

| Repo shape | mise | devcontainer.json | devpod | devenv |
|---|:--:|:--:|:--:|:--:|
| Infra repo (terraform, kubectl, sops) | ✅ | — | — | — |
| App needing production parity | ✅ | ✅ | ✅ | — |
| Nix-native repo | — | — | — | ✅ |
| App, team on VS Code, local only | opt | ✅ | — | — |

Adding a layer a repo does not need is its own kind of drift. Each tool
enters when a real failure demands it.

**What each one answers:**

- `mise.toml` — *which versions of my tools?* (1007 tools, not just
  languages). Also env vars and tasks: it replaces asdf + direnv + make.
- `devcontainer.json` — *on which OS and system libraries?* A **spec**, not a
  program; read by VS Code, Codespaces, DevPod, and the devcontainer CLI.
- `devpod` — *where does that physically run?* An orchestrator with no
  isolation of its own; it drives Podman.
- `devenv.nix` — the Nix-native alternative to mise. Pins the whole
  dependency closure, and can run services (Postgres) that mise cannot.

**mise cannot install system libraries.** `libpq-dev`, `build-essential`,
`ffmpeg` are the image's job. That boundary decides when a repo needs a
container.

---

## 4. Where dev environments run

Chosen **per workspace**, not globally.

| Provider | Runs on | Use when |
|---|---|---|
| `docker` (→ podman) | laptop | offline, fast edit loop, no cluster access needed |
| `ssh` | Proxmox devbox VM | **default** — heavy builds, or the repo talks to Talos |

**Why Proxmox by default once Talos exists:** Talos has no SSH; `talosctl`
and `kubectl` reach it over its API. A container on the devbox VM is already
on that network — no VPN, no split-horizon DNS, better bandwidth to the
registry.

**Why the devbox is a VM and not the Proxmox host:** the hypervisor owns VMs.
A hypervisor that also runs containers is one you cannot reboot safely.

**Why a local runtime is still kept:** if the only container runtime is
remote, Proxmox becomes a single point of failure for the ability to work at
all. Podman on the laptop is the offline fallback.

---

## 5. Hard rules

1. **One owner per layer.** Never introduce a second controller for something
   another controller already owns.
2. **Nothing project-specific on the host.** No terraform, kubectl, helm,
   python, node, or LSPs in `environment.systemPackages`.
3. **A repo has `mise.toml` OR `devenv.nix`**, never both.
4. **A runtime is owned by the base image OR by mise**, never both. Two
   installs of Python means PATH order decides silently — a bug even when it
   currently works.
5. **Manual configuration is drift.** An imperative install does not
   overwrite a declarative one; it silently shadows it.
6. **Never auto-reconcile the workstation.** Git is truth; the `switch` is
   manual.
7. **Declarative mistakes cost one line to reverse. Imperative ones cost an
   afternoon.** This is the reason for all of the above.

---

## 6. Current state — what is not yet true

| # | Item | Status |
|---|---|---|
| 1 | Docker and Podman both enabled | **migration state.** 4 compose stacks (linkwarden, `~/compose.yml`, agent-brain, KiroCrew) are hand-managed **outside Git** — the largest remaining drift |
| 2 | Podman on the laptop | zero consumers today. **Removal criterion:** if no local workspace and no local `podman run` for one month after the Proxmox path works, delete it from the flake |
| 3 | Editor | `variables.nix` says `nixvim`; the plan is `vscode`. Not yet switched |
| 4 | Proxmox devbox VM | **not built.** Needs podman + sshd + key auth |
| 5 | DevPod workspaces | none exist yet |
| 6 | mise | declared and built; `nixos-rebuild switch` not yet run |
| 7 | secretspec, vCluster | deliberately deferred |

---

## 7. The disposability test

Wipe the laptop → install NixOS → clone `~/NixOS` → `nixos-rebuild switch`
→ clone project repos → `devpod up`. Everything returns.

Under the Proxmox architecture this gets *stronger*: work state lives on the
devbox VM, so wiping the laptop costs a rebuild and nothing else — no
containers to recreate, no volumes to restore.

**Anything that does not survive that sequence is drift, and item 1 in §6 is
the current failure.**
