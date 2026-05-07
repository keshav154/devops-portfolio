# devops-portfolio

A self-hosted DevOps/SRE portfolio platform — the platform itself is the demo.

The site you're reading runs on a single-node k3s cluster on a €4/mo Hetzner VPS.
Every layer of this stack lives in this repo: the Terraform that provisions the
node, the cloud-init that bootstraps k3s, the ArgoCD app-of-apps that reconciles
everything from Git, the Helm releases that wire TLS and observability, and the
Astro source for the site itself.

> **Phase 1 — in progress.** Repo scaffold, Astro site shell, GitHub Actions CI.
> See [the plan](#status) for what's done and what's next.

## Stack

| Layer | Tool |
|---|---|
| VPS | Hetzner Cloud (CX22, 2 vCPU / 4 GB) |
| Cluster | k3s (single-node, embedded etcd) |
| Ingress / TLS | Traefik + cert-manager (Cloudflare DNS-01) |
| GitOps | ArgoCD (app-of-apps) |
| Secrets | SOPS + age |
| IaC | Terraform (hcloud + cloudflare providers) |
| Site | Astro + MDX |
| Observability | Grafana Cloud + Alloy |
| Backups | k3s etcd snapshots → Hetzner Object Storage |
| CI | GitHub Actions |
| Dependency updates | Renovate |

Full architecture walkthrough: [ARCHITECTURE.md](./ARCHITECTURE.md)
Recovery procedures: [RUNBOOK.md](./RUNBOOK.md)

## Repo layout

```
.
├── infra/      # Terraform — Hetzner VPS, firewall, DNS, k3s bootstrap
├── cluster/    # ArgoCD root + Application manifests (everything in the cluster)
├── site/       # Astro source for the public site
├── secrets/    # SOPS-encrypted secrets (committable)
├── docs/       # Architecture diagrams, screenshots
└── .github/    # CI workflows, PR templates
```

## Quickstart — run the site locally

```bash
git clone git@github.com:keshav154/devops-portfolio.git
cd devops-portfolio
task bootstrap     # verifies tools, installs site deps
task site:dev      # serves at http://localhost:4321
```

## Quickstart — clone the entire platform onto your own Hetzner account

This is the meta-flex: the same repo provisions a fresh copy of this platform
end-to-end on your own infrastructure.

```bash
cp .envrc.example .envrc          # fill in Hetzner / Cloudflare / Grafana Cloud creds
direnv allow
task infra:plan
task infra:apply                  # ~5 min — provisions VPS, installs k3s, hands off to ArgoCD
```

Prerequisites: Hetzner Cloud account, Cloudflare-managed domain, Terraform Cloud
or local state, Grafana Cloud free-tier account.

## Tooling

Local dev requires `git`, `node ≥ 20`, `npm`, `task`. The infra/secrets paths
also need `terraform ≥ 1.7`, `sops`, `age`, `kubeconform`. Run `task doctor` to
audit what's installed.

## Status

| Phase | Status |
|---|---|
| Phase 1 — foundation (repo, site, CI, infra, GitOps, TLS, site deploy, observability) | In progress |
| Phase 2 — content (architecture diagrams, blog posts, GitHub stats integration) | Planned |
| Phase 3 — interactive labs ("clone-this-platform" walkthroughs) | Planned |

## License

TBD — placeholder. A LICENSE file will be added in Phase 1.
