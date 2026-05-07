# infra/

Terraform module that provisions the Hetzner VPS, firewall, Cloudflare DNS
records, and Object Storage bucket for etcd snapshots, then hands off to
cloud-init to install k3s and bootstrap ArgoCD.

> Step 4 — pending. State will live in Terraform Cloud.
