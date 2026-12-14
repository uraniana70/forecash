# FORECASH — System Architecture

## 1. Architectural Overview

FORECASH is a modular financial operations system
that transforms fragmented financial information
into structured cash flow forecasts and management
insights.

The architecture separates data input, business rules,
calculation logic and reporting outputs to improve
maintainability, transparency and scalability.

The current implementation is a spreadsheet-based
functional proof of concept.

## 2. System Architecture Diagram

```mermaid
flowchart TD
    A[Opening Bank Balances] --> E[Financial Data Layer]
    B[Transaction Register] --> E
    C[Settlement Register] --> E
    D[Financial Parameters] --> E

    E --> F[Validation and Business Rules]
    F --> G[Deterministic Calculation Engine]

    G --> H[Daily Cash Flow Forecast]
    G --> I[Outstanding Balances]
    G --> J[Liquidity Risk Indicators]

    H --> K[Executive Dashboard]
    I --> K
    J --> K

    K --> L[Management Decision Support]
    G --> M[Reconciliation and Validation Controls]
```

## 3. Architectural Layers

### Layer 1 — Data Sources

- Bank account balances
- Customer invoices
- Supplier invoices
- Expected receipts
- Scheduled payments
- Estimated financial commitments
- Historical and pending bank settlements

### Layer 2 — Centralised Data Input

Structured financial registers provide the central
input layer.

The transaction register classifies financial
commitments according to direction, category,
amount, expected cash date, certainty and status.

The settlement register records partial and complete
settlements, distinguishing payment collection
from effective bank settlement.

Financial parameters define the reporting date,
forecast horizon, minimum cash threshold and
inclusion of estimated transactions.

### Layer 3 — Validation and Business Rules

The model applies business rules and validation
controls to:

- Distinguish confirmed and estimated movements
- Identify overdue financial commitments
- Prevent duplicate cash flow recognition
- Distinguish outstanding balances from pending
  bank settlements
- Exclude cancelled transactions
- Detect settlement overallocation
- Identify unknown transaction references
- Verify forecast and opening balance consistency

### Layer 4 — Calculation Engine

The deterministic calculation engine processes
financial inputs to generate:

- Daily cash flow projections
- Running cash balances
- Expected receipts and payments
- Outstanding receivables and payables
- Pending bank settlements
- Projected closing liquidity
- Minimum projected cash balance
- Liquidity threshold breaches

### Layer 5 — Reporting and Decision Support

The reporting layer translates financial data
into management information through:

- Executive Dashboard
- Daily cash flow forecast
- Financial exposure indicators
- Liquidity risk indicators
- Reconciliation and validation results

## 4. Physical Implementation

The Excel workbook implements the functional
architecture through seven interconnected worksheets.

| Worksheet | Function |
| --- | --- |
| Dashboard | Executive reporting and liquidity monitoring |
| Parameters | Forecast configuration and scenario controls |
| Bank Balances | Opening liquidity |
| Transactions | Financial commitment register |
| Settlements | Payment and bank settlement register |
| Cash Flow Forecast | Daily projections and running balances |
| Validation | Data integrity and reconciliation controls |

The workbook uses Excel formulas to connect
financial inputs, calculations and reporting outputs.

## 5. Design Principles

| Principle | Purpose |
| --- | --- |
| Centralised input | Reduce fragmented information |
| Modularity | Separate data, logic and reporting |
| Traceability | Maintain transparent calculation logic |
| Automation | Reduce repetitive manual calculations |
| Data integrity | Improve consistency and reliability |
| Usability | Support non-technical business users |
| Confidentiality | Protect sensitive financial information |
| Deterministic logic | Ensure reproducible financial calculations |

## 6. AI-Assisted Development

Artificial intelligence supports the development
process through requirements refinement, formula
generation, workflow optimisation, documentation
and test scenario design.

Business requirements, operational decisions and
validation remain under human responsibility.

The forecasting engine uses transparent,
deterministic financial calculations rather than
AI-generated financial predictions.

## 7. Scope and Limitations

FORECASH is a financial operations and management
decision-support tool.

It is not intended to replace statutory accounting
systems, professional accounting services or
regulated financial advice.

The demonstration model uses entirely synthetic
financial data.

Current implementation limitations include:

- Spreadsheet-based architecture
- Fixed 90-day forecast horizon
- Single-currency processing (EUR)
- Manual data entry and updates
- No automated external system integration

## 8. Implementation Status

**Version 1.0 — Validated Functional Proof of Concept**

- Functional architecture implemented
- Financial registers implemented
- Deterministic calculation engine operational
- Executive Dashboard implemented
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

The current architecture supports a validated
functional proof of concept within its documented
scope and limitations.

Detailed validation results are available in the
[Testing and Validation Report](../documentation/testing-validation-report.md).


**Final validation date:** December 14, 2026

The current architecture supports a validated
functional proof of concept within its documented
scope and limitations.

Detailed validation results are available in the
[Testing and Validation Report](../documentation/testing-validation-report.md).


## 9. Future Development Opportunities

- Database-backed financial information management
- Automated data ingestion
- Accounting and banking system integration
- Multi-currency support
- Configurable forecast horizons
- Advanced scenario management
- Web-based reporting interface

These opportunities represent potential future
extensions, not currently implemented features.

## 10. Related Documentation

- [Business Requirements](../documentation/business-requirements.md)
- [Financial Data Model](../documentation/financial-data-model.md)
- [Calculation Engine](../documentation/calculation-engine.md)
- [Testing and Validation Report](../documentation/testing-validation-report.md)
- [Executive Working Model](../model/README.md)
- [Professional Case Study](../documentation/professional-case-study.md)

---

**Functional Architecture & Business Design:**  
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted
