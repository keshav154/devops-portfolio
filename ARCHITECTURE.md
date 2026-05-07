# Architecture

> Placeholder — fleshed out in Step 9 (documentation pass) once each layer is in place.
> The diagram and walkthrough below capture intent; specifics will be filled in
> as components are built.

## Overview

```
                  ┌────────────────────┐
                  │  Cloudflare (DNS)  │
                  └──────────┬─────────┘
                             │ wildcard A/AAAA → VPS public IP
                             ▼
        ┌────────────────────────────────────────┐
        │     Hetzner Cloud — single VPS (CX22)   │
        │  ┌──────────────────────────────────┐   │
        │  │ k3s (embedded etcd)               │   │
        │  │  ┌────────┐ ┌──────────┐          │   │
        │  │  │Traefik │ │cert-mgr  │          │   │
        │  │  └────┬───┘ └────┬─────┘          │   │
        │  │       │          │                │   │
        │  │  ┌────▼──────────▼─────┐          │   │
        │  │  │  ArgoCD (app-of-apps)│         │   │
        │  │  │   reconciles ↓       │         │   │
        │  │  │  ┌─────────────────┐ │         │   │
        │  │  │  │ site (nginx)    │ │         │   │
        │  │  │  │ grafana-alloy ─►│ │ ─ ─ ─ ─ │ ─ ─►  Grafana Cloud
        │  │  │  └─────────────────┘ │         │   │
        │  │  └──────────────────────┘         │   │
        │  └──────────────────────────────────┘   │
        │   etcd snapshots ──┐                     │
        └────────────────────┼─────────────────────┘
                             ▼
                  ┌────────────────────┐
                  │ Hetzner Object Stg │
                  │   (etcd backups)   │
                  └────────────────────┘

   ↑                                                ↑
   │ Terraform Cloud (state)                        │ Renovate (deps)
   │ GitHub Actions (CI: plan, apply, build)        │ ArgoCD pulls Git → cluster
   └────────────────  this repo  ───────────────────┘
```

## Layers

### Provisioning — `infra/`

Terraform with the `hcloud` and `cloudflare` providers creates: a single Hetzner
Cloud server (CX22, Ubuntu 24.04), firewall (22/80/443 inbound, 6443 from admin
IP only), Cloudflare A/AAAA records pointing at the VPS, and an Object Storage
bucket for etcd snapshots. State lives in Terraform Cloud.

cloud-init runs once on first boot: SSH hardening, ufw, 2 GB swapfile (k3s
tolerates swap fine on a 4 GB box), unattended-upgrades, k3s install with
embedded etcd, and a one-shot apply of the ArgoCD bootstrap manifest.

### GitOps — `cluster/bootstrap/` and `cluster/apps/`

After cloud-init applies the bootstrap, ArgoCD takes over. A single root
Application points at `cluster/apps/`, which contains an Application per
component: ArgoCD itself (self-management), cert-manager, Traefik, the
ClusterIssuer, Grafana Alloy, and the site Deployment.

### TLS — cert-manager + Cloudflare DNS-01

A wildcard cert for `*.{domain}` is issued via DNS-01 against Cloudflare,
solving the "no public ingress yet" bootstrapping problem and giving every
subdomain TLS without per-host changes.

### Secrets — SOPS + age

Cluster secrets (Cloudflare API token, Grafana Cloud creds) are SOPS-encrypted
with age in `secrets/cluster/` and committed. The age private key lives in the
operator's password manager and is injected via cloud-init into a one-shot
manifest at `/var/lib/rancher/k3s/server/manifests/`.

### Observability — off-cluster

A 4 GB VPS can't fit a self-hosted Prometheus + Grafana + Loki stack alongside
ArgoCD and the site. Grafana Alloy ships node metrics, kube-state-metrics, and
container logs to Grafana Cloud (free tier: 10k series, 50 GB logs, 14-day
retention). Dashboards are publicly viewable for the cluster's own health.

### Backups — etcd snapshots

k3s takes a daily etcd snapshot at 03:00, retains 7 days, and ships each one
to the Hetzner Object Storage bucket via the built-in `--etcd-s3` flag. No
Velero — overkill for Phase 1.

### CI — GitHub Actions

- `terraform-plan.yml` — runs on PR, comments the plan
- `terraform-apply.yml` — runs on merge to main
- `site-build.yml` — Astro build + lychee link check
- `manifests-validate.yml` — kubeconform against `cluster/`

Branch protection on `main` enforces "checks must pass" — no manual approval
gate, since for a one-person project it's just friction.

## Trade-offs

- **Single node, no HA.** The portfolio survives a node restart (etcd snapshot
  restore takes ~5 min) but not a multi-hour Hetzner outage. Acceptable for the
  stated audience (recruiters, peer reviewers — not paying users).
- **No self-hosted observability.** Demonstrates a more realistic SRE pattern
  ("integrate with managed backend") and avoids cramming 700+ MB of stateful
  workloads onto a 4 GB box.
- **Bundled Traefik replaced by self-managed Helm release.** k3s ships an old
  Traefik; managing it ourselves gives version control and is one more thing
  the GitOps repo demonstrates.
- **No Sealed Secrets.** SOPS+age survives cluster loss (the key isn't in the
  cluster), which matters more for a portfolio than the operational simplicity
  of cluster-resident decryption.
