# Argus — Project Technical Audit, Production Readiness & Future Roadmap

| | |
|---|---|
| **Repository** | `ObservabilityPlatform` (private), branch `main`, 160 commits, last commit 2026-11-04 (`57976c4`) |
| **Audit date** | 2026-11-29 |
| **Audit type** | Read-only code, configuration and documentation review, plus local build, vet, unit-test and PostgreSQL-integration runs. Nothing was deployed, no application code was changed, and no live system was accessed. |
| **Final decision** | **NO-GO** for open public sign-up or paying customers today. The path to **GO WITH CONDITIONS** is short and costs nothing: see [Required Pre-Launch Fixes](#required-pre-launch-fixes). <br>**Update 2026-11-29:** the three code blockers are fixed and tested; once deployed, the verdict becomes **GO WITH CONDITIONS for a small known-user beta**. It stays NO-GO for paying customers until the host move. |

> **Update 2026-11-29 (same day, after live checks and fixes).** See [Live Verification and Fixes](#live-verification-and-fixes-2026-11-29) for details. In short:
> - **Domain:** the web console moved to **https://onebyphantom.com**. The old domain had lapsed and was showing a registrar parking page.
> - **Fixed in code:** the invite takeover (S1), the operator check (S2) and server-side masking of secrets in logs (S4), all with tests that pass. They are **not deployed yet**; production deployment is waiting for the owner's go-ahead.
> - **Explainer added:** a new section, [How the Agent Works](#how-the-agent-works), covers installing the agent, what it collects and where to see it.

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
| Uptime monitor | The parking page answered `200` to every URL including `/readyz`, so the external uptime check **reported "up" while the site was unreachable** | **Open (owner)**: re-run `implementation/deploy/aws-uptime/deploy.sh` (URLs already updated in the repo). Lesson: the check should also match response content, not only the status code |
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
| **S1** invite takeover | Invite/setup authorization tightened: accounts can only join another workspace once their email is confirmed; cross-workspace checks are made with full visibility | New regression test, **confirmed to fail on the old code** and pass on the new | **Pending owner approval** |
| **S2** operator access | Platform-operator pages also require a confirmed email. Operator-created (CLI) accounts count as confirmed. The live operator account was checked and is confirmed, so access isn't lost | New `TestPlatformAdminNeedsConfirmedEmail` | **Pending owner approval** |
| **S4** secrets in logs | The ingest gateway masks credentials in every log line before storage, for all agent versions: `password=`/`token:`-style pairs, Bearer/Basic headers, passwords in URLs, private-key blocks, AWS keys, JWTs, GitHub/Slack/API tokens. IPs, e-mails and lines the security detectors read (e.g. `Failed password for …`) are untouched; the agent's own events (inventory, changes) are skipped | New `TestRedactLine`, `TestRedactRecordSkipsAgentEvents`; benchmark ≈ 9 µs/line worst case | **Pending owner approval** |
| Domain | `docker-compose.yml`, uptime targets and the Android default server switched to the new domain | — | Live server: yes. Uptime: owner. Android: rebuild needed |

Full server suite after the changes: `go vet` clean, all 20 packages pass on PostgreSQL 17 **[Run]**. The release is built as **0.62.0-dev** and waits for the owner's go-ahead to deploy, using the project's own procedure: S3 DB backup → keep previous binary → recreate → health check → automatic rollback.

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
| External uptime check | **Built; deployment still PARTIAL** | `deploy/aws-uptime/*`, readiness gate C1 |
| `change` table monthly partitions | **Missing**: only the DEFAULT partition exists; nothing creates monthly ones | `migrations/0001_init.sql:121`, no `PARTITION OF` in Go code |
| PostgreSQL retention for alerts, incidents, notifications, audit log, changes | **Missing** | no `DELETE` for these tables in `server/` |
| Retention settings `OBS_RETENTION_*` | **Display only**: shown, not enforced | `cmd/obs-server/main.go` |
| Log redaction | **Missing** | no redaction/transform processor in `collector/builder-config-*.yaml` |
| CI/CD | **Missing** | no `.github/`, `.gitlab-ci.yml`, Jenkinsfile |
| Staging environment | **Missing** | only `obs-dev` exists, and it serves production |
| Customer status page | **Missing** | readiness gate F3 FAIL |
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

---

## Security Audit

Severity scale: Critical / High / Medium / Low. "Blocks launch" means it must be fixed before open sign-up or paying customers.

| # | Severity | Component | Problem | Impact | Recommended fix | Blocks launch |
|---|---|---|---|---|---|---|
| S1 | **Critical** | `server/internal/ui/admin.go` (member invite / account setup), `ui/auth.go`, `ui/device.go` | An authorization flaw in the member-invite and account-setup flow let one workspace gain control of accounts belonging to another. *(Details withheld from the public version.)* | Cross-workspace account takeover, reachable by anyone because sign-up is open | Fix the invite/setup authorization and add a regression test | **Yes** — **Fixed in code 2026-11-29 (0.62.0-dev); deploy pending** |
| S2 | **Critical** (conditional) | `ui/platform.go:36-43` (used by `/platform/*`, quotas, integration requests) | Platform-operator rights depend on an email match without requiring a verified email | Under some conditions an outsider could gain cross-tenant operator powers | Require verified email **and** 2FA for operators; better, a DB flag/role instead of an email match | **Yes** — **Fixed in code 2026-11-29; deploy pending** |
| S3 | **High** | Production host (`operations/incident-2026-10-14-github-worm.md`) | Argus runs on a host that had a remote-code beacon for 9 days, as a Docker-group user, beside public services, with no firewall. Owner items (revoke GitHub tokens, rotate secrets, rebuild decision) were open | Full compromise of Argus data, CA and customer agents' trust root if the host is still tainted | Rebuild on a dedicated fresh VPS from the S3 backups (rehearsed: 11 min); dedicated OS user; firewall allowing only 22 (key-only), 443, 17443; close the owner incident items | **Yes** |
| S4 | **High** | `agent/internal/plan/plan.go:64-67, 205-210`; `collector/builder-config-*.yaml` | Default collection includes `/var/log/*.log`, syslog and the journal, with no redaction processor; customers can't remove defaults | Customer secrets and personal data (tokens in app logs, sudo commands, emails/IPs) stored in the SaaS; GDPR exposure | Add the OTel `redaction`/`transform` processor with default masks (bearer tokens, passwords, keys, emails); let customers exclude paths; document exactly what is collected | **Yes** — **Mitigated server-side 2026-11-29 (masking at ingest); agent-side processor still recommended** |
| S5 | **High** | Windows agent (`agent/packaging/windows/install.ps1:10`, `agent/internal/control/control.go:56-58`) | Windows agent runs as LocalSystem, and policy may add log paths anywhere under `C:\ProgramData\` (deny-list matches names only) | An Argus admin, or anyone controlling the server, can read sensitive ProgramData files as SYSTEM | Narrow allowed Windows roots to log folders; run as a virtual service account; resolve links before checks | Yes for Windows customers |
| S6 | **High** | `deploy/obs-dev/publish-agent-release.sh:41` | The collector binary's hash is computed **on the remote host** and then signed on the workstation | A compromised host gets its own collector signed, defeating the signed-update design | Build and hash the collector on the signing machine (or in CI), never on the server | **Yes** (given S3) |
| S7 | **High** | `cmd/obs-server/main.go:438-450` | RLS tenant pool is optional; without `OBS_APP_DATABASE_URL` the server only warns | A config slip silently disables database-level tenant isolation | Refuse to start without the tenant pool unless an explicit dev flag is set | Yes (cheap) |
| S8 | Medium | `ui/signup.go:643`, `ui/account.go:115` | Password reset/change revokes only web sessions; mobile refresh tokens (30 days) survive; sessions in other workspaces survive | A stolen phone session persists after the user changes their password | Also revoke devices and refresh tokens, via the system pool | No (fix soon) |
| S9 | Medium | `ui/auth.go:58, 125-150, 258` | Login throttling is per-IP and in memory, never evicted; no per-account lockout; device-login 2FA has no per-challenge attempt cap; `X-Real-IP` trusted from any private-range peer | Distributed password guessing; TOTP brute force by IP rotation; memory growth | Per-account throttling and TOTP attempt counter (in PostgreSQL, no new service); trust only the nginx address | No (fix soon) |
| S10 | Medium | `cmd/obs-server/main.go:386` | UI server sets only `ReadHeaderTimeout` | Slow-body clients can tie up connections (nginx may mitigate: **[Not verified]**) | Add `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, `MaxHeaderBytes` like the agent server | No |
| S11 | Medium | `agent/internal/update/update.go:195-197, 327` | No downgrade protection; manifests never expire | Server can roll agents back to an old vulnerable signed release | Refuse lower versions unless a signed minimum-version or allow-downgrade flag is present | No |
| S12 | Medium | `~/.argus-release/release-ed25519.pem` (workstation) | Single unencrypted signing key; no backup key pinned | Loss or theft of the key breaks or hijacks agent updates | Encrypt the key (age/passphrase), keep an offline backup key pinned in `keys.go` | No |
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

**Needed soon after:** CI on GitHub Actions (free minutes are enough for vet + tests) · E2E tests in the gate · PostgreSQL retention · a non-disruptive certificate renewal script · a public status page (it can be a static page; readiness gate F3).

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
| 1 | **Done in code, tested; deploy pending owner approval** |
| 2 | **Deferred by owner** (stays on the shared host for now) |
| 3 | **Server-side masking done in code; deploy pending.** The agent-side processor and the customer-facing data list are still to do |
| 4 | Open (needs the signing workstation) |
| 5 | Open |
| 6 | Open (the 0.62.0-dev deploy plan includes a DB backup first) |
| 7 | Open |
| 8 | Domain moved and TLS verified; **uptime check: owner must re-run `deploy.sh`** |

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
- Static status page (gate F3).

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


