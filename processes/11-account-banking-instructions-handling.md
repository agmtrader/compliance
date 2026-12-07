# Account Banking Instructions Handling

## Business Purpose
Maintain two related but distinct banking-instruction workflows: internal AGM banking instructions stored in the database, and IBKR cash-instruction status and cash-availability actions used for deposits, withdrawals, and transfer execution.

## Trigger / Frequency
- Trigger: Operator opens account banking functions in Dashboard or Hub.
- Frequency: On demand.

## Systems Involved
- `agm-dashboard`
- `agm-hub`
- `agm-api`
- AGM internal account-instruction records
- IBKR bank-instruction and cash-operation APIs

## Roles / Owners
- Primary owner: Andres Aguilar
- Backup owner: Hernan Castro
- Executive oversight: Hernan Castro

## Inputs / Prerequisites
- AGM account id
- IBKR account id and master account where required
- Internal stored banking instructions when using `/accounts/instructions`
- Client instruction id when checking IBKR instruction status
- The external-transfer institution selector reads the IBKR enumeration's `brokers` array (`instructionType: COMPLEX_ASSET_TRANSFER`) using an OAuth token with `enumerations.read`. The legacy `jsonData` shape remains supported. The selector matches consecutive institution-name text, ignoring case and normalizing repeated/leading/trailing whitespace; it does not use fuzzy or scattered-letter matching. It includes a no-matches message and keyboard selection; selecting a result retains its exact IBKR name. A successful list is reused within Account Banking; closing and reopening the dialog retries a failed or empty read.
- For an external Treasury transfer: selected position quantities, receiving account type, approved broker/custodian, receiving account number, institution country, contact email, contact phone, trade date, settlement date, and the receiving custodian’s confirmed settlement-place BIC (8 or 11 characters)

## Step-by-Step Workflow
1. Internal banking instructions are read through `/accounts/instructions` using the AGM account id.
2. These internal instructions provide stored banking context maintained in the AGM database.
3. Separately, IBKR cash workflows use the IBKR-specific routes to create deposit or withdrawal instructions and to request wire instructions, active bank instructions, withdrawable cash, or current instruction status.
4. Deposit and withdrawal actions send a structured `instruction` payload to IBKR with the selected account and master account context.
5. Wire instructions are fetched for the account and requested currency.
6. Active bank instructions and withdrawable cash are read using the client instruction id and account context. Account Banking exposes the already-fetched USD deposit wire details, active WIRE bank instructions and withdrawable amounts by currency in compact informational cards. Operators can hover, focus or tap the corresponding labels; opening a card does not fetch again or submit an instruction. Each card distinguishes loading, no returned data and a failed read.
7. IBKR instruction status is checked through `/accounts/ibkr/instructions` for an existing client instruction id and the account's master account.
8. External Treasury submission is wired in source; deployment and live acceptance are pending at the owner’s request. The earlier Dashboard generated only local references/drafts despite this manual describing signed submission. The new path below reconciles that mismatch after migration and deployment.
9. Dashboard requests positions only when the operator opens the external-transfer modal, and refreshes them on each opening. Position reads use the fixed IBKR Trading API username `aguiagm2024`; alternate usernames are rejected before contacting IBKR. Opening Account Banking does not request positions or saved external transfers; the saved-transfer history section has been removed. The modal defaults to Treasuries and provides explicit Treasuries, Bonds and All assets options alongside other returned asset types. Treasuries includes BILL holdings and BOND holdings identified by Treasury CUSIP roots or a US Treasury/UST description; Bonds shows the remaining BOND holdings. Other asset types come from secType, falling back to assetClass; missing types are labeled Unknown. Dashboard opts into identifier enrichment through include_identifiers=1 on the positions read. API reads the existing account-scoped cached IBKR open-position report and copies only identifier metadata by exact account and contract ID; repeated identical lot metadata is accepted, conflicting identifiers are not joined, and live quantities/types/descriptions are preserved. Default read callers do not request enrichment; broker submission holding rechecks now request it to identify Treasury notes and bonds from server-read metadata. Report-read failures preserve live holdings with unavailable metadata; the UI explicitly warns when fixed-income rows lack identifiers. Treasury grouping also recognizes the anchored T coupon maturity description used by IBKR. Local case-insensitive search covers names, contract IDs and returned or report-enriched ISIN/CUSIP/securityId values; a full US ISIN also matches its embedded CUSIP when that is how IBKR describes the holding. Available identifiers are displayed on each row. The modal includes a matching-position count, a clear-filters action (All assets and empty search) and an explicit no-matches state. Reopening the submission step resets to Treasuries and empty search when positions are loaded. Changing filters preserves selected positions and edited quantities, including selections hidden by a filter; the selected/transferable/total summary always covers the whole account. Treasury bills (BILL) and identified Treasury notes/bonds (BOND) with a finite positive quantity can be selected or have transfer quantities edited. Corporate and unidentified BOND holdings remain blocked. Other matching positions remain visible with disabled controls. Filtering makes no additional provider requests; the optional reference-report read occurs when positions are loaded or rechecked before submission. Dashboard collects recipient, trade/settlement dates and the confirmed settlement-place BIC without descriptive/example text-input placeholders. The operator reviews and explicitly chooses Submit transfer to IBKR. No QA sample values are prefilled.
10. `/accounts/ibkr/external_asset_transfer` receives the AGM account UUID and a stable request UUID. API derives the IBKR account and supported master from the stored account, validates the request, and rechecks Treasury identity, currency and finite available quantity against IBKR holdings; Treasury BOND identity follows the same identifier/description rules as the Dashboard. An unsupported master cannot fall back to a default. Per the owner-confirmed fixed-income unit convention (November 19, 2026), the picker displays BILL/BOND holdings, including the Treasuries group, as face value: IBKR position quantity × 1,000 (4,093 units = 4,093,000 USD face value). Transfer amount inputs are labeled with currency and face value and use 1,000 increments; edits convert back to position units exactly once. API requests, immutable saved quantities and server holding rechecks continue using IBKR position units. Ticket/email drafts show the converted face value alongside explicitly labeled position units when the saved quantity unit is known. Other assets display units without this multiplier. Face value is principal, not current market value; this UI correction does not establish broker submission-unit or settlement acceptance.
11. Before calling the broker, persist `external_asset_transfer` with a database-sequenced client instruction ID and the immutable submitted business details. Send one signed `POST /gw/api/v2/external-asset-transfers` using COMPLEX_ASSET_TRANSFER / OUT, positions[], contraBrokerInfo and nonDisclosedDetail (tradeDate, settleDate, psetBic). The same request UUID cannot issue a second broker POST, including concurrent requests. An uncertain result stays UNKNOWN/SUBMITTING for status recovery; never automatically resubmit.
12. Save official instructionId, instructionSetId and clientInstructionId separately. `/accounts/ibkr/external_asset_transfers` remains available to read saved account records, but Account Banking does not call it, including after submission or status/ticket updates. The modal uses the returned current-transfer record. The explicit status action calls `/accounts/ibkr/external_asset_transfer/status`, which queries IBKR using the saved instructionId, or the original clientInstructionId when the POST response was lost. Enrich the same record with ibReferenceId, status, clearing state, errors and timestamp. PROCESSED is not settlement; only explicit SETTLED clearing state marks settlement verified.
13. Generate the Message Center ticket draft from the saved official instruction and business details. An operator submits the ticket in IBKR Portal and records the exact assigned ticket reference as text through `/accounts/ibkr/external_asset_transfer/ticket`. Save optional portal transfer reference, ticket link, actual ticket creation time when known, and BMO delivery acceptance. The capture timestamp is separate from actual ticket creation time.
14. Generate/copy the ProServe follow-up only after both official instructionId and Message Center ticket reference are saved. Include account and ibReferenceId when available. The system does not submit tickets or send emails. Use verified ProServe recipients. Coordinate the account-specific T+1 / stated 10 EST clearing cutoff and receiving-broker acceptance of delivery from BMO separately; confirm API/portal instruction equivalence and timezone convention with IBKR before operational use.

## Workflow Diagram
```mermaid
flowchart TD
    A["Open banking workflow"] --> B{"Which path?"}
    B -- "Internal AGM instructions" --> C["Read /accounts/instructions by AGM account id"]
    B -- "IBKR cash workflow" --> D["Use IBKR account and master account context"]
    D --> E{"Requested action"}
    E -- "Deposit or withdrawal" --> F["Submit structured instruction to IBKR"]
    E -- "Wire instructions" --> G["Read wire instructions by currency"]
    E -- "Active bank instructions" --> H["Read active bank instructions"]
    E -- "Withdrawable cash" --> I["Read withdrawable cash"]
    E -- "Instruction status" --> J["Read /accounts/ibkr/instructions by client instruction id"]
    E -- "External Treasury transfer" --> K["Load positions and approved institutions"]
    K --> L["Collect required contra-broker fields"]
    L --> M["Save request UUID and original client ID; submit once"]
    M --> N["Persist official IBKR IDs and refresh status"]
    N --> O["Operator creates Message Center ticket and saves its reference"]
    O --> P["Generate follow-up with instruction and ticket references"]
```

## Outputs / Records Created
- Internal AGM banking-instruction reads
- IBKR deposit or withdrawal instructions
- IBKR wire-instruction, active-bank-instruction, withdrawable-cash, and status responses
- External transfer request snapshot, original client instruction ID, official instruction/set/transaction references, status/clearing state, last error, submitted/updated timestamps, and independently assigned ticket reference/link in `external_asset_transfer`

## Exception Paths / Failure Handling
- Nested API functions propagate one ServiceError instance without reporting intermediate failures. Unexpected Python exceptions are normalized once to the generic API failure; final route/Flask or outermost direct-job boundaries handle that failure. The final exception excludes intermediate cause/context chains while retaining correlation IDs, operation/route template, status/code and frame locations without source text. Client-facing controlled errors retain their existing message/details; their final message remains in the diagnostic, while unexpected provider/cause messages are not copied into it. Query values, client IPs and error details remain excluded. This governs shared exception propagation; independent integration/audit logs retain their existing behavior.
- Known IBKR validation and account-access failures return actionable structured 4xx responses. Expired trading sessions return 409 with reconnect guidance. Dashboard preserves these messages for its existing toast handlers without error-level logging. Unexpected upstream, service-credential, and configuration failures remain reportable; failed actions are not converted to successful empty results.
- Missing internal banking-instruction record: internal route returns an empty or partial result set.
- Missing `client_instruction_id` or `master_account`: IBKR instruction-status route returns a 400 error.
- IBKR status responses with HTTP 208 are processed using the returned instruction-result payload.
- Missing account or master account context for IBKR calls: API returns validation errors.
- IBKR-side failures prevent instruction creation or lookup and require operator follow-up.
- External transfer submission is blocked until a held Treasury bill, note or bond and valid quantity, recipient, dates and confirmed BIC are supplied. TEST is a QA placeholder and fails the production form’s structural BIC validation; syntactic validity alone does not verify settlement instructions.
- If the initial response is lost or unverified, preserve the original request/client identity and use status recovery. No automatic broker POST retry. Do not create a new transfer merely because a status lookup returns not found immediately.
- Apply the migration before deploying the new API and Dashboard. Submission requires durable persistence before the broker POST; missing schema/persistence failures must prevent broker submission. The modal no longer uses saved-transfer history availability or historical pending records as a submission gate. An uncertain current submission still blocks another attempt in the mounted Account Banking view and retains its request UUID for review.
- Exact route scopes (or existing accounts/all operator scope) are enforced server-side. `accounts/read` cannot submit, refresh or save ticket records.

## Temporary UI Preview — October 20, 2026
- Updated October 21: the external-transfer dialog has four separate steps: Submission; Transfer details and ticket draft; Ticket reference and creation time; Email to IBKR. The detail/draft and email steps use the same plain background as Submission, without an orange panel.
- Operators click “Submitted in IBKR — Next” after creating the ticket in Message Center to unlock its metadata step. Only ticket reference and creation time are shown, both required before Save and continue opens the email. Ticket link, alternate portal reference and BMO acceptance inputs are removed from this wizard; existing stored values and the separate operational BMO requirement remain unchanged.
- Temporary “Skip submission — preview ticket” and “Skip ticket — preview email” buttons allow review without completing required fields or creating a transfer/ticket. The second skip is offered on the metadata step after Next, and always uses local preview data. Preview state is held only in the dialog, uses numeric example references in the production display format, and never updates real transfer records.
- Updated October 21: the preview uses normal Transfer details / Official instruction ID labels, PENDING status, ISO timestamps and the same ticket/email formatter as the operational flow. A compact Preview badge identifies the UI state; explanatory sample wording is not inserted into draft content. Entered account/receiver/position details are retained; missing positions remain explicit rather than inventing a security. Broker status refresh and server-side ticket persistence are unavailable in preview; Save and continue keeps preview reference/time in local state only; returning to the Submission screen in preview cannot submit. Back to submission or close/reopen restores normal controls and validation. Real response/ticket requirements remain enforced for the operational flow.

## Controls / Verification Points
- Preventive control: internal and external banking flows are separated by route and data source.
- Preventive control: IBKR status and cash-availability routes validate required identifiers before calling downstream services.
- Detective control: operators can compare stored AGM banking instructions against current IBKR instruction status and active bank instructions.

## Evidence to Retain
- Internal banking-instruction records
- Immutable external request business details and allowlisted response references/status/error fields; never persist signing keys, bearer tokens or signed JWTs
- Wire-instruction and withdrawable-cash outputs used for the client operation

## Related Code / Pages / Routes
- Entry surfaces: `agm-dashboard/src/utils/clients/account.ts`, `agm-hub/src/utils/clients/account.ts`
- Supporting modules: `agm-api/src/app/clients/accounts.py`
- Downstream side effects: `/accounts/instructions`, `/accounts/ibkr/instructions`, `/accounts/ibkr/active_bank_instructions`, `/accounts/ibkr/withdrawable_cash`, `/accounts/ibkr/wire_instructions`, `/accounts/ibkr/deposit`, `/accounts/ibkr/withdraw`, `/accounts/ibkr/positions`, `/accounts/ibkr/complex_asset_transfer_brokers`, `/accounts/ibkr/external_asset_transfer`, `/accounts/ibkr/external_asset_transfers`, `/accounts/ibkr/external_asset_transfer/status`, `/accounts/ibkr/external_asset_transfer/ticket`

## Last Reviewed
- Status: draft
- Date: 2026-10-16
- Reviewer: Codex; source wiring only, not deployed or live-tested
