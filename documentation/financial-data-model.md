# FORECASH — Financial Data Model

## 1. Purpose

The financial data model defines the information
structure required to support cash flow forecasting,
financial monitoring and management decision-making.

The model is designed to ensure data consistency,
traceability, maintainability and transparent
financial calculations.

The current implementation uses structured financial
registers within an Excel-based functional proof
of concept.

## 2. Core Data Entities

| Entity | Purpose |
| --- | --- |
| Transactions | Central register of financial commitments |
| Settlements | Actual payments, receipts and partial settlements |
| Bank Balances | Opening liquidity positions |
| Counterparties | Customers and suppliers |
| Categories | Classification of financial movements |
| Forecast | Calculated future cash positions |
| Outstanding Balances | Unsettled financial commitments |
| Management Dashboard | Aggregated financial indicators |

Counterparties and categories are represented as
attributes within the transaction register in the
current spreadsheet implementation.

## 3. Transaction Data Dictionary

| Field | Data Type | Required | Description |
| --- | --- | --- | --- |
| Transaction ID | Text | Yes | Unique transaction identifier |
| Direction | Enumeration | Yes | Inflow or Outflow |
| Counterparty | Text | Yes | Customer or supplier |
| Category | Enumeration | Yes | Financial classification |
| Description | Text | Yes | Description of the commitment |
| Reference | Text | No | Invoice or document reference |
| Document Date | Date | No | Date of the supporting document |
| Due Date | Date | No | Contractual payment deadline |
| Expected Cash Date | Date | Conditional | Expected bank receipt or payment date |
| Amount | Decimal | Yes | Total financial commitment |
| Currency | Text | Yes | Transaction currency |
| Certainty | Enumeration | Yes | Confirmed or Estimated |
| Status | Enumeration | Yes | Active or Cancelled |
| Notes | Text | No | Additional operational information |

## 4. Settlement Data Dictionary

| Field | Data Type | Description |
| --- | --- | --- |
| Settlement ID | Text | Unique settlement identifier |
| Transaction ID | Text | Reference to the original transaction |
| Settlement Amount | Decimal | Amount received or paid |
| Settlement Date | Date | Date of payment or collection |
| Bank Value Date | Date | Date funds become available or leave the bank |
| Expected Bank Settlement Date | Date | Expected bank credit or debit date for pending settlements |
| Bank Account | Text | Associated bank account |
| Settlement Status | Enumeration | Pending Bank Settlement or Bank Settled |
| Reference | Text | Supporting payment reference |

Multiple settlements may be associated with a
single transaction to support partial payments.

## 5. Bank Balance Data Dictionary

| Field | Data Type | Description |
| --- | --- | --- |
| Account ID | Text | Unique bank account identifier |
| Account Name | Text | Bank account description |
| Currency | Text | Account currency |
| Reference Date | Date | Opening balance reference date |
| Opening Balance | Decimal | Available balance at the reference date |

## 6. Financial Categories

### Inflows

- Customer payments
- Recurring service revenue
- Project revenue
- Capital contributions
- Other receipts

### Outflows

- Technical suppliers
- Cloud infrastructure
- Software subscriptions
- Professional services
- Office and operating expenses
- Personnel costs
- Taxes and contributions
- Other payments

## 7. Derived Financial Fields

The financial model distinguishes manually entered
information from calculated financial values.

| Field | Calculation Logic |
| --- | --- |
| Settled Amount | Sum of valid associated settlements |
| Outstanding Amount | Transaction Amount minus Settled Amount |
| Pending Bank Settlement | Funds awaiting effective bank settlement |
| Overdue Amount | Outstanding amount past its due date |
| Signed Cash Movement | Positive inflow or negative outflow |
| Projected Balance | Opening balance plus cumulative cash movements |
| Liquidity Shortfall | Projected balance below zero |

## 8. Transaction Lifecycle

```mermaid
flowchart TD
    A[Financial Commitment] --> B[Active Transaction]
    B --> C{Settlement Recorded?}
    C -->|No| D[Outstanding]
    C -->|Yes| E{Fully Settled?}
    E -->|No| F[Partially Settled]
    E -->|Yes| G[Fully Settled]
    F --> H[Remaining Outstanding Amount]
    F --> I{Bank Settlement Complete?}
    G --> I
    I -->|No| J[Pending Bank Settlement]
    I -->|Yes| K[Bank Settled]
    B -->|Cancellation| L[Cancelled]
```

The lifecycle distinguishes the settlement of a
financial commitment from the effective movement
of funds through a bank account.

A partially settled transaction may therefore
contain both an outstanding amount and a pending
bank settlement.

## 9. Logical Data Relationships

```mermaid
erDiagram
    COUNTERPARTY ||--o{ TRANSACTION : associated_with
    CATEGORY ||--o{ TRANSACTION : classifies
    TRANSACTION ||--o{ SETTLEMENT : receives
    BANK_ACCOUNT ||--o{ SETTLEMENT : records
    BANK_ACCOUNT ||--o{ BANK_BALANCE : maintains
```

The diagram represents the conceptual relationships
between financial entities.

The current Excel implementation uses structured
worksheets and reference identifiers rather than
a relational database.

## 10. Data Governance and Validation Rules

### Data Integrity Requirements

- Transaction and settlement identifiers must be unique.
- Every settlement must reference an existing transaction.
- Transaction and settlement amounts must be positive.
- Cash flow direction determines the financial sign.
- Total settlements must not exceed the transaction amount.
- Cancelled transactions must not generate new projected commitments.
- Historical bank movements must not be counted twice.
- Funds pending bank settlement must not be included in available bank liquidity.
- Partial settlements must reduce outstanding commitments.
- Mandatory fields must be reviewed before calculation.
- Invalid records must be flagged for review.

### Implemented Validation Controls

The current workbook includes controls covering:

- Cash flow reconciliation
- Overallocated transactions
- Unknown settlement transaction references
- Cancelled transaction forecast amounts
- Forecast horizon consistency
- Opening bank balance reference date consistency

The broader data integrity requirements define
the intended governance framework.

Not all requirements are enforced automatically
in the current spreadsheet implementation.

## 11. Forecast Reference Rules

The opening bank balance represents available
liquidity at the end of a defined reference date.

Bank movements already included in that balance
must not be counted again.

Subsequent expected cash movements are processed
chronologically.

Outstanding commitments with past expected cash
dates require operational review and, where
appropriate, an updated forecast date.

Funds already collected but awaiting bank
settlement are forecast separately from
unpaid receivables.

## 12. Physical Data Implementation

The demonstration dataset is available in three
structured CSV files.

| Data File | Excel Worksheet |
| --- | --- |
| bank-balances.csv | Bank Balances |
| transactions.csv | Transactions |
| settlements.csv | Settlements |

The corresponding synthetic data is incorporated
into the executive workbook.

Additional worksheets manage financial parameters,
forecast calculations, validation and reporting.

Automated CSV import and relational database
integration are outside the current implementation.

## 13. Implementation Status

**Version 1.0 — Validated Functional Proof of Concept**

- Financial data structure defined
- Transaction register implemented
- Settlement register implemented
- Bank balance register implemented
- Synthetic reference dataset available
- Financial calculation logic implemented
- Six validation controls implemented
- Initial functional testing completed
- Final regression testing completed
- Seven functional test scenarios verified
- Reconciliation reference defect identified and resolved
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified
- Original synthetic baseline dataset restored
- Corrected repository workbook downloaded and verified

**Final validation date:** December 14, 2026

The financial data model supports the validated
functional proof of concept within its documented
scope and limitations.

Detailed validation results are available in the
[Testing and Validation Report](testing-validation-report.md).


## 14. Scope and Limitations

The current implementation uses:

- EUR as the reporting currency
- A defined opening balance reference date
- Synthetic customer and supplier records
- Confirmed and estimated commitments
- Partial and complete settlements
- Pending bank settlements
- Deterministic spreadsheet calculations
- A fixed 90-day forecast horizon

Multi-currency conversion, automated bank
integration, database-backed data management
and advanced scenario modelling remain potential
future development opportunities.

## 15. Confidentiality

All demonstration records are synthetic.

NOVA is a fictional company.

No confidential corporate financial records
are included in the demonstration dataset.

## 16. Related Documentation

- [System Architecture](../architecture/system-architecture.md)
- [Business Requirements](business-requirements.md)
- [Calculation Engine](calculation-engine.md)
- [Testing and Validation Report](testing-validation-report.md)
- [Synthetic Sample Data](../sample-data/README.md)
- [Executive Working Model](../model/README.md)

---

**Financial Data Architecture & Business Design:**  
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted
