# Project state — cloud security platform

*Last updated: 2026-12-23 (Session 0 done: short-lived, least-privilege Terraform credentials).*

> **Public file.** Addresses, access details, open findings and personal goals live in `~/homelab/private/STATE-private.md`, which is outside every mirrored repo. A finding moves here as a write-up once it is fixed.

## Session 0a — ✅ done 2026-12-21

Finding F-2026-12-20: this file was public on GitHub with the lab's addresses, the open weak-points list and the state bucket name. No secrets were in it. Fix = split the file, check history, then republish.

- ✅ GitHub mirror of `platform/` set to private.
- ✅ Replace `STATE.md` with this split version; create `~/homelab/private/STATE-private.md` (not in any repo that mirrors).
- ✅ Search full git history for addresses and credentials (exact command in private notes). Addresses only → fix forward. A real secret → rotate it first, then rewrite history (ADR-0008 process).
- ✅ Re-run gitleaks over full history.
- ✅ Check the other mirrored repos the same way (`aws-infra` backend config names the state bucket too).
- ✅ Set the repo back to public. Move F-2026-12-20 to "Findings — fixed". Learning-log line.

Then: **Session 0 → L2.1 → L2.2 → L2.3** (reorder proposed — see Key decisions).

## Session 0 — ✅ done 2026-12-23

Terraform now runs on short-lived, least-privilege credentials, with no static AWS keys. Write-up under "Findings — fixed".

- Daily sign-in: `aws login --profile signin`, then `AWS_PROFILE=terraform` for anything in `stack/`.
- `iam/` and `bootstrap/` can only be changed by root (MFA, temporary credentials). Rare, on purpose.

## ▶ NOW — L2.1 (stack in Terraform)

- ☐ **Upgrade the AWS account plan by ~2027-01-20.** The Free plan ends 2027-01-31 and the account closes unless upgraded.

## What this is & why

Building toward **cloud security engineer** (with appsec), NZ-based (pivoted from platform/DevOps on 2026-11-07). **One evolving fintech-style platform I build, attack and defend.** The homelab and AWS work so far become the target environment; security is layered on top. ~2–3 hrs/week on the project, alongside a security course and TryHackMe.

## How I work

See `../CLAUDE.md`. Short: I drive the reasoning, mentor verifies; one step at a time; I write files + run commands; predict→run→see, break-then-fix, curveballs, end-of-session recall; no nudges unless I ask; cap meta-work. Mechanical chores (placeholders, boilerplate) can be "write it for me".

## Environment (summary — addresses and access in private notes)

- **Beelink** — Proxmox host, always-on. 12 cores / 31GB.
- **ThinkPad** (Ubuntu) — client. Repos at `~/homelab`.
- **Remote access** — Tailscale; the Beelink is the subnet router for the lab network.
- **Lab network** behind OPNsense — GitLab CE + runner, k3s (server + agent), Pi-hole, Ubuntu clone template.
- **GitOps** — Argo CD on k3s deploys `ledger-api`.
- **AWS** — region **ap-southeast-2 (Sydney)**. Cost guardrails live: zero-spend budget + $5 runway + anomaly detection.
- **AWS Free plan** — ends **2027-01-31**; account closes unless upgraded. **Credits last until 2027-07-31**, and a voluntary upgrade keeps them. Joining AWS Organizations (which Identity Center needs) can forfeit them under the Free Tier Terms, so not before they are used up.

## Repos (GitLab → mirrored to GitHub)

- `platform/` GitOps config: `apps/ledger-api/`, `argocd/`, `docs/adr/` 0001–0008, `architecture.md`. (This file lives here.)
- `ledger-api/` Flask `/health` + `/metrics`; CI lint(ruff) → test(pytest) → dockerize.
- `aws-infra/` Terraform for AWS. **CURRENT WORK.** `bootstrap/` = state bucket (Sydney; `prevent_destroy`; its own state at key `bootstrap/terraform.tfstate`). `iam/` = the Terraform and EC2 roles (root-only changes). `stack/` comes in L2.1 — one folder = one state, one key per folder. `docs/` six-piece evidence set, ADRs 0001–0006.
- `sample-app/` original bash pipeline (frozen). `repo-template/` starter with the six-piece evidence standard.

## Done

- **01** network segmentation (OPNsense).
- **02** GitLab CE + runner, pipelines, branch protection.
- **03** containerize: image build/push to GitLab registry, short-SHA tag on every build + `latest` on the default branch only (DinD).
- **04** k3s (2-node) + Argo CD GitOps; `ledger-api` deployed (namespace `ledger`).
- **12** Tailscale remote access.
- **P0** off-site: public GitHub mirrors, git history scanned clean.
- **B1** AWS cost guardrails.
- **B2** Terraform foundations: `terraform-cli` IAM user; S3 state bucket (versioned, encrypted, public-access-blocked); remote state (`encrypt` + `use_lockfile`).
- **B3.1** six evidence docs in `aws-infra/docs`; ADRs 0002 region, 0003 remote state, 0004 IAM user not root.
- **L2.0** region move: new Sydney state bucket in `aws-infra/bootstrap/` (applied with local state, then `init -migrate-state` into itself); Ireland bucket migrated out to local, `force_destroy` + destroyed; old root config removed. ADR-0005.
- **0a** STATE split into public + private after F-2026-12-20; history of all five mirrored repos checked (grep + gitleaks, clean); fixed forward and republished (2026-12-21).
- **Session 0** Terraform credentials: admin IAM user with a static key replaced by `aws login` (MFA) + the `terraform-deployer` role; static key deleted; `prevent_destroy` on the state bucket (2026-12-23).

## Key decisions

- `platform/docs/adr/`: 0001 record ADRs · 0002 k3s · 0003 manifests in config repo · 0004 Argo CD · 0005 Tailscale · 0006 pin images by SHA · 0007 push-mirror deploy keys · 0008 scan + rewrite history before publishing.
- `aws-infra/docs/adr/`: 0001 record ADRs · 0002 eu-west-1 (superseded) · 0003 remote state on S3 · 0004 IAM user not root (superseded) · 0005 ap-southeast-2 Sydney · 0006 `aws login` + assumed role for Terraform.
- B3 design (2026-10-19): full commercial layout — VPC, private RDS, ALB, SSM (no SSH), CloudWatch — paid from credits, **`terraform destroy` after every session**.
- **Proposed (2026-12-20, not yet ADRs):** No-deadline sprint: upgrade to Paid before ~2027-01-20 (remaining credits keep applying) and run only during sessions · order Session 0 → free baseline (CloudTrail, Prowler, Access Analyzer) → L2.1 → GuardDuty + L2.3 drills (GuardDuty last, so its 30-day trial covers the drills) · ECS Fargate instead of EC2 for L2.1 · Semgrep instead of Bandit for SAST (W5/Layer 3).

## Findings — fixed (write-ups)

Open findings are tracked in private notes and published here once fixed.

- **Proxmox host: rpcbind listening on all interfaces, port 111** ✅ fixed 2026-11-08 — no NFS storage in `/etc/pve/storage.cfg`, so `systemctl disable --now rpcbind.service rpcbind.socket`; confirmed closed by nmap from another machine. Lesson: disable the `.socket` too, and verify from the attacker's side.
- **F-2026-12-20: public STATE.md exposed the environment map** ✅ fixed 2026-12-21 — `platform/` is push-mirrored to GitHub, and this file listed lab addresses, the open weak points and the state bucket name. No secrets. Fix: repo set private → file split into public plan + private notes (outside every repo) → full history of all five mirrored repos checked with grep (addresses, AWS key format, private keys, password/token/secret) and gitleaks (`--log-opts=--all`): no secrets → republished. **Fixed forward, history not rewritten:** it was already public (copies can't be recalled), the addresses are private ranges not reachable from the internet, and ADR-0008 keeps history rewrites for real secrets (rotate first). Lesson: publish write-ups after the fix, not open findings.
- **Terraform ran as an admin user with a long-lived key** ✅ fixed 2026-12-23 — the IAM user `terraform-cli` had `AdministratorAccess` and a static access key on the laptop, so a stolen key meant full control of the account with no expiry. Fix: sign in with `aws login` (password + MFA, temporary credentials) → assume `terraform-deployer` (1 hour, MFA required). The role covers only the L2.1 services in Sydney, its own state folder, and passing one EC2 role; it has no permission to create users, keys or roles. The key is deleted and the user is no longer an admin. Verified with the IAM policy simulator (other regions, other state folders and IAM writes all denied) and by a real `AccessDenied`. Also added `prevent_destroy` to the state bucket, tested with `plan -destroy`. Lesson: prove the new way in works before removing the old one, and take admin away last.

## Roadmap — three layers

Order: **Session 0a → Session 0 → L2.1 → L2.2 → L2.3** (reorder proposed — see Key decisions). Layer 2 first: on the Free plan the account closes 2027-01-31, which at ~2–3 hrs/week is too soon for Layer 2; the no-deadline proposal depends on upgrading. The Beelink has no deadline. Layer 1 grows with the course modules. Layer 3 is threaded through both.

**Sprint principle — credits = run-costs only.** AWS credits are only for things that cost money to RUN (EC2, RDS, ALB, NAT, GuardDuty…). Defer all free work (docs, ADRs, homelab, ledger-api, CI scanners) until after the sprint.

### Workload security track — ledger-api (deadline-free; after/alongside the AWS sprint)

Grow ledger-api from skeleton → real double-entry ledger, securing each step. Each increment = build → attack → detect → fix, with a write-up. Fraud background = the edge.

- W1 Core domain: accounts, double-entry transactions, balances. Money as integers/decimals (no floats); DB constraints keep the ledger balanced.
- W2 AuthN/AuthZ: users + login; per-account object-level authz. Attack: IDOR (move another user's funds by changing an id) → fix + log denied attempts.
- W3 Money-movement safety: idempotency keys, server-side amount checks, rate limiting. Attack: replay, negative-amount, double-spend race → fix + tests.
- W4 Audit + fraud detection (my edge): immutable audit log; simple fraud rules (velocity, threshold, new-payee) → alerts into Wazuh/GuardDuty.
- W5 AppSec in CI (Layer 3): Bandit + Trivy + Gitleaks gating the pipeline; OWASP-test it. *(Semgrep instead of Bandit is proposed — see Key decisions.)*

Maps to: Layer 3 (appsec/DevSecOps) + Layer 1 (fraud alerts → detection). Runs on k3s; can later be the app deployed into the L2.1 AWS stack.

### Layer 2 · Secure AWS deploy, broken & fixed — NOW

- ~~L2.0 Region move to Sydney + ADR-0005; `bootstrap/` split~~ ✅ 2026-11-07.
- L2.1 EC2 + private RDS + ALB + SSM in Terraform. *(Proposed: ECS Fargate instead of EC2 — decide + ADR.)*
- L2.2 Security baseline: CloudTrail, GuardDuty, CloudWatch alarms; scan with Prowler/ScoutSuite → findings into `threat-model.md`.
- L2.3 Misconfigure → catch → fix drills (public bucket, open SG, over-privileged role).

### Layer 1 · Detection lab on the Beelink — light now, grows with the course

- L1.0 Isolated attack/victim network in OPNsense + a vulnerable box (Juice Shop / Metasploitable) — for the Ethical Hacking module.
- L1.1 Wazuh SIEM + Suricata IDS on OPNsense; attack the box, watch alerts fire — for Network Defence + SecOps modules.

### Layer 3 · DevSecOps in GitLab CI — threaded through

- IaC scanning on `aws-infra` during L2.1: Checkov or `trivy config` (tfsec has been merged into Trivy). SAST (Bandit, or Semgrep if adopted) + Gitleaks + Trivy on `ledger-api`; a policy gate that fails on a critical finding.
- Custom Semgrep rule idea for `aws-infra`: every IAM policy must set a `name` (unnamed policies get random names in IAM and CloudTrail, which makes them hard to trace).

**Parked:** Prometheus/Grafana (Wazuh + CloudWatch cover it). More k8s/Argo work — **un-park after the AWS sprint** (Kubernetes skills are in high demand). Later: Cloudflare Tunnel + Access + WAF in front of the homelab instead of exposing anything (free tier).

## Study alongside (not build)

- **Cert decision:** AWS **Solutions Architect – Associate → Security – Specialty** (not Security+).
- **Course** (order): Ethical Hacking (**current**) → Network Defence → Web Apps → SecOps & Incident Awareness.
- **TryHackMe** Cyber Security 101 → SOC Level 1 → Defending AWS. **OverTheWire Bandit** for Linux reps. Python security exercises on the side.
- Course ↔ project: Ethical Hacking → attack L1 lab · Network Defence → OPNsense/Suricata · Web Apps → OWASP-test `ledger-api` + Juice Shop · SecOps → triage Wazuh/GuardDuty alerts.
- Rule: only attack systems I own or have written permission to test.

## Learning log

- **2026-10-02** — Terraform state = Terraform's "save file" (maps config → real resources); moved local → S3 so it's shared, encrypted, locked. Set cost guardrails *before* building.
- **2026-10-19** — Encryption protects state from a breach (unreadable if stolen); locking protects it from two concurrent applies corrupting it. Different threats.
- **2026-11-07** — Pivot to cloud security. ADRs are immutable: a changed decision (region) is a new ADR that supersedes the old one.
- **2026-11-07** — Terraform's unit is the *folder*: one folder = one config = one state = one destroy. Resource label (`"state"`) ≠ real AWS name (`bucket = ...`, globally unique). Chicken-and-egg: create state bucket with local state, then migrate state into it. `-migrate-state` copies, doesn't delete. S3 refuses to delete non-empty buckets; `force_destroy` overrides (never on the live state bucket).
- **2026-11-08** — Exposure audit: `ss -tlnp` bind address tells you who can reach a port (`127.0.0.1`/`[::1]` = host only; `0.0.0.0`/`*`/`[::]` = anyone on the network). Socket activation: systemd (pid 1) can hold a port and start the service on demand, so disable the `.socket` too, not just the `.service`. Verify from the attacker's side (nmap from another machine), not just the host's view.
- **2026-12-20** — A plan file in a public repo is an attacker's map. Publish write-ups *after* the fix; keep open findings private. Fix forward when nothing secret leaked; rewrite history only for real secrets, and rotate them first. S3 bucket names are global: once a bucket is deleted anyone can claim its name, so never point Terraform at a name you no longer own.
- **2026-12-23** — A role has two halves: the *trust policy* (who may borrow it) and the *permissions policy* (what it can do). MFA belongs to the request, not the user, so a static key fails an MFA condition. `terraform validate` checks grammar, not meaning; the plan shows what AWS will receive. Whoever can write a state file can steer the next `apply`, so each identity gets only its own state folder.

## Starting a new chat

Open `~/homelab` as the folder. First message: *"Read CLAUDE.md, platform/STATE.md and private/STATE-private.md. We're on <stage>."*

Update this file at the end of each stage. **Public file: fixed findings only.**
