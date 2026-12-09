# FORECASH — Financial Data Model

## 1. Purpose

The financial data model defines the information structure required to support cash flow forecasting, financial monitoring and management decision-making.

The model is designed to ensure data consistency, traceability, maintainability and transparent financial calculations.

## 2. Core Data Entities

| Entity | Purpose |
| --- | --- |
| Transactions | Central register of financial commitments |
| Settlements | Actual payments, receipts and partial settlements |
| Bank Balances | Verified opening liquidity positions |
| Counterparties | Customers and suppliers |
| Categories | Classification of financial movements |
| Forecast | Calculated future cash positions |
| Outstanding Balances | Unsettled financial commitments |
| Management Dashboard | Aggregated financial indicators |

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
| Expected Bank Settlement Date | Date | Expected date of bank credit or debit for pending settlements |
| Bank Account | Text | Associated bank account |
| Settlement Status | Enumeration | Pending Bank Settlement or Bank Settled |
| Reference | Text | Supporting payment reference |

Multiple settlements may be associated with a single transaction to support partial payments.

## 5. Bank Balance Data Dictionary

| Field | Data Type | Description |
| --- | --- | --- |
| Account ID | Text | Unique bank account identifier |
| Account Name | Text | Bank account description |
| Currency | Text | Account currency |
| Reference Date | Date | Opening balance reference date |
| Opening Balance | Decimal | Verified available balance |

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

The following values are calculated rather than entered manually:

| Field | Calculation Logic |
| --- | --- |
| Settled Amount | Sum of valid associated settlements |
| Outstanding Amount | Transaction Amount minus Settled Amount |
| Pending Bank Settlement | Collected funds not yet credited to the bank |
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
    G --> I{Bank Settlement Complete?}
    I -->|No| J[Pending Bank Settlement]
    I -->|Yes| K[Bank Settled]
    B -->|Cancellation| L[Cancelled]
```

## 9. Data Relationships

```mermaid
erDiagram
    COUNTERPARTY ||--o{ TRANSACTION : associated_with
    CATEGORY ||--o{ TRANSACTION : classifies
    TRANSACTION ||--o{ SETTLEMENT : receives
    BANK_ACCOUNT ||--o{ SETTLEMENT : records
    BANK_ACCOUNT ||--o{ BANK_BALANCE : maintains
```

## 10. Data Validation Rules

- Transaction and settlement identifiers must be unique.
- Every settlement must reference an existing transaction.
- Transaction and settlement amounts must be positive.
- Cash flow direction determines the financial sign.
- Total settlements must not exceed the transaction amount.
- Cancelled transactions must not generate new projected commitments.
- Historical bank movements must not be counted twice.
- Funds pending bank settlement must not be included in available bank liquidity.
- Partial settlements must reduce outstanding commitments.
- Mandatory fields must be validated before calculation.
- Invalid records must be flagged for review.

## 11. Forecast Reference Rules

The opening bank balance represents available liquidity at the end of a defined reference date.

Bank movements already included in that balance must not be counted again.

Subsequent actual bank movements and expected cash movements are processed chronologically.

Outstanding commitments with past expected dates must be flagged for review and assigned an updated forecast date.

Funds already collected but awaiting bank settlement are forecast separately from unpaid receivables.

## 12. Initial Implementation Scope

The first demonstration will use:

- EUR as the reporting currency
- A defined opening balance reference date
- Synthetic customer and supplier records
- Confirmed and estimated commitments
- Partial and complete settlements
- Pending bank settlements
- Deterministic spreadsheet calculations

Multi-currency conversion, automated bank integration and advanced scenario modelling are outside the initial implementation scope.

## 13. Implementation Status

Proposed financial data model.

The structure will be implemented and validated through the demonstration workbook and documented test scenarios.

---

**Financial Data Architecture & Business Design:**
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted
