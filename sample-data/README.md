# FORECASH — Synthetic Financial Dataset

## 1. Demonstration Context

The FORECASH demonstration uses an entirely fictional
early-stage technology company, referred to as NOVA.

All financial amounts, transactions, counterparties,
references and operational scenarios are synthetic.

No confidential company data is included.

## 2. Financial Parameters

| Parameter | Value |
| --- | --- |
| Company | NOVA — Demo Tech Company |
| Currency | EUR |
| Opening Balance Date | 31 December 2026 |
| Reporting Date | 1 January 2027 |
| Forecast End Date | 31 March 2027 |
| Opening Bank Liquidity | EUR 42,500 |
| Minimum Cash Threshold | EUR 10,000 |
| Outstanding Receivables | EUR 38,000 |
| Outstanding Payables | EUR 51,800 |
| Pending Incoming Bank Settlements | EUR 4,500 |

## 3. Dataset Structure

The synthetic financial dataset consists of three
structured CSV files.

| File | Description |
| --- | --- |
| [bank-balances.csv](bank-balances.csv) | Opening liquidity across fictional bank accounts |
| [transactions.csv](transactions.csv) | Confirmed, estimated and cancelled financial commitments |
| [settlements.csv](settlements.csv) | Historical and pending bank settlements |

These files provide the reference input data for
the FORECASH demonstration workbook.

The corresponding data is already included in the
Excel model. Automated CSV import is not implemented
in the current version.

## 4. Demonstration Scenarios

- Confirmed customer receipts
- Estimated future revenue
- Recurring supplier payments
- Operational expenses
- Partial invoice settlements
- Outstanding customer invoices
- Overdue financial commitments
- Delayed bank settlements
- Cancelled commitments
- Temporary liquidity shortfalls
- Minimum cash threshold breaches

## 5. Data Integrity

The dataset follows the financial data model
and calculation rules defined in the project
documentation.

Key data integrity principles include:

- Unique transaction and settlement identifiers
- Traceable relationships between financial records
- Prevention of duplicate cash flow recognition
- Separation of outstanding receivables and
  pending bank settlements
- Exclusion of cancelled financial commitments
- Reconciliation of opening and projected liquidity

Final regression testing was completed on
December 14, 2026, using the synthetic reference
dataset and controlled variations of financial inputs.

The validation process confirmed:

- Seven functional test scenarios verified
- Correct handling of partial and pending settlements
- Correct treatment of confirmed and estimated commitments
- Correct exclusion of cancelled commitments
- Detection of settlement overallocation
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified

The original baseline dataset was restored
following completion of the regression tests.

Detailed validation evidence is available in the
[Testing and Validation Report](../documentation/testing-validation-report.md).


## 6. Confidentiality

This dataset is independently constructed for
educational and professional portfolio purposes.

It does not reproduce actual company transactions,
customer information, supplier information or
confidential financial records.

NOVA and all counterparties are fictional.

## 7. Implementation Status

**Version 1.0 — Validated Synthetic Demonstration Dataset**

- Synthetic financial records created
- Structured CSV files available
- Demonstration scenarios defined
- Reference data incorporated into the Excel model
- Initial functional testing completed
- Final regression testing completed
- Seven functional test scenarios verified
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified
- Original baseline dataset restored

**Final validation date:** December 14, 2026

The synthetic dataset provides the reference inputs
for the validated FORECASH Version 1.0 workbook.

## 8. Related Documentation

- [Financial Data Model](../documentation/financial-data-model.md)
- [Calculation Engine](../documentation/calculation-engine.md)
- [Testing and Validation Report](../documentation/testing-validation-report.md)
- [Executive Working Model](../model/README.md)
- [Professional Case Study](../documentation/professional-case-study.md)

---

**Business Design & Data Architecture:**  
Maria Grazia D'Ascanio
**Development Approach:** Human-led, AI-assisted

**Development Approach:** Human-led, AI-assisted
