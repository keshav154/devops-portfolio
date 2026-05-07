# secrets/

SOPS-encrypted Kubernetes Secret manifests. Safe to commit — encrypted with age,
private key never leaves the operator's password manager.

`.sops.yaml` defines which paths get encrypted and which age public keys are
authorized to decrypt them.

> Step 6 — pending.
