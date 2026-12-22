# Lambda Plan — OpportunityHub (Team 12)

- **Team:** Team `12`
- **Project name:** OpportunityHub (OppHub) — Centralized Opportunity Aggregator for Cambodia & Abroad
- **Team repository URL:** `https://github.com/PhornSophat/cloud-computing-project`
- **Application codebase URL:** `https://github.com/CheangSeyha/IT-project`
- **AWS Region:** US East (N. Virginia) `us-east-1`
- **Date:** `2026-12-19`
- **Members:** Cheang Seyha, Phorn Sophath, Bunarith Soksim, Ty-168, Luy Lyhor

---

## 1. Our app and where Lambda fits

### 1.1 Application Overview & Codebase Structure

**OpportunityHub (OppHub)** is our team's IT Project Management web application (`CheangSeyha/IT-project`). It aggregates local and international jobs, internships, upskilling programs, scholarships, and academic school work for public visitors, students, teachers, staff, and admins.

The application is built as a monorepo with a **FastAPI** backend, a **Next.js 14** frontend, **PostgreSQL 15**, and **Meilisearch v1.6**:

```text
IT-project/
├── docker-compose.yml                  # PostgreSQL 15 + Meilisearch v1.6 + FastAPI backend
├── backend/
│   ├── alembic/versions/               # 6 schema migrations (0001_baseline .. 0006_alert_last_sent)
│   └── app/
│       ├── main.py                     # FastAPI app + lifespan background loops
│       ├── core/                       # config.py, database.py, rate_limit.py, security.py
│       ├── models/                     # user.py, email_verification.py, opportunity.py,
│       │                               # tracking.py, analytics.py, scraper.py
│       ├── api/v1/                     # auth.py, opportunities.py, tracking.py,
│       │                               # scrapers.py, search.py, alerts.py
│       └── services/
│           ├── cv_skills.py            # In-memory PDF text extraction & skill matching
│           ├── alerts.py               # Scheduled student alert matching & SMTP digest
│           ├── matching.py             # Weighted 60/25/15 profile match scorer
│           ├── search.py               # SQLAlchemy after_commit -> Meilisearch sync
│           ├── email_verification.py   # 6-digit OTP HMAC verification
│           ├── email.py                # Blocking smtplib SMTP/TLS delivery
│           └── crawler/                # fetcher.py, parsers.py, normalize.py, runner.py, scheduler.py
├── frontend/src/                       # Next.js 14 + Tailwind CSS (EN/KM, RBAC dashboards)
├── lambda/cv-skill-extractor/          # First serverless Lambda function & tests
└── docs/                               # Design, backend audit, testing, and milestone docs
```

### 1.2 Architectural Bottlenecks Found in the Codebase

Auditing the OpportunityHub backend (`CheangSeyha/IT-project`, including `docs/flow/backend-audit.md`) uncovered five background or CPU-heavy workloads currently running inside the FastAPI web process:

1. **CPU-bound PDF parsing inside HTTP worker threads (`backend/app/api/v1/auth.py`, `backend/app/services/cv_skills.py`):**
   - `POST /api/v1/auth/cv` loads up to `CV_MAX_BYTES` (`5 MB`) into API RAM and runs `pypdf.PdfReader` inside `asyncio.to_thread(cv_skills.extract_text, data)`.
   - A dense 30-page or malformed PDF ties up a web worker thread that Python cannot cancel mid-parse, slowing down requests for all concurrent users.
2. **Single-instance in-process alert loop (`backend/app/main.py`, `backend/app/services/alerts.py`):**
   - `alert_loop()` runs inside FastAPI `lifespan()` every `ALERT_CHECK_MINUTES` (`15` minutes). Enabling `ALERTS_ENABLED=True` on more than one EC2/ECS backend instance would send duplicate alert emails to students.
3. **Single-instance crawler scheduler & blocking manual crawl endpoint (`backend/app/services/crawler/scheduler.py`, `backend/app/services/crawler/runner.py`, `backend/app/api/v1/scrapers.py`):**
   - `scheduler_loop()` relies on an in-memory `_locks: dict[int, asyncio.Lock]`, preventing horizontal scaling across multiple backend containers.
   - `POST /api/v1/scrapers/sources/{source_id}/run` executes `run_source()` synchronously inside the HTTP request. Crawling up to `100` detail pages with a `2.0 s` polite delay (`CRAWLER_DELAY_SECONDS`) exceeds `200 s` and triggers ALB/proxy `504 Gateway Timeout` errors.
4. **Fire-and-forget Meilisearch sync (`backend/app/services/search.py`):**
   - SQLAlchemy `after_commit` spawns an untracked `asyncio.create_task(sync_listings(ids))`. Container restarts or direct crawler inserts can leave Meilisearch out of sync until a full startup rebuild.
5. **Blocking SMTP delivery during sign-up (`backend/app/services/email_verification.py`, `backend/app/services/email.py`):**
   - `POST /api/v1/auth/register` and `POST /api/v1/auth/resend-code` open a synchronous `smtplib.SMTP` / `SMTP_SSL` connection (up to `10 s` timeout) before responding to the user's browser.

### 1.3 How We Separated Lambda Workloads from Synchronous API Endpoints

We kept interactive, latency-sensitive operations on the **FastAPI** server and moved workloads to **AWS Lambda** only when they meet all five event-driven criteria:

1. **Non-blocking caller experience:** The user or admin does not need the heavy side effect to finish before receiving an HTTP response.
2. **Spiky or scheduled traffic:** Uploads arrive in bursts (career-fair CV uploads) or on fixed schedules (15-minute alerts, 10-minute crawls).
3. **Removes single-instance state:** Eliminates in-process `asyncio` loops and `_locks` from FastAPI so the web tier can scale horizontally.
4. **Idempotent & retry-safe:** Re-processing the same S3 or SQS event produces the same final output (`processed/<user_id>/<upload_id>.json` overwrite or `dedupe_key` upsert).
5. **Bounded execution:** Completes well within Lambda limits (`15 s` for CV parsing; `<= 180 s` per single-source crawl).

| Workload on FastAPI (Stays Synchronous — Not Lambda) | Reason to Keep on EC2 / ECS behind ALB |
|---|---|
| `POST /api/v1/auth/login`, `/verify-email`, `/me`, `/profile` | Interactive `< 100 ms` request/reply with JWT validation, rate limiting, and immediate UI feedback. |
| `GET /api/v1/opportunities`, `/counts`, `/{id}` | Sub-second faceted filtering (job title, requirements, location, scholarship country, program) + Meilisearch ranking + dynamic `60/25/15` match scoring. |
| `POST/PUT/DELETE /api/v1/opportunities`, `/tracking/bookmarks`, `/applications`, `/curated` | Strict RBAC ownership checks, ACID PostgreSQL transactions, and instant Kanban/curation state updates. |
| `GET /api/v1/tracking/analytics` | Aggregation queries across `opportunity_views`, `search_logs`, `bookmarks`, and `application_trackers` for Staff/Admin dashboards. |

![OpportunityHub Hybrid Event-Driven Architecture](images/hybrid-architecture.png)

> **Resource naming note:** The architecture and sequence diagrams above use the application's short internal prefix (`opphub-*`); all AWS resources in this milestone plan and implementation are provisioned under our team's required prefix (`team12-*`, e.g., `team12-cv-skill-extractor` and `team12-cv-uploads-<Account ID>`).

---

## 2. Event inventory

| # | When ___ happens (the event) | Event source (service and event type) | Function name | Then ___ (what the function does) | Result goes to | Now / Later |
|---|---|---|---|---|---|---|
| 1 | A student uploads a CV PDF to `incoming/<user_id>/<upload_id>.pdf` via a presigned S3 PUT URL | Amazon S3 `team12-cv-uploads-<Account ID>`, `s3:ObjectCreated:Put` (Prefix `incoming/`, Suffix `.pdf`) | `team12-cv-skill-extractor` | Validates key, size (`<= 5 MB`), and `%PDF-` header; extracts text in memory with `pypdf` (`<= 30` pages); matches canonical skills; writes sanitized JSON to `processed/`; optionally sends HMAC callback to FastAPI; deletes raw PDF in `finally:` | S3 `processed/<user_id>/<upload_id>.json` + optional FastAPI callback + CloudWatch Logs | **Now** |
| 2 | A scheduled alert interval arrives (`rate(15 minutes)`) or daily deadline pass (`cron(0 1 * * ? *)`) | Amazon EventBridge Scheduler (`rate(15 minutes)` & daily `cron(0 1 * * ? *)`) | `team12-alert-dispatcher` | Queries RDS `alert_settings`, `opportunities`, and `bookmarks`; scores matches (`60/25/15`); sends EN/KM digests & 3-day deadline reminders via Amazon SES; updates `last_email_alert_at` | Amazon SES + RDS (`alert_settings`) + SQS DLQ (`team12-alerts-dlq`) + CloudWatch Logs | Later |
| 3 | A crawl schedule fires (`rate(10 minutes)`) or an admin triggers `POST /api/v1/scrapers/sources/{id}/run` | Amazon SQS `team12-crawl-queue` (fed by EventBridge or FastAPI `202 Accepted` enqueue) | `team12-crawler-worker` | Runs SSRF-safe, `robots.txt`-compliant crawl with `2.0 s` polite delay; parses RSS/Atom & JSON-LD `JobPosting`; deduplicates via `dedupe_key`; writes listings & `scraper_logs` to RDS; emits `opportunity.changed` | RDS (`opportunities`, `scraper_logs`) + SQS `team12-search-sync-queue` + CloudWatch Logs | Later |
| 4 | An opportunity is created, updated, deleted, or crawled | Amazon SQS `team12-search-sync-queue` (batch size `10`) | `team12-search-indexer` | Reads authoritative listing rows from RDS and pushes batch index updates or deletions to Meilisearch | Meilisearch `opportunities` index + CloudWatch Logs | Later |
| 5 | A new user registers or requests a verification code resend | Amazon SQS `team12-email-queue` (enqueued by FastAPI auth endpoints) | `team12-transactional-mailer` | Sends the 6-digit HMAC OTP verification email via Amazon SES (`SendEmail`), freeing FastAPI from `10 s` synchronous SMTP waits | Amazon SES + CloudWatch Logs | Later |

---

## 3. The first function we will build

| Item | Our answer |
|---|---|
| **Function name** | `team12-cv-skill-extractor` |
| **User story it serves** | *"As a student, I want to upload my CV PDF to get automatic skill suggestions without slowing down the web app or storing my raw CV file on servers."* |
| **Trigger** | Bucket: `team12-cv-uploads-<Account ID>` · Event type: `s3:ObjectCreated:Put` (**PUT only**) · Prefix filter: `incoming/` · Suffix filter: `.pdf` |
| **What it reads from the event** | Bucket name (`record["s3"]["bucket"]["name"]`), URL-decoded object key (`urllib.parse.unquote_plus(record["s3"]["object"]["key"])`), and reported object size (`record["s3"]["object"].get("size")`) |
| **What it does, step by step** | 1. Verify the decoded key starts with `incoming/` and ends with `.pdf` (skip immediately if not).<br>2. Parse `incoming/<user_id>/<upload_id>.pdf` (falling back to `user_id="unknown"` for flat console uploads) and reject path-traversal characters (`..`, `.`, `\`, control chars) with `error_reason="invalid_key"`.<br>3. Check `reported_size > 5,000,000` before `get_object`; download bytes via `s3.get_object()` and re-check actual byte length.<br>4. Extract text in memory using `pypdf.PdfReader` (`<= 30` pages, `<= 200,000` chars), rejecting non-PDFs (`not_pdf`), encrypted PDFs (`encrypted`), corrupt files (`parse_error`), and scanned image-only PDFs with `< 20` chars (`no_text`).<br>5. Normalize text (`NFKC` + whitespace collapse) and match longest-first whole-word regexes against OpportunityHub's `BASE_SKILLS`, `RELATED_SKILLS`, and `ALIASES` (excluding `NEVER_MATCH` ambiguous words like `go` and `it`), then `del text, data`.<br>6. In `finally:`, delete the raw PDF from `incoming/` via `s3.delete_object()`.<br>7. Write sanitized JSON to `processed/<user_id>/<upload_id>.json`, optionally POST HMAC-SHA256 webhook to `CALLBACK_URL`, and emit one PII-free structured log line. |
| **What it writes, and where** | Sanitized JSON object at `processed/<user_id>/<upload_id>.json` in `team12-cv-uploads-<Account ID>`, optional HMAC-signed callback to FastAPI (`users.cv_skills`), and one CloudWatch Logs line (with raw PDF deleted from `incoming/`). |
| **Runtime & Architecture** | `Python 3.12` · `x86_64` · Handler: `lambda_function.lambda_handler` · Dependency: `pypdf>=5.0,<8` (`boto3` built into runtime) |
| **Execution role** | `LabRole` (AWS Academy Learner Lab) / Least-privilege custom IAM role in production (policy below) |
| **Memory, timeout & concurrency** | `256 MB` memory (handles 5 MB PDFs in memory cleanly), `15 seconds` timeout, Reserved concurrency `10` |
| **Function code path** | `lambda/team12-cv-skill-extractor/lambda_function.py` (planned build path) |
| **What it writes to CloudWatch Logs** | One PII-free structured metric line, e.g. `cv.processed user_id=42 upload_id=cv-20261219 status=ok pages=2 skills_found=6 error_reason=None duration_ms=142` (or `cv.skipped` / `cv.rejected_invalid_key`) |
| **What happens if it fails** | Validation/extraction failures (`not_pdf`, `too_large`, `encrypted`, `no_text`, `parse_error`) are caught cleanly, the raw PDF is deleted in `finally:`, and `status="rejected"` JSON is written to `processed/`. Unexpected AWS/network errors cause Lambda to retry twice asynchronously, while a 1-day S3 Lifecycle rule on `incoming/*` guarantees no raw CV ever persists. |

### Loop check

- **Does it write into the bucket that triggers it?** **Yes** — it writes `processed/<user_id>/<upload_id>.json` into `team12-cv-uploads-<Account ID>`.
- **If yes, what stops its own output from starting it again?** Four independent safeguards prevent infinite recursion:
  1. **Prefix isolation:** The S3 trigger listens only to `Prefix: incoming/`, whereas output files are written under `processed/`.
  2. **Suffix isolation:** The S3 trigger listens only to `Suffix: .pdf`, whereas output files use `.json`.
  3. **Event type isolation:** The trigger listens only to `s3:ObjectCreated:Put` (**PUT only**, never `s3:ObjectCreated:*` / Copy).
  4. **Code-level guard:** `_process_record()` explicitly returns `status="skipped"` with zero S3 API calls if a key does not start with `INCOMING_PREFIX` and end with `.pdf`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `INCOMING_PREFIX` | `incoming/` | Prefix monitored for uploaded student PDFs |
| `PROCESSED_PREFIX` | `processed/` | Output prefix for sanitized skill-suggestion JSON files |
| `MAX_PDF_BYTES` | `5000000` | Matches backend `settings.CV_MAX_BYTES` (`5 MB`) |
| `MAX_PAGES` | `30` | Matches backend `settings.CV_MAX_PAGES` |
| `MAX_TEXT_CHARS` | `200000` | Matches backend `settings.CV_MAX_TEXT_CHARS` |
| `MAX_SUGGESTIONS` | `40` | Matches backend `cv_skills.MAX_SUGGESTIONS` |
| `DELETE_SOURCE_OBJECT` | `true` | Deletes the raw PDF from `incoming/` in `finally:` |
| `CALLBACK_URL` | `""` | Optional FastAPI internal endpoint to persist `users.cv_skills` in RDS |
| `CALLBACK_HMAC_SECRET` | `""` | Secret used to sign `X-OppHub-Signature: sha256=<hmac>` |

### IAM Permissions (Learner Lab vs. Production Least Privilege)

In **AWS Academy Learner Lab**, custom IAM role creation is restricted, so we attach the pre-existing **`LabRole`**. In **Production**, the function uses a dedicated role scoped strictly to `incoming/*`, `processed/*`, and its CloudWatch log group:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadAndDeleteIncomingCVs",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::team12-cv-uploads-<ACCOUNT_ID>/incoming/*"
    },
    {
      "Sid": "WriteProcessedSkillResults",
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::team12-cv-uploads-<ACCOUNT_ID>/processed/*"
    },
    {
      "Sid": "WriteCloudWatchLogs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:/aws/lambda/team12-cv-skill-extractor:*"
    }
  ]
}
```

### Input Event & Output JSON Schemas

**Input S3 Event (`test_event.json`):**

```json
{
  "Records": [
    {
      "eventVersion": "2.1",
      "eventSource": "aws:s3",
      "awsRegion": "us-east-1",
      "eventTime": "2026-12-19T08:30:00.000Z",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": { "name": "team12-cv-uploads-742264501749" },
        "object": { "key": "incoming/42/cv-20261219.pdf", "size": 102400 }
      }
    }
  ]
}
```

**Output Result written to `s3://team12-cv-uploads-<Account ID>/processed/42/cv-20261219.json`:**

```json
{
  "status": "ok",
  "user_id": "42",
  "upload_id": "cv-20261219",
  "source_filename": "cv-20261219.pdf",
  "pages": 2,
  "suggested_skills": ["AWS", "Docker", "FastAPI", "PostgreSQL", "Python", "React"],
  "skills_count": 6,
  "error_reason": null,
  "error_detail": null,
  "processed_at": "2026-12-19T08:30:01.142000+00:00",
  "request_id": "a1b2c3d4-5678-90ef-1234-567890abcdef"
}
```

### Failure Modes, Privacy & Retry Matrix

| Scenario | Error Reason / Behavior | Raw PDF Deleted? | Lambda Retry? |
|---|---|---|---|
| Key contains path traversal (`..`, `.`, `\`, control chars) | `status="rejected"`, `error_reason="invalid_key"`, no `processed/` write | Yes (deleted immediately) | No (handled cleanly) |
| Non-PDF file uploaded with `.pdf` extension | `status="rejected"`, `error_reason="not_pdf"` | Yes (`finally:`) | No (handled cleanly) |
| File larger than `5 MB` (event size or actual body) | `status="rejected"`, `error_reason="too_large"` | Yes (`finally:`) | No (handled cleanly) |
| Password-protected PDF | `status="rejected"`, `error_reason="encrypted"` | Yes (`finally:`) | No (handled cleanly) |
| Scanned image-only PDF (`< 20` extracted chars) | `status="rejected"`, `error_reason="no_text"` | Yes (`finally:`) | No (handled cleanly) |
| Corrupted PDF structure | `status="rejected"`, `error_reason="parse_error"` | Yes (`finally:`) | No (handled cleanly) |
| Duplicate S3 delivery (at-least-once) | Idempotent overwrite of `processed/<user_id>/<upload_id>.json` | Yes | Safe |
| Transient S3/network outage | Uncaught client exception → Lambda retries twice asynchronously | 1-day S3 Lifecycle cleans up | Yes (2 retries) |
| Privacy leak check in CloudWatch & JSON | **Zero** student names, emails, phones, addresses, or raw CV text | Always | N/A |

### Packaging & Terraform Deployment Reference

```bash
cd lambda/team12-cv-skill-extractor
mkdir -p build
pip install -r requirements.txt -t build/
cp lambda_function.py build/
cd build && zip -r ../team12-cv-skill-extractor.zip .
```

```hcl
data "aws_caller_identity" "current" {}
data "aws_iam_role" "lab_role" { name = "LabRole" }

resource "aws_s3_bucket" "cv_uploads" {
  bucket = "team12-cv-uploads-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_public_access_block" "cv_uploads" {
  bucket                  = aws_s3_bucket.cv_uploads.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "cv_incoming_ttl" {
  bucket = aws_s3_bucket.cv_uploads.id
  rule {
    id     = "expire-incoming-pdfs"
    status = "Enabled"
    filter { prefix = "incoming/" }
    expiration { days = 1 }
  }
}

resource "aws_lambda_function" "cv_skill_extractor" {
  filename                       = "team12-cv-skill-extractor.zip"
  function_name                  = "team12-cv-skill-extractor"
  role                           = data.aws_iam_role.lab_role.arn
  handler                        = "lambda_function.lambda_handler"
  runtime                        = "python3.12"
  memory_size                    = 256
  timeout                        = 15
  reserved_concurrent_executions = 10
  source_code_hash               = filebase64sha256("team12-cv-skill-extractor.zip")
}

resource "aws_lambda_permission" "allow_s3" {
  statement_id  = "AllowS3Invoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.cv_skill_extractor.function_name
  principal     = "s3.amazonaws.com"
  source_arn    = aws_s3_bucket.cv_uploads.arn
}

resource "aws_s3_bucket_notification" "cv_put_trigger" {
  bucket     = aws_s3_bucket.cv_uploads.id
  depends_on = [aws_lambda_permission.allow_s3]
  lambda_function {
    lambda_function_arn = aws_lambda_function.cv_skill_extractor.arn
    events              = ["s3:ObjectCreated:Put"]
    filter_prefix       = "incoming/"
    filter_suffix       = ".pdf"
  }
}
```

### Cost Estimation (`team12-cv-skill-extractor` in `us-east-1`)

Assuming `256 MB` (`0.25 GB`) memory and `350 ms` (`0.35 s`) average execution duration per CV upload:

| Monthly Volume | Requests | Compute (GB-seconds) | S3 Operations (`PUT`+`GET`+`PUT`+`DEL`) | AWS Free Tier Coverage | Estimated Monthly Cost |
|---|---|---|---|---|---|
| **500 CVs / month** (Campus Pilot) | `500` | `500 × 0.25 × 0.35 = 43.75 GB-s` | `2,000` requests (`~0 GB` retained) | 1M requests + 400,000 GB-s Free Tier | **`$0.00 / month`** |
| **5,000 CVs / month** (Peak Career Fair) | `5,000` | `5,000 × 0.25 × 0.35 = 437.5 GB-s` | `20,000` requests (`~5 MB` JSON) | 1M requests + 400,000 GB-s Free Tier | **`$0.00 / month`** (post-free-tier: `~$0.02/mo`) |

---

## 4. Event flow

### 4.1 First Function Flow: CV Upload → S3 Event → `team12-cv-skill-extractor`

![CV Upload S3-to-Lambda Event Flow](images/cv-upload-sequence.png)

> **Diagram label note:** The sequence diagram uses the app short prefix (`opphub-*`); in AWS this deploys as `team12-cv-uploads-<Account ID>` and `team12-cv-skill-extractor`.

1. Student browser requests a short-lived presigned S3 `PUT` URL from FastAPI (`POST /api/v1/auth/cv/upload-url` with JWT).
2. Browser uploads the PDF directly to `s3://team12-cv-uploads-<Account ID>/incoming/<user_id>/<upload_id>.pdf` (`<= 5 MB`), bypassing EC2/FastAPI memory.
3. Amazon S3 asynchronously fires `s3:ObjectCreated:Put` (`Prefix: incoming/`, `Suffix: .pdf`) to invoke `team12-cv-skill-extractor`.
4. Lambda validates the key and size, extracts text in memory with `pypdf` (`<= 30` pages), matches canonical skills with word-boundary regexes, deletes raw `text` and `data`, removes the raw PDF from `incoming/` inside `finally:`, writes zero-PII skill JSON to `processed/<user_id>/<upload_id>.json`, optionally signs an HMAC-SHA256 webhook to FastAPI, and logs one PII-free summary line to CloudWatch Logs.

### 4.2 Planned Phase 2 & 3 Flows (`Later` Events)

![Scheduled Alerts and Distributed Crawler / Search Sync Flows](images/alerts-and-crawler-flows.png)

> **Diagram label note:** Diagram nodes labeled `opphub-*` map to our `team12-*` resource names (`team12-alert-dispatcher`, `team12-crawler-worker`, `team12-search-indexer`, `team12-crawl-queue`, `team12-search-sync-queue`).

- **Flow B — Scheduled Alerts (`team12-alert-dispatcher`):** EventBridge Scheduler triggers on `rate(15 minutes)` (preserving `instant`, `daily`, and `weekly` user preferences) and daily `cron(0 1 * * ? *)` for 3-day bookmark deadline reminders. Lambda queries RDS, runs the `60/25/15` scorer, sends EN/KM emails via Amazon SES, and updates `last_email_alert_at` per student; failures route to `team12-alerts-dlq`.
- **Flow C — Distributed Crawler & Search Indexer (`team12-crawler-worker` + `team12-search-indexer`):** EventBridge or an Admin `POST /api/v1/scrapers/sources/{id}/run` enqueues `{ "source_id": 5 }` into `team12-crawl-queue` (returning `202 Accepted` immediately). `team12-crawler-worker` processes one source per invocation with SSRF protection, `robots.txt` compliance, and `2.0 s` polite delays, saves listings to RDS, and publishes changed IDs to `team12-search-sync-queue`, where `team12-search-indexer` batches updates to Meilisearch.

---

## 5. Test plan

Planned verification cases for `team12-cv-skill-extractor` (covering functional behavior and security boundaries):

| # | Test Case | What we do | What we expect to see |
|---|---|---|---|
| **T1** | Valid CV extraction & cleanup | Upload valid PDF at `incoming/42/cv-20261219.pdf` with `"Python, postgres, React.js, Docker, AWS"` | `status="ok"`, raw PDF deleted from `incoming/`, `processed/42/cv-20261219.json` contains `["AWS", "Docker", "PostgreSQL", "Python", "React"]`, CloudWatch logs `cv.processed ... status=ok` |
| **T2** | Word-boundary guard | Upload PDF containing `"I love JavaScript and plan to go to school in IT department."` | Extracts `["JavaScript"]` only (`Java`, `Go`, and `IT` are excluded) |
| **T3** | Non-PDF payload | Upload plain text bytes named `incoming/99/bad.pdf` | Raw PDF deleted; `processed/99/bad.json` has `status="rejected"`, `error_reason="not_pdf"` |
| **T4** | Oversized event size gate | Send event with `size=5000001` for `incoming/99/huge.pdf` | Rejected before `s3.get_object()` is called; source deleted; `error_reason="too_large"` |
| **T5** | Anti-recursion guard | Send event for `processed/42/cv-20261219.json` | Returns `status="skipped"` with zero S3 `get`/`put`/`delete` calls |
| **T6** | URL-encoded flat Learner Lab key | Send event for `incoming/sample+cv.pdf` | Decodes to `incoming/sample cv.pdf`, sets `user_id="unknown"`, writes `processed/unknown/sample cv.json` |
| **T7** | Scanned & encrypted PDFs | Upload blank PDF (`incoming/7/scan.pdf`) and password-locked PDF (`incoming/8/locked.pdf`) | Both deleted from `incoming/`; outputs record `error_reason="no_text"` and `error_reason="encrypted"` |
| **S1** | Spoofed event size check | Send `size=100` in event metadata with `> 5 MB` actual object body | Body length check blocks processing (`error_reason="too_large"`) and deletes source object |
| **S2** | Non-incoming / non-PDF keys | Send `processed/42/out.pdf`, `incoming/42/script.exe`, `incoming/42/cv.pdf.json`, `other/incoming/42/cv.pdf` | All 4 return `status="skipped"` with zero S3 calls |
| **S3** | Zero-PII logs & JSON output | Upload CV containing student name, phone, email, street address, and `Python, SQL` | Neither CloudWatch logs nor `processed/` JSON contains any name, phone, email, or address |
| **S4** | HMAC callback signature | Configure `CALLBACK_URL` and `CALLBACK_HMAC_SECRET` | Outgoing POST carries exact `X-OppHub-Signature: sha256=<hmac>` computed over payload bytes |
| **S5** | Empty records & corrupt PDF cleanup | Invoke with `{}` and with corrupt `%PDF-1.4` bytes while callback fails | Empty event returns `{"processed": 0, "results": []}`; corrupt PDF writes `parse_error`, omits HMAC header when unset, and deletes raw PDF |
| **S6** | S3 key path-traversal guard | Send `incoming/..%2F99/cv.pdf`, `incoming/42/..%2Fevil.pdf`, `incoming/./42/cv.pdf`, `incoming/42/..\99\cv.pdf` | All 4 return `error_reason="invalid_key"`, delete incoming key, and perform zero `put_object` writes |

---

## 6. Evidence (if you built a prototype today)

We did not deploy a prototype to AWS today; this submission covers the complete Lambda plan and build specification for `team12-cv-skill-extractor` (referencing our OpportunityHub codebase in `CheangSeyha/IT-project`). No Lab 6 or prototype resources remain active in AWS Learner Lab.

---

## 7. Who did what

| Member | Track | Part of the work |
|---|---|---|
| **Cheang Seyha (`e20221098`)** | Backend API & Cloud Infrastructure | Designed and implemented `team12-cv-skill-extractor`, Terraform deployment config, IAM least-privilege policy, and consolidated the unified Part B report |
| **Phorn Sophath** | Data Cleaning, Search & Database | Designed `opportunity.changed` → `team12-search-indexer` Meilisearch sync flow, database alignment, and repository setup |
| **Bunarith Soksim** | Backend Matching & Alerts | Designed `alerts.dispatch.due` → `team12-alert-dispatcher` flow (`60/25/15` scoring + 3-day bookmark deadline reminders) |
| **Ty-168** | Web Crawling & Frontend UI | Designed `team12-crawler-worker` SQS pipeline and frontend presigned-PUT CV upload workflow |
| **Luy Lyhor** | QA, Testing & Project Management | Verified unit & security test matrix (`T1`–`T7`, `S1`–`S6`), loop-check invariants, and PR review |

---

## 8. Questions

1. **Why is the work of your first function better done by a Lambda function than by the code on your EC2 web server?**
   Extracting text from a multi-page PDF with `pypdf` is CPU-bound and runs inside `asyncio.to_thread()` on FastAPI, where Python cannot cancel a slow or malformed 30-page parse mid-flight. Running `team12-cv-skill-extractor` on AWS Lambda triggered directly by S3 removes up to 5 MB file uploads and PDF parsing completely from EC2 memory and worker threads, isolates failures per upload, and enforces zero-CV-retention (`finally: delete_object`) automatically.

2. **Choose one event from your table that would not suit Lambda, or that you marked Later. Why not, or what is missing?**
   Row 3 (`team12-crawler-worker`, triggered by EventBridge or Admin crawl requests) and Row 2 (`team12-alert-dispatcher`) are marked **Later** because they require **Amazon SQS**, **EventBridge Scheduler**, **Amazon SES**, and **VPC-to-RDS** networking that go beyond the S3-to-Lambda trigger pattern covered in Lab 6. Meanwhile, interactive dashboard endpoints such as `GET /api/v1/opportunities` (filtered search across Meilisearch + live `60/25/15` profile scoring) do **not** suit an asynchronous S3-triggered Lambda because users are actively waiting on the UI for sub-second query responses.

3. **Fifty users upload a file in the same minute. What does Lambda do, and what would your EC2 web server have to do to handle the same work itself?**
   With S3-to-Lambda, AWS Lambda automatically spawns parallel execution environments (capped cleanly by `reserved_concurrent_executions = 10` so burst traffic never exhausts account concurrency) to parse the 50 CVs concurrently and scales back to zero when the career-fair burst ends. If the EC2 FastAPI web server handled all 50 uploads itself, it would receive up to 250 MB of raw PDF streams through HTTP workers and saturate its thread pool and CPU parsing PDFs—degrading login, search, and tracking response times for every other user unless we manually provisioned bigger EC2 instances and an external worker queue (e.g., Celery + Redis).

---

## Before the leader sends

- [x] Every name follows the naming rules (`team12-cv-skill-extractor`, `team12-cv-uploads-<Account ID>`, etc.).
- [x] The event inventory has at least four rows (5 rows covering CV upload, alerts, crawling, search indexing, and verification emails).
- [x] Section 3 is complete, including the loop check, IAM permissions, failure matrix, and buildable code.
- [x] Every picture is in `docs/lambda/images/` and linked cleanly in `docs/lambda/lambda-plan.md`.
- [x] Only one complete `lambda-plan.md` exists under `docs/lambda/` with all pictures in `docs/lambda/images/`.
- [ ] Push through a pull request, have another team member review and merge into `main`, then press **Send** on **Team → Milestones → Lambda plan** on the course website.
- [ ] Confirm Lab 6 resources are deleted in AWS Learner Lab before final submission.
