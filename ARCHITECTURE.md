# Workstation architecture — the whole picture

Companion to `gitops-workstation-blueprint.md`. The blueprint states the
design; this file states **where things physically run and who owns what**,
including decisions made after the blueprint was written.

> **Status as of 2026-09-07.** Two machines exist: this laptop and
> `management-1`. Proxmox, Talos and the `devhost` VM do **not** exist yet.
> The laptop's disposability test has been **proven** (§7). Dev environments
> (§4) are the next real work and currently have zero adoption.

---

## 1. The stack, end to end

Boxes marked **LIVE** exist today. Boxes marked *PLANNED* do not.

```
                        GitHub  ── source of truth
                          │
    ┌─────────────────────┼──────────────┬──────────────────┐
    │                     │              │                  │
NixOS flake         project repos    homelab repo      vault repo
(nazmur96/NixOS)  devcontainer.json  compose stacks   Passwords.kdbx
   PUBLIC          + mise.toml        + blueprints      private
    │                     │              │
    ▼                     ▼              │
┌───────────────────────────────────────────────────────────┐
│ LAPTOP  (NixOS, fully declarative)                 LIVE  │
│                                                           │
│  Layer 1 — host                                           │
│    kernel · drivers · hyprland · zsh · git · direnv        │
│    VS Code (UI ONLY) · ssh client + keys · browser         │
│    mise (binary) · devpod (binary) · podman · docker       │
│    tailscale · AdGuard (DNS, splits *.ts.net) · keepassxc  │
│    ✗ NO terraform, kubectl, helm, python, LSPs             │
│    ⚠ node/pnpm/bun present — the one Layer-1 exception     │
│                                                           │
│  Layer 2 — placement, chosen PER WORKSPACE                 │
│    devpod --provider docker  →  local podman   ← only one  │
│    devpod --provider ssh     →  devhost        *PLANNED*   │
└───────────────────────────────────────────────────────────┘
                          │
                          │  tailnet (MagicDNS, no public ports)
                          ▼
┌───────────────────────────────────────────────────────────┐
│ management-1  (Hetzner Cloud, 2 vCPU / 4 GB / 40 GB) LIVE │
│ The MANAGEMENT PLANE. Deliberately not the cluster, so it  │
│ survives the cluster. Declared in nazmur96/homelab.        │
│                                                           │
│   Authentik   :9443  identity — SAML→AWS, OIDC→Linkwarden  │
│   Caddy       :8080  forward-auth gate for Homepage        │
│   Homepage    :3001  dashboard (no login of its own)       │
│   Linkwarden  :3002  bookmarks — OIDC + local break-glass  │
│   Vaultwarden :3003  passwords — own login, NOT behind SSO │
│   agent-brain :8443  graphiti MCP + FalkorDB               │
│   claude-chat :443   *** PUBLIC via Tailscale Funnel ***   │
│                                                           │
│   ⚠ /opt/agent-brain is imperative — the last drift here   │
└───────────────────────────────────────────────────────────┘

    ─────────────────  everything below is PLANNED  ─────────────────

┌───────────────────────────────────────────────────────────┐
│ DEDICATED BOX  (~64 GB)                          PLANNED  │
│   PROXMOX — hypervisor, owns VMs only, never containers    │
│     devhost VM ── podman + sshd. Nothing else.             │
│       └── dev container  ← Layer 3                         │
│             devcontainer.json → userland (OS, system libs) │
│             mise.toml         → tool versions inside it    │
│             vscode-server     → installed by devpod        │
│             workspace extensions (python, terraform)       │
│             the source code                                │
│     talos VMs ── Kubernetes nodes                          │
│                                                            │
│   KUBERNETES (Talos)                                       │
│     Argo CD → in-cluster state · SOPS+age → secrets        │
│     GHCR → images · Prom/Loki/Grafana → observability      │
└───────────────────────────────────────────────────────────┘
```

**Why management-1 is separate from the cluster.** The things you need in
order to fix the cluster must not live inside it. Identity, the dashboard and
the password vault are all break-glass tools; a cluster outage must not take
them with it. That is the whole reason a 4 GB VPS is the right shape for this
job and the wrong shape for dev environments.

---

## 2. The editor — the only component that spans two layers

It is **two programs**, not one:

| Half | Runs | Contains | Must not contain | Status |
|---|---|---|---|---|
| **Client** | laptop | UI, theme, keybindings, GitLens, chat | language servers, project tools | ✅ done |
| **Server** | dev container | LSPs, formatters, debuggers, toolchain | your personal keybindings | ⬜ no container exists yet |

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

**Terminal vim keeps `$EDITOR`.** VS Code is imported explicitly rather than
through `vars.editor`, because that would set `$EDITOR=code` — and `code`
returns immediately without `--wait`, so git would see an empty commit
message every time.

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

> **Devbox (Jetify)** is deliberately not in this table. It answers the same
> question as `devenv.nix` and `mise.toml`, and a third answer to a settled
> question is drift. Not to be confused with the `devhost` VM.

---

## 4. Where dev environments run

Chosen **per workspace**, not globally.

| Provider | Runs on | Use when | Status |
|---|---|---|---|
| `docker` (→ podman) | laptop | offline, fast edit loop, no cluster access needed | ✅ **the only provider today** |
| `ssh` | `devhost` VM on Proxmox | heavy builds, or the repo talks to Talos | ⬜ host does not exist |
| — | `management-1` | ❌ **never.** 2.5 of 3.7 GB already used, and it is the management plane, not a build box | ✗ excluded by design |

**Local podman is correct for now**, and not as a compromise: the
`devcontainer.json` is byte-identical either way, and moving to a remote
provider later is one DevPod flag. That indirection is the entire reason
DevPod sits in the middle instead of running podman directly.

**Why the devhost becomes default once Talos exists:** Talos has no SSH;
`talosctl` and `kubectl` reach it over its API. A container on the devhost VM
is already on that network — no VPN, no split-horizon DNS, better bandwidth
to the registry.

**Why the devhost is a VM and not the Proxmox host:** the hypervisor owns
VMs. A hypervisor that also runs containers is one you cannot reboot safely.

**Why a local runtime is still kept:** if the only container runtime is
remote, that host becomes a single point of failure for the ability to work at
all. Podman on the laptop is the offline fallback.

---

## 5. Hard rules

1. **One owner per layer.** Never introduce a second controller for something
   another controller already owns.
2. **Nothing project-specific on the host.** No terraform, kubectl, helm,
   python, or LSPs in `environment.systemPackages`.
3. **A repo has `mise.toml` OR `devenv.nix`**, never both.
4. **A runtime is owned by the base image OR by mise**, never both. Two
   installs of Python means PATH order decides silently — a bug even when it
   currently works.
5. **Manual configuration is drift.** An imperative install does not
   overwrite a declarative one; it silently shadows it.
6. **Never auto-reconcile the workstation.** Git is truth; the `switch` is
   manual.
7. **A secret committed to a flake is a published secret.** `nazmur96/NixOS`
   is public, *and* `nixos-rebuild --flake` copies every tracked file into the
   world-readable `/nix/store` — so this holds even for a private flake repo.
8. **A value that is not secret does not belong in a secrets file.** Secrets
   files are not in Git and never appear in a diff, so anything hidden there
   is never reviewed. This cost a working SSO login to a one-character typo.
9. **A declaration is a full update, not a patch.** Declaring an object that
   already exists resets every field the declaration omits. Read the whole
   row before, diff the whole row after.
10. **Declarative mistakes cost one line to reverse. Imperative ones cost an
    afternoon.** This is the reason for all of the above.

---

## 6. Current state — what is not yet true

| # | Item | Status |
|---|---|---|
| 1 | **Dev environments** | **zero adoption.** mise, devpod and the devcontainer CLI are installed; no repo has a `mise.toml`, `devcontainer.json` or `devenv.nix`. This is the next real work. |
| 2 | `devhost` VM / Proxmox | **not built, no hardware.** Needs the dedicated box from `two-tier-server-plan`. Local podman is the working provider meanwhile. |
| 3 | DevPod workspaces | none exist yet |
| 4 | Docker **and** Podman both enabled | migration state, but **nothing is running on the laptop.** `~/compose.yml`, `~/KiroCrew` and `~/linkwarden/` are dead files, not live drift — `~/linkwarden` is superseded by the server. Delete them. |
| 5 | Podman on the laptop | now has a purpose: it is the DevPod provider. The earlier removal criterion no longer applies. |
| 6 | `/opt/agent-brain` on management-1 | **fully imperative**, including hand-edited Python and leftover `.bak` files. The last undeclared stack. |
| 7 | AWS half of the SAML federation | IAM SAML provider + `AuthentikAdmin` role created by CLI, not Terraform |
| 8 | Homepage's Authentik proxy provider | exists only in Authentik's Postgres; no blueprint. AWS and Linkwarden are declared. |
| 9 | `~/.ssh/config` | hand-written. A `programs.ssh.matchBlocks` module was written and reverted — the option would not take effect. |
| 10 | secretspec, vCluster, Infisical | deliberately deferred |

**Resolved since the last revision:** editor (both halves chosen, client
done) · mise switched · Tailscale · Homepage/Linkwarden moved off the laptop
and made declarative · human secrets settled (Vaultwarden + KeePassXC) ·
these documents committed.

---

## 7. The disposability test

Wipe the laptop → install NixOS → clone `nazmur96/NixOS` → `nixos-rebuild
switch` → clone project repos → `devpod up`. Everything returns.

**Proven on 2026-09-07**, not assumed: the repo was cloned fresh from GitHub
into a scratch directory and built with no reference to the working tree. The
resulting closure contains `tailscale` and its unit, the AdGuard split-DNS
rule, devpod, the devcontainer CLI, mise, podman, docker, VS Code with its
extensions and MCP config, and the launcher with every homelab entry.

Getting there required committing 27 files and 542 lines that existed only on
the machine — including Tailscale itself, which means a rebuilt laptop could
not have reached *anything* until that was fixed.

**The bootstrap order, since it is not obvious:**

```
GitHub login → clone nazmur96/vault → open Passwords.kdbx
  → new SSH key → clone NixOS → rebuild → tailscale up → everything else
```

Private keys and the Tailscale auth key are deliberately **not** in Git (see
rule 7), so the first two steps are the only ones that need a human.

**What still does not survive the sequence:** `~/.ssh/config` (§6 item 9) and
`~/Downloads/nextwork-day1.pem`. Everything else is now recoverable.
