# Tool inventory — every tool, its plane, its owner, its conflicts

Companion to `ARCHITECTURE.md`. That file says where things run; this one
says **what every tool is for, what it competes with, and when it enters.**

> **Status as of 2026-09-07.** Planes 0, 1 and 4 are live. **Plane 2 has zero
> adoption** — mise, DevPod and the devcontainer CLI are all installed and not
> one repository uses them. Planes 3, 5 and 6 have not started, and Plane 3
> *cannot* start: it needs running workloads.
>
> Reality diverged from the original plan in one important way: Plane 4 does
> **not** run on Proxmox. There is no Proxmox. It runs on **`management-1`**,
> a 2 vCPU / 4 GB Hetzner Cloud VPS, reachable only over Tailscale. That was
> deliberate — see `two-tier-server-plan` — and it means Plane 4 is finished
> while Plane 5's host does not exist yet.

The list feels overwhelming because it is not one list. It is **six planes**.
A tool only makes sense relative to its plane.

```
Plane 0  Source of truth ......... Git
Plane 1  Workstation ............. your laptop
Plane 2  Dev environment ......... per project
Plane 3  Inner loop vs K8s ....... writing code that runs in a cluster
Plane 4  Homelab services ........ management-1: the things you use daily
Plane 5  Kubernetes platform ..... Talos: the things that run workloads
Plane 6  Provisioning ............ what creates planes 4 and 5
```

**A shorter way to hold it.** Every tool below answers exactly one of four
questions. If you cannot say which, you do not need the tool yet.

| Question | Plane | Tools |
|---|---|---|
| Which **versions** of which tools does this project need? | 2 | mise, devenv, nix devshell |
| What **OS/libraries**, and **which machine** runs it? | 2 | devcontainer.json, DevPod |
| How do my **dotfiles** reach a machine? | 1 | home-manager (chezmoi rejected) |
| How do I **iterate on code that only runs in a cluster**? | 3 | Skaffold *or* Tilt, mirrord |

---

## Plane 0 — Source of truth

| Tool | Owns | Status |
|---|---|---|
| **Git / GitHub** | desired state of everything. Nothing else is authoritative. | ✅ |

Three repositories, with different visibility and different rules:

| Repo | Visibility | Holds | Rule |
|---|---|---|---|
| `nazmur96/NixOS` | **PUBLIC** | the workstation flake | **never a secret** — public, *and* `nixos-rebuild --flake` copies every tracked file into the world-readable `/nix/store` |
| `nazmur96/homelab` | public | management-1's compose stacks, Authentik blueprints, `serve.sh` | references secrets by name; values live outside Git in `/etc/<stack>/secrets.env` on the server |
| `nazmur96/vault` | private | `Passwords.kdbx` | the break-glass vault; laptop-only, never cloned to a server |

---

## Plane 1 — Workstation (the laptop)

| Tool | Owns | Status |
|---|---|---|
| **NixOS flake** | the entire machine: kernel, desktop, base tooling | ✅ in use |
| **home-manager** | user-level config and dotfiles | ✅ in use |
| **direnv** | auto-activating an env on `cd` | ✅ in use |
| **mise** | tool versions, env vars, tasks — per repo | ⚠️ installed, **no repo uses it** |
| **DevPod** | which machine a dev environment runs on | ⚠️ installed, one provider (`docker`, local), **no repo uses it** |
| **devcontainer CLI** | validating a `devcontainer.json` | ⚠️ installed, unused |
| **VS Code (UI only)** | editor **client** — theme, keys, chat | ✅ in use |
| **Tailscale** | network membership; MagicDNS names; TLS without a domain | ✅ in use |
| **AdGuard Home** | DNS for this machine, with `*.ts.net` split to MagicDNS | ✅ in use — runs **here**, not on the server |
| **KeePassXC** | break-glass credentials only (~6 entries) | ✅ in use, backed up to `nazmur96/vault` |
| ~~chezmoi~~ | ❌ **CONFLICT — see §Conflicts 1** | ❌ do not add |
| ~~nodejs/pnpm/bun~~ | ⚠️ in `environment.systemPackages`, against Layer-1 rule | ⚠️ deliberate exception for `npx`; revisit in Plane 2 |

**`~/.ssh/config` is still hand-written** — the one piece of Plane 1 outside
the flake. An attempt to move it to `programs.ssh.matchBlocks` was reverted
because the option would not take effect.

---

## Plane 2 — Dev environment (per project)

**Status: not started.** This is the next real work.

| Tool | Owns | Notes |
|---|---|---|
| **devcontainer.json** | the userland: base image, system libs, features, hooks | a **spec**, not a program |
| **mise.toml** | tool versions inside it | same file works on host and in container; the portable skill |
| **devenv.nix** | Nix-native alternative | can run **services** (Postgres, Redis); mise cannot |
| **nix devshell + `.envrc`** | plain flake shell | ~20 language templates already exist in `NixOS/dev-shells/` |
| ~~**Devbox** (Jetify)~~ | Nix wrapper, `devbox.json` | ❌ skip — a third answer to a question devenv and mise already answer |

**Rules:**

1. A repo has `mise.toml` **or** `devenv.nix`, never both.
2. A runtime is owned by the base image **or** by mise, never both. Two
   installs of Python means PATH order silently decides, which is a bug.
3. Language servers belong to the **container** (editor server), never the
   host (editor client).

> ⚠️ **Name collision.** "devbox" means two unrelated things in these notes.
> **Devbox (Jetify)** is the product in the table above — rejected. The
> planned **`devhost` VM** (podman + sshd, a DevPod provider target) was
> called "devbox VM" in earlier drafts; it is renamed here to stop the two
> being confused.

### Where dev environments actually run — open question

| Option | Cost | Trade |
|---|---|---|
| **Local podman** ← use this now | free | laptop RAM/CPU; laptop must be awake |
| `management-1` | free | ❌ no room (2.5 of 3.7 GB used) and wrong role for that box |
| A dedicated `devhost` | €€ | the right long-term answer, per `two-tier-server-plan` |

Local podman is correct for now. The `devcontainer.json` is identical either
way, and moving to a remote provider later is one DevPod command — which is
the entire reason DevPod sits in the middle.

---

## Plane 3 — Inner loop against Kubernetes

The plane people miss. Plane 2 gets you a dev environment. **Plane 3 answers
a different question: how do I iterate on code that only runs in a cluster?**

**Status: cannot start.** There is no cluster and no `kubectl`. These tools
solve "my rebuild-deploy-test loop takes four minutes"; that problem does not
exist yet. Adopting them now is Phase 0 of the blueprint — *"Don't."*

| Tool | Strategy | Iteration | Cost |
|---|---|---|---|
| **Skaffold** | rebuild image → redeploy → watch | seconds–minutes | simple, CNCF, config-driven |
| **Tilt** | same, plus live file-sync into running pods and a UI | seconds | richer, more opinionated |
| **mirrord** | run the process **locally**, steal/mirror cluster traffic to it | **instant** | no rebuild at all; local process, remote context |
| **vCluster** | give each dev a **virtual cluster** inside one namespace | n/a | not an inner loop — it is *where* the loop runs |

**How they combine:** vCluster is the *target*; Skaffold/Tilt/mirrord are the
*loop* pointed at it. Pick **one** of Skaffold or Tilt — direct competitors.
mirrord composes with either, or replaces both when you only need to debug one
service.

---

## Plane 4 — Homelab services (`management-1`, Hetzner Cloud)

Self-hosted things you use daily. **Not Kubernetes** — the management plane
that must survive the cluster, which is exactly why it is a separate box.

All of it is declared in `nazmur96/homelab` and reachable only over the
tailnet, except one deliberate public Funnel.

| Tool | Owns | Status |
|---|---|---|
| **Authentik** | identity: SAML to AWS, OIDC to Linkwarden, forward-auth for Homepage | ✅ in use, `:9443` |
| **Homepage** | dashboard | ✅ in use, `:3001`, behind Caddy forward-auth |
| **Caddy** | forward-auth gate in front of Homepage (it has no login of its own) | ✅ in use |
| **Linkwarden** | bookmarks and page archiving | ✅ in use, `:3002`, Authentik OIDC + local login |
| **Vaultwarden** | password **server** | ✅ in use, `:3003`, own login, **not** behind SSO |
| **agent-brain** (graphiti + FalkorDB) | knowledge-graph MCP | ✅ in use, `:8443` tailnet, `:443` **PUBLIC Funnel** |
| **Tailscale serve / funnel** | which ports are exposed and to whom | ✅ declared in `serve.sh` |
| ~~**Infisical**~~ | machine secrets for running apps | ⬜ not adopted — see Conflicts 4 |
| ~~**Portainer / Arcane**~~ | container management UI | ❌ see Conflicts 2 |
| ~~**Cockpit**~~ | Linux host management UI | ❌ see Conflicts 3 |
| ~~**Proxmox**~~ | hypervisor | ⬜ does not exist yet; Plane 5's future host |

**Known drift on this box:** `/opt/agent-brain` is fully imperative, including
hand-edited Python and leftover `.bak` files. It is the oldest stack and the
only one not in Git.

---

## Plane 5 — Kubernetes platform (Talos)

**Status: not started.** Needs the dedicated box from `two-tier-server-plan`.

| Tool | Owns | Layer |
|---|---|---|
| **Talos** | immutable node OS | foundation |
| **Kubernetes** | workload scheduling | foundation |
| **Cilium** | CNI, eBPF networking, network policy | foundation |
| **Argo CD** | in-cluster desired → actual state | **the controller** |
| **SOPS + age** | secrets committed encrypted to Git | secrets |
| **cert-manager** | TLS certificates | ingress |
| **external-dns** | DNS records from K8s objects | ingress |
| **CloudNativePG** | Postgres as an operator: HA, backup, failover | data |
| **RustFS** | S3-compatible object storage (MinIO alternative) | data |
| **Prometheus / Grafana / Loki / OTel** | metrics, dashboards, logs, traces | observability |
| **Goldilocks + VPA** | right-sizing recommendations | efficiency |
| **Velero** | backup and restore of cluster state + volumes | resilience |
| **Kyverno** | admission policy as code | governance |
| **vCluster** | virtual clusters for isolation / multi-tenancy | tenancy |

---

## Plane 6 — Provisioning

| Tool | Owns | Must not own | Status |
|---|---|---|---|
| **Terraform / OpenTofu** | VMs, networks, DNS, cloud resources | Nix packages, K8s apps | ⬜ not started |
| **Packer** | immutable VM images | being everything's dependency | ⬜ |
| **Ansible** | odd hosts Nix/TF/K8s do not fit | being the primary control plane | ⬜ |
| **Christian Lempa's Boilerplates** | a *scaffold source* to copy from | being a live dependency | — |

**Outstanding imperative work this plane should own:** the AWS half of the SAML
federation (IAM SAML provider + `AuthentikAdmin` role in account
`750702271569`) was created with the CLI and is not in code.

---

## Conflicts — resolve these before adopting

**1. chezmoi vs home-manager.** Both manage dotfiles. home-manager already
owns yours, inside the flake.
→ **Skip chezmoi.** It is the answer for people *without* Nix.

**2. Portainer / Arcane vs GitOps.** A click-ops UI that deploys containers is
a second controller against Git. Anything you click is drift.
→ **Read-only use is fine** (inspect logs, exec into a container). **Never
deploy from it.** Same rule as the Proxmox and Authentik web UIs.

**3. Cockpit vs Proxmox UI.** Proxmox already has host management; Cockpit adds
value only on non-Proxmox Linux hosts.
→ **Skip unless you have such a host.**

**4. Three secret systems — RESOLVED, split by audience.**

| System | Audience | Status |
|---|---|---|
| **Vaultwarden** | **humans** — logins, TOTP, API keys you read | ✅ chosen over 1Password |
| **KeePassXC** | the ~6 credentials on the path *to* Vaultwarden | ✅ break-glass, backed up to `nazmur96/vault` |
| **SOPS + age** | **Git** — encrypted values Argo decrypts | ⬜ Plane 5 |
| **Infisical** | **running apps / CI** | ⬜ only when an app needs a secret SOPS cannot give it |

The KeePassXC/Vaultwarden split is not preference, it is a dependency order: a
credential may not live in something that needs that credential to open. See
`never-put-secrets-in-the-flake`.

**5. Skaffold vs Tilt.** Direct competitors. → Pick one, later.

**6. Caddy in two places.** The homelab reverse proxy and a future K8s ingress
are different routing layers. Fine — but be explicit about which hostname each
owns. Today Caddy owns exactly one thing: the forward-auth gate for Homepage.

**7. DNS manager vs external-dns.** AdGuard serves this laptop and splits
`*.ts.net` to MagicDNS; external-dns would write records from K8s objects.
Separate zones, no overlap.

**8. ~~Linkwarden / Homepage on the laptop~~ — RESOLVED.** Both now run on
`management-1`, declared in `nazmur96/homelab`, deployed by `git pull`.

**9. Two owners for one config value.** The newest instance of the recurring
failure, and the most expensive so far: `AUTHENTIK_ISSUER` lived in an
ungit-ed `secrets.env`, so a trailing-slash typo was never reviewed and
Linkwarden's SSO never worked. **A value that is not secret does not belong in
a secrets file** — it belongs in the committed compose file where a diff can
catch it.

**10. A blueprint is a full update, not a patch.** An Authentik blueprint that
omits a field resets that field to its default. Omitting `grant_types` emptied
it and broke every token exchange. → When declaring an object that already
exists, **read the whole row first and diff the whole row after**.

---

## Order of adoption

| Phase | Do | Status |
|---|---|---|
| **1** | NixOS flake owns the workstation; rebuild from Git proven | ✅ **done** — clean-clone build verified 2026-09-07 |
| **2** | Tailscale | ✅ done |
| **3** | Homelab services on a real host, declaratively | ✅ done on `management-1` |
| **4** | Secrets for humans: Vaultwarden + KeePassXC break-glass | ✅ done, restore proven |
| **5** | **mise.toml + devcontainer.json on one real repo, local podman provider** | ⬜ **next** |
| **6** | Repeat on a second repo; empty the host toolchain (`nodejs`/`pnpm`/`bun`) | ⬜ |
| **7** | Migrate `/opt/agent-brain` into `homelab` | ⬜ the last drift on the server |
| **8** | Terraform owns the AWS SAML half and any new machines | ⬜ |
| **9** | Dedicated box → Talos + Cilium + Argo CD | ⬜ needs hardware |
| **10** | SOPS + age; CloudNativePG, RustFS, cert-manager, external-dns | ⬜ |
| **11** | Prometheus / Grafana / Loki | ⬜ |
| **12** | Skaffold *or* Tilt, then mirrord | ⬜ **blocked until workloads exist** |
| **13** | Velero, Kyverno, Goldilocks + VPA, vCluster | ⬜ |

**Phase 12 cannot be done early.** It requires running workloads. Adopting it
before that is buying tools for a problem you do not have.
