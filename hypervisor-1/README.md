# hypervisor-1

Hetzner dedicated (EX-line auction). Proxmox VE 9, hosting the Talos cluster
and — later — the `devhost` VM that DevPod's `ssh` provider targets.

| | |
|---|---|
| Public | 95.216.116.53 · 2a01:4f9:2b:19ce::2/64 |
| Tailnet | 100.122.216.27 · `hypervisor-1.tail8cb9b0.ts.net` |
| Hardware | i7-8700 6c/12t · 64 GB non-ECC · 2 × 512 GB Samsung PM9A1 |
| Boot | Legacy/CSM, not UEFI — GRUB in the MBR of both disks |
| Web UI | https://hypervisor-1.tail8cb9b0.ts.net:8006 — **tailnet only** |

## Files here

| | |
|---|---|
| `installimage.conf` | rebuilds the machine from Hetzner rescue: `installimage -a -c <this>` |
| `network-interfaces.d-vmbr0` | goes to `/etc/network/interfaces.d/vmbr0` |

## Storage

```
RAID 1 (mdadm) across both NVMes
└── vg0
    ├── root  80G   ext4
    ├── swap   8G
    └── data 368G   LVM-thin pool  ->  Proxmox storage "local-lvm"
```

The disks arrived with staggered wear (17% / 45%). That is *desirable* in a
mirror: evenly worn disks tend to fail together, which is the one failure a
mirror cannot survive.

**Watch `lvs` → `Data%` on the pool.** Thin provisioning lets you promise more
disk than exists; at 100% every VM writing to the pool freezes. Act at 80%.

## Networking, and why it is not a normal bridge

`vmbr0` has **no physical port**. VMs sit on a private `10.0.10.0/24` and the
host NATs them out.

Hetzner's switches drop frames from MAC addresses they have not authorised, so
the usual "put the NIC in vmbr0" setup fails *silently* — the VM looks
configured and its packets vanish. It would also mean buying one public IP per
VM.

Reaching the VMs is Tailscale's job: this host advertises `10.0.10.0/24` as a
subnet router, so the laptop routes to `10.0.10.x` over the tailnet with
nothing exposed publicly.

```
10.0.10.1      this host (VM gateway)
10.0.10.11-19  talos nodes
10.0.10.20-29  devhost and utility VMs
```

⚠️ **Both ends must consent.** The host advertises; the route is approved in
the Tailscale admin console; and each *client* needs `--accept-routes`, which
is **off by default on Linux**. All three, or the route silently does nothing.

## What is deliberately NOT in Git

- **Tailscale auth** — a key in a repo is a published key, so `tailscale up`
  and its preferences are runtime state on every machine. This is the one
  place where "not in Git" is the correct answer.
- **The root password** — in Vaultwarden. Reaching this box to fix anything
  uses the SSH key, whose passphrase is in KeePassXC, so there is no circular
  dependency.

## Operational notes

- **Key expiry is disabled** for this node in Tailscale. It must be: the
  Proxmox UI binds to the Tailscale IP, so an expired key means no web UI and
  no route to the VMs, six months later, for no visible reason.
- `pveproxy` and `spiceproxy` bind to the tailnet IP via
  `/etc/default/pveproxy`, with a systemd drop-in ordering them after
  `tailscaled` — otherwise the bind fails on a cold boot.
- One kernel owner: Debian's `linux-image-amd64` meta-package was removed. It
  would have kept pulling in Debian kernels alongside Proxmox's.
