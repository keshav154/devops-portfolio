# .github/

GitHub Actions workflows, PR template, and CODEOWNERS.

| Workflow | Trigger | What it does |
|---|---|---|
| `site-build.yml` | PR/push touching `site/` | `npm ci && npm run build`, lychee link check on built HTML |
| `manifests-validate.yml` | PR/push touching `cluster/` | `kubeconform` against all YAML in `cluster/` |
| `renovate-config-validate.yml` | PR/push touching `renovate.json` | `renovate-config-validator --strict` |
| `terraform.yml` | PR/push touching `infra/` | Placeholder — wired up in Step 4 |

PR template prompts for *what / why / how to verify / risk* — keeps reviews
focused on the things that aren't visible from the diff.
