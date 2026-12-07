# Investment Business Regulatory Reporting

## Business Purpose
Display a point-in-time set of investment-business metrics for open advisory and brokerage accounts, including NAV, account counts, geographic distribution, and 2025 managed-account trading activity.

## Trigger / Frequency
- Trigger: An authorized Dashboard user opens `Investment Business Returns`.
- Frequency: On demand. The current page is fixed to 2025 trade data and labels the output as of December 31, 2025.

## Systems Involved
- `agm-dashboard`
- `agm-api`
- Internal accounts, contacts, and account-contact data
- Clients, NAV, IBKR details, and trades reporting resources

## Roles / Owners
- Primary owner: Andres Aguilar
- Backup owner: Hernan Castro
- Executive oversight: Hernan Castro

## Inputs / Prerequisites
- Internal account, contact, and account-contact records
- Clients report used to identify accounts whose status is `Open`
- NAV report
- Latest IBKR details backup
- Trades reports for every month of 2025

## Step-by-Step Workflow
1. The page starts compact account/Clients/NAV reads, contacts, account-contact links and the daily IBKR details snapshot in parallel. The 2025 trade read starts independently alongside them. Account/NAV/category/country content appears when its required sources are ready. Trade cards explicitly show Loading until their complete response arrives.
2. It identifies open IBKR account numbers from the Clients report and filters internal accounts and trades to that population.
3. It classifies open accounts as advisory when `master_account` is `F10740574` and brokerage when it is `I6413690`. Other master accounts are not included in either category.
4. Country is taken from the first IBKR associated person when available, otherwise from the first linked contact, otherwise it defaults to `Costa Rica`.
5. NAV is joined by IBKR account number from the NAV report and defaults to zero when no row is found.
6. The page calculates advisory and brokerage NAV, account counts, total NAV, and country distribution.
7. Trade metrics keep rows whose `LevelOfDetail` is `EXECUTION`. Total trade money sums all execution rows.
8. Unique orders use `IBOrderID` when nonzero and fall back to `IBExecID`; rows sharing an order key are combined.
9. Average trades per client is based on unique orders for accounts represented in those orders. Average trade amount is based on combined unique orders.
10. A private authenticated Dashboard GET reads the 2025 trades in two-month batches, with at most two trade requests in flight, alongside the compact Clients snapshot. It verifies that rows are present for each required month, applies the open-client filter and trade formulas server-side, and returns the seven displayed counts and totals. The API requires explicit years and months for direct trade reads.
11. The page displays debug counts for source rows, execution rows, unique orders, and unique accounts.

## Outputs / Records Created
- Read-only investment-business metrics and country table
- Visible list intended to identify accounts with unknown country
- No database record, certified report file, review decision, or submission record

## Exception Paths / Failure Handling
- Account/reference failures show a retry state. Trade failures preserve loaded account/NAV/country content, label trade metrics Unavailable and offer a trade-only retry. Stale responses after unmount/retry are ignored; incomplete trades are never displayed as zero activity.
- Private reporting responses retain complete row arrays and negotiate lossless gzip. Authentication/dependency errors preserve HTTP status and are reported rather than parsed as empty activity.
- Cold full-year Drive trade reads can still take minutes; progressive rendering does not establish improved source latency.
- A failed batch or a month without rows makes the Dashboard trade totals unavailable. The AGM Codex connector downloads the same API report in batches and identifies months without rows and failed periods separately. A month with rows can still contain a partial source snapshot.
- Missing NAV values become zero.
- Missing country values become `Costa Rica`, so the separate `Unknown Country` population cannot identify those missing values.
- Accounts outside the two hardcoded master accounts are excluded from advisory/brokerage totals.
- The reporting period and page date are hardcoded to 2025.

## Controls / Verification Points
- Detective control: the page restricts account metrics to accounts marked open in the Clients report.
- Detective control: it shows account and NAV totals by business category and country.
- Detective control: it shows debug record counts for manual reasonableness review.
- Current limitation: no source snapshot ids, run timestamp, preparer, reviewer, certification, reconciliation, or submission evidence is retained.

## Evidence to Retain
- Source Clients, NAV, IBKR details, and 2025 trades files
- Screenshot or separately created report retained by the operator
- Any external filing or review evidence maintained outside the application

## Related Code / Pages / Routes
- Entry surfaces: `agm-dashboard/src/app/(dashboard)/(services)/(tools)/(private)/(compliance)/investment-business/page.tsx`
- Supporting modules: `agm-dashboard/src/components/dashboard/tools/private/reporting/investment-business/InvestmentBusiness.tsx`, reporting API utilities
- Downstream side effects: none; the current page is read-only

## Last Reviewed
- Status: draft
- Date: 2026-10-27
- Reviewer: Codex local real-data loading review; no filing or production acceptance implied

## Bounded historical downloads — October 28, 2026

Selected monthly trade files download/parse through the shared three-worker reporting pool, which reuses thread-local Drive transports and preserves source/result order. Financial row filtering, order grouping, sorting and arithmetic are unchanged. A root/year listing or selected-file download/parse failure now propagates rather than being logged and omitted from a successful partial-period response. Existing missing-year/file selection behavior remains a separate coverage limitation. No durable/shared summary cache, new schema or changed source selection is introduced by this step.

The country breakdown requests the additive IBKR `countries` view, retaining each account ID and the first associated person residence country in source order. Existing first-nonempty country choice and contact/default fallback, population and NAV calculations are unchanged. Default IBKR consumers still receive the full snapshot.
