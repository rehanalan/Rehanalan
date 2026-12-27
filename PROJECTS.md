# Project catalog

Public write-up of products, labs, and delivery work. Client names, hostnames, tickets, and secrets stay in private notes.

Back to the profile: [README.md](./README.md)

---

## Own products and labs

### Alan Support Desk
**Path of work:** freelance support site  
**Stack:** React 19, Vite, React Router, Node.js, Express, MySQL, JWT, bcrypt, Socket.IO, Multer, Nodemailer, PDFKit

A support desk for freelance DevOps work, internships, and learning requests.

- Visitor submits a JD, task, phone, designation, and budget
- Sign-up / sign-in to track the ticket
- Dashboard shows status and admin replies
- Admin console for replies, status, membership, and live users
- Live chat with file share and screen share
- WhatsApp opens after login

This is the product behind “raise a support request and track it.”

### Alan Tracker
**Stack:** React, Vite, TypeScript, Tailwind, Recharts, Node.js, Express, MySQL, JWT

Vendor-isolated workspace for user onboarding and monthly payment cycles.

- Onboard → In Progress / Hold / Rejected
- Monthly expected amount, split installments, close or continue the cycle
- KPI cards, revenue charts, collection rate, at-risk cycles
- Search, status audit history, mobile sidebar
- Each vendor sees only their own users and payments

### DevOps Empire
**Stack:** React 18, Vite, Node.js, Express, MySQL, JWT, bcrypt

Gamified Linux learning. Missions run in a simulated browser terminal.

- Story realms from navigation through permissions, pipes, processes, networking, and boss incidents
- Challenges generated from templates and parameter variants
- Virtual filesystem, pipes, redirection, globs, history, tab completion
- XP ranks from Villager to DevOps Emperor, plus a city builder and leaderboard
- Roadmap: Bash, Docker, Kubernetes, Ansible, CI/CD realms

### Auto-Mail
**Stack:** React, Vite, Node.js, Express, IMAPFlow, Mailparser, Nodemailer

Recruitment mail desk.

- Reads mailbox threads over IMAP
- Drafts replies from profile, experience, and preference notes
- Keeps a local notes store for the candidate profile
- Built so a recruiter thread can be answered without rewriting the same facts

### SENSEX same-time color match
**Stack:** React, Vite, Node.js, Express, MariaDB / MySQL, Python sync job

Market dashboard over 1-minute SENSEX candles, 09:15 to 15:29 IST.

- Compare candle color between two dates at the same minute
- Match ranking, live capture, next 1 / 5 / 10 minute view
- Gap-up / gap-down view from the same session
- Python sync is idempotent on `candle_time_ist`

This is a data + dashboard build: ingest, store, API, React UI.

### NIFTY to Elasticsearch
**Stack:** Python, Groww API, Elasticsearch, CSV backfill

Pulls NIFTY cash and F&O data into Kibana-friendly indices.

- Flat fields for Discover
- One document per option strike
- Deterministic document IDs so re-runs overwrite
- Indices for quotes, 1-minute candles, and the FO chain

### Watermark Studio
**Stack:** React, Vite, Node.js, Express, Multer, Python, Whisper

Video tool for watermark placement, captions, and voice.

- Drag-and-drop watermark and text blocks
- Caption / VTT sync
- Hindi voice pipeline with Whisper-based timing
- Draft save so a session can be resumed

### Voice to text
**Stack:** Python, MLX Whisper

Local transcription on Apple Silicon. Used to turn recordings and KT audio into text that can become a runbook.

### Self-hosted GitOps lab
**Stack:** Terraform, Ansible, kind, Gitea, Jenkins, local registry, Ingress-NGINX, Argo CD, Prometheus

A full release loop on one machine:

`push → Gitea webhook → Jenkins build → local registry → GitOps commit → Argo CD sync`

Host-backed state, reboot persistence, and a hard split between provision, CI, and GitOps.

### Frappe webpages and CMDB
**Stack:** Frappe / ERPNext, Python, JavaScript, xterm, node-pty

Portal pages linked to CMDB, plus a browser lab with a real terminal. This sits next to production Frappe / CMDB operations work.

### DECTO
**Stack:** React, Node.js

A console over engineering memory. Search runbooks, open notes, and keep ChatGPT export data dark. The vault serves markdown only.

### Alan Desk
**Stack:** React, Node.js

Daily dump of screenshots and meetings. Inbox first, then split by workstream, then promote to tasks.

### Engineering Knowledge
**Stack:** Markdown system

A personal SRE store:

- Inbox for raw dumps
- Runbooks, troubleshooting, architecture, automation, postmortems
- Reusable commands and snippets
- Security, cost, and DR folders

Search first. One canonical home. No secrets.

### Video / screenshot to Git repo
**Stack:** image review workflow

Rebuild a Git or GitLab tree from screenshot frames: folder layout, file contents, and a summary of anything that was only partly visible.

### KIND lab on Mac
**Stack:** kind, Ingress, `/etc/hosts`

Local Kubernetes practice: cluster up, ingress, service pending, host file recovery.

---

## Delivery work, sanitized

These are real support and build streams. Names of clients and internal systems are omitted on purpose.

### Enterprise operations runbooks
Turn PDFs, screenshots, and KT into numbered tasks: certificate renewal, patching, failover, service bounce, file-transfer routes, change windows. One ticket, one runbook. No invented hostnames.

### Data platform production readiness
Airflow on Kubernetes, dbt, Snowflake / Snowpipe, OpenMetadata lineage, EKS, Terraform, Prometheus and Grafana. DAG delivery through Git. Audit-log RCA across UI, cloud logs, and login hooks.

### Multi-cloud Kubernetes platform
Helm charts, Argo CD, progressive delivery, Terraform for EKS and AKS, Karpenter node pools, Kafka operators, graph and Spark workloads, private registry.

### AWS account operations
Terraform for EC2 in an existing VPC, Grafana on EC2, secret handling, restore scripts that actually restore, metrics tickets, dashboard tools.

### Benchmark and lab automation
Ansible inventories, Docker image builds, Azure VMs, pytest, HTML reports. ARM64 is fixed to match the real requirement when x86 already works.

### Policy as code
OPA / Rego libraries for AWS and Azure IaC: encryption at rest, public ACL blocks, IAM least privilege, VPC endpoints, MFA, dashboard sharing, firewall requests. GitHub Actions for policy checks.

### Azure DevOps pipeline libraries
Reusable YAML steps for build, test, deploy, scan, logging, and artifacts. Teams call the shared library for the same pipeline pattern.

### Observability installers
Prometheus, node exporters, snmp_exporter. Bash that already works is cloned into Ansible. Dual OS where the estate needs it. Done means scrape is healthy.

### Database and application support
SQL Server ticket review, safe query notes, standup language, IIS / MSDeploy, SSL from CSR to PFX, Jenkins, Nagios, CDN purge.

### Edge, ingress, and WAF
API gateway version comparison, enterprise ingress notes, meeting prep, rule review.

### Karpenter capacity changes
NodePool checks and the exact instance change requested. The fleet is adjusted to the ticket.

---

## ChatGPT and Cursor working history

A recovered ChatGPT export of **1,764 conversations** (2023–2026) plus Cursor project threads were distilled into an operating memory. That history is why support replies stay specific.

Heavy topics in that history:

- Kubernetes, Helm, AKS, Velero, taints, scheduling
- Prometheus, Grafana, Thanos, Alertmanager, PromQL
- ELK / ECK, ILM, shard allocation, cluster health
- Azure node pools, Key Vault, workload identity, VPN
- Frappe / CMDB / operational SQL
- Airflow, Snowflake, dbt, OpenMetadata
- Ansible installers versus a working Bash script
- Git revert, merge requests, pipeline failures
- Manager updates: what happened, why, impact, status, prevention

The public profile uses the method and the skill map. Raw chats, passwords, and client dumps stay private.

---

## Study bench

Hands-on folders used to keep the stack sharp: AWS, Azure, GCP, Ansible, Bash, Databricks, Docker, ELK, Flask, Frappe, Grafana / Prometheus, Jenkins, Kubernetes, Linux, Metabase, MySQL, PowerShell, Python, TiDB, Terraform, Airflow.

---

## Public boundary

This catalog keeps client names, ticket IDs, hostnames, cluster names, passwords, tokens, kubeconfigs, connection strings, other people’s files, and raw ChatGPT JSON in private notes.

If you want a demo of a product above, ask and I will walk the flow.
