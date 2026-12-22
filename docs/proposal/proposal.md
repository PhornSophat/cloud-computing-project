# Capstone Project Proposal — OpportunityHub (OppHub)

- **Team:** Team `12`
- **Project Name:** OpportunityHub (OppHub) — Centralized Opportunity Aggregator for Cambodia & Abroad
- **Team Repository URL:** `https://github.com/PhornSophat/cloud-computing-project`
- **Application Codebase URL:** `https://github.com/CheangSeyha/IT-project`
- **AWS Region:** US East (N. Virginia) `us-east-1`
- **Date:** `2026-12-22`
- **Resource Naming Prefix:** `team12-*`
- **Members:** Cheang Seyha, Phorn Sophath, Bunarith Soksim, Ty-168, Luy Lyhor

---

## 1. Problem Statement & Target Users

### 1.1 The Problem

Local and international jobs, internships, upskilling programs, scholarships, and academic school work for Cambodian students are scattered across disconnected job boards, university pages, and social channels. Students spend significant effort manually searching, filtering, and matching opportunities to their skills and graduation timeline, while faculty, staff, and administrators lack a centralized, curated catalog and analytics view of engagement.

### 1.2 Our Solution

**OpportunityHub (OppHub)** is a cloud-hosted monorepo platform (`CheangSeyha/IT-project`) built with a **Next.js 14 + Tailwind CSS** bilingual (EN/KM) frontend, a **FastAPI** backend (`api:8000`), **PostgreSQL 15** (`db:5432`, 6 Alembic migrations), **Meilisearch v1.6** (`http:7700`), and event-driven **AWS Lambda** processing. It aggregates and normalizes listings from public sources (`robots.txt`-compliant crawling), supports sub-second faceted search and weighted **`60/25/15` profile match scoring**, and extracts canonical student skills from uploaded CV PDFs in memory without retaining raw CV files on servers or storage.

### 1.3 Target Users

| User Group | Primary Needs & Actions in OpportunityHub |
|---|---|
| **Public Visitors** | Browse and search public jobs, internships, scholarships, and upskilling programs without creating an account. |
| **Students** | Register/verify via 6-digit OTP email, upload a CV PDF for automatic skill extraction, receive `60/25/15` profile match scores, bookmark listings, and track applications on a Kanban board. |
| **Teachers & Staff** | Publish and curate academic or departmental opportunities and monitor student engagement metrics. |
| **Admins** | Manage RBAC permissions, configure and trigger web crawler sources, curate featured opportunities, and inspect platform analytics (`opportunity_views`, `search_logs`, `bookmarks`, `application_trackers`). |

---

## 2. Committed Features (MVP) & Stretch Goals

### 2.1 Committed Minimum Viable Product (MVP)

Aligned with the Capstone minimum requirements and our existing codebase + [Lambda Plan](../lambda/lambda-plan.md):

1. **End-to-End Application Workflows:** User authentication (JWT + 6-digit OTP email verification), RBAC dashboards, opportunity CRUD and curation, faceted search via Meilisearch v1.6, bookmarks, and application tracking.
2. **Managed Database & Object Storage:** Relational data stored in **Amazon RDS (PostgreSQL 15)** (`db:5432`); ephemeral CV uploads handled in **Amazon S3** (`team12-cv-uploads-<Account ID>`) with strict Block Public Access and a 1-day `incoming/` lifecycle expiration fallback.
3. **High-Availability Web & API Tier (Multi-AZ):** Containerized **FastAPI** backend (`api:8000`) deployed across **at least 2 instances/tasks in 2 Availability Zones** (`us-east-1a`, `us-east-1b`) inside private subnets behind an **Application Load Balancer (ALB)**.
4. **Event-Driven Serverless CV Skill Extraction (`Now`):** **`team12-cv-skill-extractor`** (Python 3.12, `256 MB`, `15 s` timeout, `pypdf`) triggered by `s3:ObjectCreated:Put` on `incoming/*.pdf`. Validates size (`<= 5 MB`) and `%PDF-` header, extracts skills (`<= 30` pages), deletes the raw PDF in `finally:`, writes zero-PII JSON to `processed/<user_id>/<upload_id>.json`, optionally sends an HMAC-SHA256 callback to FastAPI, and enforces 4-layer anti-recursion protection.
5. **Polite Job Crawler Worker:** Containerized **Crawler Worker** (`1 task` in private subnet routing outbound HTTPS via NAT Gateway / Internet Gateway) obeying `robots.txt` and writing deduplicated listings to RDS PostgreSQL.
6. **Infrastructure as Code & Documentation:** All AWS resources defined in **Terraform** in Git (no manual console-only builds), accompanied by architecture diagrams, API documentation, and a reproducible deployment/teardown guide.

### 2.2 Stretch Goals (Phase 2 / Phase 3)

From our [Lambda Plan](../lambda/lambda-plan.md) event inventory and Capstone stretch objectives:

1. **Scheduled Student Alerts (`team12-alert-dispatcher`):** EventBridge Scheduler (`rate(15 minutes)` + daily `cron(0 1 * * ? *)`) + Amazon SES + SQS DLQ (`team12-alerts-dlq`) for EN/KM opportunity digests and 3-day bookmark deadline reminders.
2. **Queue-Backed Distributed Crawler (`team12-crawler-worker`):** Replace single-instance crawling with EventBridge / FastAPI `202 Accepted` → SQS `team12-crawl-queue` → Lambda to eliminate ALB `504` timeouts on manual crawls.
3. **Reliable Search Indexer (`team12-search-indexer`):** SQS `team12-search-sync-queue` → Lambda → Meilisearch batch indexing whenever opportunities are created, updated, deleted, or crawled.
4. **Non-Blocking Transactional Mailer (`team12-transactional-mailer`):** SQS `team12-email-queue` → Lambda → Amazon SES for 6-digit OTP verification emails without blocking FastAPI workers.
5. **CI/CD & Observability:** Automated GitHub/CodePipeline build-and-deploy workflow, Auto Scaling load demonstration, and CloudWatch dashboard/alarms for 5xx errors and latency.

---

## 3. Cloud Architecture

### 3.1 Architecture Diagram

[Explore the architecture in Archboard](https://archboard.rathpisey.site/share/9xsDRQpsT0Naa58Iaqw5dw)

![Architecture diagram](../architecture/architecture.svg)

### 3.2 Tracing One User Action Through the Architecture

**User Action: A student uploads a CV PDF for automatic skill extraction and profile matching.**

1. **Frontend Delivery:** The student's browser loads the bilingual **Next.js 14** UI through **`team12-cdn`** (Amazon CloudFront), served from the **`team12-web`** Amazon S3 bucket.
2. **Presigned URL Request:** When the student selects a CV PDF (`<= 5 MB`), the browser sends `POST /api/v1/auth/cv/upload-url` (HTTPS with JWT) to **`team12-alb`** in the public subnets (`team12-public-a` / `team12-public-b`) of **`team12-vpc`**.
3. **API Authorization:** **`team12-alb`** forwards the request (`HTTP:8000`) to a healthy FastAPI backend instance (**`team12-api-a`** in `team12-app-a` or **`team12-api-b`** in `team12-app-b`), which validates the user session against **`team12-db`** (Amazon RDS PostgreSQL 15, `TCP:5432`) and returns a short-lived presigned S3 `PUT` URL.
4. **Direct Ephemeral Upload:** The browser uploads the PDF directly to **`team12-cv-uploads`** (`s3://team12-cv-uploads-<Account ID>/incoming/<user_id>/<upload_id>.pdf`), keeping large binary payloads off EC2/ECS memory.
5. **Event Trigger:** Amazon S3 asynchronously invokes **`team12-cv-skill-extractor`** (AWS Lambda, Python 3.12, `256 MB`, `15 s`) via `s3:ObjectCreated:Put` (`Prefix: incoming/`, `Suffix: .pdf`).
6. **In-Memory Extraction & Cleanup:** **`team12-cv-skill-extractor`** validates object size and the `%PDF-` header, extracts skills in memory (`pypdf`), deletes the raw PDF in `finally:`, writes zero-PII JSON to `processed/<user_id>/<upload_id>.json`, logs one PII-free summary metric to **`team12-logs`** (**Amazon CloudWatch Logs**), and optionally sends an HMAC-SHA256 webhook to FastAPI to persist `users.cv_skills` in **`team12-db`**.
7. **Matched Opportunity Results:** When the student refreshes their dashboard, **`team12-api-a`/`b`** queries **`team12-search`** (Meilisearch v1.6, `HTTP:7700`) and **`team12-db`** to return ranked **`60/25/15`** matched opportunities.

### 3.3 Architecture Layers & Security Boundaries

- **Edge & Static UI:** **`team12-cdn`** (Amazon CloudFront) caches and serves **Next.js 14** static assets from **`team12-web`** (with **Amazon Route 53** optional; default CloudFront/ALB DNS used if Route 53 is restricted in Learner Lab).
- **Custom VPC (`team12-vpc`, `us-east-1a` & `us-east-1b`):**
  - **Public Subnets (`team12-public-a`, `team12-public-b`):** Host the **Internet Gateway**, **`team12-alb`**, and **`team12-nat`** (NAT Gateway) for private-subnet outbound HTTPS crawls and AWS API calls.
  - **Private Subnets (`team12-app-a`, `team12-app-b`):** Host **`team12-api-a`** and **`team12-api-b`** (`FastAPI`, `api:8000` across 2 AZs), **`team12-search`** (EC2 instance hosting **Meilisearch v1.6** on `http:7700` and the polite **Crawler Worker** routing outbound HTTPS via **`team12-nat`**), and **`team12-db`** (`RDS PostgreSQL 15`, `db:5432`).
- **Security Controls:** Least-privilege Security Groups restrict `api:8000` to **`team12-alb`** only, `db:5432` to **`team12-api-a`/`b`** and **`team12-search`** only, and `http:7700` to **`team12-api-a`/`b`** only. **`team12-cv-uploads`** enforces Block Public Access, a 1-day `incoming/` lifecycle expiration, and a 4-layer anti-recursion guard; **`team12-logs`** records PII-free summary metrics. Execution uses **`LabRole`** in AWS Academy Learner Lab (and a scoped IAM role in production).

---

## 4. AWS Services & Rationale

| AWS Service | Role in OpportunityHub | Why We Chose It | Learner Lab / Scope Note |
|---|---|---|---|
| **Amazon VPC (2 AZs)** | Isolated network with public & private subnets, IGW, and NAT Gateway | Keeps API, search, crawler, and RDS isolated from direct internet access across 2 AZs | Active MVP |
| **Application Load Balancer (ALB)** | HTTPS entry point routing `/api` traffic to Backend API targets | Distributes traffic across >=2 AZs with health checks and TLS termination | Active MVP |
| **Amazon EC2 Auto Scaling / ECS** | Runs containerized FastAPI Backend API (`>=2` tasks), Crawler Worker, and Meilisearch | Provides horizontal scaling and clean Docker container parity with `docker-compose.yml` | Active MVP |
| **Amazon RDS (PostgreSQL 15)** | Managed primary relational database (`db:5432`) | Eliminates manual DB patching/backups while matching our Alembic/SQLAlchemy schema | Single-AZ `db.t3.micro` in Lab |
| **Amazon S3** | Hosts static frontend assets and ephemeral CV uploads (`team12-cv-uploads-<Account ID>`) | Durable, serverless object storage with presigned URLs, lifecycle rules, and S3 event triggers | Active MVP |
| **Amazon CloudFront** | CDN caching and HTTPS delivery for frontend assets | Reduces latency for users and works cleanly with S3 static origins | Active MVP (replaces Amplify if restricted) |
| **AWS Lambda** | Runs `team12-cv-skill-extractor` (Python 3.12, 256 MB, 15 s) | Offloads CPU-bound PDF parsing from HTTP workers and scales to zero when idle | Active MVP (`Now`) |
| **Amazon CloudWatch** | Stores PII-free structured logs and operational metrics/alarms | Centralizes Lambda and container diagnostics without storing student PII | Active MVP |
| **AWS IAM** | Execution permissions (`LabRole` in Learner Lab; least-privilege in production) | Enforces scoped access to S3 prefixes, RDS, and CloudWatch without hardcoded keys | Uses `LabRole` in Learner Lab |
| **Terraform** | Infrastructure as Code definitions for the entire stack | Enables reproducible rebuilds and one-command teardown to protect the $50 Lab quota | Active MVP |
| **Amazon Route 53** | Custom domain DNS routing | Provides friendly DNS aliasing for CloudFront and ALB endpoints | Optional (use CloudFront/ALB DNS if restricted) |
| **EventBridge / SQS / SES** | Scheduled alerts, crawl/search queues, and OTP/digest email delivery | Decouples background loops and eliminates duplicate-email/timeout bottlenecks | Phase 2 / Phase 3 (`Later` stretch) |

---

## 5. Cost Estimate & Budget Management

### 5.1 AWS Pricing Calculator Screenshot

![AWS Pricing Calculator Cost Estimate](./images/01-cost-estimate.png)

### 5.2 Estimated Monthly Baseline (`us-east-1`, On-Demand)

The table below summarizes expected monthly baseline pricing in `us-east-1` for continuous 24/7 operation versus our **AWS Academy Learner Lab ($50 credit limit)** session-based workflow. Verify exact figures in the AWS Pricing Calculator screenshot above before submission.

| Resource | Planned Lab Sizing | Est. 24/7 Monthly Cost (USD) | Learner Lab Cost-Control Strategy |
|---|---|---|---|
| **Backend API + Worker + Search Compute** | 2x `t3.micro` (API across 2 AZs) + 1x `t3.small` (Search/Crawler) or Fargate equivalent | ~$25–$35 / mo | `terraform destroy` at the end of every work session |
| **Application Load Balancer (ALB)** | 1 ALB, minimal LCU traffic | ~$16–$18 / mo | Destroyed between sessions via Terraform |
| **Amazon RDS (PostgreSQL 15)** | `db.t3.micro`, Single-AZ, 20 GB gp3 | ~$13–$15 / mo | Destroyed between sessions; recreate from Alembic migrations |
| **NAT Gateway** | 1 NAT Gateway (outbound crawl & AWS APIs) | ~$32–$35 / mo | **Largest hourly cost driver** — destroy immediately after testing |
| **AWS Lambda (`team12-cv-skill-extractor`)** | `256 MB`, `350 ms` avg, 500–5,000 CVs/mo | **$0.00 / mo** (`~$0.02/mo` post-Free Tier) | Covered by AWS Free Tier (1M requests + 400,000 GB-s) |
| **Amazon S3 + CloudFront + CloudWatch** | `< 1 GB` storage, pilot traffic, PII-free logs | ~$0–$2 / mo | 1-day S3 lifecycle rule on `incoming/` prevents stale storage |
| **Total (if left running 24/7)** | — | **~$86–$105 / mo** | **Exceeds $50 Lab budget if left idle** |
| **Actual Expected Spend (Session-Managed)** | ~2–4 hours per dev/demo session with Terraform teardown | **< $15–$20 total across semester** | Safely within the **$50 AWS Academy Learner Lab** quota |

### 5.2.1 Pricing Assumptions (`us-east-1`, On-Demand)

- **Elastic Load Balancing (`team12-alb`):** 1 Application Load Balancer (`us-east-1`).
- **Amazon EC2 (Compute):** 2 × `t3.micro` (`team12-api-a`, `team12-api-b`) + 1 × `t3.small` (`team12-search` + `team12-crawler`), Linux, On-Demand, `20–30 GB` EBS `gp3`.
- **Amazon RDS (`team12-db`):** 1 × `db.t3.micro` PostgreSQL 15, Single-AZ, `20 GB` `gp3` storage.
- **Amazon VPC (NAT Gateway):** 1 NAT Gateway (`us-east-1`).
- **Amazon S3 (`team12-web`, `team12-cv-uploads`):** `1 GB` standard storage + `20,000` PUT/GET/DELETE requests/month.
- **AWS Lambda (`team12-cv-skill-extractor`):** `5,000` requests/month, `256 MB` memory, `350 ms` average duration (`x86_64`).

### 5.3 Budget Controls

- **Infrastructure Teardown Habit:** Always run `terraform destroy` after every development or testing session and rebuild cleanly with `terraform apply` before demos.
- **Cost Allocation Tags:** Tag all Terraform resources with `Team = "team12"` and `Project = "OpportunityHub"`.
- **S3 Hygiene:** Block Public Access on `team12-cv-uploads-<Account ID>` and enforce a 1-day lifecycle expiration rule on `incoming/` as a safeguard alongside `finally: delete_object`.

---

## 6. Team Roles & Responsibilities

| Member | Track | Responsibilities |
|---|---|---|
| **Cheang Seyha (`e20221098`)** | Backend API & Cloud Infrastructure | FastAPI architecture, `team12-cv-skill-extractor` Lambda, VPC/ALB/RDS Terraform modules, IAM policy design, and proposal integration |
| **Phorn Sophath** | Data Cleaning, Search & Database | RDS PostgreSQL schema/Alembic migrations, Meilisearch v1.6 indexing design (`team12-search-indexer` plan), and team repository maintenance |
| **Bunarith Soksim** | Backend Matching & Alerts | `60/25/15` match scoring service, `team12-alert-dispatcher` design, and API integration testing |
| **Ty-168** | Web Crawling & Frontend UI | Next.js 14 frontend, presigned S3 CV upload UX, and `robots.txt`-compliant Crawler Worker pipeline |
| **Luy Lyhor** | QA, Testing & Documentation | Unit/security test verification (`T1`–`T7`, `S1`–`S6`), Archboard & AWS Pricing Calculator validation, deployment guide, and PR reviews |

> All team members review pull requests into `main` and prepare to explain the end-to-end architecture, security boundaries, and cost trade-offs at demo day.

---

## 7. Main Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **AWS Academy Learner Lab $50 quota exhaustion** | Running NAT Gateway, ALB, EC2, and RDS 24/7 (`~$86–$105/mo`) would deplete credits mid-semester | Define 100% of resources in Terraform, enforce `terraform destroy` after every session, tag all resources (`Team=team12`), and verify billing before/after labs |
| **Learner Lab IAM & service restrictions** | Custom IAM role creation and Route 53/Amplify hosting may be blocked in Lab accounts | Use the pre-existing `LabRole` for compute/Lambda execution and serve the frontend via **`team12-web`** (S3) + **CloudFront** with default DNS fallback |
| **CV PII exposure or S3-to-Lambda recursion loop** | Retaining student PDFs or re-triggering Lambda on `.json` writes could violate privacy or spike invocations | Parse PDFs in memory only, delete raw files in `finally:`, enforce a 1-day `incoming/` lifecycle TTL + Block Public Access, log PII-free summaries, and apply a 4-layer anti-recursion guard (`incoming/`, `.pdf`, `Put` only, code guard) |
| **Multi-AZ private networking & search sync drift** | Misconfigured Security Groups or container restarts can cause 502 errors or stale Meilisearch results | Validate ALB target health and Security Group rules across `us-east-1a`/`us-east-1b`, run Alembic migrations on startup, and keep a Meilisearch reindex script ready until Phase 2 SQS `team12-search-indexer` |
| **External job-site rate limiting or HTML changes** | Aggressive crawling or markup shifts can break ingestion or trigger IP blocks | Enforce `robots.txt` + `2.0 s` polite delay in **`team12-crawler`**, prefer structured RSS/Atom/JSON-LD feeds, and isolate failures per source |

---

## 8. Plan for the Next Milestone

For the next milestone (Core Infrastructure Provisioning & MVP Deployment), the team will stand up the live AWS baseline via Terraform and verify end-to-end functionality across two Availability Zones:

| Owner | Milestone 2 Deliverables |
|---|---|
| **Cheang Seyha (`e20221098`)** | Provision `team12-vpc` (2 AZs, `team12-public-a`/`b`, `team12-app-a`/`b`, IGW, NAT Gateway, Security Groups), `team12-alb`, Multi-AZ compute, and `team12-cv-skill-extractor` S3→Lambda pipeline in Terraform; verify clean `terraform apply` and `terraform destroy`. |
| **Phorn Sophath** | Deploy `team12-db` (RDS PostgreSQL 15) with all 6 Alembic migrations and configure `team12-search` (Meilisearch v1.6) indexing and health verification. |
| **Bunarith Soksim** | Wire FastAPI presigned S3 upload endpoint, optional HMAC callback persistence (`users.cv_skills`), and verify `60/25/15` match scoring against live RDS + Meilisearch. |
| **Ty-168** | Deploy Next.js 14 frontend to `team12-web` (S3 + CloudFront), connect CV upload UI to the presigned S3 `PUT` flow, and verify `team12-crawler` outbound HTTPS crawl via the NAT Gateway. |
| **Luy Lyhor** | Execute end-to-end QA and Lambda unit/security test matrix (`T1`–`T7`, `S1`–`S6`), verify Multi-AZ failover behavior, and update deployment/teardown guides via PR reviews. |
