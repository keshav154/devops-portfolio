---
title: "DevOps portfolio platform (this site)"
summary: "Self-hosted k3s + ArgoCD platform that reconciles itself from this repo. Terraform-provisioned, GitOps-managed, observability via Grafana Cloud."
repo: "https://github.com/keshav154/devops-portfolio"
stack: ["k3s", "ArgoCD", "Terraform", "Cloudflare", "Astro", "Grafana Cloud", "SOPS"]
status: "in-progress"
featured: true
order: 0
---

## What it is

The site you're reading. A single-node k3s cluster on a small VPS, reconciled by
ArgoCD from this Git repo, fronted by Cloudflare for DNS and CDN, with
observability shipped off-cluster to Grafana Cloud.

## Why build it

A DevOps/SRE portfolio that's a static "about me" page doesn't demonstrate any
of the work the role is about. This one *is* the work — every layer is in the
repo, every commit goes through CI, every deploy is GitOps.

## Architecture

See [ARCHITECTURE.md](https://github.com/keshav154/devops-portfolio/blob/main/ARCHITECTURE.md)
in the repo for the full diagram and walkthrough.

## Status

Phase 1 in progress — repo scaffold and Astro site shell complete; Terraform
module, ArgoCD bootstrap, TLS, and observability wiring next.
