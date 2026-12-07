# Accounts Metadata Review and Analysis

## Business Purpose
Provide an on-demand operational account list for reviewing NAV, status, advisor assignment, SLS devices, application state, temporal-email alignment, and resolved contact labels. This page is not the Accounts Audit compliance process; that process is documented separately in [Accounts Audit Review](22-accounts-audit-review.md).

## Trigger / Frequency
- Trigger: A user opens the Dashboard `Accounts` page.
- Frequency: On demand. No review schedule or completion record is enforced.

## Systems Involved
- `agm-dashboard`
- `agm-api`
- Full accounts-read API and separate reporting APIs
- Advisors and contacts APIs

## Roles / Owners
- Primary owner: Andres Aguilar
- Backup owner: Hernan Castro
- Executive oversight: Hernan Castro

## Inputs / Prerequisites
- One full `/accounts/read` request alongside account-contact links, contacts and advisors
- Advisor list keyed by advisor code
- Contact list and any embedded account-contact/contact data returned with accounts
- Derived metadata such as status, NAV, SLS devices, fee-template summary, client email, temporal email, IBKR account number, application presence/customer type, and IBKR submission date

## Population and Display Derivation

1. The page shows a spinner while authenticated GET section requests fetch the full account population, account-contact links, contacts and advisors concurrently. The spinner disappears as soon as full accounts arrive, and the table appears even while links, contacts or advisors remain pending. Each completed dataset recomputes rows without wiping prior results. Clients and NAV reports start concurrently when accounts arrive, filling their columns independently. No IBKR-details report is requested by this page. GET handlers avoid client Server Action queuing; the legacy combined loader remains for other reports. Filters, general table search and CSV export remain unavailable until all reference datasets and both reports succeed. A report failure preserves the core table with an explicit warning. An accounts failure immediately shows a load error; reference-data failure preserves the table with a warning.
2. A non-array accounts response fails the load. Valid rows are sorted newest to oldest by the internal `created` string.
3. Missing alias, status, title, master account, SLS devices, client email, and fee-template summary are normalized to `-`; missing NAV remains null with no IBKR-equity fallback.
4. The contact label uses the first available source in this order:
   - direct first/second contact-name fields, joined with `and` when both exist;
   - account-contact links resolved against embedded and global contacts;
   - direct embedded contact names when links are absent;
   - exact case-insensitive global contact email match to `client_email_address`;
   - exact case-insensitive global contact name match to account title;
   - `-` when no source resolves.
5. The grid displays Account Number, Contacts, IBKR Username, Master Account, Status, Advisor, and NAV, in that order. Status uses only the Clients report Status field; NAV uses only the NAV report Total field. Missing report values display `-`; pending report columns display Loading.
6. Master account is displayed as `Broker` only when `master_account == I6413690`; every other value is displayed as `Advisor`.

## Alias Review and individual changes

The Dashboard Alias Review joins internal accounts to the daily Clients ETL account-details snapshot by IBKR account number. Every internal account remains in the report. Accounts without a unique matching detail are Unknown. For fresh details, an omitted, blank, null or `-` alias is Missing and a nonblank value is Present. The snapshot may omit aliases present in the Clients report, so verify current IBKR state before making a change. Stale or invalid values are Unknown; a stale alias is displayed with its snapshot status. Title and account status also come from the snapshot. The default view is All accounts, with Missing, Present and Unknown filters, status multi-select, CSV export, and account view and alias-edit actions. Counts reflect accounts across alias states for the selected account statuses. The snapshot may lag IBKR and does not record review completion.

The individual account overview displays `account.accountAlias` from its account-details response first, falling back to the Clients report Alias when the details alias is omitted, null, blank, whitespace-only or a dash placeholder. Values are trimmed and the label identifies Account details or Clients report as the displayed source. If neither source has an alias, it shows `-`. The alias-edit dialog uses the same displayed alias. The AGM default uses the account-details title and stored IBKR account number. The Clients supplement also remains the source for Security Device. This display fallback does not establish a live broker alias or change scheduled alias-update selection.

From the review row actions or account overview, an authorized administrator may see the reported alias and enter a nonblank alias of up to 80 characters or fill in the AGM default `Account Number + space + Account Title`, then submit it to IBKR. The default requires both fields and must fit the limit. The API resolves the broker account and supported master account from the stored internal account, and does not automatically retry. A submission response does not establish persistence; verify directly in IBKR before another attempt. Reported values may update later. Failed or uncertain requests require the same verification before retrying.

## Filter Definitions

Account type, status, alias presence, application presence, contact state, NAV, advisor, SLS device and email conditions combine with logical AND. The DataTable also provides its own general table filtering and CSV export. Reset Filters restores every filter, including alias presence, to All.

| Filter | Exact current rule |
|---|---|
| NAV | `All`; exactly 0; greater than 0 through 5,000; greater than 5,000 through 10,000; greater than 10,000 through 50,000; or greater than 50,000. Text NAV removes commas before parsing. Unparseable NAV is excluded from specific bands. |
| Advisor | All or normalized advisor code; blank codes and codes absent from the advisor map match Unassigned. |
| SLS device | Dynamic values are created by splitting `sls_devices` on commas and trimming each value. Blank/null/`-` becomes `None`. A row matches when any normalized device equals the selected value. |
| Status | Uses the Clients report Status field for every row, with `-` for a missing value. Status keys are normalized to lowercase underscore-separated values. Multiple selections combine with OR. |
| Alias | All (default), With alias or Without alias, using only the Clients report `Alias` column joined by Account ID. Missing/null, empty, whitespace-only and trimmed `-` values count as without alias; other trimmed values count as with alias. Accounts absent from the report count as without alias. The control stays disabled until all metadata succeeds. |
| Application state | With application or Without application checks whether application_json is truthy. |
| Account type | Individual, Joint or Organization from stored application customer type. |
| Contact state | With/without linked contacts. |
| Email state | `Requires Email Change` includes only rows where both temporal email and client email are present after trim/lowercase normalization and the values are unequal. Rows missing either email are excluded. Other filter conditions are evaluated before this condition. |

## Step-by-Step Workflow

1. Open `Accounts`; the spinner stays visible only until the full account list arrives; reference data and Clients/NAV then fill the visible table. Wait for loading to complete before filtering or exporting. A failed supplementary load preserves the available rows but leaves filters/export unavailable; refresh to retry.
2. Select the intended population filters using the exact rules above.
3. Use the grid search/filter where a further text-based subset is needed.
4. Review unusual account status, zero/low NAV, missing devices, fee-template summary, contact label, application state, or email mismatch.
5. Use `View` to open the account/application in a new tab for follow-up.
6. If retaining review evidence, export `accounts.csv` and separately record the selected filters and review date because the export does not embed them.

## Outputs / Records Created
- Filtered browser view
- Optional `accounts.csv` export
- Navigation to account/application follow-up
- No persisted review assignment, exception, disposition, filter set, reviewer, or completion status

## Exception Paths / Failure Handling
- Full accounts failure displays a load error; reference-data and Clients/NAV failures preserve the table with an explicit warning and disabled filters/export. Pending NAV and status display Loading rather than a confirmed zero or status.
- Missing contact metadata triggers fallback matching; email/title fallback can associate a display label without an account-contact link and must not be treated as relationship evidence.
- Missing report NAV remains unknown and do not match specific NAV bands.
- The master-account label treats every account other than `I6413690` as `Advisor`, including unknown or unexpected master-account values.

## Controls / Verification Points
- Detective control: explicit NAV, device, status, application, and email filters help identify operational exceptions.
- Detective control: CSV export can retain the resulting population when paired with a manual record of the filters used.
- Control limitation: display fallbacks can hide missing source data; pending NAV/status are explicitly marked during loading.
- Control limitation: this page is analysis only and does not prove that an exception was reviewed or corrected.

## Evidence to Retain
- `accounts.csv` plus selected filters and review timestamp
- Source account metadata response where needed for reconciliation
- Downstream account/application changes and their separate evidence

## Related Code / Pages / Routes
- Entry: `agm-dashboard/src/app/(dashboard)/(services)/(clients)/accounts/page.tsx`
- Page logic: `agm-dashboard/src/components/dashboard/clients/accounts/AccountsPage.tsx`
- Server loader: `agm-dashboard/src/utils/tools/account_pages.ts`
- Data client: `agm-dashboard/src/utils/clients/account.ts`
- Current compliance audit: [Accounts Audit Review](22-accounts-audit-review.md)

## Email Change Review

The admin-only Compliance page `/email-change-review` provides a separate,
read-only comparison of each linked contact's `email` with its account's
`temporal_email`. Unlike the existing Accounts email filter, it does not compare
against the Clients report email or infer contact relationships from names or
email addresses. It resolves only explicit `account_contact` links by contact ID.
Duplicate links to the same account/contact are collapsed; multiple linked
contacts retain separate rows. Accounts with no links and links whose contact
cannot be resolved remain explicit Missing data rows.

The default view is **Matches**, as requested by the owner. **Differs**,
**Missing data**, and **All** remain available. Comparison trims surrounding
spaces and ignores letter case. Blank, null, non-string, and `-` email values are
missing, never confirmed matches. Numeric advisor codes from the API are
formatted as text for display and advisor lookup. These views describe
stored-value comparisons, not confirmed broker email changes or persisted
review/completion states.

Accounts, links, and contacts load concurrently through the existing
authenticated Accounts section GET route; comparisons wait for all three.
Required-read failures show an error and Retry instead of an empty review queue.
Account status from fresh uniquely matched IBKR account details and advisor context load independently and do not block the comparison; pending/failed context is labeled Loading/Unavailable. Missing, stale or duplicate details show Unavailable. No Clients or NAV report is needed. Late results are ignored after leaving/retrying.

Rows show account number, contact name, contact email, temporal email,
comparison, account status, advisor, and a direct account/application link.
Counts distinguish review rows from distinct accounts and are labeled before
table search. The shared table provides search and `email-change-review.csv`
export of the selected view/search after context succeeds. Retain that export
with review date and selected view if review evidence is required. The page
does not update contacts/accounts, send email, or save reviewer/disposition data.

Source: `agm-dashboard/src/components/dashboard/tools/private/reporting/email-change-review/EmailChangeReview.tsx`
and `agm-dashboard/src/utils/tools/email-change-review.ts`.

## Individual Account Loading

The individual account/application resolver uses one authenticated private/no-store GET to read the selected internal account and, for submitted accounts, current IBKR details. Unsubmitted applications resolve without an IBKR request. The Account page reuses that response instead of rereading the account during initial rendering; explicit refresh obtains fresh core data. Its Overview shows NAV (IBKR equity) directly from accountDetails.account.equity with two-decimal number formatting. True zero and negative equity are preserved; missing, blank or invalid equity is shown as unknown. This is the provider-reported account-details equity, with no real-time valuation or assumed-currency claim and no additional report request. The Accounts list retains its separately sourced NAV report. All associated individuals start collapsed behind named holder disclosures; operators can expand one, expand all holders or collapse all. Expanded content retains the complete holder fields and existing profile editor. Account changes and full account refresh reset holder disclosures to collapsed; disclosure toggles add no data requests. After core rendering, private/no-store GET requests independently load client report data, advisors, financial ranges, primary-contact lookup and linked holder contacts, avoiding browser Server Action queuing. Linked contact IDs are deduplicated and resolved in filtered bulk reads of at most 100 IDs. Screening history is excluded from initial holder loading; opening the Screenings tab requests histories in bulk for only the account-linked contact IDs. Completed histories are retained across tab switches; refresh/navigation clear them. The tab uses one table row per contact, showing total screenings, cumulative per-list and total hits, latest date and highest historical risk; repeated matches count on each screening, while contacts without history are explicitly marked Not screened. Holder and screening failures show separate explicit retry controls, preserve the core account page, and never appear as an empty contact population. Existing missing entity/external ID link reconciliation remains; links are reread only after an actual update, and contact reads are reused. Account-navigation data is requested only when the search dropdown is opened, using accounts, links and contacts without a client report; responses omit application payloads and unrelated contact fields. A failed search shows a toast and can be retried by reopening the dropdown. Supplementary failure preserves the core page with an explicit warning. Request generations and resolver cleanup prevent late responses from replacing data after navigation or refresh.

## Implementation Boundary

Local change: if the primary-contact email matches multiple contacts, the
account page shows a toast asking staff to notify Andrés. No contact is selected
from the ambiguous matches. This change is not yet deployed.

Company/person identity control (October 21, local source): individual-account
holder reconciliation skips contacts whose type is `company`. It never assigns
a representative's `entity_id` or `external_id` to a company through shared email
or name matching, and company links cannot shadow people in the holder lookup.
Company contacts remain in the linked contact/document population. This source
guard requires release before it protects hosted page visits; the separately
authorized eleven-company database correction is already applied and verified.

The loader fetches the entire population in one request without an initial 50-row preview to preserve existing browser filters and complete CSV exports. Report-derived filtering remains client-side; it has not been moved into SQL. The concurrent datasets do not form a transactional snapshot across inserts/deletes. The list GET response retains only application presence/customer type rather than full application bodies; the individual account/application response remains complete. Clients and NAV list responses retain the fields used by joins, display and filters. The API caches the parsed Clients and NAV reports independently in each process for 30 seconds by default (`REPORT_CACHE_TTL_SECONDS`, 0 disables, maximum 300 seconds). Concurrent misses for the same report share one read. Every request still authenticates and checks scopes. Errors are not cached, and expired values are not served after a failed refresh. A source update can take up to the configured cache TTL to appear; this is additional to the daily report source schedule. New instances/workers start empty. No schema changes are included.

## API Startup and Deployment Gate

API Cloud Build imports and exports Docker BuildKit layers using the dedicated `agm-api:buildcache` Artifact Registry tag. Dependency installation is reusable when its inputs are unchanged; application source changes invalidate subsequent layers. A missing cache on the first run allows a full build. Each candidate retains its own image tag, and cache reuse does not bypass the exact-image schema preflight described below. Build logs retain cache-hit and timing evidence.

API workers construct local table metadata from the declared models without live schema inspection, table creation, or full reflection. Cloud Build and the daily refresh workflow both call `agm-api/operations/deploy_api.sh`. It resolves an exact image tag through Artifact Registry tag metadata, without querying Container Analysis or requiring vulnerability-metadata permissions. Already pinned SHA256 digests bypass lookup; missing, ambiguous or malformed digest results block deployment. The daily refresh reads the serving revision’s resolved image digest rather than re-resolving its mutable tag. It runs that exact image as a temporary Cloud Run schema-preflight job, waits for successful completion, and only then updates the API service with the same digest. The job uses the existing API service account, region and VPC route and has no automatic retries. A missing permission, unavailable database or table/column/constraint/type mismatch stops deployment and preserves the current service. Job cleanup is attempted while execution/deployment logs retain the outcome. Direct manual deployments must use this gate; a direct gcloud service update can bypass it. Strict schema validation runs even when DEV_MODE is true. Schema changes require explicit migrations before preflight; the application no longer calls create_all. This does not prevent schema drift after a successful deployment. Drive and IBKR connector construction is deferred until the first operation that uses each connector; first-use latency and failure can therefore appear on a request rather than at startup. Authentication/scope enforcement remains per request.

## Last Reviewed
- Status: draft
- Date: 2026-10-08
- Reviewer: Codex current-state code review


## Shared Production and Development Database Capacity

Application connections to the recognized shared Supabase pooler use transaction mode (port 6543) by default, including when the configured URL still names the session port 5432. Credentials, hostname, database, and query options are retained. Direct and custom endpoints remain unchanged. `DB_POOL_MODE=session` or `preserve` is an explicit maintenance override; migrations and tools requiring session state must use an appropriate direct/session endpoint. The psycopg2 application driver does not automatically prepare statements. Application work must not depend on session settings, session advisory locks, temporary tables across transactions, or LISTEN/NOTIFY. Existing upload locks use transaction-scoped advisory locks and finish inside their transaction.

Each production API/job process defaults to three SQLAlchemy client connections; local `DEV_MODE=true` defaults to one. Overflow defaults to zero; zero-sized/unlimited pools, negative overflow and non-positive checkout timeouts are rejected. All process/instance counts must be included when budgeting client connections: ten API instances at three clients, two local dev processes at one client, and one job at three clients total 35 clients. Transaction pooling releases backend connections on commit/rollback instead of reserving a backend for each idle application client. It does not provide unlimited concurrent database work or isolate development data from production. Pooler client and backend limits, long transactions, additional jobs, worker counts and revision overlap still require capacity monitoring. Each client supplies an API/job/dev application-name label for diagnostics; shared-pooler backend rows in pg_stat_activity can still show only Supavisor and cannot alone attribute client ownership.

Capacity failures and local checkout timeouts return HTTP 503 without retry loops or disposing the shared process pool. Transient read failures may retry within the configured attempt limit using SQLAlchemy connection invalidation/pre-ping; writes are not automatically replayed after an uncertain outcome. Every attempt closes its session; successful read-only calls roll back their transaction. Database-unavailable 503 errors during user/advisor resolution propagate as dependency failures while missing/inactive users and insufficient access remain denied. A successful process startup does not establish database readiness because runtime metadata is local.

Validate configuration, bounded concurrent failures and Flask/JWT dependency semantics with `python -m pytest tests/test_database_connections.py tests/test_authz_contract.py -q`. The direct read-only script `python -m dev.check_database_capacity` holds 35 transaction-pool client sockets and exercises them with at most four concurrent SELECT 1 queries, closes every transaction and disposes its own test connections. This validates idle-client multiplexing, not unlimited throughput or a full production HTTP login. Run the exact-image schema preflight before API rollout; retain the serving revision and read-only route evidence separately from local test results.

## Account and Advisor Statement Retrieval

From the individual Account page or an Advisor page's managed-account menu, open Download Statement. Monthly is the default: select a completed month and English or Spanish. The API receives the same six-digit `YYYYMM` value for both bounds. Preset range offers Last 1–12 months and Last 1–5 years, calculated backward from today using calendar months (clamping to the last valid day for month-end and leap-day dates). The exact start and end dates are displayed before downloading. Preset ranges and custom date ranges send eight-digit `YYYYMMDD` bounds; they are not interchangeable with a monthly request. Successful statements open in the PDF viewer with the selected account, period and language in the filename. Use Download to save the original PDF, Open in New Tab for a separate preview, or Close to return to the page.

The admin flow uses `/accounts/ibkr/statements`. The advisor flow uses `/advisors/me/account_statement`, verifies ownership, and derives the IBKR account and master from the stored owned account. Monthly selection does not change authorization.

IBKR can return HTTP 200 with text/plain containing a JSON business-error message instead of a PDF. The API parses these responses, returns the provider's unavailability detail as HTTP 409 with code `ibkr_statement_unavailable`, and logs success only after validating a PDF signature. Raw PDFs and JSON/base64 PDFs share the same response envelope. Malformed/non-document responses fail with HTTP 502 rather than becoming downloaded documents. The dialog keeps the provider error visible and permits a new selection/retry; it does not silently switch periods. Retain the selected account/period, request ID and error message where investigating a failed download. No statement retrieval creates a persisted review or completion record.

## Dashboard report loading — October 23, 2026

The Fee Template Review consumer uses the server-built list/selected-detail projection documented below, retaining application presence/customer type and the complete population needed for filters/export. Overview consumers can request compact Clients/NAV summaries; Cash uses its own projection retaining all cash calculations. Daily snapshot cache scope is described in processes 04 and 05; live account/provider details remain outside it.

October 27 transport follow-up: shared private read routes negotiate lossless gzip for larger JSON responses when the browser accepts it. The decoded records, structured errors, HTTP status and per-request authentication remain the same; clients without gzip receive ordinary JSON. Responses remain private/no-store and vary by Cookie and Accept-Encoding. This is transport compression, not a new report cache or a reduction in financial/export records.

Legacy monthly NAV, trade and monthly deposit/withdrawal read routes now use the same authenticated no-store transport and compression. Successful responses retain the complete plain row-array contract. Authentication/dependency failures retain their actual HTTP status and structured error instead of a generic server response or a successful-looking non-array payload; report readers reject malformed/non-array success responses.

## Consumer projections and deferred fee/position detail — October 28, 2026

Fee Template Review uses a private authenticated Dashboard GET that builds review rows from internal accounts, NAV and IBKR account details. Status, title, alias and account email come from fresh unique account details; missing, stale and duplicate details are unavailable. The SLS-device filter is removed because the details snapshot does not supply that field. The email comparison uses the account-details email. It no longer loads the Clients report. The DB-backed reference reads use one lane while reporting reads run alongside them. Account population, fee data, NAV, sorting and column CSV remain available. Repeated raw IBKR envelopes and fee objects do not cross into the initial list; flattened fee search values preserve general search. Opening a fee-template dialog requests the selected account's original fee object; loading/errors are explicit and close/reopen retries. A failed list read has an explicit retry.

Advisor overview requests an ownership-filtered position count without quote enrichment. Complete rows and stored-market quote enrichment are requested only on opening Open Positions, then retained for tab revisits. Count and detail both require the same account ownership and nonblank OpenDateTime rule. Empty account selections perform no global position read. Detail failures have retry and never appear as zero positions; stale responses after navigation are ignored.

The fee list transmits repeated long primitive fee values once in a string dictionary, then reconstructs the complete search/row values before display. The on-demand dialog uses a filtered internal account summary and an additive daily-snapshot fee-only API view; it does not fetch all internal accounts or unrelated holder/financial details. Default full IBKR snapshot reads are unchanged.


### HTTP protocol error preservation — December 1, 2026
The shared Flask boundary preserves Werkzeug HTTP exception status and protocol headers (including Content-Range for HTTP 416 and Allow for HTTP 405) while returning the established JSON error/error_id contract. Response and component decorators propagate HTTP exceptions to that boundary. Expected 4xx errors do not create server-exception reports; genuine 5xx failures retain one final exception report and the request completion log. Static landing-page malformed/unsatisfiable ranges return 416 rather than internal_error 500. This control is locally validated; source publication and deployment are separate.


### Regulatory contact-screening source — December 1, 2026
Regulatory reads stored screening history exclusively from GET /contacts/screening using the selected account-linked contact IDs, deduplicated and batched at 100 IDs. There is no account-screening API read or IBKR-score substitution for screening history. The shared history summary retains every observation, cumulative per-list hits, latest date and highest observed risk; no history is Not screened. Malformed/out-of-scope results and read failures show an explicit retryable unavailable state rather than an empty successful history. Newer refresh/navigation generations reject obsolete results. The retired /accounts/screening frontend helpers are removed. This change reads existing records only and does not run screenings or alter customer records.
