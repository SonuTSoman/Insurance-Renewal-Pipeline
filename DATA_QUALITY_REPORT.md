# Data Quality Report: Insurance Renewal Pipeline

**Source file:** `Insurance_Renewal_Dataset.xlsx` (4 sheets)
**Cleaning notebook:** `Insurance_Renewal_Cleaning.ipynb`
**Output:** `RENEWAL_MASTER.csv` (8,000 policies, one row per policy)

---

## 1. Executive summary

The four source sheets contained duplicates, inconsistent spellings, missing values, impossible dates and amounts, and records that disagree across sheets. All of these were identified, documented and handled following one rule: **only duplicate rows are removed; every other problem is fixed in place or flagged.**

| Measure | Result |
|---|---|
| Raw rows across 4 sheets | 24,205 (85 + 8,030 + 8,050 + 8,040) |
| Duplicate rows removed | 125 |
| Final policies in `RENEWAL_MASTER` | **8,000** (all unique) |
| Policies with at least one data error (wrong/missing value) | **523 (6.5%)**, i.e. 93.5% of records are clean |
| Policies with a status conflict between sheets | 2,803 (35.0%) |
| Policies whose Request Log RM differs from the Tracker RM | 7,899 (98.7%) |

**Most serious findings**
1. The **RM in the Request Log differs from the RM in the Renewal Tracker for almost every policy** (98.7%). The two sheets cannot both be right.
2. The **renewal status disagrees** between the Policy Master and the Renewal Tracker for 35% of policies.
3. **Premium and ratio errors**: negative premiums and impossible `PR_RATIO` values (raw range -1.2 to 99.9; valid range is 0 to 5).

---

## 2. Method

For every table the same four steps were followed:

1. **Profile** the raw data (row counts, data types, missing values, duplicates, value ranges, unusual text).
2. **Flag** each problem in a column ending in `_FLAG` *before* correcting it.
3. **Fix** only where a reliable correct value exists (for example, the same value held in another column or sheet). Where no reliable value exists, the row is kept and only flagged.
4. **Verify** with checks in the notebook (for example, premiums must be positive, `PR_RATIO` must be between 0 and 5, and the merged table must still have 8,000 unique policies).

---

## 3. Record counts

| Sheet | Rows before | Rows after | Removed | Duplicate key |
|---|---:|---:|---:|---|
| T2 Hierarchy Master | 85 | 80 | 5 | `RM_ENTRA_ID` |
| T3 Policy Master | 8,030 | 8,000 | 30 | `POLICY_NUMBER` |
| T1 Request Log | 8,050 | 8,000 | 50 | `POLICY_NUMBER` |
| T4 Renewal Tracker | 8,040 | 8,000 | 40 | `POLICY_NUMBER` |
| **RENEWAL_MASTER (merged)** | | **8,000** | 0 removed in joins | `POLICY_NUMBER` |

Where a key appeared more than once, the copy with the fewest missing values was kept. Most duplicates were exact copies of another row; a few (3 in T4, 1 in T3, 1 in T1) differed slightly.

---

## 4. Issues found and actions taken

Counts for duplicates and spelling fixes (4.1, first four rows) are on the raw rows; all other counts are after duplicates were removed.

### 4.1 Inconsistent text

| Table | Column | Issue | Rows | Severity | Action |
|---|---|---|---:|---|---|
| T2 Hierarchy | `RM_ENTRA_ID` | Doubled prefix (`RMRM0028` instead of `RM0028`), which breaks joins to other sheets | 4 | High | Replaced `RMRM` with `RM` |
| T2 Hierarchy | `REGION` | Lower-case values (`north`, `west`, ...) | 5 | Low | Converted to Title Case |
| T3 Policy | `STATUS1` | Variants such as `Over Due`, `due`, `Upcoming` | 48 | Medium | Upper-cased, spaces removed |
| T4 Tracker | `CURRENCY` | `Rs` and `usd` instead of `INR` and `USD` | 30 | Low | Standardised to `INR` / `USD` |
| T1 Request | `UPDATED_STATUS` | Blank or `UNKNOWN` status | 29 | Medium | Upper-cased; blanks set to `UNKNOWN`; flagged (`REQUEST_STATUS_UNKNOWN_FLAG`) |

### 4.2 Missing values

| Table | Column | Rows | Severity | Action |
|---|---|---:|---|---|
| T2 Hierarchy | `REGION`, `BRANCH` | 4 each | Medium | Filled from other RMs under the same Branch Manager |
| T3 Policy | `RENEWAL_DATE` | 80 | High | Filled from the Tracker (same policy) |
| T3 Policy | `PREMIUM_AT_RENEWAL` | 150 | High | Filled from the Tracker (same policy); flagged |
| T1 Request | `RM_NAME` | 60 | Medium | Looked up from the hierarchy using `RM_ENTRA_ID` |
| T1 Request | `COMMENTS` | 855 | Low | Labelled `No comment` |
| T4 Tracker | `CLIENT_NAME` | 100 | Medium | Labelled `UNKNOWN`; flagged |
| T4 Tracker | `EDIT_APPROVAL` | 60 | Medium | Labelled `Not Specified` |
| T4 Tracker | `CLIENT_EMAIL_ADDRESS` | 80 | Low | Left blank (cannot be invented); flagged |
| T4 Tracker | `COMMENTS` | 891 | Low | Labelled `No comment` |

**Blanks that are expected and were left alone:**
- `CLIENT_CONTACTED_DATE` and `DAYS_SINCE_CONTACTED` (1,985 rows): empty when the client was never contacted.
- `NEW_POLICY_NUMBER` (6,472 rows): empty when no new policy was created.
- `REASON` (6,349 rows): only applies to NOT RENEWED policies, so the rest are labelled `Not applicable`.

### 4.3 Invalid dates and numbers

| Table | Column | Issue | Rows | Severity | Action |
|---|---|---|---:|---|---|
| T3 Policy | `LOAD_DATE` | Impossible snapshot date `2026-12-31` (in the future); every other row is `2026-04-15` | 15 | High | Set to the common snapshot date |
| T3 Policy | `DAYS_TO_RENEWAL` | Stored value is 2 days off from `RENEWAL_DATE - LOAD_DATE` (7,960 rows) or wildly wrong (40 rows, raw range -498 to +491 days) | 8,000 | High | Recalculated from the cleaned dates |
| T3 Policy | `PREMIUM_AT_RENEWAL` | Zero or negative (raw minimum -465,281) | 18 | High | Replaced with the Tracker value; flagged |
| T4 Tracker | `NEW_PREMIUM` | Negative (raw minimum -595,549) | 25 | High | Replaced with `PREMIUM`, the positive copy of the same amount; flagged |
| T4 Tracker | `PR_RATIO` | Outside valid range 0 to 5 (placeholders `12.3` and `99.9`) | 15 | High | Recalculated as `NEW_PREMIUM / PREMIUM_AT_RENEWAL`; flagged |
| T4 Tracker | `PREMIUM_DIFF`, `LAC_PREMIUM` | Must match their formulas | all | Medium | Recalculated |
| T1 Request | `UPDATED_TIME` | Earlier than `REQUESTED_TIME` | 30 | Medium | Flagged only; `REQUEST_TURNAROUND_HOURS` left blank for these rows |
| T4 Tracker | `CLIENT_PHONE_NUMBER` | Too short (should be `91` + 10 digits) | 39 | Medium | Flagged only |
| T4 Tracker | `CLIENT_EMAIL_ADDRESS` | Badly formatted | 50 | Medium | Flagged only |
| T4 Tracker | `CLIENT_CONTACTED_DATE` | Client contacted after the renewal date | 378 | Low | Flagged only (plausible for overdue policies) |

### 4.4 Business-rule violations (flagged, not changed)

When two sources disagree there is no reliable way to know which is correct, so these rows are only marked.

| Rule | Flag | Rows | % of policies | Severity |
|---|---|---:|---:|---|
| The RM in the Request Log should be the policy's RM in the Tracker | `RM_MISMATCH_FLAG` | 7,899 | 98.7% | High |
| "Renewed" in the Policy Master should match "Renewed" in the Tracker | `STATUS_CONFLICT_FLAG` | 2,803 | 35.0% | High |
| A RENEWED policy should not be CANCELLED or LAPSED | `RENEWED_BUT_INACTIVE_FLAG` | 821 | 10.3% | High |
| Policy cover end date must not be before the renewal date | `COVER_BEFORE_RENEWAL_FLAG` | 0 | 0% | OK |
| Amounts should be in one currency (USD mixed with INR, no exchange rate given) | `USD_CURRENCY_FLAG` | 1,533 | 19.2% | Medium |

---

## 5. Before and after

| Check | Raw data | After cleaning |
|---|---|---|
| Unique policies | 8,030 / 8,050 / 8,040 rows with duplicates | 8,000 |
| `PR_RATIO` range | -1.2 to 99.9 | 0.85 to 1.25 |
| `PREMIUM_AT_RENEWAL` minimum | -465,281 | 5,026 |
| `NEW_PREMIUM` minimum | -595,549 | 4,771 |
| `DAYS_TO_RENEWAL` range | -498 to +491 | -28 to +122 |
| `STATUS1` distinct values | 7 (with spelling variants) | 4 (UPCOMING, DUE, OVERDUE, RENEWED) |
| `CURRENCY` distinct values | 4 (INR, USD, Rs, usd) | 2 (INR, USD) |
| `LOAD_DATE` distinct values | 2 | 1 |
| RM IDs not found in the hierarchy | 3 distinct IDs | 0 |

---

## 6. Data quality scorecard

**Records with data errors (wrong or missing value):**

| Errors in the row | Policies |
|---|---:|
| 0 (clean) | 7,477 |
| 1 | 510 |
| 2 | 13 |
| **Total with at least one error** | **523 (6.5%)** |

**Flag counts in `RENEWAL_MASTER`**

| Flag | Policies |
|---|---:|
| `PREMIUM_INVALID_FLAG` (missing or negative premium, repaired) | 168 |
| `NEW_PREMIUM_INVALID_FLAG` | 25 |
| `PR_RATIO_INVALID_FLAG` | 15 |
| `PHONE_INVALID_FLAG` | 39 |
| `EMAIL_MISSING_FLAG` | 80 |
| `EMAIL_INVALID_FLAG` | 50 |
| `CLIENT_NAME_MISSING_FLAG` | 100 |
| `REQUEST_STATUS_UNKNOWN_FLAG` | 29 |
| `TIME_ORDER_FLAG` | 30 |
| `CONTACT_AFTER_RENEWAL_FLAG` | 378 |

**Share of policies with a data error, by region**

| Region | Policies with a data error |
|---|---:|
| East | 7.5% |
| South | 6.7% |
| West | 6.5% |
| Central | 6.2% |
| North | 5.7% |

Data errors are spread fairly evenly, so no single region stands out as the source of the problems.

---

## 7. Assumptions and decisions

1. **Only duplicates are deleted.** No other row was dropped at any point.
2. **The Policy Master (T3) is the base table**, so `RENEWAL_MASTER` has exactly one row per policy.
3. **The policy's RM comes from the Renewal Tracker (T4).** The Request Log RM is kept as `REQ_RM_ENTRA_ID` and compared using `RM_MISMATCH_FLAG`.
4. **Renewal KPIs use `STATUS1`** from the Policy Master. The Tracker's status is kept as `TRACKER_STATUS`.
5. **`LOAD_DATE` is trusted** as the snapshot date. (`DAYS_SINCE_CONTACTED` in the Tracker appears to be counted to 2026-04-17, two days later; it was left unchanged.)
6. **No currency conversion.** No exchange rate was supplied, so USD policies are flagged and premium totals combine INR and USD amounts as recorded.
7. **At risk** = policy is DUE or OVERDUE and the client has not been contacted.
8. **Negative premiums** were treated as sign errors and replaced with the positive value held in another column or sheet for the same policy.
9. **Contact details** (phone, email) are never guessed; invalid ones are flagged only.

---

## 8. Remaining limitations

- **RM and status conflicts are unresolved.** Because 98.7% of RM assignments and 35% of statuses disagree between sheets, RM-level performance figures and renewal rates depend on the decisions above (assumptions 3 and 4) and should be read with that in mind.
- **Mixed currencies.** Premium totals combine USD and INR policies without conversion.
- **Flagged-only rows** (invalid phones and emails, impossible request times) still contain the original values.

## 9. Recommendations for the source system

1. Use dropdowns or validation lists for status, region and currency so spellings cannot vary.
2. Keep one master source for the policy's RM and for renewal status, and make other tables refer to it.
3. Block negative premiums and force `PR_RATIO` to be calculated, not typed.
4. Validate phone and email format when they are entered.
5. Store an exchange rate (or a single reporting currency) with every USD policy.
6. Prevent duplicate policy records with a unique constraint on `POLICY_NUMBER`.
7. Stop the load process from writing placeholder values (such as `2026-12-31`, `99.9`).

---

## 10. Reading the flag columns

All flag columns are stored as `1` (problem found) or `0` (no problem) in `RENEWAL_MASTER.csv`, so they can be summed directly in Power BI. `DQ_ERROR_COUNT` is the number of data-error flags in a row, and `HAS_DATA_ERROR` is `1` when that number is above zero.
