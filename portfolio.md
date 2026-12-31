# Bryan Debnam

**Systems Architect → AI Platform Architect / MLOps**
Lewisville, TX · bdebnam@gmail.com · [linkedin.com/in/bryanhd](https://www.linkedin.com/in/bryanhd)

**Resume —** [request a copy](mailto:bdebnam@gmail.com?subject=Resume%20request) · PDF or DOCX,
AI Platform / MLOps or Systems Architect.

---

## Positioning

20+ years in enterprise IT, 3+ at the architecture level — cloud migrations, M&A technology
integration, and identity modernization across four acquisitions, plus building and owning a
60+-control SOX/ITGC compliance program.

**At work:** I own the 60+-control SOX/ITGC compliance program and the org's GitHub Enterprise
Copilot deployment, and owned the technology integration for four acquisitions, including identity
modernization for ~1,800 users.

**Independently** (personal R&D; foundation: Texas McCombs AI/ML post-grad, 2024–2025): a full
MLOps governance lifecycle (model registry, champion/challenger promotion with rollback,
automated drift detection, data lineage), an LLM security triage tool, and LLM cost analytics —
all on a self-hosted, dual-GPU Incus/k3s fleet.

**What's distinctive:** the intersection of SOX/ITGC audit discipline and hands-on AI-platform
engineering — few people have both.

---

## Selected projects

Personal projects, built and run on my own infrastructure. Each is scoped:
**Reference build** (complete and running, single-environment / not scale-tested), **POC**
(proves the pattern).

### 1. AI Governance & MLOps Lifecycle · *Reference build, flagship*

An end-to-end model-governance pipeline for a 7-agent LLM system, applying SOX/ITGC evidentiary
rigor to AI oversight.

**Detail —** [Case study: a real gate-fail → fix → re-validate cycle](case-studies/mlops-governance/)

- **Model registry & staged promotion** (MLflow) — preflight validation gates, automated
  rollback, and a silent-no-op safety guard that blocks unvetted model changes from reaching
  production.
- **Champion/challenger A/B gate** — a staged candidate model is evaluated head-to-head against
  the live champion before any cutover.
- **Automated drift detection** — weekly scheduled scanning, parameter-order-insensitive.
  Caught a live defect in my R&D production environment: an arithmetic self-contradiction in
  a prompt-scoring agent that was inflating its own output score.
- **Data lineage** (Marquez / OpenLineage) across the MLflow ↔ Ollama pipeline — every model
  version, eval run, and promotion decision is auditable.
- **LLM-as-judge evaluation harness** — scores agents on substance (accuracy, completeness, no
  fabrication) rather than surface grammar; registered judge model; testsets logged as MLflow
  GenAI datasets. Brought all 7 agents to a validated quality gate.
- **AI Gateway** (FastAPI/uvicorn) — unified model-access boundary with a local detect-quality
  model; GenAI UI wired (Prompts registry for 7 agent system prompts, review queues, label
  schemas).
- **Model-version cost/quality comparison** — compare cost and quality across registered
  model versions to inform promotion decisions.
- **Stack:** MLflow 3.x (Postgres backend, decoupled artifact volume, Vault-sourced secrets,
  AppRole), Marquez, Ollama, Grafana, Python.

### 2. Agentic-OS Sandbox · *Reference build (self-hosted AI platform)*

A ~60-instance self-hosted platform on a single dual-GPU host — the environment projects 1 and 3 run in.

**Detail —** [Architecture & infrastructure deck](architecture/) ·
[AI service cards](model-cards/) for the on-prem model fleet ·
[Case study: self-hosted GPU economics](case-studies/gpu-economics/) ·
[The SSD as a memory tier for a local 744B-parameter judge](colibri/)

- **Incus** (LXD-successor) fleet — ~60 containers/VMs across projects; a 3-master/3-worker
  k3s cluster; ZFS/Btrfs pools with snapshot rollback; four segmented bridge networks with
  reverse-proxy-only external exposure (Caddy).
- **Dual RTX 3090** GPU passthrough at the container level — PCI-addressed device assignment,
  runtime NVIDIA library injection (survives host driver upgrades), consumed by an Ollama fleet
  (~20 models, role-based routing) and an image-gen stack.
- **Observability:** Prometheus, Grafana, Loki, Pyroscope, Checkmk, OpenTelemetry collector;
  a custom token-metrics proxy tapping Ollama traffic for per-model Prometheus metrics;
  Langfuse traces costed against a per-model pricing model for per-model spend reporting.
- **Secrets:** HashiCorp Vault — every generated credential, per-service AppRole delivery,
  Shamir unseal with auto-unseal automation.
- **Data:** Postgres, MariaDB, MongoDB, Qdrant (vectors), Redis, Elasticsearch/OpenSearch;
  Spark 3.5 + MinIO (S3A) + JupyterLab.
- **Agent orchestration R&D:** MCP/A2A interoperability services (router, HR-policy, time-off
  agents); a local Ollama fleet (~20 models) with role-based routing behind a metrics-tapping
  proxy.

### 3. AI Security Triage (garak-triage) · *Reference build*

A red-team scanning and triage pipeline for LLM endpoints.

- Runs **garak** probes against model endpoints; guardrail-aware scans (with/without the
  llm-guard layer in path).
- Triage web UI — finding cards, severity, richer reports, `inspect_report` deep-dive.
- **Remediation library** — maps findings to concrete mitigations.
- Deployable as a service (systemd unit, deploy script, auth'd login).
- Paired with an **llm-guard guardrail** (LiteLLM integration) that returns a graceful
  200-refusal instead of a hard 400 on block.

### 4. Multi-Account AWS Landing Zone · *Reference build (control plane)*

A personally-owned **9-account AWS Organization** built as a governance reference
architecture — the multi-account control plane, not a workload environment.

- **Account topology** separated by blast radius rather than by team: Security (CloudTrail
  administration, Config aggregation), Shared Services (Central Backup, Backup Administrator,
  Network), and Workloads.
- **OU hierarchy** — Security, Shared Services (nested Network OU), and a Workloads OU
  subdivided into Dev, Test, QA, Prod, Prod-Sim, ML, and IoT, so **service control policies**
  scope per environment tier.
- **Federated identity** — IAM Identity Center fronting all member accounts, federated to an
  external **Entra ID** tenant; SSO device-code flow with per-account permission sets, so no
  account carries long-lived IAM access keys.
- **Centralized security telemetry** — dedicated CloudTrail administration and Config
  aggregator accounts, keeping audit evidence where workload OUs cannot write to it.
- **Backup separation of duties** — distinct Central Backup and Backup Administrator accounts,
  isolating backup data from the identities that administer it.

*Scope: control-plane and governance build. The workload OUs are provisioned but intentionally
unpopulated — the artifact is the account structure, delegation model, and identity federation,
not running services.*

### 5. DevSecOps Pipeline, Secrets Hygiene & Backup Automation · *Reference build*

The CI/CD, security-scanning and recovery layer behind project 2: every change to the platform
repo goes through a multi-scanner security gate, and every finding lands in one tracked place.

**Detail —** [Case study: patching and backup reliability](case-studies/patching-backup-reliability/)

- **Security gate (Azure DevOps, self-hosted agent)** — five scanners, hard-gating on the
  serious tiers: **gitleaks** (secrets, full history), **checkov + trivy config** (IaC),
  **semgrep** (SAST), **trivy** (container-image CVEs), plus a custom **"no secrets on command
  lines"** check (below). **SonarQube** runs on every main build for code quality and tech-debt
  tracking — informational, not a gate; semgrep is the SAST gate.
- **One findings dashboard** — all scanners feed **DefectDojo** as one product: SARIF reimports
  into long-lived tests with automatic closure of fixed findings, a stale-run guard so an older
  build can't reopen what a newer one fixed, and SonarQube pulled in through its API import.
- **Case study — credentials in process arguments.** Found Vault AppRole secrets, tokens and
  database passwords being passed to `curl` as command-line arguments (readable by any process
  via `/proc/<pid>/cmdline`) across 28 scripts and pipelines. Fixed all of them (stdin and
  process substitution instead of argv; CI secret variables mapped through `env:` instead of
  inlined), verified against live Vault, and turned the rule into a **CI gate** so it can't
  regress.
- **Pipeline credential model** — HashiCorp Vault AppRole per pipeline with single-path,
  read-only policies; secret IDs bound to the agent's address; deploy access through
  **forced-command SSH keys** (one key can run exactly one allow-listed installer script).
- **App deploy pipelines** — deploy/teardown for an EHR demo stack, FHIR/DICOM services, a ledger
  API service and sports-analytics apps, each logging in to Vault with its own narrow role.
- **Backup & recovery** — nightly fleet backups via ZFS snapshot + incremental send with a
  bounded window and a carryover queue; daily logical dumps of every PostgreSQL and MariaDB
  database (read-only dump accounts); everything **age-encrypted to a hardware-key recipient**,
  shipped off-box to a NAS and checksum-verified; a status dashboard over the job history.

### 6. Propose-only Outlook assistant (MCP) · *Reference build (in daily use)*

An MCP server that lets a local agent read my Outlook.com mail and calendar, but never change
them: every move, delete, folder, draft or unsubscribe is filed as a proposal that I approve.

- **Read is automatic, acting needs a person** — the model gets read tools and `propose_*`
  tools only; there is no approve or apply tool for it to call. Approval happens in a separate
  service with its own page, and the change is applied with a separate write credential the
  agent's process cannot read.
- **Split identities** — two Entra app registrations (read-only and read/write, no send
  permission), tokens kept in Vault and loaded at start by per-service AppRoles.
- **Mail is data, never instructions** — red-team tests with planted "your change was approved"
  and instruction-carrying emails; proposals expire, and an approval must match the exact
  revision the owner previewed (staged attachments are checked by hash).
- **Locked-down runtime** — default-deny firewall in and out, a Microsoft-only egress proxy,
  audit log of every applied change.
- Now the base of a self-hosted proactive assistant: a morning brief plus a proposal queue
  across mail accounts (Graph and IMAP).

### 7. Photography studio site and chatbot (Shutterbot) · *Reference build (internal, pre-launch)*

A generated studio website for a local photographer, with a retrieval-augmented chatbot.

- **Page generator** — every page, price sample and option comes from one Python generator;
  sample prices are backed by a sourced Dallas–Fort Worth market survey.
- **Local vision model tags real photos** — alt text, session type and quality flags (blurry,
  eyes closed) from a model on my own GPUs; a person reviews the result before it is used.
- **Shutterbot** — RAG chat over the site's own content behind a guarded LLM gateway; always
  says it is an AI, has a one-file off switch, and is reachable only through the reverse proxy.
- **Honest labelling** — AI-generated placeholder images are marked on the page and never
  passed off as the photographer's work; client permission is confirmed before any real photo
  goes public.

### 8. Entra ID single sign-on for self-hosted apps · *Reference build*

One identity for the sandbox's web apps instead of a local login per app.

- **Sign-in at the edge** — oauth2-proxy instances behind Caddy put Entra ID sign-in (with
  MFA by conditional access) in front of apps that have no SSO of their own, per app or per
  path (e.g. viewing is open, delete/restore needs sign-in).
- **Native OIDC where the app supports it** — knowledge base and security-findings tooling
  signed in through Entra directly, with group claims mapped to app roles.
- **Two-track auth** — people sign in with Entra; pipelines and services keep machine
  identities (Vault AppRole), so automation never depends on an interactive login.

### 9. AI software factory and agent operating model · *Reference build (factory at v0)*

How I run AI coding agents across many parallel work streams without giving up review or control.

- **AI Code Factory** — an unattended spec-to-code pipeline that escalates from a small local
  model, to a stronger model with best-of-n, to an agent in an isolated VM. Work is accepted only
  if it passes **held-out tests the models never see** plus linter, semgrep and gitleaks; every
  task has a hard budget (tokens, minutes, watt-seconds). Output is a branch for a human to
  review — nothing merges automatically.
- **Measuring the AI reviewers, not trusting them** — the first hand-checked review measurement
  found about half of all reviewer claims wrong, and two suggested "fixes" that would have caused
  harm. Reviewers are now calibrated with **planted bugs**: the best local model caught 5 of 6
  with no false alarms; others caught 0–3. The factory never lets a model judge be the final
  arbiter.
- **Many work streams, one rulebook** — parallel agent sessions, one per project or branch,
  under a shared agent standard; every change goes through a pull request and the security gate,
  and agents never approve or merge their own work.
- **Rules enforced in code, learned from incidents** — guard hooks block secrets pasted into
  chat and commands that would dump configuration; destructive actions need an explicit yes to
  the exact command and a verified backup first.

### 10. Data centers in orbit · *POC (interactive model)*

I was curious what my own workstation would look like in space after watching
[SpaceX's Million Satellites Fail a Basic Physics Test](https://www.youtube.com/watch?v=piuEOeBkNQc)
(Astraveo), so I built a visual model inspired by it: **[Data centers in orbit](orbit/)**.

- Sizes the solar panels, radiator and batteries for anything from one workstation to every data
  center on Earth, in low Earth orbit or at the Sun–Earth L1 point, drawn to scale.
- Simulates one orbit (coolant and GPU temperature, battery charge), estimates the Kessler
  chain-reaction risk and satellite limit per orbital shell, and compares the cost with building
  on the ground.
- Rough estimates for exploring the trade-offs, not an engineering design.

## Skills — evidenced vs. actively building

| Area | Evidenced | Actively building |
|---|---|---|
| **MLOps** | MLflow registry, champion/challenger, staged promotion + rollback, drift detection, Marquez lineage, LLM-as-judge eval, GenAI datasets | production-scale operation; Prefect/Dagster pipelines |
| **Agentic AI** | MCP/A2A services, propose-only MCP tools with human approval, RAG chat (Shutterbot), role-based routing across a local model fleet, RAG (Qdrant), guardrails (llm-guard), garak red-teaming | LangGraph multi-agent; agentic RAG |
| **AI security / governance** | garak triage app, remediation library, guardrail-aware scans, SOX/ITGC rigor applied to AI | NIST AI RMF / EU AI Act mapping; eval-gated release in CI |
| **Infra / platform** | Incus fleet, k3s, Slurm, GlusterFS, GPU passthrough, ZFS, segmented networking, Caddy, Vault, Entra ID SSO (oauth2-proxy, OIDC) | Terraform; GitOps (ArgoCD/Flux) |
| **Observability** | Prometheus, Grafana, Loki, Pyroscope, OTel collector, custom metrics proxy, Langfuse | — |
| **Cloud** | AWS SA-Associate + AI Practitioner; Azure Solutions Architect Expert; multi-account AWS Organization (project 4), Landing Zones, Well-Architected | deeper hands-on breadth on both |
| **Data** | Spark 3.5, MinIO/S3A, Qdrant, Postgres; MLflow on Postgres | Iceberg/Delta lakehouse + catalog |
| **Languages** | Python, Bash, PowerShell | — |
| **Enterprise delivery** | M&A integration ×4, identity modernization (~1,800 users), SOX program owner, Copilot rollout, lead-by-influence | — |

---

## Certifications & education

- **AWS** *(all current)***:** Solutions Architect – Associate (2026, exp. 2029) · AI
  Practitioner (2025, exp. 2028) · Cloud Practitioner (2024, exp. 2029)
- **Microsoft** *(active through 2027)***:** Azure Solutions Architect Expert · Azure
  Administrator Associate · Azure Fundamentals (2019) · **AI-102 Azure AI Engineer
  Associate — in progress**
- **Post Graduate Program in AI & Machine Learning: Business Applications** — McCombs School
  of Business, The University of Texas at Austin (conferred July 2025)
- **A.A.S., Information Technology — CIT: Network Administration & Support** — Dallas County
  Community College District (now Dallas College)
- U.S. patent (2014 Microsoft hackathon project, placed 25th worldwide)

---

## Honest scope statement

Two separate evidence bases, never blurred:

- **Independent R&D** is personal work, not a production system with a user base — it
  demonstrates architecture judgment, integration breadth, and knowledge of failure modes. The
  sandbox is a **single-host reference platform** (projects 1, 2, 3, 6, 8); the AWS landing zone is a
  control-plane build with intentionally unpopulated workload OUs (project 4).
- **"At scale / in production" evidence** comes from the **work** at my current employer: four
  M&A integrations, identity modernization for ~1,800 users, a 60+-control SOX program I own,
  and an org-wide Copilot rollout. Work projects are not shown on this site.

---

## Verification

Issuer-hosted records, verifiable without an account:

- **Microsoft Certified: Azure Solutions Architect Expert** — [verify on Microsoft
  Learn](https://learn.microsoft.com/api/credentials/share/en-us/DebnamBryan-0771/9CE5F1B1F5EE4BF?sharingId=3CD650BEC1A4B731)
  · earned Nov 18, 2019, expires Nov 19, 2027 · certification number ABA961-E2X9C0
- **Microsoft Certified: Azure Administrator Associate** — [verify on Microsoft
  Learn](https://learn.microsoft.com/api/credentials/share/en-us/DebnamBryan-0771/2A541EB9D2212380?sharingId=3CD650BEC1A4B731)
  · earned Apr 24, 2019, expires Oct 25, 2027 · certification number 628584-CT21D1
- **AWS certifications** — [Credly badge
  wall](https://www.credly.com/users/bryan-debnam.158b6f96) · Solutions Architect – Associate
  (earned Jan 4, 2026, expires Jan 4, 2029), AI Practitioner (earned Nov 2, 2025, expires Nov 2,
  2028), Cloud Practitioner (earned Aug 15, 2024, expires Jan 4, 2029)
- **Post Graduate Program in AI & Machine Learning: Business Applications**, McCombs School of
  Business, UT Austin — [verify](https://vrfy.digital/index.php?key=onsxllql) · conferred July
  2025, 9.5 CEUs
