# Daily IBKR Details Backup and Reporting Feed

## Business Purpose
Provide a backed-up dataset of IBKR account details, including account metadata, financial information, and account-holder associations, for downstream review and analysis workflows.

## Trigger / Frequency
- Trigger: The daily Clients ETL refreshes the backup and resource copy; reporting routes and Dashboard pages read the stable resource on demand.
- Frequency: Daily ETL configured for midnight Costa Rica (06:00 UTC), subject to scheduler delays, plus on-demand consumption.

## Systems Involved
- `agm-api`
- Google Drive reporting resources
- `agm-dashboard` review pages that consume the dataset

## Roles / Owners
- Primary owner: Andres Aguilar
- Backup owner: Hernan Castro
- Executive oversight: Hernan Castro

## Inputs / Prerequisites
- Latest IBKR details backup file stored in the reporting resources location
- Working Google Drive access

## Step-by-Step Workflow
1. During Clients ETL extract, `extract_account_details_backup` reads the most recent file from the account-details backup folder.
2. It refreshes the union of internal IBKR accounts and prior-backup accounts using validated master mappings; a prior broker response may supply a missing internal master. Missing or unsupported masters, the configured root master and previously confirmed delinked accounts are explicitly skipped; conflicting mappings and malformed identities remain failures. A skip is not a fresh result.
3. For an HTTP 403 only, try one additional read using the other configured credential set. Both attempts share the existing pacing and bounded request deadlines. Other statuses, transport/authentication errors and identity/master mismatches do not trigger fallback. Validate the exact account ID and original expected parent regardless of which credential grants access; record credential/status attempts in the private overview without changing database mappings.
4. Replace previous details only after successful validation. Otherwise retain last-good details with explicit stale metadata; do not invent details for failures without a previous record. Exact-identity broker delinking tombstones remain separately skipped and historical. Publish the details backup and companion refresh report through the existing extract path.
5. The transform stage selects the most recent backup and replaces the stable `ibkr_account_details.json` resource.
6. The reporting helper `get_ibkr_details` reads the stable resource and exposes it through the reporting layer.
7. Dashboard pages use the resource for account dates, financial information, applicant type, associated-person roles, fee templates, and other account context.

## Outputs / Records Created
- Daily backup dataset of IBKR details
- API responses consumed by Dashboard workflows
- Derived review rows on downstream pages

## Exception Paths / Failure Handling
- Per-account refresh failure: retain prior details as stale when present, otherwise leave details absent; record the explicit failure and continue other accounts.
- Missing or stale backup file: downstream review pages may fail to load or may produce incomplete classifications.
- Google Drive access failure: the reporting helper cannot provide the dataset.
- Clients ETL reports completed runs with account or stage errors as completed with errors; fatal runner or infrastructure failures fail the job. The legacy manual API may still return HTTP 200 for partial results. See process 04 for the current job controls.

## Controls / Verification Points
- Detective control: Dashboard review workflows rely on the same backed-up source rather than ad hoc manual extraction.
- Detective control: downstream pages can be cross-checked against the latest backup date when investigating review anomalies.

## Evidence to Retain
- Latest IBKR details backup file
- Reporting API logs for `get_ibkr_details`
- Dashboard reviews that consume the backup

## Related Code / Pages / Routes
- Entry surfaces: `agm-api/.github/workflows/etl_clients.yaml`, `agm-api/src/components/tools/private/etl.py`, `agm-api/src/components/tools/public/reporting.py`
- Supporting modules: `agm-dashboard/src/components/dashboard/tools/private/reporting/accounts-audit/AccountsAuditReport.tsx`
- Downstream consumers: Accounts Audit and other account-analysis workflows

## Last Reviewed
- Status: draft
- Date: 2026-07-15
- Reviewer: Codex current-state code review

## Historical accepted coverage and cloud execution — superseded

On 2026-10-14 the owner accepted a known incomplete account-coverage baseline. That historical baseline is not the current job completion gate: captured processing errors now yield `completed_with_errors`, and terminal evidence and fatal errors remain subject to the workflow's checks. Raw partial status and stale/absent evidence remain visible. The job retains terminal overviews in private GCS and companion details reports in Drive. Current follow-up is tracked in API #86.

## Credential fallback — October 29, 2026

One alternate credential read after HTTP 403 applies only to eligible supported-master details reads. Unsupported-parent cases remain unresolved pending IBKR guidance; fallback must not relabel their actual parents. Missing-master accounts are skipped visibly rather than treated as successful refreshes. Source review alone does not establish the current hosted job configuration or broker outcomes.

The current Clients policy supersedes the historical accepted-baseline gate above: all stages are attempted; captured processing errors yield `completed_with_errors`, while fatal runner/infrastructure or terminal-evidence failures still fail. Completion never certifies full freshness.

## Owner-directed refresh exclusions — November 3, 2026

Supersedes the earlier missing/unsupported-master failure classification. Accounts without a usable master (including no master in prior broker details) and unsupported parent mappings, including the two known nested-STL cases, are skipped before broker requests. Reasons and counts remain visible separately from failures/freshness; they are not classified as closed or successfully refreshed. Unsupported mappings remain deferred pending IBKR guidance and no parent mapping is rewritten. Conflicting mappings and malformed identities remain failures.

Previously broker-confirmed delinked accounts are skipped before repeat reads only when the prior refresh metadata retains the account_delinked reason and a valid nonfuture delinking date. New exact-identity delinking tombstones retain the existing validation. Historical details remain stale with last-success and delinking evidence; no deletion occurs. Eligible HTTP 403 accounts can try the alternate credential. The source also explicitly skips the configured root master as described below; independent hosted verification remains separate.

### Root master exclusion — November 3, 2026

The source excludes the configured FD root account itself as `root_master_account`, reports it separately and retains any historical record as stale. This does not accept a parentless response as fresh or relax exact identity/parent validation for subaccounts. Earlier population and HTTP 403 counts were point-in-time observations, not current coverage. Inspect a current run and its private overview for present outcomes.
