# GitOps-Native Disposable DevOps Workstation — Blueprint

> **The one-sentence version:** Git defines everything; CI builds and validates; registries hold immutable artifacts; **Nix** owns the workstation, **containers** own dev environments, **Terraform** owns infrastructure, **Talos** owns Kubernetes nodes, **Argo CD** reconciles the cluster, **SOPS** protects secrets; the physical machines are disposable.
>
> The elegance is not one tool everywhere — it's giving **each layer one correct owner** and connecting them through Git and immutable artifacts.

---

## 0. The whole plan on one page

Everything below is elaboration on this. Read this section and you have the shape.

Tier 3 is **nested under Tier 2**, not a peer of it: the cluster physically runs on the VMs that Terraform provisions.

```text
                        ┌─────────────────────────┐
                        │      GitHub / Gitea      │
                        │     SOURCE OF TRUTH      │
                        └────────────┬────────────┘
                                     │
                                     ▼
                        CI  (build · test · validate · publish)
                                     │
                ┌────────────────────┴────────────────────┐
                ▼                                          ▼
      TIER 1: WORKSTATION                        TIER 2: INFRASTRUCTURE
      ───────────────────                        ──────────────────────
      NixOS  (declarative OS)                    Terraform → Proxmox / Hetzner
        │                                        Packer  (golden VM images)
      Podman (OCI runtime)                       Ansible (supporting only)
        │                                                  │
      DevPod → OCI dev images                              │ provisions VMs
        │                                                  ▼
      your daily driver                          TIER 3: CLUSTER  (runs on the VMs)
                                                 ────────────────
                                                 Talos (node OS)
                                                   │
                                                 Kubernetes
                                                   │
                                                 Argo CD (reconcile)
                                                   │
                                      ┌────────────┼────────────┐
                                      ▼            ▼            ▼
                                    Apps    Observability    Policy
                                            (Prom/Loki/       (Kyverno)
                                             OTel → Grafana)

  CROSS-CUTTING (touches every tier):
    • Registries (GHCR/ECR) — immutable artifacts
    • Secrets (SOPS + age/KMS, optional Vault for dynamic secrets)
    • CI/CD — the factory that produces every artifact
```

### The layer-ownership table — the single reference

This is the heart of the design. Each row has **one owner** and an explicit "must not do."

| Layer | Owner | Owns | Must **not** own |
|---|---|---|---|
| Source of truth | GitHub / Gitea | Desired state of everything | — |
| CI | GH/Gitea Actions | Build, test, validate, publish | Deployment via SSH |
| Workstation OS | NixOS | Kernel, drivers, desktop, base tooling | Project/client toolchains |
| Container runtime | Podman | Running OCI containers | — |
| Dev environments | DevPod + devcontainers | Per-project toolchains, isolation | Host-level installs |
| Artifact store | GHCR / ECR | Immutable OS/OCI/VM images | — |
| Infrastructure | Terraform | VMs, networks, DNS, cloud resources | Nix packages, K8s apps |
| Golden VM images | Packer | Immutable VM images (experiment) | Everything's dependency |
| Supporting automation | Ansible | Odd hosts Nix/TF/K8s don't fit | Primary control plane |
| K8s node OS | Talos | Immutable node OS | Being replaced by NixOS "for consistency" |
| Workload platform | Kubernetes | Running workloads | — |
| K8s reconciliation | Argo CD | Desired → actual state in-cluster | — |
| Secrets | SOPS + age/KMS (opt. Vault) | Encrypted config secrets / dynamic secrets | Plaintext in Git or images |
| Observability | Prom / Loki / OTel / Grafana | Metrics, logs, traces, dashboards | Living inside every DevPod |
| Policy | Kyverno / etc. | Admission enforcement as code | Tribal knowledge |

**The rule that makes all of it work:** *Never introduce a second controller for something another controller already owns.* If Argo owns cluster state, Ansible doesn't deploy apps. If Nix owns the workstation, Ansible doesn't configure it. This single discipline is the difference between a platform and a pile of scripts.

---

## 1. Principles

1. **Git is the source of truth.** If it matters, its desired state is in Git. Manual configuration is drift.
2. **Build, don't mutate.** `Git change → CI → new artifact → deploy/reconcile`, never `SSH → apt install → edit → restart`.
3. **Separate layers.** Each technology gets one clearly defined responsibility (see the table above).
4. **Everything important is replaceable.** The goal isn't *zero manual steps* — it's **zero rediscovery**. You should never have to remember what you installed three months ago.
5. **Artifacts are immutable.** Pin `:v17` or a digest. `latest` is a convenience channel, never a recovery reference.
6. **Reconciliation beats orchestration.** CI builds and validates; the target system reconciles itself wherever practical.

---

## 2. Tier 1 — The workstation (your daily driver)

**Design intent:** the physical machine is boring substrate. All the unique state lives in Git and registries.

```text
┌───────────────────────────────────────────┐
│               PHYSICAL PC                  │
│  CPU / RAM / SSD / GPU / WiFi              │
│                  │                         │
│                NixOS                       │
│         kernel + drivers + desktop         │
│                  │                         │
│          Git + Nix + Podman + DevPod + SSH │
│                  │                         │
│              NOTHING ELSE                  │
└───────────────────────────────────────────┘
```

### Layer 0 — Physical hardware
Provides CPU/RAM/SSD/GPU/network/firmware only. Inherently not GitOps — you can't put a motherboard in Git. Keep machines interchangeable: **common NixOS + a small per-machine `hardware.nix`**, not a unique OS per box.

### Layer 1 — NixOS host
NixOS owns the operating system — "Terraform for the workstation."

**Host contains:** kernel, firmware, drivers, GPU/display, filesystem, networking, audio, Bluetooth, desktop, Nix, Git, SSH, Podman, DevPod, minimal bootstrap tooling.

**Host does NOT contain:** Terraform, kubectl, Helm, cloud CLIs, Ansible, language toolchains (Python/Go/Node/Java), or any project/client dependency. Those live in dev environments.

**Repo structure:**
```text
workstation/
├── flake.nix / flake.lock
├── hosts/
│   ├── laptop/{configuration.nix, hardware.nix}
│   ├── desktop/{configuration.nix, hardware.nix}
│   └── rescue/configuration.nix
├── modules/
│   ├── base.nix, desktop.nix, networking.nix,
│   ├── security.nix, containers.nix, devpod.nix, ssh.nix
└── CI/
```

**Rollback is free.** NixOS generations = `Kubernetes rollout + immutable infra + Git history` for your laptop. Bad generation → `nixos-rebuild --rollback` → previous generation.

> ⚠️ **Caveat — do not auto-reconcile the workstation.** A tempting idea is to have the machine periodically pull the flake and auto-`switch`. Don't. A reconciliation loop on your *interactive daily driver* can rebuild the OS out from under you mid-task or half-apply a broken generation while you're away. Keep Git as truth, but keep the **switch manual** (`nixos-rebuild switch --flake .#laptop`). You lose nothing in disposability; you keep control of *when* the rug moves. Unattended reconciliation is for the fleet (Tier 3), not the desktop.

### Layer 2 — Podman
Rootless, OCI-native, Linux-first. Docker works too but there's no reason to make it mandatory here.

### Layer 3 — DevPod + dev environments
DevPod is the **dev environment orchestrator**. The host never becomes the dev environment; disposable containers do.

```text
NixOS → Podman → DevPod
                   ├── aws-env
                   ├── kubernetes-env
                   ├── terraform-env
                   ├── client-a / client-b
                   └── personal
```

- **Golden dev images:** `Git → Containerfile → CI (scan + test) → OCI image → GHCR`. DevPod consumes `ghcr.io/you/devops:v17`. Adding a tool = edit Containerfile → CI → new image → recreate DevPod. Never a manual install.
- **Isolation:** each client/project gets its own container. No "which global Terraform version?" and no Python 3.11-vs-3.13 collisions.
- **Worktrees:** `worktree A → DevPod A`, `worktree B → DevPod B` for parallel branches.
- **Editor:** integrates *into* the DevPod, so it sees kubectl/Helm/Terraform/etc. from the container, not the host.

> 🔎 **Tooling risk to track:** DevPod's maintainer (formerly Loft Labs, now vCluster Labs) has publicly refocused on vCluster/AI-infra, and DevPod is no longer front-and-centre in their marketing — though it remains open source and was still shipping releases in mid-2026. Because it's a *client-only* tool built on the standard `devcontainer.json` spec, your environment definitions are portable: if DevPod stalls, you can fall back to plain devcontainers, VS Code Remote Containers, or Podman + Compose without rewriting anything. Build on it, but keep that escape hatch in mind.

---

## 3. Tier 2 — Infrastructure

```text
Git → Terraform → Proxmox/Hetzner → VMs → (Talos → Kubernetes, see Tier 3)
```

### Terraform
Owns provisioning: VMs, networks, firewalls, DNS, storage, cloud resources. Flow: `fmt → validate → plan → policy checks → apply`. It must **not** manage Nix packages, DevPod deps, or normal K8s apps.

- **State:** use a **remote backend**, never an authoritative local file. Keep two ideas distinct: *Git = desired configuration*, *remote state = Terraform's record of managed resources.*

### Packer *(experiment layer, not a dependency)*
`Git → Packer → golden VM image → Proxmox`. Best use: build the same conceptual machine two ways (NixOS vs Packer) and compare reproducibility, build time, portability, rollback, complexity, and hardware-dependence. You'll learn *why Nix and Packer solve related-but-different problems.*

### Ansible *(supporting only)*
Bootstrap, odd Linux hosts, operational glue — systems not naturally owned by Nix/Terraform/Kubernetes. Not your primary control plane, and not a second deployer for anything Argo/Nix/TF already owns.

### Proxmox / Hetzner
Your existing `Hetzner → Proxmox → Talos → Kubernetes` stack stays **separate from the workstation** — and that separation is a feature. Laptop = control/dev plane. Hetzner = remote infrastructure lab. The workstation only needs the *tooling* to talk to it, not to contain it.

---

## 4. Tier 3 — The cluster

```text
Talos → Kubernetes → Argo CD → { Apps · Observability · Policy }
```

### Talos
Owns the Kubernetes **node OS**: immutable, API-driven, K8s-native, minimal. Don't swap it for NixOS "for consistency" — it's the same philosophy as your NixOS workstation, specialized for nodes. `NixOS = disposable workstation; Talos = disposable K8s nodes.`

### Kubernetes
The workload platform. Manual `kubectl apply` is the exception, not the workflow.

### Argo CD — the strongest true-GitOps piece
`Git (desired) → Argo CD → Kubernetes (actual)`, continuously reconciled.

**Cluster repo layout:**
```text
cluster-config/
├── clusters/hetzner/{argocd, ingress, storage, observability, security}
├── applications/{app-a, app-b, app-c}
├── platform/{monitoring, logging, tracing, policy}
└── infrastructure/
```

### Observability *(platform-level, not per-DevPod)*
`Prometheus (metrics) · Loki (logs) · OTel (traces) → Grafana`, all deployed *through Argo CD* — dashboards and alert rules version-controlled too. Dev containers may carry kubectl/helm/promtool to *interact*, but they never *run* the monitoring platform.

### Policy *(add later)*
Kyverno (or similar) as admission enforcement from Git: no privileged containers, images only from approved registries, required resource limits/labels, no `latest` tags. Security policy becomes code, not tribal knowledge.

---

## 5. Secrets & credentials

This is the layer that most often quietly breaks the "disposable" promise, so it gets full treatment.

### The core insight
There is **always an irreducible root of trust that lives outside Git** — by definition, the thing that decrypts everything else can't be committed encrypted-to-itself. So the goal is **not** to eliminate the bootstrap secret. It's two moves:

1. **Collapse the bootstrap down to exactly one secret.**
2. **Make recovering that one secret redundant.**

Do both and `laptop dies → working` stops being a lie.

### Move 1 — collapse everything to a single secret (the age identity)
Most of the implicit bootstrap set can be made *derivable* instead of *primary*:

- **Git credential + SSH keys →** store them **SOPS-encrypted in the repo**. They stop being bootstrap secrets; they fall out the moment you can decrypt.
- **But you still need to pull the repo before you can decrypt it.** Break that loop with a single **deploy PAT carried on your break-glass media**, or make the repo **public-read** (every sensitive value in it is already age-encrypted — that's the whole SOPS premise). Prefer **private + PAT** for a homelab: an encrypted repo still leaks *topology* (hostnames, IPs, cluster layout) — free recon. Encryption protects the values, not the shape.

After this, the **only** thing you truly cannot derive is the **age private key**. One secret. That's now the entire game.

### Move 2 — kill the single point of failure (multi-recipient encryption)
A SOPS file isn't encrypted to *a* key — it's encrypted to a **list of recipients**, any of which decrypts independently. Your `.sops.yaml` creation rules list several age recipients, so every secret is simultaneously decryptable by:

- your **primary** age identity (daily driver),
- a **backup / break-glass** age identity,
- and — *for cluster-facing secrets only* — the **cluster's own** key.

Lose any single path and you're still fine. Adding or rotating a recipient is a re-encrypt, not a re-architecture. This is the native answer to "isn't the age key a single point of failure?" — used correctly, no.

### Concrete setup

**Primary root of trust — age on a YubiKey** (`age-plugin-yubikey`). Key material is generated on the token and never touches disk, so the workstation genuinely holds nothing — the property the blueprint claims but doesn't otherwise deliver. **Buy two**, enroll both as recipients; one on your keyring, one in a drawer elsewhere. (YubiKey rule: two tokens or you're one dishwasher away from lockout.)

**Break-glass** — a plaintext age key **plus** the Git deploy PAT on a **LUKS-encrypted USB**, stored offsite (safe / relative's place), also a recipient. The LUKS passphrase is the one thing you memorize. So break-glass = *{physical stick}* + *{passphrase in your head}* — clean two-factor that survives a house fire if the stick is offsite.

**Alternative primary — cloud KMS.** SOPS supports KMS directly; the "key" becomes "can I call `kms:Decrypt`." Cleaner audit trail and revocation, piggybacks on IAM recovery you already maintain. Cost: a hard runtime dependency on the cloud being reachable and your cloud auth working during recovery — you've *moved* the bootstrap problem to cloud SSO, not removed it, but moved it somewhere with mature recovery. For a personal lab, start with the YubiKey; fewer moving parts on a bad day.

**Hard rule — workstation key ≠ cluster key.** The cluster gets its *own* age identity, bootstrapped once at cluster init (Talos machine config or a one-time `kubectl create secret`), listed as a recipient only on the secrets Argo actually needs in-cluster. Don't let your laptop's key decrypt the cluster's secrets or vice versa. **Two bootstrap roots, deliberately kept apart** = separate blast radii.

**The recovery runbook is part of the secret.** Store a six-line runbook *with* the break-glass USB: `plug stick → cryptsetup open → copy keys.txt → clone repo → nixos-rebuild → done`. A recoverable key is worthless if you can't remember the sequence 18 months later. This is what "zero rediscovery" actually means for secrets.

### Where Vault fits — keep it, but layer it correctly

SOPS and Vault solve overlapping-but-different problems. Keep both, but for different jobs:

| | **SOPS + age/KMS** | **Vault** |
|---|---|---|
| Model | Secrets **at rest, in Git** | A runtime secrets **service** |
| Best for | Config-shaped secrets that change rarely | **Dynamic** secrets: short-lived DB/cloud creds, PKI, leasing, revocation, central audit |
| Runtime dependency | None (decrypt at apply/deploy) | Must be up and **unsealed** to hand out anything |
| GitOps fit | Native — commit ciphertext | Via External Secrets Operator / Vault Secrets Operator — commit *references*, not values |

**The trap to avoid:** Vault does **not** solve the bootstrap problem — it *relocates* it. Vault itself must be unsealed, and its unseal keys / root token become your new irreducible root of trust. If you use Vault to hold the key that unlocks your other keys, you've recreated the same chicken-and-egg one layer up, plus a stateful HA service you must keep alive just to deploy.

**So layer it non-circularly:**

```text
age / KMS  (root of trust, protected by YubiKey or cloud KMS)
    │  bootstraps + auto-unseals
    ▼
Vault  (consumer, not root — issues short-lived creds to workloads)
    │  via External Secrets Operator
    ▼
Kubernetes secrets  (ephemeral, never committed)
```

- **SOPS is always the bootstrap + config-secret layer** (Phase 6, below). It's the root.
- **Vault is optional and comes later** (Phase 6+/7), for *dynamic* runtime secrets inside the cluster.
- **Vault's own unseal is protected by KMS/age — never the reverse.** Auto-unseal via the *same* cloud KMS you'd use for SOPS is the clean pattern.

**Threat-model sanity check** (so you don't over-build): for a personal lab your real adversaries are *laptop dies*, *laptop stolen*, and *secret leaks into Git history* — not a targeted attacker. YubiKey-primary + offline break-glass + multi-recipient covers all three proportionately. You don't need Vault *for the bootstrap* at all; add it only when you genuinely want credentials that expire on their own. If you reach for Vault to hold the key that unlocks your other keys, stop — that's the circular trap.

---

## 6. CI/CD — the factory

CI is the factory that produces every artifact. GitHub Actions vs Gitea Actions is secondary.

```text
git push → CI → { lint · unit tests · security scan · dependency scan ·
                  config validation · image build · image scan · publish }
                                    │
                                    ▼
                                 artifact  → reconciler → system
```

**CI builds, tests, validates, publishes. Reconcilers deploy.** Do **not** turn CI into a giant deploy script that SSHes into the laptop, then Proxmox, then the cluster, and restarts everything — that's automation, not GitOps. Different layers produce different artifacts:

```text
Source Git → CI ├── Nix build       → OS artifact
                ├── Container build  → OCI image
                ├── Packer           → VM image
                └── Terraform        → infrastructure
```

---

## 7. Repository model

Start with fewer repos; split once boundaries are obvious.

```text
├── workstation-nixos
├── dev-environments
├── infrastructure/{terraform, packer, ansible}
├── talos-config
├── kubernetes-platform
├── kubernetes-applications
└── secrets/  (SOPS-encrypted)
```

---

## 8. GitOps in practice — every change is the same shape

The old doc spelled these out one at a time; they're all the same pattern — `Git → CI validate → reconciler → new state`, no manual step:

| You want to… | Path | Deployed by |
|---|---|---|
| Add a tool to your dev env | edit Containerfile → CI build/scan → GHCR | DevPod recreate |
| Add a workstation package | edit NixOS config → PR → CI eval/build → merge | `nixos-rebuild switch` (manual) |
| Add a VM | edit Terraform → CI fmt/validate/plan/policy → approve | Terraform apply |
| Update a K8s app | edit Helm/Kustomize → CI validate → merge | Argo CD |
| Add a credential | SOPS-encrypt → commit | Argo / consuming system |
| Add a policy | edit Kyverno policy → merge | Argo CD → admission |

---

## 9. Disposability & recovery — the real test

"Disposable" means **replace, don't repair**. Every failure has a Git-driven path back:

| What died | Recovery path |
|---|---|
| **Physical workstation** | new hardware → NixOS bootstrap → *(unlock age key, see §5)* → Git → Nix config → Podman → DevPod → OCI images → projects |
| **Dev environment** | DevPod recreate → pull immutable image → mount repo → continue |
| **Proxmox VM / K8s node** | Terraform recreate VM → Talos config → join cluster → Argo CD → workloads restored |
| **K8s workload** | Argo CD notices drift → re-applies desired state |

The point: the machine itself contained **very little unique information** — and the one thing it did (the age key) has a redundant recovery path by design (§5).

---

## 10. Phased build plan

Do **not** build it all in week one. Value is heavily front-loaded — Phases 1–2 deliver most of the daily-life payoff and are the smallest, most self-contained chunk.

> **Sequencing note for your situation:** you already run Hetzner → Proxmox → Talos → Kubernetes. So Phases 3–5 are mostly *re-plumbing infrastructure you already operate* into GitOps — excellent learning, but not new capability. The genuinely new part is **Phase 1–2 (NixOS host + containerized dev environments)**. If the disposable-*workstation* goal is what you're after, build 1–2 to completion first and consciously decide before letting 3–9 pull you into re-doing a working cluster.

| Phase | Goal | Stack | Success criterion |
|---|---|---|---|
| **0. Don't** | Resist over-building | NixOS + Git + Podman + DevPod + GH/Gitea | Disposable workstation works at all |
| **1. Workstation** | New PC → workstation from Git | NixOS, flake, Git, Podman, DevPod, SSH, desktop | `new PC → NixOS → Git → rebuild → usable` |
| **2. Containerize DevOps life** | Toolchain leaves the host | devops-base/aws/kubernetes/terraform images via CI → GHCR | Host has almost none of your toolchain |
| **3. Infra GitOps** | Rebuild remote env from Git | Terraform (`Git → CI → plan → approve → apply`) | Remote env reconstructable from Git |
| **4. K8s GitOps** | Argo owns the cluster | Argo CD, workloads in Git | `kubectl apply` becomes the exception |
| **5. Observability** | Investigate without SSH | Prometheus, Loki, OTel, Grafana via Argo | Debug without logging into every machine |
| **6. Secrets** | Config in Git, creds safe | SOPS + age/KMS (see §5) | Git holds config without exposing creds |
| **7. Policy** | Guardrails as code | Kyverno / admission policies | Policy is Git-managed, not tribal |
| **8. Golden-image experiments** | Answer it *experimentally* | Packer vs NixOS images vs bootc/Fedora Atomic | You know which model you actually prefer |
| **9. Ansible + comparisons** | Fill the gaps, learn the trade-offs | NixOS vs Ansible, TF vs Ansible, Packer vs Nix, Argo vs kubectl | Workstation is a genuine DevOps lab |

*(Vault, if you add it, slots in around Phase 6–7 as the dynamic-secrets layer above SOPS — see §5.)*

---

## 11. The final target

```text
                     GitHub / Gitea  (source of truth)
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
       NixOS                 DevPod               Terraform
         │                     │                     │
     Workstation          OCI images             Proxmox
                                                     │
                                                   Talos → Kubernetes → Argo CD
                                                                          │
                                            ┌─────────────────────────────┼──────────────┐
                                            ▼                             ▼              ▼
                                       Applications                 Observability     Security
                                                              (Prom/Loki/OTel→Grafana) (Kyverno)
```

Your daily driver becomes an exercise in the same principles you're learning for production infrastructure — a **personal DevOps platform**, not just a convenient laptop.
