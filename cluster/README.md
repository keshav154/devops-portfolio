# cluster/

Everything that runs *inside* the cluster. ArgoCD watches this directory and
reconciles every Application defined here.

```
cluster/
├── bootstrap/   # one-shot manifests applied by cloud-init to install ArgoCD
└── apps/        # ArgoCD Application CRs — root + every managed component
```

> Steps 5–8 — pending.
