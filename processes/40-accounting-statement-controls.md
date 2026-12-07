# Bank and IBKR Accounting Statement Controls

## Purpose and frequency
On demand, authorized staff review original monthly statements, backup coverage and reconciliation for a selected year and account. Dashboard calls this page **Statements** (`/statements`); the older `/accounting-statements` route is retained for existing links.

## Sources and access
The API's `/reporting/accounting_statements` routes require `all` scope. The service reads the account register and controlled Google Drive originals. The register is revisioned; concurrent or stale edits are rejected. Staff can update account settings and upload originals through authorized routes. These are real Drive writes and are not performed merely by opening or reviewing the report.

## Review
1. Select the year and accounts; inventory loading and failures are shown per account. Completed months in an account's lifecycle are evaluated, while current and future months are not yet due.
2. Review pending and completed months. Backup completeness and financial reconciliation are separate: a month requires both to be audit-ready. Missing, ambiguous, partial, unreadable or unsupported originals remain exceptions.
3. Open a month to review original sources, transactions, statement totals and reconciliation, including continuity to the prior month where applicable. The API uses deterministic institution-specific parsers. IBKR transactions use the original CSV; bank summaries use native PDF text only, with the existing 25 MiB file limit. Accounting performs no OCR and makes no calls to an OCR provider when loading the list, opening or checking a month, refreshing, uploading or downloading originals. A scanned bank summary with insufficient native text remains an explicit review exception. It does not infer missing financial values.
4. An authorized operator can upload a missing original, select a source where applicable, refresh and repeat the review. Uploads retain original bytes and integrity receipts. Download individual originals or an annual ZIP with a manifest; an incomplete bundle is labeled accordingly.
5. Record the review and unresolved items in the existing operational case record. An application status is not an independent auditor's approval, and this process does not automatically send originals to auditors.

## Failure and evidence
Report/source failures and unresolved account periods remain visible; missing inputs are not treated as zero or successful reconciliation. Preserve the source originals, selected account and period, review outcome, exceptions and owner. The annual manifest identifies included files and incomplete coverage; it is not a certification of historical immutability.

If a bank PDF has insufficient readable text, analysis reports that automatic OCR is disabled and asks for a PDF with selectable text or manual review of the original. Scanned PDF upload validation fails before writing to Drive. An unreadable statement must not be recorded as successful reconciliation. Contact-document OCR remains a separate workflow under process 31.

## Source and verification status
Updated November 30, 2026 for the owner-directed removal of automatic accounting OCR. This describes source behavior, not an independently verified deployment or an authenticated financial reconciliation. Historical account-specific decisions and approvals must be checked in their original records before use.
