<!-- Keep PRs small and reviewable. The repo is the demo; bad PRs are visible. -->

## What

<!-- One or two sentences. The "why" matters more than the "what" — the diff shows what. -->

## Why

<!-- Motivation, link to plan step or issue, any constraint that drove the choice. -->

## How to verify

- [ ] `task site:build` (if site/ touched)
- [ ] `task manifests:validate` (if cluster/ touched)
- [ ] `task infra:validate` (if infra/ touched)
- [ ] CI green
- [ ] Live URL still serves with valid TLS (if cluster/ or site/ touched)

## Risk / blast radius

<!-- What breaks if this is wrong? Is the change reversible? Is observability in place to catch regression? -->
