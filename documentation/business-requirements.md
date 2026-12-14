# FORECASH — Business Requirements

## 1. Business Context

Early-stage technology companies need reliable financial visibility to support operational planning, supplier management and strategic decision-making.

Financial information is often distributed across bank accounts, invoices, supplier records, payment platforms and internal communications.

Forecash is designed to consolidate this information into a structured financial operations system.

## 2. Problem Statement

Without a centralised financial monitoring framework, management may face:

- Limited visibility into future liquidity
- Fragmented financial information
- Difficulty tracking outstanding payments
- Uncertainty regarding expected receipts
- Repetitive manual reconciliation
- Dependence on individual knowledge
- Delayed identification of liquidity risks

## 3. Business Objectives

| ID | Objective |
| --- | --- |
| BO-01 | Centralise operational financial information |
| BO-02 | Improve visibility into future cash flows |
| BO-03 | Monitor outstanding financial commitments |
| BO-04 | Identify potential liquidity shortfalls |
| BO-05 | Reduce repetitive administrative activities |
| BO-06 | Support management decision-making |
| BO-07 | Improve information traceability |

## 4. Stakeholders

| Stakeholder | Business Need |
| --- | --- |
| Founders and Management | Financial visibility and decision support |
| Operations Team | Structured financial workflows |
| Accounting Professionals | Consistent financial information |
| Technical Teams | Clear visibility into operational commitments |
| Suppliers | Accurate tracking of payment commitments |

## 5. Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Maintain a centralised transaction register | Must have |
| FR-02 | Record opening bank balances | Must have |
| FR-03 | Classify incoming and outgoing cash movements | Must have |
| FR-04 | Distinguish actual, expected and estimated transactions | Must have |
| FR-05 | Record expected payment and receipt dates | Must have |
| FR-06 | Calculate projected running cash balances | Must have |
| FR-07 | Monitor outstanding receivables and payables | Must have |
| FR-08 | Identify overdue financial commitments | Must have |
| FR-09 | Identify potential liquidity shortfalls | Must have |
| FR-10 | Prevent duplicate cash flow recognition | Must have |
| FR-11 | Distinguish payment collection from bank settlement | Must have |
| FR-12 | Support partial payments and outstanding balances | Must have |
| FR-13 | Generate a management dashboard | Must have |
| FR-14 | Provide category-based financial reporting | Should have |
| FR-15 | Support alternative forecast scenarios | Could have |

## 6. Non-Functional Requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Usability for non-technical users |
| NFR-02 | Transparent and traceable calculations |
| NFR-03 | Consistent data validation |
| NFR-04 | Maintainable system architecture |
| NFR-05 | Clear operational documentation |
| NFR-06 | Protection of confidential information |
| NFR-07 | Reproducible calculation results |

## 7. Business Rules

- Every transaction must have a unique identifier.
- Transaction amounts must be positive, with cash flow direction recorded separately.
- Actual and projected cash movements must remain distinguishable.
- Opening bank balances must have a defined reference date.
- Cash movements already reflected in opening balances must not be counted again.
- Outstanding amounts must reflect partial settlements.
- Cancelled transactions must be excluded from projections.
- Overdue commitments must remain visible until resolved.
- Funds collected through external payment platforms must not be recognised as available bank liquidity before settlement.
- Forecast calculations must be transparent and deterministic.

## 8. Success Criteria

The demonstration model is considered functionally
successful when:

- Transactions can be entered through a structured input layer.
- Forecast balances update correctly when input data changes.
- Actual and expected cash movements remain distinguishable.
- Outstanding balances reflect recorded settlements.
- Duplicate cash flow recognition is prevented.
- Potential liquidity shortfalls are clearly identified.
- Management reports reconcile with the underlying transaction data.
- Defined test scenarios produce the expected results.

### Functional Acceptance Results

Final regression testing was completed on
December 14, 2026.

The validation process confirmed:

- Seven functional test scenarios verified
- Correct handling of confirmed and estimated commitments
- Correct treatment of partial and pending bank settlements
- Forecast sensitivity to changes in expected cash dates
- Correct exclusion of cancelled commitments
- Detection of settlement overallocation
- Identification and correction of a reconciliation reference defect
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified

The demonstration meets its functional acceptance
criteria within the documented test scope and
implementation limitations.

Detailed evidence is available in the
[Testing and Validation Report](testing-validation-report.md).

Functional acceptance does not constitute production
certification or a comprehensive financial audit.

## 9. Scope and Boundaries

FORECASH is designed for operational financial
monitoring and management decision support.

It does not replace statutory accounting,
tax reporting, audited financial statements
or professional accounting services.

The current demonstration uses a validated
spreadsheet-based functional proof of concept
and entirely synthetic financial data.

The implementation is limited to:

- Single-currency processing (EUR)
- Fixed 90-day forecast horizon
- Manual data entry and updates
- Deterministic financial calculations
- Limited automated exception detection
- No automated banking or accounting integration

The current implementation supports operational
analysis within its documented scope and limitations.


## 10. Development Methodology

Business requirements are translated into functional specifications, data structures, calculation rules and test scenarios.

AI-assisted development supports implementation and documentation, while human oversight remains responsible for business logic, validation and operational decisions.

## 11. Requirements Status

**Version 1.0 — Validated Functional Proof of Concept**

- Business requirements defined
- Functional specifications documented
- Financial data model implemented
- Business rules translated into deterministic calculations
- Executive Dashboard implemented
- Six validation controls implemented
- Initial functional testing completed
- Final regression testing completed
- Seven functional test scenarios verified
- Reconciliation reference defect identified and resolved
- Six out of six baseline validation controls passed
- Ten out of ten baseline Dashboard indicators verified

**Final validation date:** December 14, 2026

The original requirements baseline is retained
to ensure traceability between business needs,
functional design and implementation.

The current demonstration meets its functional
acceptance criteria within the documented test
scope and implementation limitations.

Not all original requirements are fully automated
or implemented in the current proof of concept.

Detailed implementation and validation evidence
is available in the following documents:

- [System Architecture](../architecture/system-architecture.md)
- [Financial Data Model](financial-data-model.md)
- [Calculation Engine](calculation-engine.md)
- [Testing and Validation Report](testing-validation-report.md)

---

**Business Analysis & Requirements Definition:**
Maria Grazia D'Ascanio

**Development Approach:** Human-led, AI-assisted

- [Testing and Validation Report](testing-validation-report.md)

