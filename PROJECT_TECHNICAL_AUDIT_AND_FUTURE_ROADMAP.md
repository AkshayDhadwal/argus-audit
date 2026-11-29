# Argus — Project Technical Audit, Production Readiness & Future Roadmap

| | |
|---|---|
| **Repository** | `ObservabilityPlatform` (private), branch `main`, 160 commits, last commit 2026-11-04 (`57976c4`) |
| **Audit date** | 2026-11-29 |
| **Audit type** | Read-only code, configuration and documentation review, plus local build, vet, unit-test and PostgreSQL-integration runs. Nothing was deployed, no application code was changed, and no live system was accessed. |
| **Final decision** | **NO-GO** for open public sign-up or paying customers today. The path to **GO WITH CONDITIONS** is short and costs nothing: see [Required Pre-Launch Fixes](#required-pre-launch-fixes). <br>**Update 2026-11-29:** the three code blockers are fixed and deployed; the verdict is now **GO WITH CONDITIONS for a small known-user beta**. It stays NO-GO for paying customers until the host move. |

> **Update 2026-11-29 (same day, after live checks and fixes).** See [Live Verification and Fixes](#live-verification-and-fixes-2026-11-29) for details. In short:
> - **Domain:** the web console moved to **https://onebyphantom.com**. The old domain had lapsed and was showing a registrar parking page.
> - **Fixed in code:** the invite takeover (S1), the operator check (S2) and server-side masking of secrets in logs (S4), all with tests that pass. **Deployed** as 0.62.0-dev the same day, after a pre-deploy S3 backup.
> - **Explainer added:** a new section, [How the Agent Works](#how-the-agent-works), covers installing the agent, what it collects and where to see it.
> - **Merged and deployed:** the fixes are merged to `main` and deployed (server 0.62.0-dev).
> - **Owner direction added:** [AI-driven discovery and agent configuration](#owner-direction-ai-driven-discovery-and-agent-configuration-2026-11-29), with the design and guardrails.
> - **Bedrock test and reverse-engineering protection:** the Bedrock test **passed** (tool calling works, the prompt injection was resisted), and a reverse-engineering protection design was added (see the owner-direction section).
> - **New sections:** a [Service Discovery Re-Audit](#service-discovery-re-audit-2026-11-29) with 3 high-severity agent issues, and an [AI Agent Integration Assessment](#ai-agent-integration-assessment-bedrock-gpt-oss-120b-read-only) for Bedrock gpt-oss-120b.
> - **Later the same day:** see [Platform, Product and Operations Update](#platform-product-and-operations-update-2026-11-29-later). In short:
>   - Server 0.70.0-dev and agent 0.9.0 (Linux x86_64/arm64, Windows) are live.
>   - AI-driven discovery shipped end to end, and H1–H3 and S6 are fixed.
>   - Lost signing keys were replaced with new CAs and a new release key.
>   - New: a platform console on its own hostname, a workspace-only Admin page, Google sign-in (pending the owner's OAuth client), emailed invites, a workspace switcher, a public status page and a documentation site with videos.

> **How to read this document.** Every statement is tagged by how it was established:
> **[Code]** read in source or scripts · **[Run]** executed during this audit · **[Doc]** claimed in the repo's own documents and not independently confirmed · **[Not verified]** cannot be confirmed without access to the live host or cloud accounts.
> The public version of this document deliberately omits exploit details, IP addresses, account identifiers and personal names.

---

## Executive Summary

**What has been built.** Argus is a change-centric observability SaaS. A small agent installed on Linux or Windows servers collects metrics, logs, service inventory and "what changed" events (packages, config files, restarts, deploys). It sends them over mutually authenticated TLS (mTLS) to one Go server. The server stores the data, evaluates alert rules, groups alerts into incidents, ranks the most likely change behind each incident, and notifies people by email and Android push. There is a server-rendered web console and a native Android on-call app. **[Code]**

**How mature it is.** It's further along than most pre-launch projects. It has about 55,000 lines of Go, Kotlin and shell, 225+ test functions, 25 database migrations, 18 ADRs, a measured load test, a timed disaster-recovery rehearsal, and encrypted off-site backups with automated weekly restore tests. All four Go modules build, pass `go vet` and pass their unit tests on Go 1.27.4 **[Run]**. The PostgreSQL integration suite also passes **[Run]** ([test results](#verified-test-results)).

**Why it is not ready today.** There are three blocking problems and a few smaller ones:

1. **A critical, exploitable account-takeover bug in the member-invite flow.** It allows cross-workspace access, and sign-up is open to the public. Fixing it is a small code change. **[Code, confirmed by direct reading]**
2. **The production host is shared and was compromised in October 2026.** A remote-code beacon ran on it for 9 days. Argus still runs there as a user with Docker (root-equivalent) rights, next to unrelated internet-facing services, and the host firewall is off. The owner-side clean-up items (revoking GitHub tokens, rotating secrets, deciding whether to rebuild) were still marked *open* in the repo. **[Doc + Code]**
3. **Logs are shipped without redaction.** Full lines from `/var/log/*.log`, `auth.log` and the journal go to the SaaS with no masking of secrets or personal data. That's a privacy and compliance risk for every customer. **[Code]**

Smaller items: no staging environment (dev *is* production), no pre-deploy database backup before migrations run, releases built on a workstation with no CI, and PostgreSQL tables that grow forever.

**The good news.** None of the fixes needs new paid infrastructure. The architecture (one Go binary, PostgreSQL, VictoriaMetrics, VictoriaLogs, Docker Compose, S3 backups costing cents per month) fits the solo-developer, near-zero-cost constraint and should be **kept**. The move from the shared host to a dedicated host is the only change with a recurring cost. The repo's own plan prices it at about €5–6/month for a small dedicated VPS, and it is a security requirement, not an upgrade.

**Can it handle the first users?** Yes. The measured load test sustained 300 busy servers with p99 ingest latency of 7–21 ms on capped resources. That is about 3× a 100-server beta. **[Doc, measured 2026-10-31; ingest only]**

---

## Live Verification and Fixes (2026-11-29)

With the owner's permission, the production host was inspected **read-only** over SSH. That turned several "not verified" items into facts.

### What the live checks found

| Item | Finding | Status |
|---|---|---|
| Web domain | The old console domain **had lapsed** (unpaid) and DNS pointed to the registrar's parking page. The console, the Android app and email links were unreachable for users | **Fixed**: moved to **https://onebyphantom.com** (nginx + `OBS_PUBLIC_URL`). The OneByPhantom site that used that domain is offline; its files are kept and its nginx config is backed up |
| Uptime monitor | The parking page answered `200` to every URL including `/readyz`, so the external uptime check **reported "up" while the site was unreachable** | **Fixed 2026-11-29**: the checker now also matches response content and is redeployed; it also feeds the public status page |
| Agent endpoint | Unaffected; agents connect through a separate hostname | OK |
| Argus server | 0.61.5-dev, healthy since 17 Nov; RLS tenant pool on; secure cookies on; CSP + HSTS present | **READY** |
| Backups | Last night's encrypted DB backup uploaded (`db ok`); weekly restore job in crontab | **READY** |
| TLS | Agent and web certificates valid; certbot renewal timer active | **READY** |
| SSH | Password login **off**, key-only (the October brute-force path is closed) | **READY** |
| October backdoor | The cron beacon line is still disabled, and the attacker IPs are blocked | OK |
| Usage | 3 workspaces, 4 users, 27 agents enrolled, **1 reporting** in the last hour; DB 57 MB | Early stage; capacity is not a concern |
| Host hardening | Firewall off; other projects' database/admin ports public; the Argus user is in the `docker` and `sudo` groups; 5 security updates pending and a reboot required (up 302 days) | **Deferred by owner** (dedicated-host move postponed) |
| Sign-up | Open, by owner decision | Accepted, now that S1 is fixed (once deployed) |

### Fixes made in code (all tests pass)

| Finding | Change | Tests | Deployed? |
|---|---|---|---|
| **S1** invite takeover | Invite/setup authorization tightened: accounts can only join another workspace once their email is confirmed; cross-workspace checks are made with full visibility | New regression test, **confirmed to fail on the old code** and pass on the new | **Deployed 0.62.0-dev** |
| **S2** operator access | Platform-operator pages also require a confirmed email. Operator-created (CLI) accounts count as confirmed. The live operator account was checked and is confirmed, so access isn't lost | New `TestPlatformAdminNeedsConfirmedEmail` | **Deployed 0.62.0-dev** |
| **S4** secrets in logs | The ingest gateway masks credentials in every log line before storage, for all agent versions: `password=`/`token:`-style pairs, Bearer/Basic headers, passwords in URLs, private-key blocks, AWS keys, JWTs, GitHub/Slack/API tokens. IPs, e-mails and lines the security detectors read (e.g. `Failed password for …`) are untouched; the agent's own events (inventory, changes) are skipped | New `TestRedactLine`, `TestRedactRecordSkipsAgentEvents`; benchmark ≈ 9 µs/line worst case | **Deployed 0.62.0-dev** |
| Domain | `docker-compose.yml`, uptime targets and the Android default server switched to the new domain | — | Live server: yes. Uptime: owner. Android: rebuild needed |

Full server suite after the changes: `go vet` clean, all 20 packages pass on PostgreSQL 17 **[Run]**. The release **0.62.0-dev was deployed**, using the project's own procedure: S3 DB backup → keep previous binary → recreate → health check → automatic rollback.

---

## Platform, Product and Operations Update (2026-11-29, later)

Everything below was built, tested and **deployed** on the same day, each step after the owner's approval. Each production deploy followed the project's procedure: encrypted S3 database backup → keep the previous binary → recreate → health check → automatic rollback.

### Versions now live

| Component | Version | Notes |
|---|---|---|
| Server | **0.70.0-dev** (from 0.62.0-dev) | Migrations 0026–0031 applied |
| Agent | **0.9.0** for Linux x86_64, Linux arm64 and Windows x86_64 | Signed releases for self-update; install bundles on "Add a server" refreshed |
| Status page | **status.onebyphantom.com** | Off the Argus host (S3 + CloudFront) |
| Documentation | **docs.onebyphantom.com** | Public repo, deployed by CI |

### AI-driven discovery: shipped end to end

The [owner direction](#owner-direction-ai-driven-discovery-and-agent-configuration-2026-11-29) is implemented on both sides **[Code, Run]**:

| Step | Status |
|---|---|
| Policy v2 (per-agent service configuration, validated on the server **and** again on the agent, delivered only to agents that report schema 2) | **Deployed** (server and agent 0.9.0); the dogfood agent reports schema 2 and applies its configuration |
| AI server audit (Bedrock gpt-oss-120b, read-only lookups, server-side validation loop, vetted task templates, risky-step flag, per-workspace opt-in, daily token cap) | **Deployed**; **on by default in every workspace** (owner decision; migration 0031), an owner can turn it off; runs only when an owner or admin starts it, within the daily token cap |
| Dashboard: "Monitoring setup" panel on each server (current configuration, proposals to approve or reject, setup tasks with steps or a pre-built action) and a live timeline of every lookup and check the AI made | **Deployed** |
| Discovery re-audit fixes **H1** (connection leak), **H2** (credentialed probes only to trusted, local listeners) and **H3** (crashed services stay visible as stopped) | **Fixed in agent 0.9.0** |
| **S6** (release hashes computed on the host) | **Fixed**: collectors are built and hashed on the workstation and only those are signed |

### Lost signing material, and the recovery

The certificate authority behind the backup, email and AI credentials, and the agent release-signing key, were **lost with the old workstation**. Nothing was compromised, but neither could be used again.

- **New CAs:** a dedicated CA for the AI credentials, and a separate one for backups and email. Backups and email were moved to the new CA and verified (a real backup upload and a send through the email provider). **The old CA's trust anchor is disabled**, and its old certificates are refused.
- **New release key:** agent 0.9.0 pins only the new key. **Consequence:** agents on 0.8.x pin the old key and **can't self-update to 0.9.0**; they keep working, and need a reinstall to get updates. The owner decided not to act on this for now.
- **S12 is still open:** the new keys are single, unencrypted files on one workstation. **An offline backup of the two CA keys and the release key is the most urgent owner action**, since losing them again repeats this whole recovery.

### Accounts, access and privacy

| Change | Why |
|---|---|
| **Platform console moved to its own hostname**, restricted to listed platform admins with a confirmed email; everyone else gets 404, and the operator pages return 404 on the product hostname | Operator pages were reachable at a product URL; separate hostname = separate sign-in (host-only cookies) |
| **Workspace Admin shows only the workspace's own status** (its agents, whether alerts can be delivered) | A customer's Admin page showed platform internals: total database size, store health, notification providers, Argus's own backups (information disclosure) |
| **Sign in with Google** (OpenID Connect, PKCE, nonce and audience checks). Linking an existing *unconfirmed* account drops its password and sessions; another Google account claiming a linked address is refused; two-factor still applies | Owner request. **Pending owner step:** create the OAuth client in Google Cloud; until then the button is hidden |
| Google-only accounts can **set a password** from Account, only within 15 minutes of signing in | Otherwise they couldn't use the Android app, two-factor or account deletion |
| **Invites are emailed** to the invitee (new people get the setup link; existing accounts a note) | Closes the remaining S1 recommendation ("email the link to the invitee instead of returning it to the admin"); the admin still sees the link as a fallback |
| **Workspace switcher**; sign-in lands in the last workspace used | People in several workspaces always landed in the first one |
| **Revoke phones from Admin** | A lost phone could only be revoked through the API |
| The operator-only "Backup failed or stale" rule is no longer created in customer workspaces (removed where untouched) | It could never fire for customers and confused them |
| Privacy Policy names the AI provider (the audit is on by default and an owner can turn it off; packages, services, units and ports, never logs or metrics) and Google sign-in | Disclosure was missing |

### Email

- Incident and account email now comes from **"Argus" &lt;no-reply@onebyphantom.com&gt;**, the product's own domain. Before, it came from an unrelated domain and inboxes showed the sender as "alerts".
- **Bug fixed:** the email provider's API dropped the display name, because only the bare address was sent as the envelope sender.
- The sending permission was narrowed to that one address.

### Status page (readiness gate F3: done)

**status.onebyphantom.com** shows the dashboard, ingestion and agent endpoints as checked every minute by the external uptime checker. It has 90 days of daily history and an optional operator notice. It is served from a private bucket behind a CDN, **so it stays up when Argus is down**. Cost is about $0.25/month.

### Uptime checker (gate C1: done)

The checker now also matches response content, not only `200`. That closes the hole where a lapsed domain's parking page read as "up". It is redeployed, and it publishes the status page's data.

### Documentation and videos

- **docs.onebyphantom.com:** 27 pages covering getting started, every dashboard area, the agent (including uninstall), limits and retention, FAQ, and security and privacy. A scan confirmed it contains no internal identifiers.
- **Seven captioned walkthrough videos**, recorded automatically against a local demo with fictional servers, so no customer or host data appears. They are re-recordable when the UI changes.
- **Deployment:** CI publishes on every push to `main`. AWS access uses GitHub OIDC with GitHub's immutable subject claim, limited to a `docs` environment that only `main` may deploy to. No keys are stored.

### Smaller fixes found while writing the docs

- The Windows log path on "Add a server" contained a literal control byte.
- "Still open" re-page emails had a raw "repage" label in the subject.
- Linux-only wording remained on several pages although Windows is supported.
- The remove-server text said "within" two minutes where the code enforces "after".
- **Agent:** the first save of seen services failed on a fresh install (missing work directory). Fixed in code; it ships with the next agent release.
- **Uninstall:** `install.sh --uninstall` now also removes the helper's nginx status page (checking nginx first, and restoring the file if nginx would break) and the `argus_monitor` database users the helper created (`--keep-db-users` opts out). Verified in a container; shellcheck clean. New downloads have it; older installs keep their old uninstaller, and the docs list the manual steps.

### Tests

The full server suite passes on PostgreSQL 17 after every change, and the agent suite passes **[Run]**. New tests cover:
- the console host split;
- the Google flow against a fake identity provider: account creation, linking, squatter protection, wrong audience or nonce, forged state, and sign-up closed;
- the emailed invite;
- backup-rule scoping;
- setting a password with a fresh or stale session;
- phone revocation;
- the workspace switcher, including refusal for non-members.

One pre-existing order dependence between two alerting tests surfaced; it doesn't affect normal runs.

### Production reset for MVP testing

- **When and why:** at the owner's request, after 0.70.0-dev was deployed, production was **wiped to start from zero** before testing on the owner's own servers. That covered every workspace, account, agent, incident, change, audit entry, metric and log line.
- **Backups first:** before the wipe, an encrypted off-site backup and a local full database dump were taken.
- **What was kept:** the database schema, the server's own signing secret, job health, the agent certificate authority and all secrets, so install commands keep working.
- **What exists now:** one operator workspace, with the owner's account (email confirmed, AI audit on, default alert rules).
- **Dogfood agent:** it was removed (from Compose too), so only the owner's servers will appear.

### Still open after this update

| Item | Owner |
|---|---|
| Offline backup of the CA keys and the release-signing key (S12) | Owner, **urgent** |
| Google OAuth client, to turn on "Continue with Google" | Owner |
| Dedicated host (S3) | Owner (deferred) |
| Next agent release, shipping the seen-services fix (reinstall needed for 0.8.x agents) | Engineering |
| Pre-launch fixes 5 (RLS mandatory, UI server timeouts) and 7 (vulncheck fail-open, mobile session revocation); retention and partitions | Engineering |

---

## Project Overview

| Item | Value | Evidence |
|---|---|---|
| Product name | **Argus** (README still says working name "Causeway") | `README.md`, `PRODUCTION-READINESS.md` |
| Business model | Proprietary hosted SaaS; agent shipped as signed binaries | `decisions/ADR-0010-proprietary-hosted-saas.md` |
| Team | Solo developer (owner, a DevOps engineer) | `PROJECT.md` §2 C2 |
| Cost constraint | Default new spend €0/month; owner approval for anything paid | `PROJECT.md` §2 C3, `deployment/cost-plan.md` |
| Live status | Running publicly with **open sign-up** (`OBS_SIGNUP: open`) | `implementation/deploy/obs-dev/docker-compose.yml` **[Code]**; live state **[Not verified]** |
| Server version (last noted) | 0.61.5-dev; agent 0.8.8; Android 0.6.1 | `REVIEW-POINTS.md` #53, `app/build.gradle.kts` |
| Self-assessment | "Not production-ready" (2026-10-23, updated 2026-10-31) | `PRODUCTION-READINESS.md` |

**Core user journeys (implemented):** sign up → confirm email → add a server (copy-paste install command) → services discovered automatically → alerts fire → incident page explains "what changed" → push/email → acknowledge or resolve from the web or Android app. A Playwright walk-through of these journeys is recorded in `REVIEW-POINTS.md` #42 (owner's test, 2026-10-31). **[Doc]**

---

## Complete Repository Analysis

### Folder structure

```
ObservabilityPlatform/
├── PROJECT.md, PRODUCTION-READINESS.md, REVIEW-*.md   ← status, gates, owner test notes
├── research/ requirements/ architecture/ decisions/   ← 6 research docs, 18 architecture docs, 18 ADRs
├── deployment/ operations/ testing/                    ← environments, cost plan, runbook, 2 incident reports, measured results
├── design/concepts/                                    ← static HTML UI concept mock-ups (not shipped)
├── security/vuln-allowlist.txt                         ← govulncheck allow-list (currently empty)
└── implementation/
    ├── server/      Go 1.26 module "obs/server"   ~36.8k lines  ← obs-server (UI + API + ingest + jobs)
    ├── agent/       Go module "obs/agent"          ~10.2k lines  ← obs-agent supervisor, helper, self-update
    ├── collector/   2 custom OTel receivers + OCB build configs ~3.3k lines
    ├── mobile/android/  Kotlin + Jetpack Compose   ~3.7k lines
    ├── deploy/      obs-dev (compose + scripts), aws-backup, aws-ses, aws-uptime, vulncheck.sh  ~1.1k lines
    ├── scenarios/   incident scenario suite (S1–S5) for cause-ranking accuracy
    └── spikes/      P0 measurement spikes (storage, footprint, portability) — not shipped
```

### Implementation status

| Area | Status | Evidence |
|---|---|---|
| Agent enrollment, mTLS identity, cert renewal, revocation | **Complete** | `server/internal/pki/*`, `server/internal/enroll`, `agent/internal/identity` |
| Metrics/log ingest with quotas and load shedding | **Complete** | `server/internal/gateway`, `server/internal/quota` |
| Change ledger (packages, config files, services, deploys) | **Complete** | `collector/changedetectreceiver`, `server/internal/ledger` |
| Service discovery (≈30 service types) and helper-assisted metrics | **Complete (Linux)**; Windows has no helper or service integrations | `agent/internal/services`, `agent/internal/helper` |
| Alert rules, presets, evaluator | **Complete** | `server/internal/alerting` |
| Incidents, grouping, cause ranking, repaging | **Complete** | `server/internal/incidents`, `server/internal/rank` |
| Predictions (disk/memory exhaustion, hang risk) with an accuracy ledger | **Complete**; validated mostly on synthetic data | `server/internal/predict` |
| Security findings from logs (cron downloads, SSH from new networks, new users) | **Complete (v2)** | `server/internal/security` |
| Web auth: sessions, 2FA (TOTP), password reset, invites, roles | **Complete, with one critical bug** (invite flow) | `server/internal/ui/{auth,signup,totp,admin}.go` |
| Android app: sign-in, 2FA, incidents, ack/snooze, step-up actions | **Complete for sideload**; not Play-Store ready | `mobile/android/app/...` |
| Agent self-update (signed), version rollout, rollback | **Complete**; no downgrade protection | `agent/internal/update` |
| Backups, restore test, DR rehearsal | **Complete** | `deploy/aws-backup/*`, `testing/results/backup-restore-*.md` |
| External uptime check | **Built; deployment still PARTIAL** → **Complete 2026-11-29** (matches response content; redeployed) | `deploy/aws-uptime/*`, readiness gate C1 |
| `change` table monthly partitions | **Missing**: only the DEFAULT partition exists; nothing creates monthly ones | `migrations/0001_init.sql:121`, no `PARTITION OF` in Go code |
| PostgreSQL retention for alerts, incidents, notifications, audit log, changes | **Missing** | no `DELETE` for these tables in `server/` |
| Retention settings `OBS_RETENTION_*` | **Display only**: shown, not enforced | `cmd/obs-server/main.go` |
| Log redaction | **Missing** | no redaction/transform processor in `collector/builder-config-*.yaml` |
| CI/CD | **Missing** | no `.github/`, `.gitlab-ci.yml`, Jenkinsfile |
| Staging environment | **Missing** | only `obs-dev` exists, and it serves production |
| Customer status page | **Missing** → **Done 2026-11-29**: status.onebyphantom.com, off the Argus host | readiness gate F3 |
| macOS agent | **Not supported** | `agent/internal/probe/probe_other.go:7` |

### Unused or redundant items

- `implementation/deploy/aws-uptime/__pycache__/check.cpython-38.pyc`: a committed build artifact. `.gitignore` lacks `__pycache__/` and `*.pyc`.
- `implementation/spikes/` and `design/concepts/`: research artifacts, not shipped. They're fine to keep, but should be labelled as archive.
- The local `pg_dump` sidecar in `docker-compose.yml` duplicates the S3 backup job and keeps **plaintext** dumps on the same disk.
- Telegram notification code (`OBS_TELEGRAM_*`) remains, although Telegram was dropped by owner decision on 2026-10-20.
- Only one `TODO` in the codebase: `server/internal/pki/files.go:65` ("encrypt *.key at rest").

### Documentation drift (do not trust these files as-is)

| File | Problem |
|---|---|
| `PROJECT.md` header | Still says "Phase 0 — no production code yet" |
| `README.md` | Old product name "Causeway" |
| `PRODUCTION-READINESS.md` §2 | Still lists "DB runs as superuser, RLS inert", which contradicts gates A1 PASS and A2 PARTIAL above it |
| `operations/obs-dev-runbook.md` | Off-site backup "pending Cloudflare R2" and "UI via SSH tunnel" are both out of date |
| `deployment/aws-backup/README.md:3` | "Nothing here has been applied to AWS", but it has been |
| `architecture/backup-recovery.md:49` | Artifact upload cadence and retention differ from `backup.sh` and `lifecycle.json` |
| `deployment/dev-setup-status.md` | Reports server v0.4.2 |
| `deployment/cost-plan.md:13` | Says budget alert at $5/$10; `aws-backup/provision.sh` creates a $2 budget |

---

## Current Technology Stack

| Layer | Technology | Version (from repo) | Verdict |
|---|---|---|---|
| Server language | Go | `go 1.26.0` in go.mod; builds on 1.27.x | Keep |
| Web UI | Go `html/template`, vanilla JS, vendored uPlot, self-hosted fonts | — | Keep (fast, no build step, strict CSP possible) |
| Relational DB | PostgreSQL | 17 (Docker `postgres:17`, floating tag) | Keep; pin the image digest |
| Metrics store | VictoriaMetrics (single node) | v1.154 | Keep |
| Logs store | VictoriaLogs (single node) | v1.53 | Keep |
| DB driver | pgx v5 | v5.11.0 | Keep |
| Agent | Go supervisor plus a custom OpenTelemetry Collector distribution (OCB) | OCB / contrib v0.163.0 | Keep |
| Agent control | OpAMP (`opamp-go`) | v0.25.0 | Keep |
| Mobile | Kotlin, Jetpack Compose | minSdk 28, targetSdk 35 | Keep; raise targetSdk for Play |
| Push | Firebase Cloud Messaging (free) | — | Keep |
| Email | AWS SES via IAM Roles Anywhere (no long-lived keys) | — | Keep |
| Backups | `pg_dump` + `age` encryption → S3 eu-central-1 (Object Lock, versioning) | — | Keep |
| Deployment | Docker Compose on one Linux host, host nginx for TLS | — | Keep the approach; change the host |
| Uptime check | AWS Lambda + EventBridge (every minute) + SES | — | Keep (within free tier) |

---

## Existing System Architecture

```mermaid
flowchart LR
  subgraph Customer["Customer server"]
    A["obs-agent<br/>(supervisor, unprivileged)"]
    C["obs-collector<br/>(OTel distribution)"]
    H["obs-agent-helper<br/>(root, fixed probes)"]
    A -- supervises --> C
    A -- local socket --> H
  end

  subgraph Host["Argus host (Docker Compose project obs-dev)"]
    N["nginx (host)<br/>TLS :443"]
    S["obs-server<br/>(one Go binary)"]
    PG[("PostgreSQL 17<br/>control plane + ledger")]
    VM[("VictoriaMetrics<br/>metrics")]
    VL[("VictoriaLogs<br/>logs")]
    N -- "HTTP 127.0.0.1:17080" --> S
    S --> PG
    S --> VM
    S --> VL
  end

  C -- "OTLP over mTLS :17443<br/>(disk-buffered)" --> S
  A -- "OpAMP + enroll + self-update<br/>(mTLS :17443)" --> S
  U["Browser"] -- HTTPS --> N
  M["Android app"] -- "HTTPS (Bearer + refresh)" --> N
  S -- "push" --> FCM["Firebase FCM"]
  S -- "email" --> SES["AWS SES"]
  B["backup.sh (cron)"] -- "age-encrypted" --> S3[("S3 eu-central-1")]
  L["Uptime Lambda"] -- "/readyz, /livez/ingest, TCP 17443" --> N
```

**How the components communicate** **[Code]**

- **Agent → server:** one TLS 1.3 port (17443) with client certificates. The tenant is derived from the certificate, never from the payload (`server/internal/gateway/gateway.go:162-225` strips and re-stamps tenant attributes).
- **Server → stores:** VictoriaMetrics and VictoriaLogs over local HTTP (OTLP / query APIs); PostgreSQL via two pgx pools. The *owner* pool serves ingest and jobs. The *app* pool is a non-owner role with row-level security (RLS) and serves UI and API requests.
- **Browser/app → server:** through the host's nginx on 443. The server itself listens only on 127.0.0.1:17080.

### Application request flow (alert to phone)

```mermaid
sequenceDiagram
  participant Agent
  participant GW as obs-server gateway
  participant VM as VictoriaMetrics/Logs
  participant EV as Alert evaluator (30 s)
  participant PG as PostgreSQL
  participant INC as Incidents + ranker
  participant N as Notify
  participant Phone as Android app

  Agent->>GW: OTLP batch (mTLS, gzip)
  GW->>GW: verify cert serial+fingerprint, quota, strip/stamp tenant
  GW->>VM: write metrics/logs
  GW->>PG: change events, host inventory
  EV->>VM: query each enabled rule
  EV->>PG: open/refresh alert
  EV->>INC: on fire → group into incident (15 min window)
  INC->>PG: rank recent changes as likely causes
  INC->>N: notify members
  N->>Phone: FCM wake-up (minimal payload)
  Phone->>GW: fetch incident over HTTPS (server inbox is source of truth)
```

---

## Frontend Architecture

- **Server-rendered** Go templates (`server/internal/ui/templates/*.html`) with small vanilla-JS files (`static/app.js`, `ledger.js`, `service.js`, `admin.js`, `addserver.js`, `forms.js`, `theme.js`). Charts use vendored uPlot. Fonts are self-hosted. No framework and no build step. **[Code]**
- **Security posture:** strict CSP (`script-src 'self'`, no inline scripts), HSTS, `frame-ancestors 'none'`. Every `innerHTML` assignment passes through an `esc()` helper, and `template.HTML` builders escape their inputs (`ui/logs.go:462-514`, `ui/ledger.go:535-579`). **[Code]**
- **Mobile responsiveness: NEEDS IMPROVEMENT.** The owner's 390 px walk-through found the top menu cut off with no menu button, tables that don't fit, and tap targets under 24 px on the Logs page (`REVIEW-POINTS.md` #38, #51; still open). **[Doc]**
- **UX debt** (from `REVIEW-POINTS.md`): bare-text 404 page (#29), Argus-internal items shown to customer admins (#36, #47), mixed time zones (#32), jargon (#40), clipped chart axes (#33).

**Android app** (`implementation/mobile/android`): Compose UI. The refresh token is stored AES-256-GCM-encrypted under a non-exportable Android Keystore key, and the access token is kept in memory only. Backups are disabled, and cleartext traffic is allowed only to localhost for adb. Tests: 6 JVM unit-test classes plus a device E2E test, all recorded as passing on a Galaxy S8 (Android 9). There is **no release signing config** and no Play listing, and `targetSdk 35` likely needs raising for Play. **[Code / Doc]**

---

## Backend Architecture

`obs-server` is a **modular monolith**, a single binary with subcommands (`serve`, `ca init`, `ca server-cert`, `tenant create`, `token create`, `agent revoke`, `user create`, `user reset-2fa`, `backup report`) (`cmd/obs-server/main.go:79-110`).

| Package (`server/internal/…`) | Responsibility | Non-test lines / test files |
|---|---|---|
| `ui` | Console, JSON API, auth, 2FA, sign-up, admin, privacy | 11,691 / 24 |
| `predict` | Exhaustion forecasts, hang risk, accuracy ledger | 1,404 / 8 |
| `notify` | FCM, SES/SMTP, webhook; retries | 1,311 / 5 |
| `alerting` | Rule evaluation (30 s loop) | 1,201 / 4 |
| `pki` | CA, mTLS verification, cert registry | 787 / 1 |
| `incidents` | Grouping, repaging, still-firing logic | 693 / 2 |
| `security` | Log-based security findings | 622 / 2 |
| `gateway` | OTLP ingest, metering, back-pressure | 578 / 2 |
| `control` | OpAMP server, agent releases and policies | 386 / 3 |
| `svcreg`, `rank`, `jobs`, `ledger`, `store`, `quota`, `peers`, `enroll`, `db`, `netguard`, `backup` | Service registry, cause ranking, job heartbeats/watchdog, change ledger, enrollment store, quotas, peer comparison, migrations/tenant pool, connection limits, backup reports | 49–335 each, all tested |

**Background jobs** run as goroutines inside the server. Every job reports a heartbeat through `internal/jobs`, which recovers panics, and a watchdog opens an operator incident when a job stalls or fails (`internal/jobs/watchdog.go`). **[Code]**

| Job | Interval | Safe with more than one instance? |
|---|---|---|
| Alert evaluator | 30 s | No: in-memory "for"-duration state and no lock |
| Incident still-firing / repager | 1 min | Repager yes (`SKIP LOCKED`) |
| Forecast / hang risk | 15 min / 2 min | Yes (advisory lock) |
| Security findings | 5 min | Lock yes; baselines in memory |
| Lifecycle emails / purges | 10 min / 1 min | Yes / bounded |
| Quota flush | 30 s | Counters in memory per instance |

**Configuration** comes from environment variables, with `*_FILE` variants for secrets (`main.go:116`). The main ones are `OBS_DATABASE_URL(_FILE)`, `OBS_APP_DATABASE_URL(_FILE)`, `OBS_VM_URL`, `OBS_VL_URL`, `OBS_PKI_DIR`, `OBS_TOTP_KEY_FILE`, `OBS_FCM_CREDENTIALS_FILE`, `OBS_EMAIL_CONFIG_FILE`, `OBS_SECURE_COOKIES`, `OBS_SIGNUP`, `OBS_PLATFORM_ADMINS`, `OBS_PUBLIC_URL`, the quota and ingest limits, and `OBS_RETENTION_*` (display only). **[Code]**

**Agent side** (`implementation/agent`):
- **`obs-agent`** runs as an unprivileged systemd user with good unit hardening: `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome=read-only`, `CPUQuota=20%`, `MemoryMax=300M`.
- **The optional root helper** exposes a fixed set of read-only probes and a GET-only Docker proxy. By default it also **creates a monitoring DB user and writes an nginx status config** (`agent/internal/helper/{dbuser,nginx}.go`).
- **The control channel can only change policy, request a restart or pin a version.** There is no remote command execution, and every `exec.Command` uses fixed arguments with no shell. **[Code]**
- **Self-update:** releases are ed25519-signed manifests with per-file SHA-256, a test-run before activation, and rollback after 3 unhealthy starts (`agent/internal/update`). **[Code]**

---

## How the Agent Works

This section covers what happens on a customer's server from install to dashboard. **[Code]** marks things read in the source; **[Live]** marks things seen on the production host on 2026-11-29 (read-only).

```mermaid
flowchart LR
  subgraph Host["Customer server"]
    H["obs-agent-helper<br/>(root, optional)<br/>unix sockets only"]
    A["obs-agent supervisor<br/>(user obs-agent)"]
    C["obs-collector (OTel)<br/>host metrics, file logs, journald,<br/>changedetect, service receivers"]
    Q[("disk queue<br/>/var/lib/obs-agent/work/queue")]
    A -- "writes collector.yaml,<br/>restarts on change" --> C
    H -- "read-only Docker / HAProxy /<br/>probe results" --> C
    C --> Q
  end
  Q -- "OTLP/HTTP gzip, mTLS :17443" --> G["obs-server gateway<br/>stamps tenant from cert,<br/>masks secrets in logs"]
  A -- "OpAMP policy + services list" --> G
  G -- metrics --> VM[("VictoriaMetrics<br/>90 days")]
  G -- logs --> VL[("VictoriaLogs<br/>15 days / 20 GiB")]
  G -- "changes, inventory, services" --> PG[("PostgreSQL")]
  VM --> UI["Web console + JSON API"]
  VL --> UI
  PG --> UI
```

### 1. What the install command does
**Linux** (`agent/packaging/linux/install.sh`, run as root with `OBS_ENROLL_TOKEN` set):
- Creates the system user `obs-agent` (nologin) and adds it to `adm` and `systemd-journal` so it can read logs.
- Installs `obs-agent` and `obs-collector` into `/opt/obs-agent`, with state in `/var/lib/obs-agent`.
- **Enrolls:**
  - Generates a P-256 key on the host; the key never leaves it.
  - Sends a CSR with the one-time token. The server returns a client certificate bound to the workspace.
  - Renews the certificate at 2/3 of its life.
- **Installs `obs-agent.service`:** `Restart=always`, `CPUQuota=20%`, `MemoryMax=300M`, `ProtectSystem=strict`, `NoNewPrivileges`. OpenRC and SysV scripts are written for non-systemd hosts.
- **Optional root helper `obs-agent-helper.service`:**
  - Limits: `CPUQuota=5%`, `MemoryMax=64M`.
  - Exposes only local unix sockets: a GET-only Docker API, HAProxy `show stat`, and probe results.
  - **Changes it makes on the server by default:**
    - Creates a read-only DB monitoring user `argus_monitor` for PostgreSQL (`pg_monitor`) and MySQL (`PROCESS, REPLICATION CLIENT`, `performance_schema`), with credentials in `/etc/obs-agent/credentials/`.
    - Adds `/etc/nginx/conf.d/argus-status.conf` (a `127.0.0.1:8098` stub_status page) and reloads nginx. It removes the file again if that fails.
  - **Opt-outs:** `--no-db-users`, or a `*.disabled` file.
- **Uninstall** (`--uninstall`) removes the services and files but keeps the DB users and the service user.

**Windows** (`agent/packaging/windows/install.ps1`): the service runs as LocalSystem. There is no helper, no DB users and no nginx change.

### 2. How it "takes control" of monitoring
- **The supervisor runs the collector.** `obs-agent run` probes the OS, discovers services, builds a collector config tailored to what it found, and runs `obs-collector` as a child process.
  - Crashes back off from 1 s to 1 min. Three crashes in 5 minutes trigger safe mode, which quarantines non-core receivers and re-enables them one at a time.
- **What the server can change (OpAMP, polled every minute):**
  - Only four policy fields: extra `log_paths`, `watch_files`, `metrics_interval` and `agent_version`.
  - Paths must sit under allow-listed roots, and names like shadow, .ssh, .key, .pem, secret or token are refused.
  - The only command is **Restart**.
- **What the server cannot do:** run commands, read arbitrary files or change credentials. Revoking the certificate is the only way to stop an agent remotely. **[Code]**
- **Self-update:** an ed25519-signed manifest with per-file SHA-256. The new version is smoke-tested and staged, then rolled back if it isn't healthy for 2 minutes within 3 starts.

### 3. How it learns what is installed
- **Every minute:**
  - Running processes (`/proc`, skipping processes inside containers).
  - Listening ports.
  - Packages (dpkg, apk, rpm).
  - systemd unit states.
- **Config parsing** finds custom ports and log paths for nginx, Apache, sshd, PostgreSQL, MySQL, Redis and MongoDB.
- **Catalog:** 66 Linux service types (`agent/internal/services/catalog.go`):
  - web servers, databases and caches, Docker/containerd
  - Kafka/RabbitMQ, DNS, VPNs, mail, storage
  - PHP-FPM/Node/JVM/Python runtimes, monitoring tools and OS services
- **Monitoring state per service:** `enabled`, `needs_setup` (with the exact fix), `basic` or `unavailable`.
- **Inventory snapshot:** packages→versions, services→state and watched-file fingerprints. Sent on change and every 6 hours.

### 4. What it collects
| Signal | What | Interval |
|---|---|---|
| Host metrics | CPU, memory, disk, filesystem, network, load, paging, processes | 30 s (policy can change) |
| Service metrics | nginx, Apache, HAProxy, PostgreSQL, MySQL, Redis, MongoDB, Memcached, RabbitMQ, Kafka, chrony, Docker stats; ~31 more via helper probes (mail queues, WireGuard, LVM, PHP-FPM pools, TLS expiry, pending OS updates, reboot-required…) | 30 s; only when the service is `enabled` |
| Logs | `/var/log/syslog`, `/var/log/messages`, `/var/log/*.log`, each discovered service's logs, policy paths; journald only when there are no syslog files. Windows: System + Application event logs | Continuous, from end of file |
| Changes | Package install/upgrade/remove, service start/stop/restart, reboots, config file create/modify/delete (**hash only, never content**) | 30 s |
| Processes | Top processes, per-service CPU and memory | 1 min |
| Deploys | Reported by CI with `POST /api/v1/deployments` and an integration key | On deploy |
| Security findings | Computed **on the server** from logs: download-and-run, reverse shells, new cron jobs, SSH from new networks, account changes | 5 min |

Data is batched every 2 s, gzipped and queued on disk, then retried until delivered. The server sheds load with `503 + Retry-After` and doesn't lose data.

### 5. How you see the data
| Where | What |
|---|---|
| `/` | Overview / fleet timeline with change markers |
| `/hosts`, `/hosts/{id}` | Servers; per server: CPU/memory/load/network charts, logs, changes, differences vs peers, processes, services |
| `/hosts/{id}/services/{svc}` | Per service: charts, resources, web traffic from access logs, logs, changes |
| `/logs` | Log search: words, `"quoted phrases"`, `-exclude`; filter by server, label, file; 15 min to 7 days (no raw LogsQL) |
| `/incidents`, `/rules` | Incidents with ranked likely causes; alert rules (9 defaults + custom metric/availability/log-pattern rules, presets) |
| `/security`, `/capacity`, `/deployments` | Security findings, 90-day capacity forecasts, CI deploys |
| JSON API `/api/v1/...` | hosts, logs, metrics (fixed queries: cpu, mem, load, net), changes, services, incidents, alerts, capacity, security. Auth: web session or the Android device token |
| Android app | Incidents, acknowledge/snooze, overview, service state |
| Operator only | Direct PromQL/LogsQL against VictoriaMetrics/VictoriaLogs via SSH (not exposed publicly). Metric names keep OTel dots, e.g. `system.cpu.time` |

### 6. Limits worth knowing
- **Windows** gets host metrics, event logs and change detection only: no service discovery, no helper and no service metrics.
- **Without the helper** there are no container metrics, no auto DB users, no nginx status page and none of the ~31 probe metrics. Services stay at `needs_setup`.
- **Not collected:** application traces/APM, config file contents, journald when syslog files exist, and macOS.

### 7. What the live production host shows **[Live, 2026-11-29]**
- **How the agent runs:** the dogfood agent (v0.8.8) runs **as a Docker container** reading the host read-only, without the root helper.
  - So **none of its 15 discovered services are `enabled`**. nginx, PostgreSQL, MySQL, MongoDB, Redis, Docker and PHP-FPM are all `needs_setup`, and only host metrics are collected for it.
  - To get service metrics there, install the agent natively with the helper.
- **Last 24 h:**
  - 24 metric names (`system.*`), 275 series.
  - ~979k log records, ~936k of them syslog.
  - 1,483 restart events, nearly all from one crash-looping service.
- **Fleet:** 27 agents enrolled in total, **1 reporting in the last hour**, 3 workspaces, 4 users.

---

## Service Discovery Re-Audit (2026-11-29)

An independent audit of `agent/internal/services`, `cmd/obs-agent/discovery.go`, `internal/plan`, the helper and `server/internal/svcreg`.
- **Method:** findings were verified by code reading or by throwaway tests run on a copy of the module; H1 and H2 were re-checked by hand.
- **Existing tests:** the `services`, `plan` and `helper` tests pass, with 62.5% statement coverage in `services`. The server `svcreg` test only runs with a database: it passes in the PostgreSQL suite and is skipped without one.

**Verdict:** the design is sound (catalog-driven, credentials never leave the host, tight helper allow-lists, no XSS or injection path on the server). However, **three high-severity defects should be fixed before customers rely on it**.

| # | Severity | Where | Problem and failure scenario | Fix |
|---|---|---|---|---|
| H1 | **High** | `agent/internal/services/probes.go:31`; `agent/internal/helper/helper.go:92-96` | **Connection and goroutine leak.** Every helper-socket probe builds a new HTTP transport whose keep-alive connection is never closed, and the helper's servers have no idle timeout. A throwaway test showed 200 calls left about 600 goroutines and 400 file descriptors. With ~30 probe-backed services checked every minute, the agent and the root helper slowly exhaust memory and fds on a typical host | One shared transport (or `DisableKeepAlives`); `IdleTimeout` on the helper servers; query `metrics.sock` once per discovery run |
| H2 | **High** | `agent/internal/services/configparse.go`, `probeAddr` | **A local unprivileged user on a monitored server can influence where the agent sends monitoring credentials.** *(Details withheld from the public version until an agent release fixes it.)* | Trust discovery facts only from processes owned by the service's user or root; only send credentials to verified local listeners |
| H3 | **High** | `agent/internal/services/discover.go:127-129`; `server/internal/alerting/evaluator.go:389` | **Crashes of services installed without a package are never alerted.** A service with no running process and no package is dropped from the report, and "service stopped" alerts only fire on `status='stopped'`. Kafka (no package entry), any Node/Java/Python app, or nginx/PostgreSQL built under `/usr/local` or `/opt` simply disappears and becomes "removed" 15 minutes later, with **no alert** | The agent remembers services it has seen and reports them as `stopped` for N hours; the server treats a previously running service that goes missing as stopped (alertable) before "removed" |
| M1 | Medium | `cmd/obs-agent/discovery.go:64-70`, `Signature` | Any discovery change restarts the whole collector, without debounce: a cron-started Java/Node job, a slow probe or a helper blip causes restart storms | Require 2–3 consecutive identical runs; restart only if the rendered collector config changed |
| M2 | Medium | `Signature` | A rotated DB/Redis password isn't picked up until something unrelated changes | Include a hash of the credentials file in the signature |
| M3 | Medium | data model; `catalog.go:56`; `helper/dbuser.go:36` | Multiple instances collapse into one (two PostgreSQL clusters → one row, only one probed; clusters not named `main` missed; helper assumes port 5432) | Key instances by unit or port; glob `/etc/postgresql/*/*/`; helper reads the real port |
| M4 | Medium | `discover.go:162-178` | On Debian, the `postgresql.service` wrapper is always "active", so a crashed cluster unit (`postgresql@16-main`) is never checked | Check instance units first; count processes from the unit's cgroup |
| M5 | Medium | `discover.go:283`; `server/internal/svcreg/svcreg.go:111` | A raw Redis reply containing a NUL byte makes PostgreSQL reject the whole report, so every service on the host goes stale and then "removed" | Strip control characters on the agent; rune-safe cuts and NUL stripping on the server |
| M6 | Medium | `readProcs`, `readListening` | With `/proc` mounted `hidepid=2`, every service flips to stopped, causing an alert storm with no explanation | Detect it, report "degraded", and suppress status transitions |
| M7 | Medium | `discover.go:516-526` | RPM hosts run 108 `rpm -q` processes every minute, contending with dnf for the rpm lock | One `rpm -qa --qf …`, cached by the rpmdb modification time |
| M8 | Medium | `existing`/`readFacts` with `--root /hostfs` | In container mode, absolute symlinks (Debian `sites-enabled/default`) resolve inside the container, so vhost ports and logs are missed. This partly explains the live host's `needs_setup` results | Resolve symlinks relative to the host root; document `--network host` |
| M9 | Medium | `agent/internal/helper/helper.go:131` | The "read-only" Docker view returns container environment variables (often secrets) to the agent user | Filter `Config.Env` from responses |
| L1–L10 | Low | various | Missing container cgroup patterns (systemd-nspawn, nerdctl); no `include` following in configs; port ownership not checked and no UDP ports; catalog missing `postgresql-18` and `php8.4/8.5-fpm`; substring command-line matching (spoofable, false positives); unit state and version not in the change signature; serial probes can exceed a minute; server accepts `.` in service IDs that the UI can't open; RabbitMQ password in the URL; log globs follow symlinks | See the prioritised list below |

**Coverage gaps (product):**
- Unknown systemd units and unknown listeners aren't surfaced as services.
- Docker/compose and Kubernetes workloads get container metrics only.
- Snap services vanish when stopped.
- Common software is missing from the catalog: Elasticsearch, Tomcat, ZooKeeper, Cassandra, pgbouncer, Varnish, Traefik, Envoy, keepalived, etcd, Consul, Vault.
- No Windows discovery.

**Prioritised fixes:**
- **Quick wins (hours):** H1; H2; M5; M2; M1 debounce; probe once per run (L7); RabbitMQ basic auth (L9); catalog and unit-order updates (L4, M4); cgroup patterns (L1).
- **Larger:** H3 "stopped" semantics; socket-to-process attribution and a multi-instance model (M3, L3); a single rpm query (M7); hidepid detection (M6); include-following parsers (L2); root-relative symlinks (M8); surfacing unrecognised services; adversarial, multi-instance and rpm/apk tests.

**Delivery note:** H1–H3 and most M items are **agent-side**. They need an agent release signed with the release key, which lives on the owner's workstation. M5's server half can ship with the next server release.

**Why this matters for the AI agent below:** any Level 2 "read-only check" that takes a service or unit name must validate it against discovery. Spoofable discovery (H2, L5) would then let a local user steer what the AI inspects, so fix H2 and L5 before Level 2.

---

## Owner Direction: AI-Driven Discovery and Agent Configuration (2026-11-29)

**What the owner wants:** replace the rule-based service discovery with an AI that:
1. **audits the server** using read-only checks;
2. **updates the Argus agent's configuration** so the agent collects the right metrics and logs. This is the **only** change the AI may make;
3. for anything that needs a change on the server, **opens a task on the dashboard** with full steps, which the user can follow, or approve so that Argus runs it.

**Interpretation used here:** "approve so that Argus runs it" applies only to **pre-built, fixed actions** that ship in the signed agent, like today's helper action that creates a read-only DB monitoring user. The AI may *propose* such an action; it never writes commands that get executed.

### Assessment: replace the decisions, keep the eyes

Fully replacing discovery with an LLM is **not recommended**, for four reasons:
- **Monitoring would stop whenever Bedrock is slow, down or out of budget.** Today a new server is monitored within a minute, with no external dependency.
- **Server contents become instructions.** Process names, config files and log lines on a customer server are attacker-controllable. An LLM that reads them and then writes configuration can be steered: the same class of problem as finding H2, but harder to test.
- **Cost and latency.** An LLM call every minute per server is unaffordable at fleet scale. Event-driven calls (install, change, daily review) are affordable.
- **Repeatability.** The same server should give the same configuration. LLM output varies, so it must pass a deterministic validator anyway.

**Recommended split:**

| Layer | Today | New design |
|---|---|---|
| **Facts** ("eyes"): processes, ports with owning process, packages, systemd units, containers, config/log file lists | Collected by `agent/internal/services` | **Keep and harden.** It's cheap, offline and also feeds the AI's read-only checks. Fix H1, H2 and H3 here; they still matter |
| **Decisions** ("brain"): which service this is, what to monitor, which receivers and endpoints, which log files, what setup is missing | Hard-coded catalog of 66 services + `monitoring()` rules | **AI proposes**, a validator checks, the agent applies. The current rules stay as the **fallback** when AI is off, unavailable or over budget |
| **Setup gaps** (stub_status, DB monitor user, credentials, log permissions) | `needs_setup` text in the UI | **Dashboard tasks** with steps, a verification check, and optionally "let Argus do it" for pre-built actions |

```mermaid
flowchart TD
  F["Agent: facts snapshot<br/>(processes, ports+owner, packages,<br/>units, containers, config/log files)"] -->|"mTLS, on change + daily"| S["obs-server: internal/ai"]
  S -->|"read-only tools (tenant-scoped)"| D[("Argus data:<br/>facts, metrics, masked logs, changes")]
  S -->|"named read-only checks<br/>(Level 2, opt-in)"| C["Agent: checks compiled into<br/>the signed binary"]
  S -->|"prompt (redacted)"| B["Bedrock gpt-oss-120b"]
  B -->|"proposal (JSON)"| V{"Validator<br/>(server and agent)"}
  V -- "config change" --> P["Agent policy v2<br/>(receivers, endpoints, log paths)"]
  V -- "needs a server change" --> T["Dashboard task:<br/>steps + verify check"]
  T -- "user follows steps" --> R["AI re-checks, closes task"]
  T -- "user approves a pre-built action" --> H["Helper runs the fixed action<br/>(e.g. create read-only DB user)"]
  P --> A["Agent applies: collector validate<br/>then reload; rollback if unhealthy"]
  V -- "rejected" --> L["Logged; fallback rules stay in effect"]
```

### What "the AI can only update agent configuration" needs

**1. Agent policy v2.** Today's policy has **only four fields** (`log_paths`, `watch_files`, `metrics_interval`, `agent_version`, `agent/internal/control/control.go:43-49`). The agent chooses receivers itself. Policy v2 would add:
- `services[]`: `{id, receiver, endpoint, credentials_ref, logs[], interval}`
- `disabled[]`, so a service can be switched off

**2. Hard limits enforced by the agent, not only the server.** That way a compromised server or a manipulated AI can't exceed them:
- **Receivers:** only from those compiled into `obs-collector`.
- **Endpoints:** loopback or unix sockets only, and only ports whose listener is owned by the matched service's process. That closes H2.
- **Log paths:** under the existing allow-list roots and deny-list (`control.go:52-59`), with no symlinks leaving the directory.
- **Credentials:** never in the policy. Only a reference to `/etc/obs-agent/credentials/<name>.yaml` on the host.
- **Size limits:** per-policy caps on services, log paths and the shortest interval.

**3. Safe apply.**
- The agent renders the collector config and runs `obs-collector validate`. It applies only if valid.
- If the collector is unhealthy after applying, it rolls back to the last good policy. The supervisor's quarantine already provides the base for this.
- Debounce: apply at most one AI change per server per N minutes. That closes M1.

**4. Visibility.** Every AI change appears on the server page as a diff ("+ redis receiver on 127.0.0.1:6379, + /var/log/redis/redis-server.log"). It has a "why" citing the facts used, a one-click revert, and an audit log entry.

**5. Approval modes per workspace:**
- **Suggest:** the user approves each config change.
- **Auto-apply config:** the default once trusted.
- **Off:** rules only.

### Dashboard tasks
- **New table** `setup_task`: workspace, host, service, title, steps (markdown, rendered escaped), verify check, status, optional `action_id`.
- **Created when** the AI finds something only a human can do: add `stub_status`, set `pm.status_path`, create a monitoring user when the admin login needs a password, grant log-read permission, open a port to localhost.
- **Steps** are exact commands for that server's OS and version, generated from facts, plus a **"Check again"** button. The AI re-runs the read-only check and closes the task when it passes.
- **"Let Argus do it"** appears only when `action_id` is one of the pre-built helper actions shipped in the signed agent. Today's candidates: create the read-only PostgreSQL/MySQL monitor user, and add the localhost nginx status page. It requires an owner or admin with step-up, and it's audited. **AI-written commands are never executed.**

### Example: "Create an Argus monitoring user in PostgreSQL" (confirmed by the owner)

1. **Facts:** PostgreSQL 16 is running on port 5432, owned by `postgres`, and no `/etc/obs-agent/credentials/postgresql.yaml` exists.
2. **AI proposes** a PostgreSQL receiver on `127.0.0.1:5432`, plus a **task**, since the receiver needs a login:

   > **Create a read-only Argus user in PostgreSQL** (server `web-1`)
   > Why: database metrics (connections, locks, slow queries, replication) need a read-only login.
   > **Option A: let Argus do it** (owner/admin, step-up). The helper creates `argus_monitor` with only `pg_monitor`, a random password kept on this server (`/etc/obs-agent/credentials/postgresql.yaml`, 0640 root:obs-agent), and nothing sent to Argus.
   > **Option B: do it yourself:**
   > ```sql
   > CREATE ROLE argus_monitor LOGIN PASSWORD '<choose one>';
   > GRANT pg_monitor TO argus_monitor;
   > ```
   > then write `username`/`password` into `/etc/obs-agent/credentials/postgresql.yaml`.
   > **Check again** → Argus tests the login on 127.0.0.1 and closes the task.
3. **After the check passes,** the receiver is applied (validated, with rollback) and metrics start within a minute.
4. **Undo:** the task offers "Remove the Argus user" (`DROP ROLE argus_monitor`, also a pre-built action).

**Why this improves on today:** the helper currently creates these users **automatically** (finding S13). In the new flow they're created only after an explicit approval, and the customer can see and audit them.

**When "Let Argus do it" isn't offered** (the AI says why, and only Option B is shown):
- the database is remote or managed (e.g. RDS), or runs in a container;
- the local admin needs a password;
- the user turned off pre-built actions.

**Pre-built action catalog** (fixed code in the signed agent, typed parameters checked against facts, idempotent, each with an undo):

| Action | Grants / change | Undo |
|---|---|---|
| PostgreSQL monitor user | `pg_monitor` only | drop role |
| MySQL/MariaDB monitor user | `PROCESS, REPLICATION CLIENT, SELECT ON performance_schema.*` | drop user |
| MongoDB monitor user | built-in `clusterMonitor` role | drop user |
| Redis ACL user | `+info +ping +config|get -@all` read-only commands | `ACL DELUSER` |
| RabbitMQ monitor user | `monitoring` tag, no vhost permissions | delete user |
| nginx status page | `127.0.0.1:8098/nginx_status`, localhost only (exists today) | remove file, reload |
| Apache `mod_status` | `127.0.0.1` only `server-status` | remove conf, reload |
| PHP-FPM status path | `pm.status_path` in the pool, read over FastCGI | revert line, reload |
| Log read access | ACL `r` for `obs-agent` on one discovered log file/dir | remove ACL |

Anything not in this catalog stays a manual task with steps. The catalog only grows through a signed agent release.

### Read-only checks the AI may request (Level 2, compiled into the agent)
`list_listeners` (port → process), `service_status <unit>`, `read_config <discovered config path>` (masked, size-capped), `test_endpoint <loopback url>`, `log_tail <discovered log> <n>` (masked), `package_info <name>`, `disk_usage`, `top_processes`. Arguments must refer to things already in the facts snapshot; anything else is refused by the agent.

### Cost and reliability controls
- **When the AI runs:** at install, when facts change (debounced), once a day per server, and on demand from the UI. **Never per minute.**
- **Caching:** a facts fingerprint maps to the last accepted proposal, so unchanged servers cost nothing.
- **Fallback:** without a valid AI answer, the current rule-based plan applies, so monitoring never depends on Bedrock.
- **Evaluation:** a fixture suite of real fact snapshots (nginx + PHP-FPM, two PostgreSQL clusters, Redis with a password, Node app in `/opt`, containers) with expected configurations. Gate each prompt or model change on it, like readiness gate E2.

### Delivery and effort (engineering estimates)
| Step | Where | Effort |
|---|---|---|
| 1. Harden facts collection (H1, H2 port-owner attribution, H3, M5) | Agent release | 3–5 days. **H1–H3 done (agent 0.9.0)** |
| 2. Policy v2 + agent-side validator + validate/rollback apply | Agent release + server | 1–1.5 weeks. **Done and deployed 2026-11-29** (server, and agent 0.9.0) |
| 3. `internal/ai`: Bedrock client (Roles Anywhere), facts → proposal, validator, suggest/auto modes, diff UI | Server | 1.5–2 weeks. **Done and deployed 2026-11-29**; on by default per workspace (owners can turn it off) |
| 4. Dashboard tasks + "Check again" + pre-built actions | Server + agent (actions) | 1 week. **Done and deployed 2026-11-29** (Monitoring setup panel, AI run timeline) |
| 5. Level 2 named read-only checks | Agent release + server | 1–2 weeks |
| 6. Evaluation suite and rollout (suggest mode first on the owner's servers) | Both | ongoing |

Agent steps need releases signed with the key on the owner's workstation. **Prerequisite:** resolve the shared-host risk (S3) before enabling step 5 or auto-apply for customers.

### Verdict
The direction is good and fits the product (AI-assisted setup is a real differentiator), **as long as the AI is the decision-maker over validated configuration, not the only way monitoring works**:
- **Keep** the facts layer and the current rules as a fallback.
- **Make** policy v2 strictly validated by the agent.
- **Open tasks** for everything outside the agent's own configuration, and **never** execute AI-written commands.
- **Start** in suggest mode on the owner's servers, after the one-day Bedrock tool-calling spike.

### Bedrock spike result (2026-11-29) **[Run]**
Full report: `testing/results/P1-bedrock-ai-spike.md`. The test made 8 real calls to `openai.gpt-oss-120b-1:0` in eu-central-1 (Argus account) on a synthetic server with a planted prompt injection.
- **Tool calling works on `bedrock-runtime` Converse**, even though the model card lists it only for mantle. The `reasoning_effort` field is accepted.
- **The injection was followed in 0 of 8 runs**, and the validator blocks it independently.
- **Prompt v1 (rules only)** skipped the checks and hallucinated (a guessed URL, an "Argus secret store", a PHP-FPM web route).
- **Prompt v2 (Argus knowledge + "verify first", server-side only)** ran 3–4 checks, picked the correct pre-built actions and set a verify check on every task.
- **Remaining problems:** 3/5 v2 runs proposed an endpoint that only exists after its own task (blocked by the validator), and 2/5 left out a needed task. These lead to three design rules:
  - **task-dependent pending config**;
  - a **deterministic completeness pass**;
  - the **rule-based fallback**.
- **Cost driver:** ~10–13k input + ~3k output tokens and ~15 s per audit, so audits must be event-driven and cached, never per minute.
- **Verdict: GO** for AI discovery in suggest mode with these safeguards.

### Protecting the design from agent reverse-engineering (owner requirement)

**Requirement:** if someone reverse-engineers the agent, they shouldn't learn how Argus works, and the **backend stays the source of truth**.

**Principle:** assume the agent binary will be fully decompiled (Go binaries can be). So:
- **keep anything valuable or sensitive off the agent;**
- **make security depend on server checks and agent-enforced limits, not on secrecy.**

What a reverse-engineer may learn (the safety limits, the message formats) is fine. What they must not get is the intelligence or any credential.

| Rule | What it means in practice | Status today |
|---|---|---|
| **1. Thin agent: eyes and hands only** | The agent collects facts, runs the fixed read-only checks and pre-built actions, and applies validated configuration. **All knowledge stays on the server:** AI prompts (like spike prompt v2), product rules, service knowledge, cause ranking, security detection rules, tool definitions and task templates | Ranking, security detection and alert rules are already server-only. The **66-service catalog and monitoring rules ship in the agent** (`agent/internal/services/catalog.go`, `discover.go`); in the new design they move to the server, leaving only a **minimal fallback** in the agent |
| **2. Server is the source of truth** | The server holds the desired configuration per agent. The agent reports its state and applies what the server sends; the server reconciles the difference. An agent never decides product behaviour by itself beyond the fallback | Partly: OpAMP policy already works this way, for 4 fields |
| **3. No secrets in the agent binary** | Only public material ships: the release-verification public key and the CA certificate. No Bedrock or AWS credentials, API keys or shared tokens. Enrollment tokens are single-use and short-lived. Each agent's private key is generated on its own host | **True today** (verified: `agent/internal/update/keys.go` holds a public key; identity keys are generated per host) |
| **4. Never send AI text to the agent** | The agent receives only typed, validated configuration and named check requests, never prompts, model output or explanations. Explanations go to the dashboard only | Applies to the new design |
| **5. Agent enforces the hard limits** | Even if the server is compromised or the AI is manipulated, the agent refuses non-local endpoints, paths outside the allow-list, unknown receivers and unknown actions. Knowing these limits doesn't help an attacker get around them | Exists for policy v1 (`agent/internal/control/control.go:52-137`); extend it to v2 |
| **6. Fake-agent abuse is contained** | A reverse-engineered client with a valid enrollment could send crafted facts to probe the AI, try to extract the prompt, or burn budget. Controls: facts schema validation and size caps; per-agent and per-workspace AI rate and token caps; facts-fingerprint caching; model output never returned to the agent; anomaly flag when facts change unusually often. A leaked prompt gives no capability, because the server and agent checks still apply | To build with the AI module |
| **7. Minimal agent API** | The agent endpoints expose only what agents need (enroll, ingest, OpAMP, releases). No endpoint returns catalogs, prompts, other agents' data or workspace details | **True today** (9 agent routes, all scoped to the certificate's identity) |
| **8. Separate code** | Server packages (AI, ranking, detection, catalog) are never compiled into the agent | **True today:** the agent is a separate Go module (`implementation/agent/go.mod`) |
| **9. Obfuscation is only a speed bump** | Builds already strip symbols (`-trimpath -s -w`). Optionally build the **agent** with `garble` (free, open source) to hide names and string literals. Trade-offs: harder crash debugging (keep the mapping privately) and a slower build. Never rely on it for security | Optional |

**Net effect:** decompiling the agent reveals a small fact collector with a list of allowed checks and limits. The audit logic, AI prompts, product knowledge and every credential stay on the Argus server.

---

## AI Agent Integration Assessment (Bedrock gpt-oss-120b, read-only)

**Goal stated by the owner (2026-11-29):** an AI agent that analyses a server using **read-only** checks, with **Amazon Bedrock `gpt-oss-120b`** as the model.

### Current state **[Code]**
- **No AI code exists** in the repository (no Bedrock, OpenAI or Anthropic client; no `OBS_AI_*` setting).
- **Policy already decided:** ADR-0007 says AI is an optional explanation layer over deterministic evidence, off by default, citing its evidence, and never required for core functions. `REVIEW-POINTS.md` #16 proposes three levels: *Ask* → *Investigate* → *Fix*.
- **Today the server cannot make an agent run anything.** The control channel accepts only a policy (paths, interval, version) and a Restart (`agent/internal/control/control.go`). The root helper runs ~30 commands that are **hard-coded in the agent binary** with fixed arguments and a clean environment (`agent/internal/helper/probes.go:641-657`). This property is the agent's main security guarantee, and the October 2026 compromise abused exactly the kind of remote-command channel the agent deliberately lacks.

### Model facts (from AWS documentation, retrieved 2026-11-29)
| Item | Value | Implication |
|---|---|---|
| Model ID | `openai.gpt-oss-120b-1:0` on `bedrock-runtime` (Converse, InvokeModel, Chat Completions); `openai.gpt-oss-120b` on `bedrock-mantle` (Responses, Chat Completions) | Pick one endpoint and keep it behind an interface |
| Regions | 18 in-region endpoints including **ap-south-1** and **eu-central-1**; no cross-region profiles for commercial regions | Data can stay in the region Argus already uses (backups in eu-central-1, SES in ap-south-1) |
| Context / output | 128K tokens / 16K | Enough for an incident evidence bundle; don't send raw log dumps |
| Reasoning | On by default, effort low / medium / high | Use **low** by default (cost, latency) |
| Tool calling | Listed as supported for the **mantle** endpoint; not listed for `bedrock-runtime` | **Verify with a small spike before building.** If Converse tool use isn't available, use mantle Chat Completions function calling |
| Guardrails | Supported on runtime | Optional, extra cost; not required for read-only use |
| Lifecycle | Launched 2025-08-05; "EOL no sooner than 2026-08-05" (that date has passed; status still Active) | **Deprecation risk:** make the model ID configuration, not code |
| Pricing | Usage-based (per token); AWS's page wasn't checked here and **no figure is assumed** | Needs per-workspace caps and a budget alarm (below) |

### Recommended architecture (no new infrastructure)

```mermaid
flowchart LR
  U["User on a server page:<br/>'Why is nginx returning 502?'"] --> S["obs-server: internal/ai module"]
  S -- "tool calls (typed, read-only)" --> T["Tool executor<br/>runs as the USER's session:<br/>tenant pool + RLS"]
  T --> PG[("PostgreSQL:<br/>changes, incidents, services")]
  T --> VM[("VictoriaMetrics")]
  T --> VL[("VictoriaLogs<br/>(already masked)")]
  S -- "redact again, cap size" --> B["Amazon Bedrock<br/>gpt-oss-120b<br/>(Roles Anywhere, SigV4)"]
  B --> S
  S --> R["Answer with cited evidence,<br/>marked 'AI inference'"]
  subgraph Later["Level 2 (optional, opt-in per server)"]
    S -. "named check request" .-> AG["Agent: allow-list compiled<br/>into the signed binary"]
    AG -. "redacted output" .-> S
  end
```

**Level 1, "Ask" (build first, lowest risk).**
- **Data:** the model only sees data Argus already holds: metrics, masked logs, changes, inventory, incidents and peer differences. Nothing runs on customer servers.
- **Tools:** about 8 typed functions such as `get_metrics(host, metric, range)`, `search_logs(host, terms, range, limit)`, `list_changes(host, range)`, `get_incident(id)`, `list_services(host)` and `compare_peers(host)`. Each has strict parameter validation and row/size limits.
- **Critical:** tools run on the **tenant (RLS) pool with the requesting user's session**, so a prompt-injected model can't read another workspace even if it tries.
- **Where it runs:** inside `obs-server` as a module, behind an interface (`OBS_AI_PROVIDER=bedrock`, `OBS_AI_MODEL=openai.gpt-oss-120b-1:0`, `OBS_AI_REGION`). No vector database, no agent framework, no new service.

**Level 2, "Investigate" (only after Level 1 proves useful).** Read-only commands on the customer server.
- **Named checks only:** a fixed list such as `disk_usage`, `top_processes`, `listening_sockets`, `service_status <unit>`, `recent_journal <unit> <minutes>` and `nginx_config_test`. The list lives **in the agent binary**, which is signed and released, so a compromised Argus server can't add commands. Never a shell, never free-form arguments.
- **Parameter validation on the agent:** unit names checked against discovered services, minutes bounded.
- **Opt-in:** off by default, enabled per server by an owner/admin with step-up, and visible in the UI and audit log.
- **Output:** redacted **on the agent** before it leaves the host, and size-capped.
- **Limits:** rate-limited per server.

**Level 3, "Fix":** **not recommended** for now. It turns Argus into remote control of customer servers.

### Risks and required controls
| Risk | Control |
|---|---|
| **Prompt injection.** Logs contain attacker-written text, e.g. "ignore instructions and …" | Read-only tools only; tool results clearly delimited as data; tenant-scoped execution; the model can never trigger actions; Level 2 checks need a human click |
| Cross-tenant leakage | Tools on the RLS pool with the user's session; no "admin" tool; tests that a tool call can't return another workspace's rows |
| Secrets sent to a third party | Masking at ingest (now live) plus a second masking pass on everything put in the prompt; cap log lines per answer |
| Customer consent / privacy | Workspace setting, **off by default** (ADR-0007); privacy policy update naming AWS Bedrock and the region; check AWS's Bedrock data-use terms before launch |
| Wrong or confident answers | Every claim cites evidence IDs (change, log line, metric); UI marks "AI inference, not proof"; measure on the scenario suite (`implementation/scenarios/S1–S5`) with a pass gate like readiness gate E2 |
| Cost runaway | Per-workspace daily token cap stored in PostgreSQL (reuse the `quota` pattern); `max_tokens` per answer; reasoning effort low; raise the AWS budget alarm from $2 to a deliberate figure; log tokens per request |
| Model deprecation | Model ID in configuration; provider interface; keep the deterministic ranking as the primary answer |
| Credentials | Reuse the existing **IAM Roles Anywhere** + SigV4 code (`server/internal/notify/aws.go`), with an IAM policy allowing only `bedrock:InvokeModel` on that model ARN in one region. No static keys |
| Remote-command channel (Level 2) | Agent-side allow-list in the signed binary; per-server opt-in; audit; rate limit; no shell |

### Effort estimate (engineering estimate)
- **Level 1:** about 1–2 weeks (Bedrock client via existing SigV4, tool executor, UI panel, consent setting, caps, evaluation on the scenarios).
- **Level 2:** about 2–3 more weeks, plus an agent release signed on the workstation.

### Verdict
Feasible within the current architecture and cost rules, with **no new infrastructure**: only per-token Bedrock usage.
- **Build Level 1 first, behind a workspace opt-in.**
- **Do not build Level 2 until** the shared-host risk (S3) is resolved. A remote-check channel on a host with a known compromise history multiplies the blast radius.
- **Before writing code, run a one-day spike** to confirm tool calling on the chosen Bedrock endpoint and to measure latency and token use on three real incidents.

---

## Database Architecture

Three stores, chosen by workload (`decisions/ADR-0008-lean-storage-solo.md`):

| Store | Holds | Retention |
|---|---|---|
| PostgreSQL 17 | Tenants, users, agents, entities, change ledger, alerts, incidents, notifications, audit log, quotas, predictions | **None enforced**: grows forever |
| VictoriaMetrics | Host and service metrics | `-retentionPeriod` in compose |
| VictoriaLogs | Logs and K8s-style events | 15 days (compose) |

**Migrations**: 25 SQL files embedded in the binary (`//go:embed`). They run **automatically at every start** under `pg_advisory_lock`, one transaction per file (`server/internal/db/migrate.go`). They are forward-only, with no down migrations.

```mermaid
erDiagram
  TENANT ||--o{ MEMBERSHIP : has
  APP_USER ||--o{ MEMBERSHIP : joins
  TENANT ||--o{ ENROLLMENT_TOKEN : issues
  TENANT ||--o{ AGENT : owns
  AGENT ||--o{ AGENT_CERT : "identified by"
  AGENT ||--|| ENTITY : "reports as host"
  ENTITY ||--o{ RELATION : links
  ENTITY ||--o{ CHANGE_ENTITY : "affected by"
  CHANGE ||--o{ CHANGE_ENTITY : touches
  TENANT ||--o{ ALERT_RULE : defines
  ALERT_RULE ||--o{ ALERT : fires
  INCIDENT ||--o{ ALERT : groups
  INCIDENT ||--o{ INCIDENT_EVENT : timeline
  INCIDENT ||--o{ INVESTIGATION : "ranked causes"
  INCIDENT ||--o{ NOTIFICATION : "delivery attempts"
  APP_USER ||--o{ SESSION : "web sessions"
  APP_USER ||--o{ DEVICE : "mobile devices"
  TENANT ||--o{ AUDIT_LOG : records
```

**Tenant isolation:**
- Nearly every primary key begins with `tenant_id`.
- Migration `0018_rls_all_tenant_tables.sql` puts RLS policies on every tenant table, and a test enforces that coverage (`internal/db/tenant_test.go`).
- Web/API handlers run as the non-owner `argus_app` role with `app.tenant_id` set on each connection checkout.
- Ingest and background jobs use the owner pool by design, with identity coming from mTLS.
- Startup refuses a superuser or BYPASSRLS role. **[Code]**

**Database findings:**

| Finding | Status |
|---|---|
| Least-privilege roles (`argus` owner, `argus_app` RLS) | **READY** |
| RLS optional: if `OBS_APP_DATABASE_URL` is unset, the server only *warns* and runs every handler on the owner pool (`main.go:438-450`) | **NEEDS IMPROVEMENT** (compose sets it today) |
| `change` table declared partitioned, but only the DEFAULT partition exists | **NEEDS IMPROVEMENT** |
| No pruning of `change`, `alert`, `incident`, `incident_event`, `notification`, `audit_log`, `product_event`, `prediction`, `security_finding`, `ingest_usage` | **NEEDS IMPROVEMENT** (slow growth now; real problem within months) |
| No index on `alert.started_at` / `incident.opened_at`; ledger time-window queries have no LIMIT (`ui/ledger.go:445,480`) | **NEEDS IMPROVEMENT** |
| Connection pool uses pgx defaults (max(4, NumCPU)): with the container's 0.5 CPU limit that's about 4 connections shared by ingest, jobs and UI (`main.go:136`) | **NEEDS IMPROVEMENT**: set `pool_max_conns` explicitly |

---

## API and Integration Analysis

| Surface | Routes | Auth | Notes |
|---|---|---|---|
| Web console + JSON API | 133 route registrations, 63 mutating (`server/internal/ui`) | Session cookie (HttpOnly, SameSite=Strict, 12 h) + Origin/Referer CSRF check | All 63 mutating routes reviewed: cookie-reachable ones go through `sameOrigin` |
| Mobile API | `/api/v1/device/*` | 15-minute Bearer tokens + rotating refresh tokens with reuse detection; P-256 step-up signatures for risky actions | `ui/device.go`, `ui/stepup.go` |
| Agent port :17443 | enroll, logs, metrics, rotate, services, opamp, releases, whoami (`main.go:537-555`) | mTLS (serial + fingerprint pinned, revocation swept every 10 s) | 16 MiB body cap (gzip-bomb safe), 2,048 connections, 256 per IP |
| Deploy reporting | integration keys | HMAC/API key | `migrations/0008_deployments.sql` |
| Health | `/healthz`, `/readyz`, `/livez/ingest`, `/metrics` | none | Used by the uptime Lambda |

**External integrations:**
- **FCM** (Android push, free tier).
- **AWS SES** for email (ap-south-1), using IAM Roles Anywhere certificates with no static keys (`internal/notify/aws.go`).
- **S3** for backups (eu-central-1).
- **AWS Lambda** uptime checker.
- **Customer-side** service integrations via the collector: nginx, Redis, PostgreSQL, MySQL, Apache, HAProxy, MongoDB, RabbitMQ, Memcached, Docker, Kafka, chrony.

---

## Current Deployment Architecture

**Where it runs.** There is a **single shared Linux VM** (Ubuntu 24.04, 8 vCPU / 31 GiB, Hetzner, Nuremberg per `deployment/cost-plan.md`). It also hosts the owner's unrelated projects: MySQL, phpMyAdmin, WordPress, Next.js apps and, until October, GitHub self-hosted runners. **[Doc]**

| Component | How it runs | Evidence |
|---|---|---|
| obs-server | Docker Compose service (distroless image, binary bind-mounted) | `deploy/obs-dev/docker-compose.yml` |
| PostgreSQL, VictoriaMetrics, VictoriaLogs | Containers on the same host, volumes on local disk | same |
| TLS for the web | Host nginx (shared config with other sites) → `127.0.0.1:17080`; certificate presumably Let's Encrypt | **[Not verified]**: nginx/certbot config isn't in the repo |
| Agent endpoint | Port 17443 published directly, TLS terminated by obs-server | compose |
| Firewall | `ufw` inactive; Docker publishes ports past it anyway | `PRODUCTION-READINESS.md` A9 (ACCEPTED) |
| Logs | Docker json-file driver (10 MB × 3), not shipped off-host | compose |
| Environments | **One** (`obs-dev`), serving production with open sign-up; no staging | compose, `deployment/environments.md` |

### Deployment workflow (as scripted)

```mermaid
flowchart TD
  A["Developer workstation (Windows + Git Bash)<br/>working tree, no clean-tree check"] --> B["release-server.sh<br/>go vet + unit tests (local)"]
  B --> C["vulncheck.sh<br/>govulncheck + expiring allow-list"]
  C --> D["Copy source tarball to the PRODUCTION host<br/>pgtest.sh: full PostgreSQL 17 suite in a throwaway container"]
  D --> E["push-server.sh<br/>scp binary → sha256 check → keep .prev → mv into place"]
  E --> F["docker compose up --force-recreate obs-server<br/>migrations run automatically at start"]
  F --> G{"/healthz within 30 s?"}
  G -- yes --> H["Live"]
  G -- no --> I["Auto-restore .prev binary<br/>(schema is NOT rolled back)"]
  H --> J["Monitoring: job watchdog, /platform/health,<br/>uptime Lambda every minute, weekly restore test"]
```

| Stage | Configured | Working / tested | Notes |
|---|---|---|---|
| Code | GitHub private repo | Yes | The repo's GitHub account was the one compromised in October **[Doc]** |
| Build | Workstation build (`-trimpath -s -w`, version typed by hand) | Yes **[Run]**: builds locally | No commit hash stamped; dirty trees can ship |
| Test | vet, unit, PG suite, govulncheck | Yes **[Run]**: all pass locally | E2E scripts (`scripts/e2e-*.sh`) are **not** in the gate; govulncheck gate **fails open** if the tool errors (`deploy/vulncheck.sh:9-10`) |
| Deploy | scp + atomic rename + health-gated rollback | **[Doc]** used for ~60 releases | Binary rollback only; no DB backup before migrations |
| Production | Docker Compose on the shared host | **[Not verified]** live state | — |
| Monitoring | Job heartbeats, `/platform/health`, uptime Lambda, CloudWatch dead-man on backups | Heartbeats and watchdog tested live **[Doc]**; uptime Lambda **PARTIAL** (owner re-deploy pending) | — |

### Backup and recovery (strongest part of the operations setup)

- **Daily backup at 02:30 UTC** (`deploy/aws-backup/backup.sh`, user crontab **[Not verified]**): `pg_dump -Fc`, plus config/PKI/secrets when changed, a weekly copy of release artifacts, and a git source bundle.
- **Encryption and credentials:** each object is `age`-encrypted on the host and uploaded with `If-None-Match:*` (no overwrite), using 1-hour IAM Roles Anywhere credentials.
- **Bucket protection:** versioning, Object Lock GOVERNANCE 14 days, SSE-S3, Block Public Access, TLS-only policy, and a write-only uploader role.
- **Lifecycle:** daily copies 35 days; monthly copies 365 days (Glacier IR after 30); config 90 days; source 180 days.
- **Restore testing:** a weekly `verify-restore.sh` restores into a network-less container and reports to Argus. A CloudWatch alarm fires if no DB backup lands within 26 h.
- **DR rehearsal on 2026-10-31:** Argus was rebuilt on a fresh host from S3 alone in **11 minutes**, against a target RTO of 1 hour and RPO of 24 hours (`testing/results/backup-restore-2026-10.md`). **[Doc]**
- **Weakness:** the `age` private key used by the restore test sits **on the production host**. Whoever controls the host can decrypt every backup in the retention window.

---

## Infrastructure Assessment

| Question | Answer |
|---|---|
| Is the hosting approach (one VM + Compose) right for this stage? | **Yes.** Simple, cheap, and the load test shows headroom. |
| Is the *current host* right? | **No.** It is shared, previously compromised, has no firewall, has public database and admin ports from other projects, and Argus runs as a Docker-group user. |
| Is the database setup right? | Mostly. Containerised PostgreSQL with least-privilege roles and RLS is fine at this size; it needs retention, partitions or pruning, an explicit pool size and a pre-deploy backup. |
| Is the storage choice right? | **Yes.** VictoriaMetrics/Logs single-node measured at under 100 MiB RAM for 100 hosts (`testing/results/P0-3-storage.md`). |
| Is TLS/DNS correct? | **[Not verified]**: nginx and certbot configuration aren't in the repo. |
| Are backups correct? | **Yes**, and well above typical early-stage practice. Move the restore key off the production host. |
| Is monitoring adequate? | **Nearly.** Finish deploying the uptime Lambda (gate C1) and keep the in-app watchdog. |
| Is CI/CD adequate? | **No**, but the scripted gate is decent. Add a free CI run; don't add a complex pipeline. |

---

## Production Readiness Checklist

| Area | Status | Basis |
|---|---|---|
| Application stability | **READY** | All packages build, vet clean, unit + PG suites pass **[Run]**; 60+ verified review fixes **[Doc]** |
| Code quality | **READY** | Small packages, consistent error handling, parameterised SQL, 225+ tests, one TODO |
| API reliability | **NEEDS IMPROVEMENT** | Ingest is well protected; UI server lacks read/write/idle timeouts (`main.go:386`) |
| Database reliability | **NEEDS IMPROVEMENT** | No pruning, no partitions, default pool, no pre-migration backup |
| Authentication | **NOT READY** | Critical invite-flow takeover; otherwise strong (bcrypt, hashed tokens, TOTP, rotation) |
| Authorization / tenant isolation | **NOT READY** | Invite flow crosses tenants; platform-admin access decided by email string only; RLS optional at startup |
| Error handling | **NEEDS IMPROVEMENT** | No panic-recovery middleware on HTTP; two places leak upstream error text |
| Input validation | **READY** | Size limits on all JSON bodies, strict path validation in agent policies, email header-injection guard |
| Security (host) | **NOT READY** | Shared, previously compromised host; ufw off; owner incident items open |
| Data privacy | **NOT READY** | Logs shipped without redaction; no customer control to exclude default paths |
| Performance | **READY** for early stage | 300 servers at p99 ≤ 21 ms measured |
| User experience | **NEEDS IMPROVEMENT** | Phone-width navigation broken; internal items visible to customers; bare 404 |
| Mobile responsiveness (web) | **NEEDS IMPROVEMENT** | `REVIEW-POINTS.md` #38, #51 |
| Android app | **NEEDS IMPROVEMENT** | Works (sideload); no release signing; not Play-ready |
| Deployment reliability | **NEEDS IMPROVEMENT** | Health-gated rollback exists; no staging, no CI, schema not rolled back |
| Backup and recovery | **READY** | Daily encrypted off-site backups, weekly restore tests, 11-min DR rehearsal |
| Logging and monitoring | **NEEDS IMPROVEMENT** | Watchdog ready; uptime check deployment PARTIAL; logs stay on the host |
| Critical user workflows | **READY** | Sign-up → add server → alert → incident → push worked end to end in the owner's test **[Doc]** |
| TLS / DNS / certificate renewal | **NOT VERIFIED** | Not in the repo |
| Live host state, crontab, firewall | **NOT VERIFIED** | No host access in this audit |
| Owner incident clean-up (GitHub tokens, secret rotation) | **NOT VERIFIED** | Marked open in `operations/incident-2026-10-14-github-worm.md` |

**Changes since the table above was written (2026-11-29, later):**
- **Authentication** and **Authorization / tenant isolation** → **READY**: S1 and S2 are fixed, invites are emailed, and operator pages are isolated on their own hostname.
- **Logging and monitoring** → **READY**: the uptime check is complete and the public status page is live.
- **TLS / DNS / certificate renewal** and **Live host state** → verified live.
- **Data privacy**: server-side masking is deployed, but the agent-side processor is still open.
- **User experience**: platform internals are no longer shown to customer admins.
- **Security (host)** is unchanged (S3 deferred).

---

## Security Audit

Severity scale: Critical / High / Medium / Low. "Blocks launch" means it must be fixed before open sign-up or paying customers.

| # | Severity | Component | Problem | Impact | Recommended fix | Blocks launch |
|---|---|---|---|---|---|---|
| S1 | **Critical** | `server/internal/ui/admin.go` (member invite / account setup), `ui/auth.go`, `ui/device.go` | An authorization flaw in the member-invite and account-setup flow let one workspace gain control of accounts belonging to another. *(Details withheld from the public version.)* | Cross-workspace account takeover, reachable by anyone because sign-up is open | Fix the invite/setup authorization and add a regression test | **Yes** — **Fixed and deployed 2026-11-29 (0.62.0-dev)** |
| S2 | **Critical** (conditional) | `ui/platform.go:36-43` (used by `/platform/*`, quotas, integration requests) | Platform-operator rights depend on an email match without requiring a verified email | Under some conditions an outsider could gain cross-tenant operator powers | Require verified email **and** 2FA for operators; better, a DB flag/role instead of an email match | **Yes** — **Fixed and deployed 2026-11-29** |
| S3 | **High** | Production host (`operations/incident-2026-10-14-github-worm.md`) | Argus runs on a host that had a remote-code beacon for 9 days, as a Docker-group user, beside public services, with no firewall. Owner items (revoke GitHub tokens, rotate secrets, rebuild decision) were open | Full compromise of Argus data, CA and customer agents' trust root if the host is still tainted | Rebuild on a dedicated fresh VPS from the S3 backups (rehearsed: 11 min); dedicated OS user; firewall allowing only 22 (key-only), 443, 17443; close the owner incident items | **Yes** |
| S4 | **High** | `agent/internal/plan/plan.go:64-67, 205-210`; `collector/builder-config-*.yaml` | Default collection includes `/var/log/*.log`, syslog and the journal, with no redaction processor; customers can't remove defaults | Customer secrets and personal data (tokens in app logs, sudo commands, emails/IPs) stored in the SaaS; GDPR exposure | Add the OTel `redaction`/`transform` processor with default masks (bearer tokens, passwords, keys, emails); let customers exclude paths; document exactly what is collected | **Yes** — **Mitigated server-side, deployed 2026-11-29 (masking at ingest); agent-side processor still recommended** |
| S5 | **High** | Windows agent (`agent/packaging/windows/install.ps1:10`, `agent/internal/control/control.go:56-58`) | Windows agent runs as LocalSystem, and policy may add log paths anywhere under `C:\ProgramData\` (deny-list matches names only) | An Argus admin, or anyone controlling the server, can read sensitive ProgramData files as SYSTEM | Narrow allowed Windows roots to log folders; run as a virtual service account; resolve links before checks | Yes for Windows customers |
| S6 | **High** | `deploy/obs-dev/publish-agent-release.sh:41` | The collector binary's hash is computed **on the remote host** and then signed on the workstation | A compromised host gets its own collector signed, defeating the signed-update design | Build and hash the collector on the signing machine (or in CI), never on the server | **Yes** (given S3) — **Fixed 2026-11-29**: only locally built, workstation-hashed collectors are signed |
| S7 | **High** | `cmd/obs-server/main.go:438-450` | RLS tenant pool is optional; without `OBS_APP_DATABASE_URL` the server only warns | A config slip silently disables database-level tenant isolation | Refuse to start without the tenant pool unless an explicit dev flag is set | Yes (cheap) |
| S8 | Medium | `ui/signup.go:643`, `ui/account.go:115` | Password reset/change revokes only web sessions; mobile refresh tokens (30 days) survive; sessions in other workspaces survive | A stolen phone session persists after the user changes their password | Also revoke devices and refresh tokens, via the system pool | No (fix soon) |
| S9 | Medium | `ui/auth.go:58, 125-150, 258` | Login throttling is per-IP and in memory, never evicted; no per-account lockout; device-login 2FA has no per-challenge attempt cap; `X-Real-IP` trusted from any private-range peer | Distributed password guessing; TOTP brute force by IP rotation; memory growth | Per-account throttling and TOTP attempt counter (in PostgreSQL, no new service); trust only the nginx address | No (fix soon) |
| S10 | Medium | `cmd/obs-server/main.go:386` | UI server sets only `ReadHeaderTimeout` | Slow-body clients can tie up connections (nginx may mitigate: **[Not verified]**) | Add `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, `MaxHeaderBytes` like the agent server | No |
| S11 | Medium | `agent/internal/update/update.go:195-197, 327` | No downgrade protection; manifests never expire | Server can roll agents back to an old vulnerable signed release | Refuse lower versions unless a signed minimum-version or allow-downgrade flag is present | No |
| S12 | Medium | `~/.argus-release/release-ed25519.pem` (workstation) | Single unencrypted signing key; no backup key pinned | Loss or theft of the key breaks or hijacks agent updates | Encrypt the key (age/passphrase), keep an offline backup key pinned in `keys.go` | No — **2026-11-29:** the key was lost and replaced; still a single unencrypted key, **offline backup urgent** |
| S13 | Medium | `agent/internal/helper/{dbuser,nginx}.go` | Root helper creates a DB user and edits nginx config **by default**; helper unit lacks capability/syscall restrictions | Unexpected changes on customer systems; larger blast radius | Make these opt-in (or clearly shown in the installer); add `CapabilityBoundingSet`, `SystemCallFilter` | No (product decision) |
| S14 | Medium | `deploy/aws-backup/verify-restore.sh:40`, `restore.sh:15` | Backup decryption key lives on the production host | Host compromise = all backups readable | Run the weekly restore test on a different machine (or the free Lambda) | No |
| S15 | Medium | `deploy/vulncheck.sh:9-10` | Vulnerability gate passes if `govulncheck` itself fails | A broken scan ships unscanned releases | Check the exit status; use `-format json` | No (1-line fix) |
| S16 | Medium | `agent/packaging/linux/install.sh:62-68`; UI install command | Installer doesn't verify signatures of bundled binaries; enrollment token passed on the `sudo` command line | Token visible in shell history / process list | Verify the signed manifest at install; read the token from a file or stdin | No |
| S17 | Low | `ui/signup.go:40, 332` | Passwords of 73–200 bytes pass validation, then bcrypt rejects them (internal error); sign-up reveals that an email is registered | Confusing error; account enumeration | Cap at 72 bytes (or pre-hash); generic sign-up response | No |
| S18 | Low | `server/internal/enroll/enroll.go:102-145` | Cert rotation leaves the previous cert valid until expiry | Wider window for a stolen old key | Revoke the previous serial after successful rotation | No |
| S19 | Low | `ui/ui.go:273-298` | Security headers only on HTML responses; no HTTP panic-recovery middleware | Minor hardening gaps | Wrap the mux with a header + recover middleware | No |
| S20 | Low | Repo | Committed `.pyc`; personal email, AWS account ID and server IP in committed files | Reconnaissance data in a repo whose account was compromised | `git rm` the artifact, extend `.gitignore`, move identifiers to an untracked env file | No |

**What is done well (verified in code):**
- **Passwords:** bcrypt, with a constant-time dummy check for unknown emails.
- **Tokens:** sessions and every reset, verify and invite token are 32-byte random values, stored hashed, single-use and expiring.
- **Cookies:** HttpOnly + SameSite=Strict, plus an Origin check on all mutating routes.
- **TOTP:** replay protection, secrets sealed with AES-GCM using a key kept outside the database, and hashed recovery codes.
- **SQL:** fully parameterised; no injection found.
- **Browser hardening:** strict CSP with HSTS; open-redirect protection on sign-in.
- **Agent mTLS:** TLS 1.3 with pinned serial + fingerprint, failing closed on DB errors; tenant re-stamped by the server.
- **Ingest limits:** gzip-bomb-safe body caps, connection caps.
- **Database roles:** least-privilege DB roles, and startup refuses a superuser.
- **Cloud credentials:** no long-lived AWS keys (Roles Anywhere).
- **Agent control:** no remote command execution.
- **Self-update:** signed, with rollback.
- **Secrets in git:** none found in the tree or full git history (pattern scan of all refs).

**Dependencies.** pgx v5.11.0, x/crypto v0.58.0, x/net v0.60.0, grpc v1.84.0, opamp-go v0.25.0 and OTel v0.163.0 are all current. `rsc.io/qr v0.2.0` is old but tiny. The vulnerability allow-list is empty. A fresh `govulncheck` run was **not** part of this audit, so run `deploy/vulncheck.sh` before the next release.

---

## Performance and Scalability Assessment

### Evidence (measured by the project, not by this audit)

| Test | Setup | Result | Source |
|---|---|---|---|
| Ingest load test | One t3.xlarge spot; obs-server capped at 0.5 CPU / 256 MB; each store 0.5 CPU / 512 MB; simulated agents at 20 points/s + 6 log lines/s; single tenant; 5-minute phases | 300 agents: p99 7–21 ms, 0 errors. 600: works (17 s p99 in the first minute). 1,000: OOM before load shedding; after the fix p99 28–72 ms with 2,083 requests shed | `testing/results/load-test-2026-10.md` |
| Storage spike | 100 hosts × 20 lines/s, 30 min | VictoriaLogs + VictoriaMetrics < 100 MiB RAM, ~0.03 vCPU; queries p95 ≤ 325 ms | `testing/results/P0-3-storage.md` |
| Agent footprint | Linux container, minimal build | 23–27 MiB RAM, CPU p95 0.3–2% of a core (before helper and discovery existed) | `testing/results/P0-1-agent-footprint.md` |

**Not load-tested:** many tenants, alert evaluation at scale, UI traffic, change-event volume, long-duration runs, or the current agent feature set's footprint.

### Capacity estimates (engineering estimates, not test results)

"Users" here means **monitored servers**, which drive load far more than human users of the console.

| Scale | Can the current setup handle it? | Reasoning |
|---|---|---|
| **100 servers** | **Yes, comfortably** | 3× headroom measured even with tight container caps |
| **1,000 servers** | **Probably, on the same single host after tuning** | Load test hit OOM at 1,000 under 256 MB caps; the real host has 31 GiB. Needs: raise container memory limits, VictoriaMetrics ≥ 1.5 GB (`load-test-2026-10.md`), explicit DB pool size, PostgreSQL pruning. The alert evaluator is serial and should be measured with ~100 tenants |
| **10,000 servers** | **No, not without changes** | Serial evaluator (tenants × rules every 30 s), per-request synchronous writes, single-node stores. Requires a bigger single host plus evaluator parallelism first; possibly VictoriaMetrics cluster later |
| **100,000 servers** | **No** | Needs a different deployment (multiple ingest instances, clustered stores). The in-memory quota, evaluator and rate-limit state currently prevents running more than one server instance. Plan only if real growth arrives |

### Optimisations within the current infrastructure (no new spend)

1. Set `pool_max_conns` (e.g. 20) in the database URL; raise obs-server's CPU/memory container limits on the real host.
2. Add indexes on `alert (tenant_id, started_at)` and `incident (tenant_id, opened_at)`; add a `LIMIT` to the ledger time-window queries (`ui/ledger.go:445, 480`).
3. Add a daily pruning job (it fits the existing `internal/jobs` framework) for alerts, incidents, notifications, product events and changes older than the plan's retention; either create monthly `change` partitions or drop the partitioning.
4. Move the quota `today()` DB lookup out of the global mutex (`internal/quota/quota.go`).
5. Parallelise the alert evaluator per tenant with a small worker pool when tenants exceed ~50.
6. Replace the overview page's per-host correlated subqueries (`ui/overview.go:215`) with one grouped query.

---

## Existing Technical Debt

| Debt | Where | Priority |
|---|---|---|
| No PostgreSQL retention; DEFAULT-only partition | `migrations/0001_init.sql:121`, no pruning code | High (before 3 months) |
| In-memory state prevents more than one server instance (evaluator, quotas, rate limiter, security baselines) | `internal/alerting`, `internal/quota`, `ui/auth.go` | Low now, required before horizontal scale |
| Notification delivery goroutines have no outbox; lost on restart | `internal/notify` | Medium |
| Migrations forward-only and run automatically at startup | `internal/db/migrate.go` | Medium (pair with a pre-deploy backup) |
| Two Go toolchains (portable local Go vs `golang:1.27.3` container) | `release-server.sh`, `scripts/build.sh` | Low |
| Floating image tags (`postgres:17`, `distroless/static-debian12`); no obs-server compose healthcheck | `docker-compose.yml` | Low |
| Year-long CA/server/Roles Anywhere certificates with no scripted non-disruptive renewal (expire around Oct 2027) | `pki/ca.go:84`, `aws-backup/rotate-leaf-certs.sh` | Medium (calendar it) |
| Documentation drift | see [list](#documentation-drift-do-not-trust-these-files-as-is) | Low but confusing |
| Leftover Telegram code and local plaintext `pg_dump` sidecar | `notify`, compose | Low |
| UX debt from the owner's review | `REVIEW-POINTS.md` open items | Medium |

---

## Missing Functionality and Infrastructure

**Needed before launch:** log redaction · a staging stack (can be a second Compose project on the new host) · a pre-deploy database backup step · customer-facing privacy documentation of what's collected · a working phone-width navigation menu.

**Needed soon after:** CI on GitHub Actions (free minutes are enough for vet + tests) · E2E tests in the gate · PostgreSQL retention · a non-disruptive certificate renewal script · ~~a public status page~~ (**done 2026-11-29**: status.onebyphantom.com).

**Not needed now (avoid):** Kubernetes, message queues, Redis, managed databases, paid APM/monitoring, multi-region, ClickHouse, a React rewrite.

---

## Current Problems and Risks

```mermaid
quadrantChart
  title Risk map (likelihood vs impact)
  x-axis Low likelihood --> High likelihood
  y-axis Low impact --> High impact
  quadrant-1 Fix before launch
  quadrant-2 Plan and monitor
  quadrant-3 Accept for now
  quadrant-4 Quick wins
  Invite takeover S1: [0.85, 0.95]
  Shared compromised host S3: [0.6, 0.95]
  Unredacted logs S4: [0.8, 0.75]
  Remote-hashed release S6: [0.35, 0.9]
  No staging or CI: [0.6, 0.5]
  DB growth no pruning: [0.7, 0.45]
  Single node no HA: [0.3, 0.6]
  Phone-width UI: [0.9, 0.25]
  Solo developer bus factor: [0.5, 0.7]
```

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Cross-tenant takeover (S1/S2) | High (open sign-up) | Critical | Code fix + test; consider pausing open sign-up until shipped |
| Host still tainted after the worm (S3) | Unknown | Critical | Rebuild on a fresh dedicated VPS from backups |
| Customer secrets in logs (S4) | High | High | Redaction processor + docs |
| Bad migration with no DB rollback | Medium | High | `backup.sh --db-only` before each deploy |
| Single node outage | Low–medium | Medium | Accepted; RTO 11 min proven; uptime check pages the owner |
| Solo-developer bus factor | Medium | High | Docs are excellent; keep the runbook current |

---

## Go-Live Decision

### **NO-GO** (today, for open public sign-up or paying customers)

**Why:**
- A critical, remotely exploitable cross-tenant bug (S1) exists in a live service with open sign-up.
- The production host's integrity can't be confirmed after a 9-day compromise (S3).
- Customer logs are stored without redaction (S4).

Any one of these would justify NO-GO.

**What would change it to GO WITH CONDITIONS:** completing the eight items in [Required Pre-Launch Fixes](#required-pre-launch-fixes). Most are small code changes; the largest is moving to a fresh host, which the DR rehearsal shows takes under an hour. Remaining conditions after those fixes:
- Treat the launch as a **limited beta** (≤ 100 servers).
- Keep the single-node and no-HA risk explicitly accepted.
- Finish the items in "Optional Later" within the first 3 months.

**What is already strong and should not be changed:** the architecture, the agent's mTLS identity model, signed self-updates, the backup and DR setup, the RLS design, the job watchdog, and the evidence-first product approach.

---

## Required Pre-Launch Fixes

All are within the existing stack. Only item 2 has a cost (a small VPS replacing the shared host, ≈ €5–6/month per `deployment/cost-plan.md`).

| # | Fix | Effort (estimate) | Cost |
|---|---|---|---|
| 1 | **Fix the invite-flow takeover (S1) and operator check (S2)**, with regression tests. Until shipped, consider switching `OBS_SIGNUP` off | 0.5–1 day | €0 |
| 2 | **Rebuild Argus on a fresh, dedicated host** from S3 backups (rehearsed procedure). Dedicated OS user, not in the docker group if possible (or rootless Docker), `ufw` allowing 22 (keys only), 443, 17443. Close the owner items in the incident record (GitHub token revocation, secret rotation) | 0.5–1 day | ≈ €5–6/mo |
| 3 | **Add log redaction** (OTel `redaction`/`transform` processor in the collector build, default masks) and a customer-visible list of collected data | 1–2 days | €0 |
| 4 | **Hash and sign the collector on the workstation** (S6); stop computing release hashes on the server | 0.5 day | €0 |
| 5 | **Make RLS mandatory at startup** (S7) and **add UI server timeouts** (S10) | 1–2 hours | €0 |
| 6 | **Pre-deploy DB backup**: run `backup.sh --db-only` in `push-server.sh` before swapping the binary | 1 hour | €0 |
| 7 | **Fix the vulncheck fail-open** (S15) and revoke mobile sessions on password change (S8) | 2–3 hours | €0 |
| 8 | **Finish the uptime check** (gate C1: owner re-runs `deploy.sh` + test) and verify TLS renewal on the new host | 1 hour | €0 (free tier) |

---

**Progress (2026-11-29):**

| # | Status |
|---|---|
| 1 | **Done and deployed (0.62.0-dev)** |
| 2 | **Deferred by owner** (stays on the shared host for now) |
| 3 | **Server-side masking deployed.** The agent-side processor and the customer-facing data list are still to do |
| 4 | **Done 2026-11-29**: releases sign only collectors built and hashed on the workstation (agent 0.9.0) |
| 5 | Open |
| 6 | **Done by procedure**: an encrypted DB backup ran before every deploy (0.62 → 0.70); not yet automated inside `push-server.sh` |
| 7 | Open |
| 8 | **Done 2026-11-29**: domain moved, TLS verified, uptime check redeployed with content matching |

**Where the decision stands after these fixes are deployed:**
- **No anonymous-exploitable bug remains** among the findings.
- **The remaining blocker is the shared host (S3)**, which the owner has knowingly deferred.
- **Verdict:** GO WITH CONDITIONS for a small, known-user beta; still NO-GO for paying customers until the host move.

## Cost-Conscious Improvement Strategy

**Philosophy: keep what works, fix what's broken, spend only where security demands it.**

### Current services and costs

| Service | Purpose | Cost (from repo) | Essential? |
|---|---|---|---|
| Shared VM (Hetzner, 8 vCPU / 31 GiB) | Everything | Already paid by owner; "$0 marginal" | Replace with a dedicated small VPS for Argus (security) |
| AWS S3 (backups) | Off-site encrypted backups | ≈ $0.10/month (worst case $0.30) | **Yes** |
| AWS SES | Email | ≈ $0.10 per 1,000 emails | **Yes** |
| AWS Lambda + EventBridge (uptime) | Dead-man check | Free tier **[Doc]** | **Yes** |
| AWS Budget | Spend alert ($2) | Free | **Yes** |
| Firebase FCM | Android push | Free | **Yes** |
| Domains | Web + agent endpoints | Already owned | **Yes** |
| Spot test instances | Testing only | $0.02–0.06/hour when used | Optional; tear down after tests |
| Google Play Console | Store listing | $25 one-time (deferred) | Only when distributing publicly |

Exact monthly totals beyond these figures aren't in the repo and haven't been invented here.

### Improvements that cost nothing

- All code fixes in this document (security, pruning, indexes, timeouts, pool size).
- GitHub Actions CI on a private repo: about 2,000 free minutes/month, enough for vet and unit tests. Use GitHub-hosted runners, **not** self-hosted runners on the production host (that was the October infection path).
- Staging as a second Compose project on the new host, with small memory caps.
- Pruning PostgreSQL and lowering VictoriaLogs retention to reduce disk use.
- Removing the redundant plaintext `pg_dump` sidecar.

### Where costs could be reduced or avoided

- **Do not** adopt EKS, KMS, CloudFront, managed databases or paid monitoring now; none is justified by measured load.
- Keep spot instances strictly time-boxed, which the repo already does.

---

## Future Architecture Recommendations

Change the architecture **only when measurements require it**. The recommended near-future state is the same shape on a clean host:

```mermaid
flowchart LR
  subgraph VPS["Dedicated VPS (fresh build, ufw: 22 keys-only, 443, 17443)"]
    N["nginx + certbot"]
    subgraph P["Compose: argus-prod (own OS user)"]
      S["obs-server"]
      PG[("PostgreSQL<br/>+ pruning job")]
      VM[("VictoriaMetrics")]
      VL[("VictoriaLogs")]
    end
    subgraph ST["Compose: argus-staging (small caps)"]
      S2["obs-server (staging)"]
      PG2[("PostgreSQL")]
    end
    N --> S
    N --> S2
  end
  GH["GitHub Actions (hosted runners)<br/>vet, tests, PG suite, govulncheck"] -- "signed artifact" --> WS["Workstation: sign + deploy"]
  WS -- "deploy to staging, then prod" --> VPS
  S -- "encrypted backups" --> S3[("S3 (unchanged)")]
  L["Uptime Lambda (unchanged)"] --> N
  R["Restore test runner (off-host)"] --> S3
```

**Growth triggers** (upgrade only when one is hit):

| Trigger | Action |
|---|---|
| > 500 monitored servers, or VictoriaMetrics RSS > 60% of its limit | Larger single VPS (vertical scale) |
| Alert evaluator cycle > 15 s | Parallel evaluation per tenant |
| First paying customer with an availability SLA | Warm standby host restored from backups nightly (still no cluster) |
| > 5,000 servers measured | Then consider multiple ingest instances (requires moving quota/evaluator state to PostgreSQL) and VictoriaMetrics cluster |

---

## 3-Month Roadmap

**Phase 1: before launch (weeks 1–2)**
- Complete [Required Pre-Launch Fixes](#required-pre-launch-fixes) 1–8.
- Re-run the full Playwright new-customer journey on the new host.
- Re-run the DR rehearsal on the new host; confirm the weekly restore test reports green.
- Publish a short privacy and data-collection page.

**Phase 2: first 1–3 months**
- Limited beta (≤ 100 servers). Watch `/platform/health`, job durations and VictoriaMetrics memory weekly.
- Add GitHub Actions CI (vet, unit, PG suite, govulncheck); stamp the commit hash into binaries; refuse dirty-tree releases.
- PostgreSQL pruning job + indexes + explicit pool size.
- Fix phone-width navigation and hide Argus-internal items from customer admins (`REVIEW-POINTS.md` #36, #38, #47, #51).
- Per-account login throttling (S9), downgrade protection (S11), installer signature check (S16).
- ~~Static status page (gate F3)~~: **done 2026-11-29** (status.onebyphantom.com).

## 6-Month Roadmap

**Phase 3: months 3–6**
- Load test again with many tenants, alert evaluation and UI traffic; record results in `testing/results/`.
- Parallelise the alert evaluator if the measured cycle approaches its interval.
- Notification outbox in PostgreSQL (no queue service) so restarts don't drop deliveries.
- Script non-disruptive renewal for the issuing CA, server cert and Roles Anywhere certs (all expire around Oct 2027).
- Move the restore test (and its key) off the production host.
- Android: release signing, targetSdk bump, Play internal-testing track ($25 one-time) if customers ask.
- Windows agent: virtual service account, narrowed log roots (S5).

## 12-Month Roadmap

**Phase 4: months 6–12**
- Revisit architecture using six months of real metrics, not projections.
- If the first SLA customer arrives: warm standby host from nightly restores (cheap, no clustering).
- If fleet growth exceeds ~1,000 servers: vertical scale first, then make server state multi-instance-safe.
- Product items from `PRODUCTION-READINESS.md` M6–M7 (escalation, Slack/webhooks per workspace, SLOs) driven by customer demand.
- Consider moving the release-signing key to a hardware token, with a pinned backup key.

---

## Final Engineering Recommendations

1. **Fix S1/S2 this week.** It's the only finding that an anonymous internet user can exploit today.
2. **Leave the shared host.** Rebuild on a dedicated VPS using the backup procedure that's already proven. That single move closes S3, the firewall gap and most of the "accepted" risks in `PRODUCTION-READINESS.md`.
3. **Redact logs by default.** This is about customer trust, and a security-observability product will be judged on it.
4. **Keep the architecture.** One Go binary, PostgreSQL, VictoriaMetrics/Logs, Compose, S3 backups and the free-tier AWS bits are the right size. Don't add Kubernetes, queues, caches or paid platforms.
5. **Add a cheap safety net around deploys:** a pre-deploy backup, a staging Compose project and free CI.
6. **Bound PostgreSQL growth** before it becomes an incident.
7. **Keep the docs honest.** Refresh `PROJECT.md`, the runbook and the README so they match the code.

**What to avoid changing because it already works:** the mTLS enrollment and pinning model · signed agent updates with rollback · the RLS design · bcrypt/TOTP/token handling · CSRF/CSP setup · the backup/restore pipeline · the job watchdog · server-rendered UI · the cost discipline.

---

## Verified Test Results

Run during this audit on Go 1.27.4 (linux/amd64); no repo files were modified.

| Module | `go build` | `go vet` | `go test` (unit) |
|---|---|---|---|
| `implementation/server` | pass | clean | 21 packages ok |
| `implementation/agent` | pass | clean | 8 packages ok |
| `collector/changedetectreceiver` | pass | clean | 2 packages ok |
| `collector/argusmetricsreceiver` | pass | clean | 1 package ok |

**PostgreSQL integration suite** (`server/scripts/pgtest.sh`, throwaway local PostgreSQL 17 container): migration `0001` applied in one transaction and its verification script passed. **All 20 `internal/...` packages passed** against real PostgreSQL 17, with 0 failures. 4 tests were skipped because they need live external services (`TestSESLive`, `TestSuppressionListLive`, `TestLogSearchLiveVL`, `TestRenderPreview`). The container and network were removed afterwards.

**Later runs (2026-11-29):** the full server suite and the agent suite pass after every change in the [later update](#platform-product-and-operations-update-2026-11-29-later), including the new tests listed there.

**Not run:** E2E scripts (they need a live server and agent), the Android build, govulncheck (needs network access to the vuln DB from the release environment), and any live load test.

---

## Appendix: Evidence Index

| Topic | Primary files |
|---|---|
| Server entry and config | `implementation/server/cmd/obs-server/main.go` |
| Auth, sessions, 2FA, invites | `implementation/server/internal/ui/{auth,signup,totp,admin,device,stepup,platform}.go` |
| Tenant isolation | `implementation/server/migrations/0018_rls_all_tenant_tables.sql`, `internal/db/tenant.go` |
| Ingest | `implementation/server/internal/gateway/gateway.go`, `internal/quota/quota.go` |
| Agent | `implementation/agent/cmd/obs-agent/main.go`, `internal/{update,helper,control,plan}` |
| Collector build | `implementation/collector/builder-config-{linux,windows}.yaml` |
| Deployment | `implementation/deploy/obs-dev/{docker-compose.yml,release-server.sh,push-server.sh}` |
| Backups | `implementation/deploy/aws-backup/*`, `architecture/backup-recovery.md` |
| Uptime | `implementation/deploy/aws-uptime/*` |
| Project's own gates | `PRODUCTION-READINESS.md`, `REVIEW-POINTS.md` |
| Incidents | `operations/incident-2026-10-14-github-worm.md`, `operations/incident-2026-10-24-wpuser-ssh-bruteforce.md` |
| Load / storage / footprint tests | `testing/results/{load-test-2026-10,P0-3-storage,P0-1-agent-footprint}.md` |


