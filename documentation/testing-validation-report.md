# FORECASH — Testing & Validation Report

## 1. Executive Summary

FORECASH underwent a structured functional testing and validation process to assess the reliability of its cash flow forecasting engine, financial calculations, scenario management and data integrity controls.

Seven functional test cases were successfully completed during the development of the working model.

The validation process followed a human-led, AI-assisted approach, combining financial operations expertise, structured testing, manual verification and iterative refinement.

## 2. Testing Objectives

- Verify the accuracy of financial calculations.
- Validate the reconciliation of cash movements.
- Assess responsiveness to changes in financial assumptions.
- Verify liquidity risk monitoring.
- Prevent double counting of financial settlements.
- Ensure the exclusion of cancelled transactions.
- Detect inconsistent financial data.

## 3. Testing Environment

- Platform: Microsoft Excel
- Dataset: Fully synthetic
- Business context: Fictional technology startup
- Reporting date: January 1, 2027
- Forecast horizon: 90 days
- Currency: EUR
- Initial liquidity threshold: EUR 10,000
- Testing methodology: Manual functional testing and user acceptance testing (UAT)

## 4. Baseline Financial Results

| Financial Indicator | Validated Result |
|---|---:|
| Opening liquidity | EUR 42,500 |
| Projected closing liquidity | EUR 33,200 |
| Minimum daily balance | EUR -3,800 |
| Days below zero | 6 |
| Days below liquidity threshold | 26 |
| Outstanding inflows | EUR 38,000 |
| Pending incoming settlements | EUR 4,500 |
| Active outflows | EUR 51,800 |

## 5. Functional Test Cases

### TC-00 — Initial Data Reconciliation

Objective: Verify the consistency of opening balances, outstanding transactions, settlements and projected cash movements.

Result: PASS

The baseline financial indicators were reconciled against the synthetic dataset.

### TC-01 — Scenario Analysis

Objective: Verify the model's ability to distinguish confirmed financial flows from estimated flows.

Test action: Exclude estimated inflows and outflows.

Validated results:

- Projected closing liquidity: EUR 39,200
- Minimum daily balance: EUR 8,200
- Days below zero: 0

Result: PASS

### TC-02 — Liquidity Risk Monitoring

Objective: Verify the dynamic recalculation of liquidity risk indicators.

Test action: Increase the minimum liquidity threshold from EUR 10,000 to EUR 20,000.

The model recalculated the liquidity exposure indicators without changing the underlying cash balances.

Result: PASS

### TC-03 — Payment Delay Simulation

Objective: Assess the impact of delayed customer payments on short-term liquidity.

Test action: Postpone an outstanding customer receipt of EUR 7,500 from January 20 to February 20, 2027.

Validated results:

- Projected closing liquidity remained unchanged.
- Minimum daily balance remained unchanged.
- Days below the liquidity threshold increased from 26 to 31.

Result: PASS

### TC-04 — Partial Settlement Management

Objective: Verify the distinction between transaction settlement and actual bank availability.

Test action: Postpone a pending bank settlement of EUR 4,500 from January 18 to January 25, 2027.

The model reflected the revised timing of bank availability without duplicating the underlying financial transaction.

Result: PASS

### TC-05 — Cancelled Transaction Exclusion

Objective: Verify the exclusion and reintegration of cancelled financial obligations.

Test action: Reactivate a cancelled supplier transaction of EUR 5,000.

The model incorporated the additional financial obligation into the forecast and recalculated the projected liquidity indicators.

Result: PASS

### TC-06 — Data Integrity Controls

Objective: Verify the detection of overallocated financial settlements.

Test action: Increase a partial settlement to EUR 20,000 against an original transaction amount of EUR 15,000, with an additional EUR 3,000 already settled.

Validated results:

- Overallocated transactions: 1
- Validation result: FAIL

The expected error was successfully detected.

Test result: PASS

## 6. Automated Validation Controls

The working model includes the following integrity controls:

- Cash reconciliation
- Overallocated transactions
- Unknown settlement transactions
- Cancelled forecast amounts
- Forecast horizon consistency
- Opening bank date consistency

These controls support financial data reliability and operational transparency.

## 7. Test Results Summary

| Test ID | Test Case | Result |
|---|---|---|
| TC-00 | Initial Data Reconciliation | PASS |
| TC-01 | Scenario Analysis | PASS |
| TC-02 | Liquidity Risk Monitoring | PASS |
| TC-03 | Payment Delay Simulation | PASS |
| TC-04 | Partial Settlement Management | PASS |
| TC-05 | Cancelled Transaction Exclusion | PASS |
| TC-06 | Data Integrity Controls | PASS |

Functional test cases executed: 7

Functional test cases passed: 7

Pass rate: 100% within the tested scope.

## 8. Lessons Learned

The testing process highlighted the importance of:

- Distinguishing contractual due dates from expected cash dates.
- Separating financial settlements from actual bank availability.
- Monitoring daily liquidity exposure rather than relying exclusively on closing balances.
- Independently verifying expected test results.
- Confirming that input changes are correctly recorded and recalculated.
- Combining AI-assisted development with human oversight and financial reasoning.

Discrepancies encountered during testing were investigated through manual reconciliation, input verification and repeated test execution.

## 9. Scope and Limitations

FORECASH is a functional proof of concept rather than a production-ready financial management platform.

Current limitations include:

- Fixed 90-day forecast horizon.
- Preconfigured input rows.
- Single-currency implementation.
- No automatic bank integration.
- No automated CSV import.
- Manual data entry and scenario configuration.

The functional tests apply to the working model tested during development.

The Executive Dashboard was subsequently redesigned. Its visual rendering, save-and-reopen behaviour and regression testing require separate confirmation.

The reported pass rate does not constitute exhaustive software certification or independent financial audit.

## 10. Conclusion

FORECASH demonstrates how structured financial data, operational knowledge, process design and AI-assisted development can be combined to create a practical cash flow forecasting and decision-support solution.

The project illustrates competencies in:

- Financial Operations
- Business Operations
- Process Improvement
- Financial Data Governance
- Scenario Analysis
- Risk Monitoring
- User Acceptance Testing
- AI-assisted Workflow Development

## Project Ownership

Author: Maria Grazia D'Ascanio

Development approach: Human-led, AI-assisted

Project type: Independent professional portfolio project

All financial data, counterparties and business scenarios used in this demonstration are synthetic.
