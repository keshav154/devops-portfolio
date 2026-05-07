# Runbook

> Placeholder — populated incrementally as each component lands. The sections
> below are the contract: every recoverable incident class will have a runbook
> entry by the end of Phase 1, Step 9.

A senior portfolio is judged by what it looks like *when something is broken*.
This file is where that's demonstrated.

## Incident classes

### Site is down

Symptoms, triage, common causes (cert expiry, ingress, pod crashloop), recovery
steps, and how to verify.

### Cluster is unreachable (kubectl times out)

Triage: ssh to node? if yes, k3s service? if no, hcloud console? Recovery:
restart k3s, check disk, restore etcd from snapshot.

### Cert is expiring or expired

cert-manager events, ClusterIssuer health, manual challenge re-trigger.
Acceptable downtime budget.

### Node is gone (Hetzner outage, accidental destroy)

Re-run `task infra:apply` to provision a fresh node. cloud-init reinstalls k3s,
restores from the latest etcd snapshot in Hetzner Object Storage. Expected
recovery time: ~10 min.

### Lost age private key

The encrypted secrets in `secrets/cluster/` become unrecoverable. Generate a new
age key, re-encrypt all secrets (rotating the underlying values), update the
public key in `.sops.yaml`, push, ArgoCD reconciles.

## Routine procedures

### Restore etcd from snapshot

```
ssh root@<vps>
sudo k3s etcd-snapshot ls
sudo systemctl stop k3s
sudo k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>
sudo systemctl start k3s
```

### Rotate Cloudflare API token

1. Create a replacement token in Cloudflare with `Zone:Read + DNS:Edit` scoped
   to the portfolio zone.
2. Update `secrets/cluster/cloudflare-api-token.enc.yaml`:
   `sops secrets/cluster/cloudflare-api-token.enc.yaml`
3. Commit, push. ArgoCD reconciles the Secret. cert-manager picks it up on the
   next renewal.
4. Revoke the old token in Cloudflare.

### Rotate the age key

To be documented — multi-step, involves re-encrypting every file under
`secrets/`. Use `sops updatekeys` after editing `.sops.yaml`.

### Add a new ArgoCD-managed app

1. Create the manifest under `cluster/apps/<name>.yaml` (an `Application` CR
   pointing at a Helm chart or kustomization).
2. Reference it from the app-of-apps if not auto-discovered.
3. Push. Verify with `argocd app list` or the UI.

### Force-reconcile a stuck Application

```
kubectl -n argocd patch app <name> --type merge -p '{"operation":{"initiatedBy":{"username":"manual"},"sync":{"force":true}}}'
```

## Observability

Where to look first when things go wrong. Filled in once Grafana Cloud is wired.

- Cluster health dashboard: `<grafana-cloud-url>/d/cluster-overview`
- Pod logs: Loki query `{namespace="<ns>"}`
- Cert expiry alert: documented in Step 8.
