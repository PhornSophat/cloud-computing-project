# Lambda Plan

- **Team:** Team `06`
- **Project name:** Web information retrieval dashboard
- **Team repository URL:** `<your-team-repo-url>`
- **Lab session date:** `<YYYY-MM-DD>`
- **Members present:** `<Member 1, Member 2, ...>`
- **Report written by:** `<Your Name>`

## 1. Our app and where Lambda fits

Our web app retrieves data from given web URLs for job opportunities, upskilling programs, internships, and scholarships, separating local and international items for public users, students, teachers, staff, and admins. Background tasks such as validating or parsing uploaded opportunity batch/export files, moving processed files between prefixes, and writing clean records or logs should run automatically via event-driven Lambda functions rather than blocking users on the web server. Interactive filtering by job title, requirements, location, scholarship country, or program stays on the main web app where users expect immediate responses.

## 2. Event inventory

| # | When ___ happens (the event) | Event source (service and event type) | Function name | Then ___ (what the function does) | Result goes to | Now / Later |
|---|---|---|---|---|---|---|
| 1 | An admin or staff member uploads a source opportunity batch file (CSV/JSON) to `incoming/` | S3 `team06-feeds-<Account ID>`, `PUT` in `incoming/` | `team06-check-batch` | Checks file type and size, copies valid files to `validated/` or invalid ones to `rejected/`, deletes the original from `incoming/`, and logs a summary | S3 `validated/` or `rejected/` prefix + CloudWatch Logs | Now |
| 2 | A validated opportunity batch file lands in `validated/` | S3 `team06-feeds-<Account ID>`, `PUT` in `validated/` | `team06-record-items` | Parses opportunities, normalizes local/international and category fields, and stores structured records | Target database / table + CloudWatch Logs | Now |
| 3 | An admin clicks a manual "Fetch URLs now" action in the dashboard | API Gateway / HTTP request (not yet covered) | `team06-fetch-urls` | Fetches source URLs and queues new job, internship, upskilling, or scholarship entries | Opportunity store + CloudWatch Logs | Later |
| 4 | A scheduled time arrives (such as daily at 00:00) to check source URLs for new scholarships or internships | EventBridge Schedule / cron (not yet covered) | `team06-sync-feeds` | Runs scheduled URL retrieval and records newly discovered opportunities | Opportunity store + CloudWatch Logs | Later |

## 3. The first function we will build

| Item | Our answer |
|---|---|
| Function name | `team06-check-batch` |
| User story it serves | "As an admin or staff member, I want to upload a batch file of job, internship, upskilling, or scholarship records so the system can validate it and keep valid files ready for processing." |
| Trigger | Bucket: `team06-feeds-<Account ID>` · Event type: `PUT` · Prefix filter: `incoming/` · Suffix filter: None (function checks extension/size itself) |
| What it reads from the event | Bucket name (`event['Records'][0]['s3']['bucket']['name']`) and decoded object key (`urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])`) |
| What it does, step by step | 1. Read bucket and decoded key; call `head_object` and skip/log if already missing (`ClientError`) so duplicate events are harmless. 2. Check file extension (`.csv` or `.json`) and byte size limit. 3. Copy to `validated/` if valid or `rejected/` if invalid, delete the source object from `incoming/`, and log one summary line. |
| What it writes, and where | Copied file in `validated/` or `rejected/` inside `team06-feeds-<Account ID>` (with original removed from `incoming/`), plus one log line in CloudWatch Logs |
| Runtime | Python 3.12 |
| Execution role | `LabRole` |
| Memory and timeout | `128` MB, `10` seconds (checking metadata and copying/deleting a small batch file takes well under a second, and 128 MB is sufficient for `boto3` operations) |
| What it writes to CloudWatch Logs | `accepted incoming/opportunities.csv (4120 bytes) -> validated/opportunities.csv` (or `rejected ... -> rejected/...`) |
| What happens if it fails | Lambda retries failed S3-triggered invocations automatically, and the file remains in `incoming/` until a run succeeds |

### Loop check

- Does it write into the bucket that triggers it? **Yes**
- If yes, what stops its own output from starting it again? The trigger uses prefix filter `incoming/` (and `PUT`), while outputs are written to different prefixes (`validated/` and `rejected/`) and the original key in `incoming/` is deleted, so output objects never match `incoming/` and cannot re-trigger the function.

## 4. Event flow

![Event flow for the first function](images/01-event-flow.png)

## 5. Test plan

| # | What we do | What we expect to see |
|---|---|---|
| 1 | Upload a valid `opportunities.csv` file to `incoming/` in `team06-feeds-<Account ID>` | File is copied to `validated/opportunities.csv`, removed from `incoming/`, and one `accepted ... -> validated/...` log line appears in CloudWatch Logs |
| 2 | Upload an invalid file (such as `notes.txt` or an oversized file) to `incoming/` | File is copied to `rejected/notes.txt`, removed from `incoming/`, and one `rejected ... -> rejected/...` log line appears in CloudWatch Logs |
| 3 | Upload a file to `validated/` or `rejected/` directly | `team06-check-batch` does not trigger because its prefix filter is only `incoming/` |

## 6. Evidence (if you built a prototype today)

We did not build or deploy a prototype today; this submission covers the Lambda plan.

## 7. Who did what

| Member | Part of the work today |
|---|---|
| `<Member 1>` | Event hunt for batch ingestion and filtering user stories |
| `<Member 2>` | Designed `team06-check-batch` trigger, loop check, and test plan |
| `<Member 3>` | Drafted Section 1, Section 8 answers, and GitHub PR review |

## 8. Questions

1. **Why is the work of your first function better done by a Lambda function than by the code on your EC2 web server?**
   Validating and sorting uploaded batch files happens asynchronously after upload and does not need to block a user waiting on a page response. Offloading this work to Lambda avoids tying up EC2 web worker capacity during file processing and scales automatically without managing background workers on the server.

2. **Choose one event from your table that would not suit Lambda, or that you marked Later. Why not, or what is missing?**
   Row 3 (`team06-fetch-urls` triggered when an admin clicks a manual fetch action) is marked **Later** because it starts from an HTTP/API request rather than an S3 event covered in Lab 6, so it needs an API trigger setup not yet covered. Interactive dashboard filtering (by job title, requirements, location, scholarship country, or program) is also not a good fit for an S3-triggered Lambda because users are actively waiting on the page for immediate query results.

3. **Fifty users upload a file in the same minute. What does Lambda do, and what would your EC2 web server have to do to handle the same work itself?**
   Lambda invokes concurrent instances of the function side by side to handle the burst of uploads and scales back down when uploads stop. If the EC2 web server handled all of that file validation and moving itself, its CPU, memory, or request queue could get congested during the spike and require manual server sizing or background queue management.

## Before the leader sends

- [ ] Every name follows the naming rules above.
- [ ] The event inventory has at least four rows from at least two user stories.
- [ ] Section 3 is complete, including the loop check.
- [ ] Every picture shows in the Workspace tab of the course website.
- [ ] The pull request is merged into `main`.
- [ ] The Lab 6 resources are deleted, and any prototype function and bucket are either deleted or named by the rules above.
