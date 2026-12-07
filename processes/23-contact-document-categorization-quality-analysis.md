# Contact document metadata review

## Purpose and frequency
A daily read-only action reports aggregate contact-document metadata gaps for staff review. The earlier draft described a filename/OCR classifier at `dev/contact_document_category_analysis.py`; that script and its tests are absent from the current API source. This replacement reports stored metadata only and makes no classification or correction.

## Sources and rules
The scoped API action `/actions/review_document_metadata` reads `contact_document` category, type, issue date and expiry date through the existing database connection. It counts all links by stored category and reports blank type for Proof of Identity, Proof of Address and Source of Wealth; blank expiry date for Proof of Identity; and blank issue date for Proof of Address. Per owner direction, Source of Wealth does not require an issue date. Other categories are counted without asserted metadata requirements until rules are agreed. Unknown or noncanonical categories remain visible. Blank counts are review indicators, not confirmed compliance violations; date validity and category/type correctness are not established.

## Trigger and evidence
GitHub Actions `document_metadata_review.yaml` requests the authenticated API action daily and publishes aggregate counts and timestamp to its run summary. Route scope enforcement applies; the workflow principal must have the required action scope. The scheduled AGM items overview should read the latest action output and highlight gaps and unavailable runs. Neither the action nor workflow changes database records, retrieves document contents, starts OCR, sends emails or performs remediation. Aggregate results are review evidence, not a per-document queue.

## Validation and status
Validate route authorization, counts against an independent database aggregate, the workflow principal's scope, and the retained output from an ordinary scheduled execution. Source-of-Wealth issue dates are intentionally excluded.

## Staff document corrections
In Dashboard Compliance → Document Corrections, staff with full access can open the Metadata Review and Document Exceptions queues. Metadata Review uses the same missing-field rules as the daily aggregate. Document Exceptions shows files without any contact-document record and files that belong to repeated nonblank stored-checksum groups. A stored checksum match is a review signal.

## Daily aggregate metadata check

GitHub Actions runs Daily Document Metadata Review at 08:00 Costa Rica time. The scheduler authenticates to the API and calls the read-only `GET /actions/review_document_metadata` route. The scheduled aggregate is separate from the on-demand category review above.

The Actions summary and downloadable receipt cover category totals and configured metadata gaps, documents with no contact-document row, repeated exact stored checksums and missing checksums, duplicate-contact signals, and OCR coverage for unique linked documents. Metadata checks cover missing types for proof of identity, proof of address and source of wealth, missing identity expiry dates, and missing address issue dates.

The contact section counts shared normalized email, phone, and name with birthday using stored AGM data. Shared signals can overlap and require human review. The offline identity-aware review retains its separate private workflow and corroboration against IBKR holder evidence. The OCR section distinguishes completed extraction with text, failed extraction without completion, other incomplete records, and documents with no extraction record.

Both queries use a single read-only database snapshot. Scheduled receipts contain aggregate counts only. Raw documents, client identifiers, extracted text, and provider exception payloads stay out of Actions. This job does not modify, link, merge, delete, or reprocess records. The workflow retains the Markdown summary and, on success, the aggregate JSON. If token acquisition, authorization, retrieval or validation fails, it retains a failure summary with the stage and HTTP status and fails the workflow. The summary exposes neither credentials nor response bodies.

Open one stored file, review the preview, choose the correct contact, and save only the required fields. A new association requires a category. Reassignment of an account-linked record requires a contact linked to that account. Shared files require selection of the exact association. Proof of Existence retains its category. The API rejects stale selections and duplicate associations, preserves the original file and its other links, and logs the reviewer, file, association and action. Leave unresolved items in the queue. Duplicate consolidation and deletion require a separate procedure.
