# Homelab / cloud platform — Claude orientation

**Read `platform/STATE.md` first** — it's the living status: current stage, what's done, next step, access, decisions, weak points, learning log.

## Repos (under ~/homelab; GitLab at http://10.10.20.10 group `homelab`, mirrored to github.com/esoung11)
- `platform/`   — GitOps config repo: k8s manifests, Argo apps, docs/ADRs, and `STATE.md`.
- `ledger-api/` — Flask service (the one workload).
- `aws-infra/`  — Terraform for AWS (current active work).
- `sample-app/` — original bash pipeline sandbox (frozen).
- `repo-template/` — starter for new portfolio repos (README + docs layout). Copy it when starting a new project.

At the end of each stage, update `platform/STATE.md`.
