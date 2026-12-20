# Project state — cloud security platform

_Last updated: 2026-12-20 (Session 0 planned before L2.1; credit principle; cert path; Beelink IP fix)._

## ▶ NOW — Session 0 (free, urgent, before building L2.1)
Fix the top weak point: `terraform-cli` IAM user has `AdministratorAccess` + long-lived keys in `~/.aws`. Use the AWS study-session skill. I'm at the keyboard.
- [ ] Choose short-lived creds: **IAM Identity Center** vs an **assumed role** (decide + ADR).
- [ ] Least-privilege permissions for Terraform (not `AdministratorAccess`).
- [ ] Remove static access keys from disk (`~/.aws/credentials`) and deactivate/delete them in IAM.
- [ ] `prevent_destroy` lifecycle on the state bucket (`aws-infra/bootstrap/`).
- [ ] When done: move the two IAM items out of "Known weak points", add Session 0 to "Done", learning-log line.
Then: **L2.1 → L2.2 → L2.3**.

## What this is & why
Building toward **cloud security engineer**, NZ-based (pivoted from platform/DevOps on 2026-11-07). **One evolving fintech-style platform I build, attack and defend.** The homelab and AWS work so far become the target environment; security is layered on top. ~10 hrs/week, alongside a security course and TryHackMe.

## How I work
See `../CLAUDE.md`. Short: I drive the reasoning, mentor verifies; one step at a time; I write files + run commands; predict→run→see, break-then-fix, curveballs, end-of-session recall; no nudges unless I ask; cap meta-work. Mechanical chores (placeholders, boilerplate) can be "write it for me".

## Environment & access (NO SECRETS in this file)
- **Beelink** — Proxmox host (`proxmox.hub`), always-on. `ssh root@192.168.1.234` (home LAN) or via Tailscale (`100.114.143.75`, name `proxmox`). 12 cores / 31GB. Web UI: **https://192.168.1.234:8006** (self-signed cert; user `root`, realm Linux PAM).
  - ⚠️ **Home-LAN IP changed** `.250` → `.234` (confirmed 2026-12-20: `.250` no reply; `.234:8006` serves the PVE cert). The router's DHCP moved it. **Fix: DHCP reservation for the Beelink's MAC in the Vodafone hub** (or a static IP in `/etc/network/interfaces`), then re-check. Tailscale IP is stable — prefer it in scripts/notes.
- **Proxmox inventory** (`qm list; pct list`, 2026-11-08) — VMs: 100 opnsense, 200 k3s-server, 201 k3s-agent, 9000 `ubuntu-2404-template` (stopped, clone source). LXCs: 101 gitlab, 102 gitlab-runner, 103 pihole (DNS ad-blocker).
- **ThinkPad** (Ubuntu) — client. Repos at `~/homelab`.
- **Remote access** — Tailscale (Beelink = subnet router advertising `10.10.20.0/24`; ThinkPad on tailnet with `--accept-routes`). If `10.10.20.x` connects but hangs: don't run Ethernet + WiFi at once.
- **Lab net `10.10.20.0/24`** — OPNsense .1, host .5, GitLab .10, runner .11, k3s-server .20, k3s-agent .21.
- **GitLab CE** — http://10.10.20.10 (group `homelab`). Shell into a container: `ssh root@192.168.1.234` then `pct enter <id>` (101 GitLab, 102 runner).
- **kubectl** — from ThinkPad (`~/.kube/config`, server → 10.10.20.20). **Argo CD** — `kubectl port-forward -n argocd svc/argocd-server 8080:443` → https://localhost:8080 (user `admin`, password in my notes).
- **AWS** — scoped IAM user `terraform-cli` (NOT root), creds in `~/.aws`. Region **`ap-southeast-2` (Sydney)**. Cost guardrails live: zero-spend budget + $5 runway + anomaly detection.
- **AWS Free plan** — $119.76 credits (2026-10-19), **expires 2027-01-31**. On expiry/zero credits the account closes unless upgraded — the state bucket goes with it. Decide on upgrade before Jan.

## Repos (GitLab → mirrored to github.com/esoung11)
- `platform/`   GitOps config: `apps/ledger-api/`, `argocd/`, `docs/adr/` 0001–0008, `architecture.md`. (This file lives here.)
- `ledger-api/` Flask `/health` + `/metrics`; CI lint(ruff) → test(pytest) → dockerize.
- `aws-infra/`  Terraform for AWS. **CURRENT WORK.** `bootstrap/` = state bucket `esoung-tfstate-apse2-project` (Sydney; never destroyed; its own state at key `bootstrap/terraform.tfstate`). `stack/` (EC2/RDS) comes in L2.1 — one folder = one state, one key per folder. `docs/` six-piece evidence set, ADRs 0001–0005.
- `sample-app/` original bash pipeline (frozen). `repo-template/` starter with the six-piece evidence standard.

## Done
- **01** network segmentation (OPNsense).
- **02** GitLab CE + runner, pipelines, branch protection.
- **03** containerize: image build/push to GitLab registry, SHA + main-`latest` tags (DinD).
- **04** k3s (2-node) + Argo CD GitOps; `ledger-api` deployed (namespace `ledger`).
- **12** Tailscale remote access.
- **P0** off-site: public GitHub mirrors, git history scanned clean.
- **B1** AWS cost guardrails.
- **B2** Terraform foundations: `terraform-cli` IAM user; S3 state bucket (versioned, encrypted, public-access-blocked); remote state (`encrypt` + `use_lockfile`).
- **B3.1** six evidence docs in `aws-infra/docs`; ADRs 0002 region, 0003 remote state, 0004 IAM user not root.
- **L2.0** region move: new Sydney state bucket in `aws-infra/bootstrap/` (applied with local state, then `init -migrate-state` into itself); Ireland bucket migrated out to local, `force_destroy` + destroyed; old root config removed. ADR-0005.

## Key decisions
- `platform/docs/adr/`: 0001 record ADRs · 0002 k3s · 0003 manifests in config repo · 0004 Argo CD · 0005 Tailscale · 0006 pin images by SHA · 0007 push-mirror deploy keys · 0008 scan + rewrite history before publishing.
- `aws-infra/docs/adr/`: 0001 record ADRs · 0002 eu-west-1 (superseded) · 0003 remote state on S3 · 0004 IAM user not root · 0005 ap-southeast-2 Sydney.
- B3 design (2026-10-19): full commercial layout — VPC, private RDS, ALB, SSM (no SSH), CloudWatch — paid from credits, **`terraform destroy` after every session**.

## Known weak points → findings to scan, report and fix
Privileged DinD runner · plain-HTTP GitLab registry · single k3s control-plane · manual image-tag bumps · AWS IAM user has `AdministratorAccess` (not least-privilege) · long-lived AWS access keys on disk.

Found 2026-11-07:
- **GitLab: plaintext creds over HTTP** — `~/.git-credentials` stores the GitLab credential in plaintext; remotes are `http://`, so it crosses the network unencrypted on every push. Fix: SSH keys or HTTPS.
- **GitLab: `root` is the only human user** — daily work (pushes, MRs) runs as admin; the saved git credential is likely root's. Fix: personal user for daily work, `root` = break-glass only.
- **GitLab: unknown project access token** — bot user `project_2_bot_…` means a project access token exists on project #2. Unknown project, scope, expiry. Fix: audit, scope down or revoke.
- **`aws-infra` `main` not protected** — pushes go straight to `main` with no MR/review, on the repo that changes AWS. Fix: protect `main`; later, Terraform applies only from CI (Layer 3).
Found 2026-11-08 (Beelink exposure audit):
- ~~**Proxmox host: rpcbind on `0.0.0.0:111`**~~ ✅ fixed — no NFS storage in `/etc/pve/storage.cfg`, so `systemctl disable --now rpcbind.service rpcbind.socket`; confirmed `closed` by nmap from the ThinkPad.
- Tailscale Serve/Funnel: none configured (nothing public via Tailscale).
- Home router (Vodafone hub): Port Mapping = none defined; DMZ/manual forwards none; connected devices = 5, all recognised.
- **ACCEPTED RISK — router answers NAT-PMP with UPnP off.** Any device on the home LAN (`192.168.1.x`, e.g. IoT/TVs/phones) can open a port to the internet without anyone knowing; only visible in the router's UPnP mapping page.
  - *Evidence:* `tailscale netcheck` on the Beelink → `PortMapping: NAT-PMP`; `natpmpc` from the ThinkPad → gateway `192.168.1.1` responds OK. Unchanged after re-saving UPnP off and rebooting the router. No NAT-PMP/PCP toggle in the hub UI. (Lesson: `upnpc` said "no IGD" — one tool's "nothing found" isn't proof.)
  - *Current exposure:* one mapping — Tailscale WireGuard, UDP 41641 → Beelink (`tailscaled`). WireGuard drops unauthenticated packets silently.
  - *Why accepted:* firmware can't disable it; lab VMs sit behind OPNsense on `10.10.20.x` and can't reach the router's NAT-PMP.
  - *Compensating control:* check the router's UPnP mapping page for any entry that isn't Tailscale.
  - *Revisit when:* setting up new VMs or networking projects (esp. the L1 hacking range / malware lab); any VM or container is attached to the home LAN bridge instead of behind OPNsense; a new device joins the home network; a mapping appears that isn't Tailscale. *Long-term fix:* OPNsense as edge firewall, or ask One NZ about firmware.
- **Still to check:** full `nmap -sV` of `192.168.1.0/24` and `10.10.20.0/24`; outside-in scan of public IP (phone hotspot); SSH hardening (root + password login?); pending `apt` upgrades on the host.
- **To investigate (L2.2):** existing CloudTrail bucket `aws-cloudtrail-logs-…` (created 2026-08-01) — which region, is the trail still logging, who can read it?

## Roadmap — three layers
Order: **Layer 2 first** (credits expire 2027-01-31; the Beelink has no deadline). Layer 1 grows with the course modules. Layer 3 is threaded through both.

**Sprint principle — credits = run-costs only.** AWS credits are only for things that cost money to RUN (EC2, RDS, ALB, NAT, GuardDuty…). Defer all free work (docs, ADRs, homelab, ledger-api, CI scanners) until after the sprint. Sequence: **Session 0 → L2.1 → L2.2 → L2.3** first.

## Workload security track — ledger-api (deadline-free; after/alongside the AWS sprint)
Grow ledger-api from skeleton → real double-entry ledger, securing each step.
Each increment = build → attack → detect → fix, with a writeup. Fraud background = the edge.

- W1 Core domain: accounts, double-entry transactions, balances. Money as integers/decimals
  (no floats); DB constraints keep the ledger balanced.
- W2 AuthN/AuthZ: users + login; per-account object-level authz. Attack: IDOR (move another
  user's funds by changing an id) → fix + log denied attempts.
- W3 Money-movement safety: idempotency keys, server-side amount checks, rate limiting.
  Attack: replay, negative-amount, double-spend race → fix + tests.
- W4 Audit + fraud detection (my edge): immutable audit log; simple fraud rules (velocity,
  threshold, new-payee) → alerts into Wazuh/GuardDuty.
- W5 AppSec in CI (Layer 3): Bandit + Trivy + Gitleaks gating the pipeline; OWASP-test it.

Maps to: Layer 3 (appsec/DevSecOps) + Layer 1 (fraud alerts → detection). Runs on k3s;
can later be the app deployed into the L2.1 AWS stack.

**Layer 2 · Secure AWS deploy, broken & fixed — NOW**
- ~~L2.0 Region move to Sydney + ADR-0005; `bootstrap/` split~~ ✅ 2026-11-07.
- L2.1 EC2 + private RDS + ALB + SSM in Terraform.
- L2.2 Security baseline: CloudTrail, GuardDuty, CloudWatch alarms; scan with Prowler/ScoutSuite → findings into `threat-model.md`.
- L2.3 Misconfigure → catch → fix drills (public bucket, open SG, over-privileged role).

**Layer 1 · Detection lab on the Beelink — light now, grows with the course**
- L1.0 Isolated attack/victim network in OPNsense + a vulnerable box (Juice Shop / Metasploitable) — for the Ethical Hacking module.
- L1.1 Wazuh SIEM + Suricata IDS on OPNsense; attack the box, watch alerts fire — for Network Defence + SecOps modules.

**Layer 3 · DevSecOps in GitLab CI — threaded through**
- tfsec/Checkov on `aws-infra` (during L2.1); Gitleaks + Trivy on `ledger-api`; a policy gate that fails on a critical finding.

**Parked:** Prometheus/Grafana (Wazuh + CloudWatch cover it); more k8s/Argo work.

## Study alongside (not build)
- **Cert decision:** AWS **Solutions Architect – Associate → Security – Specialty** (not Security+).
- **Course** (order): Ethical Hacking (**current**) → Network Defence → Web Apps → SecOps & Incident Awareness.
- **TryHackMe** Cyber Security 101 → SOC Level 1 → Defending AWS. **OverTheWire Bandit** for Linux reps.
- Course ↔ project: Ethical Hacking → attack L1 lab · Network Defence → OPNsense/Suricata · Web Apps → OWASP-test `ledger-api` + Juice Shop · SecOps → triage Wazuh/GuardDuty alerts.
- Rule: only attack systems I own or have written permission to test.

## Learning log
- **2026-10-02** — Terraform state = Terraform's "save file" (maps config → real resources); moved local → S3 so it's shared, encrypted, locked. Set cost guardrails *before* building.
- **2026-10-19** — Encryption protects state from a breach (unreadable if stolen); locking protects it from two concurrent applies corrupting it. Different threats.
- **2026-11-07** — Pivot to cloud security. ADRs are immutable: a changed decision (region) is a new ADR that supersedes the old one.
- **2026-11-07** — Terraform's unit is the *folder*: one folder = one config = one state = one destroy. Resource label (`"state"`) ≠ real AWS name (`bucket = ...`, globally unique). Chicken-and-egg: create state bucket with local state, then migrate state into it. `-migrate-state` copies, doesn't delete. S3 refuses to delete non-empty buckets; `force_destroy` overrides (never on the live state bucket).

- **2026-11-08** — Exposure audit: `ss -tlnp` bind address tells you who can reach a port (`127.0.0.1`/`[::1]` = host only; `0.0.0.0`/`*`/`[::]` = anyone on the network). Socket activation: `systemd` (pid 1) can hold a port and start the service on demand, so disable the `.socket` too, not just the `.service`. Verify from the attacker's side (nmap from another machine), not just the host's view.

## Starting a new chat
Open `~/homelab` as the folder. First message: _"Read CLAUDE.md and platform/STATE.md. We're on <stage>."_ Update this file at the end of each stage.
