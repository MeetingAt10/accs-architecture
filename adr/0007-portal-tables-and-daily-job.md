# 0007. Five portal tables and a daily scheduled job

- Status: Proposed
- Date: 2026-12-09
- Extends: [0004](0004-dynamodb-domain-tables.md)

## Context

The approved project proposal adds five portals to ACCS: Request Forms, Laboratory Equipment (for CCS Staff), Capstone Archive, CCS News and a documents hub, and Alumni. Their data does not fit the twelve DOC006 domains:

- Request forms are routed and approved like cases, but they are not grievances, and filers include alumni.
- Laboratory loans have their own life cycle (requested, reserved, borrowed, returned, overdue) and a damage and repair log.
- Capstone papers, news items, documents and alumni profiles are new kinds of records with their own readers.

The Lab Equipment portal also needs reminders on a schedule: one day before an item is due, on the due date, and every day while it is overdue. Nothing in the stack runs on a schedule today; every Lambda invocation is an HTTP request.

## Decision

`templates/database.yaml` adds one table per portal, in the same shape as the domain tables (generic `PK`/`SK` keys, `GSI1` and `GSI2` with projection `ALL`, on-demand, PITR, deletion protection, `DeletionPolicy: Retain`, no TTL):

| Table | Portal |
|---|---|
| `ccs_services` | Request Forms: request types, their form fields and approval steps, requests and their history |
| `ccs_laboratory` | Lab Equipment: items, loans, damage reports and repairs |
| `ccs_archive` | Capstone Archive: approved capstone papers |
| `ccs_news` | CCS News and the documents hub |
| `ccs_alumni` | Alumni: profiles, registrations, tracer surveys and responses |

- The API Lambda gets the same item-level actions on these tables and their indexes as on the eleven business tables, without `Scan`.
- Files for the portals (request attachments, equipment and damage photos, capstone PDFs, news pictures, documents) go in the existing `MaterialsBucket` under `materials/<portal>/...`, so the Lambda's S3 policy (`materials/*`) does not change.
- `templates/api.yaml` adds `DailyJobRule`, an EventBridge rule with `cron(0 23 * * ? *)`: every day at 23:00 UTC, which is 07:00 Philippine time. It invokes the API Lambda with the constant input `{"source":"accs.scheduler","task":"daily"}`. `DailyJobPermission` lets only that rule invoke the function. The backend recognises the event and runs its daily tasks instead of handling an HTTP request (accs-backend `src/jobs.ts`).

## Consequences

- Seventeen tables to back up and monitor instead of twelve. Empty on-demand tables cost nothing beyond storage.
- The backend can be deployed before this change reaches a stack: it never loads a portal table for an ordinary page, and a missing portal table makes only that portal's pages answer `503` ("not set up yet").
- Infrastructure deploys only from `main`. Until this change is merged to `main`, the portals do not work on the dev site and the daily job does not run.
- The daily job shares the API's 29-second timeout and its role. A job that outgrows it moves to its own function.
- The rule exists on both stacks (`accs-dev` and `accs-prod`), so the dev stack also sends reminders to its own accounts.
