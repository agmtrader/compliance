# Unfunded Accounts Follow-up

## Business Purpose
Identify open accounts that remain unfunded and send a funding reminder email to the client, with the advisor copied when available.

## Trigger / Frequency
- Trigger: GitHub Actions workflow calls `POST /token` and then `GET /actions/send_unfunded_emails`.
- Frequency: Weekly on Mondays at 14:00 UTC / 8:00 AM Costa Rica time, plus manual workflow dispatch.
- GitHub may delay scheduled starts; retain actual run timestamps. Workflow concurrency queues overlapping scheduled/manual runs without cancelling an active send batch.

## Systems Involved
- `agm-api`
- GitHub Actions
- NAV reporting dataset
- Clients reporting dataset
- AGM accounts, contacts, and advisors data
- Email sending through the Gmail helper

## Roles / Owners
- Primary owner: Andres Aguilar
- Backup owner: Hernan Castro
- Executive oversight: Hernan Castro

## Inputs / Prerequisites
- Latest NAV report
- Latest clients report
- Current accounts table
- Contacts table with client email addresses
- Advisors table with advisor-contact linkage

## Step-by-Step Workflow
1. The scheduled workflow requests an authenticated AGM user token and calls `/actions/send_unfunded_emails`.
2. The API loads NAV data, clients data, accounts data, contacts data, and advisors data.
3. It excludes accounts without a real IBKR account number (blank or `-`) and identifies accounts whose NAV report `Total` is below `0.5` or whose NAV report row is missing. The threshold matches the Accounts page's whole-unit NAV display.
4. Before contact lookup, it removes the account IDs in the explicit exclusion set: `U24289762`, `U26306704`, `U2421560`, `U27640959`, `U8458872`, `U20351921`, `U20405882`, `U20613112`, `U22335324`, `U7115856`, `U11438607`, `U12443091`, `U19565575`, `U2580655`, `U6170355`, `U26450466`, `U26540841`, and `U27090911`. These accounts receive no funding reminder even if their NAV is zero or missing.
5. It filters the remaining candidates to accounts whose client status is `Open`, after trimming whitespace and ignoring case.
6. It merges each candidate account with the clients report `Date Opened`.
7. It calculates business days since the account opened and derives a `notice_number` using five-business-day intervals.
8. It maps each account’s advisor code to an advisor email address by joining advisors to contacts.
9. It merges candidate accounts to the selected contact record. For the explicitly requested joint account `U28420921` only, when that contact has no valid email, it resolves the second holder's stored application external/entity ID to exactly one linked contact with a valid email. A trusted or unrelated linked contact cannot become the fallback. A valid selected email is preserved. No unrelated contact/address or advisor email substitutes for a holder; ambiguous alternatives remain skipped. One reminder is attempted per account.
10. It skips records whose client email is missing or blank.
11. It excludes the following opt-out addresses from the outreach batch, matching case-insensitively after trimming whitespace: `ramirezfumero1995@gmail.com`, `andrealeon.aluz@gmail.com`, `paulbernavidesr@gmail.com`, and `esquivelyrodriguez358@gmail.com`. Additional owner-requested opt-outs are stored as SHA-256 digests of the same trimmed, lowercase email value. On December 1, 2026, the AGM owner requested an additional recipient exclusion using this digest mechanism. An email exclusion applies wherever the address is selected, without changing account or contact linkage.
12. For each remaining contact, it sends a funding notification email in Spanish, optionally copying the advisor.
13. The route returns actual sent/failed/skipped/total counts and per-recipient outcomes; explicit account exclusions are removed before contact selection, while email opt-outs and missing-email recipients remain labelled skipped.

## Outputs / Records Created
- Funding notification emails to qualifying clients
- A response payload listing actual recipient outcomes and reconciled counts
- Workflow logs showing an overview (sent, failed, skipped, and total records) plus expandable per-recipient context/outcome (client, account, email, advisor, aging, notice number)

## Exception Paths / Failure Handling
- Token failure: GitHub workflow exits without calling the route.
- Reporting or database failure: route fails and the workflow returns a non-200 response.
- Missing or blank client email: account is logged and skipped instead of failing the full batch.
- Explicit opt-out email: account is logged and excluded from the batch without sending.
- Missing advisor email: client email still sends with blank CC.
- Email-send failure: record one failure and uncertain delivery, then continue independent recipients without retrying the failed send. Return partial/failed status and actual outcomes. The workflow gives an explicit partial notification; all-failed or fatal runs fail. Sent means the Gmail helper returned successfully, not verified inbox delivery.

## Controls / Verification Points
- Preventive control: only accounts with `Open` status are eligible.
- Preventive control: explicit account and email exclusions prevent reminders to those recipients.
- Preventive control: clients without a nonblank email value are skipped before the send helper runs.
- Detective control: business-day aging and notice-number calculation provide a consistent reminder cadence.
- Detective control: workflow summaries retain the API's recipient outcomes and counts for post-run review.
- Detective control: API outcomes include recipient context and message/error IDs; Actions retains per-recipient results and checks that counts/status match outcomes. Existing squad notifications distinguish partial completion from complete success.

## Evidence to Retain
- GitHub Actions run history for `send_unfunded_emails.yml`
- API logs showing skipped invalid-email records
- API logs showing prepared batch counts and each send attempt, success, exclusion, skip, or failure with client/account/advisor context
- GitHub Actions summary overview showing total sent, failed, skipped, and returned records
- Sent funding-notification emails
- Returned recipient outcomes from the route, including failure IDs and confirmed-send message IDs

## Related Code / Pages / Routes
- Entry surfaces: `agm-api/.github/workflows/send_unfunded_emails.yml`, `agm-api/src/app/tools/private/actions.py`
- Supporting modules: `agm-api/src/components/tools/private/actions.py`, `agm-api/src/components/tools/public/reporting.py`
- Downstream side effects: `agm-api/src/components/clients/accounts.py`, `agm-api/src/utils/connectors/gmail.py`
- Summary renderer: `agm-api/.github/scripts/unfunded_summary.py`

## Last Reviewed
- Status: draft
- Date: 2026-12-01
- Reviewer: Codex, aligned with the current code and requested account/email exclusions
