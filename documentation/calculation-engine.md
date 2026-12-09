# FORECASH — Calculation Engine

## 1. Purpose

The calculation engine transforms validated financial data into transparent, reproducible cash flow projections and management indicators.

It separates financial commitments, actual settlements and available bank liquidity to prevent duplicate recognition and misleading financial projections.

## 2. Calculation Parameters

| Parameter | Description |
| --- | --- |
| Reference Date | Date of the verified opening bank balance |
| Reporting Date | Date of the financial assessment |
| Forecast End Date | End of the projection period |
| Reporting Currency | EUR for the initial demonstration |
| Minimum Cash Threshold | Management-defined liquidity threshold |

## 3. Opening Liquidity

Opening Liquidity = Sum of Verified Opening Bank Balances

All opening balances must refer to the same reference date.

Bank movements already included in the opening balance must not be recognised again.

## 4. Outstanding Commitments

Settled Amount = Sum of Valid Settlements

Outstanding Amount = Transaction Amount - Settled Amount

Settlements include both completed bank settlements and valid payments awaiting bank settlement.

Partial payments reduce the outstanding commitment.

Cancelled commitments are excluded from future projections, but historical bank movements remain recorded.

## 5. Pending Bank Settlements

Pending Bank Settlement = Sum of Valid Settlements Not Yet Credited or Debited

Pending settlements are projected separately using their expected bank settlement dates.

They must not be recognised as available bank liquidity before the actual bank settlement occurs.

This rule prevents double counting between outstanding commitments and funds already collected through external payment platforms.

## 6. Cash Flow Direction

| Direction | Calculation Sign |
| --- | --- |
| Inflow | Positive |
| Outflow | Negative |

All source amounts are recorded as positive values.

The calculation engine applies the appropriate financial sign according to transaction direction.

## 7. Cash Flow Recognition Rules

| Movement Type | Forecast Treatment |
| --- | --- |
| Historical bank movement included in opening balance | Excluded |
| Actual bank movement after reference date | Included once |
| Outstanding confirmed commitment | Included on expected cash date |
| Outstanding estimated commitment | Included as an estimate |
| Pending bank settlement | Included on expected bank settlement date |
| Cancelled outstanding commitment | Excluded |
| Invalid or duplicate record | Flagged for review |

Missing or outdated forecast dates must be flagged for review rather than silently excluded or automatically assigned arbitrary dates.

## 8. Running Cash Balance

Projected Balance = Previous Balance + Signed Cash Movements

For the first calculation period:

Projected Balance = Opening Liquidity + Signed Cash Movements

Cash movements are aggregated by date and processed chronologically.

Actual movements and projected movements remain separately identifiable.

## 9. Liquidity Risk Indicators

| Indicator | Calculation |
| --- | --- |
| Current Bank Liquidity | Opening balance plus subsequent actual bank movements through reporting date |
| Projected Closing Balance | Balance at the forecast end date |
| Minimum Projected Balance | Lowest projected balance within the forecast period |
| Liquidity Shortfall | Maximum of zero and the negative projected balance |
| Threshold Breach | Projected balance below management-defined threshold |
| First Risk Date | Earliest date of a projected threshold breach |
| Outstanding Receivables | Sum of active unpaid customer commitments |
| Outstanding Payables | Sum of active unpaid supplier commitments |

## 10. Overdue Commitments

A commitment is classified as overdue when:

- Its contractual due date precedes the reporting date.
- Its outstanding amount is greater than zero.
- Its status is active.

Overdue commitments remain visible until resolved.

An updated expected cash date must be provided for forecasting purposes.

## 11. Calculation Workflow

```mermaid
flowchart TD
    A[Financial Input Data] --> B[Validation]
    B --> C{Valid Record?}
    C -->|No| D[Exception Report]
    C -->|Yes| E[Calculate Outstanding Amounts]
    E --> F[Identify Pending Settlements]
    F --> G[Generate Signed Cash Movements]
    G --> H[Aggregate Movements by Date]
    H --> I[Calculate Running Balance]
    I --> J[Evaluate Liquidity Risks]
    J --> K[Management Dashboard]
```

## 12. Exception Management

The calculation engine must identify and flag:

- Duplicate transaction identifiers
- Duplicate settlement identifiers
- Missing mandatory information
- Invalid financial amounts
- Settlements exceeding transaction amounts
- Settlements without a valid transaction reference
- Missing expected cash dates
- Overdue commitments requiring review
- Unsupported currencies
- Inconsistent settlement information

Unresolved exceptions must remain visible to the user.

Reports containing unresolved material exceptions must be identified as incomplete.

## 13. Reconciliation Controls

The following controls support calculation integrity:

- Opening liquidity plus recognised cash movements must equal the closing balance.
- Outstanding commitments and settlements must reconcile with original transaction amounts.
- Pending bank settlements must not be counted as both outstanding commitments and available bank liquidity.
- Dashboard totals must reconcile with underlying forecast data.
- Invalid records must be identifiable and traceable.

## 14. AI-Assisted Development

AI supports formula design, logic refinement, documentation and test scenario generation.

The financial calculation engine itself uses deterministic rules.

AI does not independently generate financial predictions or make financial decisions.

Human oversight remains essential for data quality, assumptions and operational validation.

## 15. Implementation Status

Proposed calculation specification.

The calculation rules will be implemented in the demonstration workbook and verified against documented test scenarios using entirely synthetic data.

---

**Business Logic & Functional Design:**
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted
