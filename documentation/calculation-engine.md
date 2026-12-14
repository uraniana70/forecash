# FORECASH — Calculation Engine

## 1. Purpose

The calculation engine transforms structured financial
data into transparent, reproducible cash flow projections
and management indicators.

It separates financial commitments, actual settlements
and available bank liquidity to prevent duplicate
recognition and misleading financial projections.

The current implementation uses deterministic Excel
formulas within a functional proof of concept.

## 2. Calculation Parameters

| Parameter | Description |
| --- | --- |
| Reference Date | Date of the opening bank balances |
| Reporting Date | Date of the financial assessment |
| Forecast End Date | End of the projection period |
| Reporting Currency | EUR |
| Minimum Cash Threshold | Management-defined liquidity threshold |
| Include Estimated Transactions | Scenario control for estimated commitments |

The demonstration covers a fixed 90-day forecast period.

The inclusion of estimated transactions can be enabled
or disabled through the Parameters worksheet.

## 3. Opening Liquidity

```text
Opening Liquidity = Sum of Opening Bank Balances
```

All opening balances must refer to the same reference date.

Bank movements already included in the opening balance
must not be recognised again.

## 4. Outstanding Commitments

```text
Settled Amount = Sum of Associated Settlements

Outstanding Amount = Transaction Amount - Settled Amount
```

Settlements include both completed bank settlements
and payments awaiting bank settlement.

Partial payments reduce the outstanding commitment.

Cancelled commitments are excluded from future
outstanding commitment projections.

Historical bank movements remain part of the
financial record.

## 5. Pending Bank Settlements

Pending bank settlements represent amounts already
collected or paid but not yet effectively credited
or debited through a bank account.

They are projected separately using their expected
bank settlement dates.

This distinction prevents duplicate recognition
between outstanding commitments and funds awaiting
bank settlement.

## 6. Cash Flow Direction

| Direction | Calculation Sign |
| --- | --- |
| Inflow | Positive |
| Outflow | Negative |

Source transaction and settlement amounts are
represented as positive values.

The calculation engine applies the appropriate
financial sign according to transaction direction.

## 7. Cash Flow Recognition Rules

| Movement Type | Forecast Treatment |
| --- | --- |
| Historical bank movement included in opening balance | Excluded |
| Subsequent bank-settled movement | Recognised according to its bank value date |
| Outstanding confirmed commitment | Included on expected cash date |
| Outstanding estimated commitment | Included when estimated transactions are enabled |
| Pending bank settlement | Included on expected bank settlement date |
| Cancelled outstanding commitment | Excluded |
| Invalid or inconsistent record | Subject to validation and operational review |

Missing or outdated forecast dates require
operational review.

The current proof of concept does not implement
a comprehensive automated exception management
system.

## 8. Running Cash Balance

For the first forecast day:

```text
Projected Balance =
Opening Liquidity + Signed Cash Movements
```

For subsequent forecast days:

```text
Projected Balance =
Previous Day Balance + Daily Signed Cash Movements
```

Cash movements are aggregated by date and
processed chronologically.

The resulting daily balances provide the basis
for liquidity monitoring and management reporting.

## 9. Liquidity Risk Indicators

| Indicator | Calculation |
| --- | --- |
| Opening Liquidity | Sum of opening bank balances |
| Projected Closing | Balance at the forecast end date |
| Minimum Balance | Lowest projected daily balance |
| Days Below Zero | Number of days with negative projected liquidity |
| Days Below Threshold | Number of days below the minimum cash threshold |
| Minimum Cash Threshold | Management-defined liquidity threshold |
| Outstanding Inflows | Aggregate outstanding active inflow commitments |
| Active Outflows | Aggregate outstanding active outflow commitments |
| Pending Bank Settlements | Amounts awaiting effective bank settlement |
| Model Status | Consolidated validation status |

### Scenario-Dependent Forecast Indicators

Projected closing liquidity, minimum balance, days below
zero, days below threshold and the liquidity trajectory
respond to the selected forecast scenario and applicable
financial assumptions.

### Aggregate Cash Exposure Indicators

Outstanding inflows, active outflows and pending bank
settlements provide an aggregate overview of financial
exposure.

These indicators are not filtered by the Include Estimated
Transactions parameter.

Switching to the confirmed-only scenario therefore changes
the cash flow forecast without changing the aggregate
Cash Exposure indicators.

This distinction was verified during regression testing
and is important for the correct interpretation of the
Executive Dashboard.

### Liquidity Risk Interpretation

A negative projected balance indicates a potential
liquidity shortfall.

A balance below the management-defined threshold
indicates a potential liquidity risk even when
available funds remain positive.

## 10. Overdue Commitments

A commitment is classified as overdue when:

- Its contractual due date precedes the reporting date.
- Its outstanding amount is greater than zero.
- Its status is active.

The contractual due date and the expected cash date
serve different purposes.

The due date identifies the contractual obligation,
while the expected cash date supports realistic
cash flow forecasting.

Overdue commitments require operational review
and, where appropriate, an updated expected cash date.

## 11. Calculation Workflow

```mermaid
flowchart TD
    A[Financial Input Data] --> B[Calculate Outstanding Amounts]
    B --> C[Identify Pending Bank Settlements]
    C --> D[Apply Status and Scenario Rules]
    D --> E[Generate Signed Cash Movements]
    E --> F[Aggregate Movements by Date]
    F --> G[Calculate Running Cash Balance]
    G --> H[Evaluate Liquidity Risks]
    H --> I[Executive Dashboard]
    A --> J[Data Validation Controls]
    G --> J
    J --> K[Reconciliation and Validation Results]
    K --> I
```

The workflow separates financial calculations
from validation and reconciliation controls.

Validation results support human review and do
not represent an automatic approval mechanism.

## 12. Exception Management

The intended exception management framework
includes the identification of:

- Duplicate transaction identifiers
- Duplicate settlement identifiers
- Missing mandatory information
- Invalid financial amounts
- Settlements exceeding transaction amounts
- Unknown transaction references
- Missing expected cash dates
- Overdue commitments requiring review
- Unsupported currencies
- Inconsistent settlement information

These requirements define the broader business
control framework.

Not all exception types are automatically detected
in the current spreadsheet implementation.

## 13. Implemented Validation Controls

The Validation worksheet provides six controls.

| Control | Purpose |
| --- | --- |
| Cash Reconciliation | Verify consistency between opening liquidity, recognised movements and closing liquidity |
| Overallocated Transactions | Detect settlements exceeding original transaction amounts |
| Unknown Settlement Transaction | Identify settlement records without a corresponding transaction |
| Cancelled Forecast Amounts | Verify exclusion of cancelled outstanding commitments |
| Horizon Length Mismatch | Verify consistency of the forecast period |
| Opening Bank Date Mismatch | Verify consistency of opening balance reference dates |

### Cash Reconciliation Logic

```text
Reconciliation Difference =
Projected Closing Liquidity
- Opening Liquidity
- Total Forecast Inflows
+ Total Forecast Outflows
```

The expected reconciliation difference is zero.

### Implemented Excel Formula

```excel
=Dashboard!F7-Dashboard!B7-SUM('Cash Flow Forecast'!C2:C91)+SUM('Cash Flow Forecast'!D2:D91)
```

The formula references the current Executive Dashboard
layout:

- Dashboard!B7: Opening Liquidity
- Dashboard!F7: Projected Closing

These references were corrected during final regression
testing following the Executive Dashboard redesign.

The corrected formula was verified under both normal
and anomalous input conditions.

### Validation Status

Individual validation controls return PASS or FAIL.

The Executive Dashboard provides a consolidated model
status:

- PASS: No inconsistencies detected by the implemented
  validation controls.
- REVIEW: Detected inconsistencies require investigation
  before forecast results are relied upon.

Validation results support human review and do not
represent an automatic approval mechanism.

A PASS result confirms that the implemented controls
have passed. It does not constitute a comprehensive
financial audit.

### Final Validation Results

All six validation controls returned PASS following
restoration of the original synthetic baseline dataset.

The corrected workbook was uploaded to GitHub,
downloaded and reopened for final verification.

Detailed test results and corrective actions are
documented in the
[Testing and Validation Report](testing-validation-report.md).


## 14. Baseline Demonstration

The synthetic NOVA dataset illustrates the
calculation engine under the default scenario,
including estimated transactions.

| Indicator | Baseline Result |
| --- | ---: |
| Opening Bank Liquidity | EUR 42,500 |
| Outstanding Receivables | EUR 38,000 |
| Pending Incoming Bank Settlements | EUR 4,500 |
| Outstanding Payables | EUR 51,800 |
| Projected Closing Balance | EUR 33,200 |
| Minimum Projected Balance | EUR -3,800 |
| Days Below Zero | 6 |
| Minimum Cash Threshold | EUR 10,000 |
| Days Below Threshold | 26 |

### Closing Balance Reconciliation

```text
  42,500  Opening Bank Liquidity
+ 38,000  Outstanding Receivables
+  4,500  Pending Incoming Bank Settlements
- 51,800  Outstanding Payables
------------------------------------------
  33,200  Projected Closing Balance
```

The demonstration illustrates why a positive
projected closing balance does not necessarily
indicate adequate liquidity throughout the
forecast period.

Temporary cash shortfalls may occur before
expected customer receipts become available.

## 15. AI-Assisted Development

AI supports formula design, business logic
refinement, documentation and test scenario
generation.

The financial calculation engine itself uses
deterministic rules.

AI does not independently generate financial
predictions or make financial decisions.

Human oversight remains essential for data
quality, assumptions, interpretation and
operational validation.

## 16. Implementation Status

**Version 1.0 — Validated Functional Proof of Concept**

- Deterministic calculation engine implemented
- Outstanding commitment calculations implemented
- Partial settlement logic implemented
- Pending bank settlement logic implemented
- Daily cash flow forecasting operational
- Estimated transaction scenario control implemented
- Liquidity risk indicators implemented
- Aggregate Cash Exposure indicators implemented
- Six validation controls implemented
- Initial functional testing completed
- Final regression testing completed
- Seven functional test scenarios verified
- Reconciliation reference defect identified and resolved
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified
- Original synthetic baseline configuration restored
- Corrected repository workbook downloaded and verified

**Final validation date:** December 14, 2026

The current implementation is a manually validated
functional proof of concept within its documented
scope and limitations.

It is not a production-certified financial system.

## 17. Known Limitations

- Fixed 90-day forecasting horizon
- Single-currency processing (EUR)
- Manual data entry and updates
- Limited automated exception detection
- No automated bank reconciliation
- No external accounting system integration
- Spreadsheet-based proof of concept

The model supports financial operations and
management decision-making but does not replace
statutory accounting or professional financial
services.

## 18. Related Documentation

- [System Architecture](../architecture/system-architecture.md)
- [Financial Data Model](financial-data-model.md)
- [Business Requirements](business-requirements.md)
- [Testing and Validation Report](testing-validation-report.md)
- [Synthetic Sample Data](../sample-data/README.md)
- [Executive Working Model](../model/README.md)
- [Professional Case Study](professional-case-study.md)

---

**Business Logic & Functional Design:**  
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted
