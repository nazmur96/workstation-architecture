# Tier 2 — Infrastructure: the execution plan

Companion to `gitops-workstation-blueprint.md` §3. The blueprint says *what
Tier 2 is*; this file says **what we will actually do, in what order, and what
we will deliberately not do.**

```text
Git → Terraform → Proxmox / Hetzner → VMs → (Talos → Kubernetes, Tier 3)
```

Tier 3 is **nested under** Tier 2, not beside it. The cluster runs on VMs that
Tier 2 provisions, so every decision here is really a decision about what
Tier 3 inherits.

---

## 1. What "done" means

Tier 2 is finished when all five are true:

1. **No machine exists that Git does not describe.** Today `management-1` was
   created by clicking, which makes it the same class of drift the flake was
   this morning.
2. `terraform plan` on a clean checkout says **No changes** — the code and the
   world agree.
3. State lives in a **remote backend**, not an authoritative local file.
4. Rebuilding the Talos nodes is `terraform apply`, not a runbook.
5. **No provisioning tool is installed on the host.** Terraform lives in the
   dev container (Tier 1 rule 2).

Point 5 is why Tier 2 cannot start before Plane 2 does. That is a feature: it
forces the dev environment to stop being practice.

---

## 2. The cloud-agnostic question, answered honestly

The stated goal is to avoid being locked to one provider. **Terraform does not
give you that**, and believing it does leads to the wrong design.

HCL is portable as a *language*. The resources are not:

```hcl
resource "hcloud_server"     ...   # Hetzner Cloud
resource "proxmox_virtual_environment_vm" ...   # Proxmox
resource "aws_instance"      ...   # AWS
```

Three different schemas, three different lifecycles. Moving between them is a
rewrite, not a variable change. Anyone selling "write once, run on any cloud"
with Terraform is selling something.

**What actually delivers portability, in order of how much it does:**

| | Why it travels |
|---|---|
| **Talos** | identical node OS on any hypervisor or cloud. The thing that actually moves. |
| **Kubernetes** | the real abstraction layer. Workloads never see the provider. |
| **Immutable images + cloud-init** | the same artifact boots anywhere |
| **Terraform** | only that the *workflow* is the same. The code is not. |

**The design consequence:** keep provider-specific code in a thin, clearly
marked layer, and everything above it provider-neutral. Concretely — a
`modules/talos-node/` that takes cpu/memory/disk/network and is called by a
tiny `proxmox/` or `hcloud/` wrapper. Swapping providers then means rewriting
the wrapper, not the cluster.

That is the honest version of the goal: **cheap to move, not free to move.**

---

## 3. Tool decisions

| Tool | Verdict | Why |
|---|---|---|
| **Terraform** | ✅ **use** | the word on job adverts; the skill transfers |
| **OpenTofu** | ⚪ drop-in alternative | identical HCL and CLI, better licence. A one-word swap if HashiCorp's licensing ever bites. Not worth switching pre-emptively. |
| **Terragrunt** | ❌ **skip** | see below |
| **Packer** | ⚠️ **experiment only** | not on the critical path; see §6 |
| **Ansible** | ⚠️ **last resort** | only for hosts Nix, Terraform and K8s genuinely cannot own |
| **`bpg/proxmox` provider** | ✅ when Proxmox exists | actively maintained; `Telmate/proxmox` is effectively stale |
| **`siderolabs/talos` provider** | ✅ Tier 2/3 seam | generates machine config and bootstraps the cluster from HCL |
| **`hetznercloud/hcloud`** | ✅ now | for `management-1` and any future cloud node |

### Why not Terragrunt

Terragrunt exists to solve two problems: backend/provider boilerplate repeated
across many root modules, and keeping dev/staging/prod DRY across accounts.

You have **one Hetzner project, one AWS account and one cluster.** Neither
problem exists. Adding it means every `terraform` command becomes a
`terragrunt` command wrapping a tool you are still learning — a second layer
between you and the error messages, bought against a problem you do not have.

Modern Terraform also absorbed much of the original case: `import` blocks,
`-backend-config`, and provider-level `for_each`.

**Revisit when** there is a second environment that must not share state with
the first. Until then it is Phase 0 of the blueprint: *don't*.

### Why Ansible is last

Everything in this stack is meant to be *replaced*, not *repaired*. Ansible's
model is repair — converge a mutable machine toward a described state. That is
the right tool for a pet, and every machine here is deliberately cattle.

The legitimate uses: bootstrapping a Proxmox host before it can manage itself,
and one-off operational glue. Not a control plane, and never a second deployer
for anything Nix, Terraform or Argo already owns.

---

## 4. Repo layout

New private repo `nazmur96/infrastructure`.

```text
infrastructure/
├── .devcontainer/devcontainer.json   # terraform lives HERE, not on the host
├── mise.toml                          # terraform, hcloud, talosctl, awscli — pinned
├── modules/
│   └── talos-node/                    # provider-neutral shape of a node
├── live/
│   ├── hetzner/                       # management-1 (imported)
│   ├── proxmox/                       # the devhost + talos VMs (later)
│   └── aws/                           # the SAML provider + AuthentikAdmin role
└── docs/
```

`live/*` is the thin provider-specific layer from §2. `modules/*` is the part
that survives a provider change.

**State:** S3 in AWS account `750702271569`. Terraform now does locking
natively in S3, so no DynamoDB table is needed. One bucket, one key per
`live/*` directory. Hetzner Object Storage is the single-vendor alternative;
S3 wins because the account already exists and it is what employers use.

---

## 5. Phases

| # | Phase | Blocked on | Value |
|---|---|---|---|
| **2.0** | **Import `management-1`** — repo, dev container, S3 backend, `hcloud` provider, `import` blocks until `plan` is clean | a Hetzner API token | the machine everything depends on stops being undeclared. Brownfield import is the realistic skill. |
| **2.1** | **Terraform the AWS SAML half** — the IAM SAML provider and `AuthentikAdmin` role, currently CLI-created | 2.0 | closes a debt already written into `homelab/README.md` |
| **2.2** | **Provision the Proxmox host** | **hardware** | the dedicated box from `two-tier-server-plan` |
| **2.3** | **Talos VMs via Terraform** + `siderolabs/talos` provider | 2.2 | this is the handoff to Tier 3 |
| **2.4** | **Packer experiment** | nothing, but do it last | see §6 |

**2.0 and 2.1 are doable today and cost nothing.** 2.2 onward waits on a
machine that does not exist. Writing Proxmox HCL before the host exists is
writing fiction.

---

## 6. Packer — what it is actually for here

Not a dependency. An **experiment with a specific question**:

> Build the same conceptual machine twice — once with NixOS, once with Packer —
> and compare reproducibility, build time, portability, rollback cost,
> complexity, and how much each depends on the hardware underneath.

The point is to be able to say *why* Nix and Packer solve related but different
problems, from having done both. That is worth a weekend after 2.3, and worth
nothing before it.

Talos also weakens the case: it ships its own images, so there is little golden
image to build for the cluster nodes. The interesting target is the Proxmox
host or the devhost.

---

## 7. What Tier 2 must hand to Tier 3

Tier 3 starts the moment these exist:

- VMs with predictable names, IPs and sizes, declared in Git
- Talos machine configuration generated from HCL, not by hand
- A kubeconfig and talosconfig that are **break-glass** — stored outside the
  cluster, in KeePassXC, for the same reason Vaultwarden is not behind
  Authentik
- Networking the cluster can rely on: firewall rules, and the tailnet

---

## 8. Rules carried down from Tier 1

Unchanged, and they are why this stays boring:

1. **One owner per layer.** Terraform owns machines. It must not own Nix
   packages, Kubernetes apps, or anything Argo reconciles.
2. **Nothing project-specific on the host.** Terraform, `hcloud`, `talosctl`
   and `kubectl` live in the dev container.
3. **Git is desired state; remote state is Terraform's record of reality.**
   Two different things, and conflating them is how people lose a cluster.
4. **Never auto-apply.** `plan` is reviewed, `apply` is deliberate — the same
   rule as `nixos-rebuild switch` staying manual.
5. **A declaration is a full update, not a patch** — learned the hard way from
   an Authentik blueprint that emptied `grant_types` by not mentioning it.
6. **Secrets are referenced, never committed.** Credentials go in the dev
   container's environment or SOPS, never in HCL and never in a flake.
