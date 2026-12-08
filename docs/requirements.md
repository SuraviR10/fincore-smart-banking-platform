# FinCore – Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Project Name
**FinCore – Smart Banking & Transaction Reliability Platform**

### 1.2 Purpose

FinCore is a web-based banking simulation platform developed using Python and Django. It focuses on secure banking operations, reliable transaction processing and accurate financial record management.

The application will simulate banking activities using fictional accounts and funds while implementing practical software engineering concepts.

### 1.3 Project Vision

To develop a maintainable banking application that demonstrates how financial transactions can be processed consistently, tracked accurately and handled safely under exceptional conditions.

### 1.4 Scope

The application will support:

- User registration and authentication.
- Customer account management.
- Deposits and withdrawals.
- Transfers between accounts.
- Transaction history and status tracking.
- Duplicate transaction prevention.
- Double-entry bookkeeping.
- Pending transaction reconciliation.
- Suspicious activity monitoring.
- Spending analytics.
- Complaint and dispute management.
- Administrative monitoring.

**Out of scope:**

- Actual bank account integration.
- Real UPI, NEFT, RTGS or card payments.
- Real-money settlement.
- Integration with banking networks.
- Production banking regulatory certification.

All financial operations will use simulated funds.

---

## 2. Problem Statements

### 2.1 Uncertain Transaction Outcomes

A customer initiates a transfer, but a network interruption or delayed response prevents the application from displaying the final result.

The sender may see a debit while the receiver does not immediately see a credit.

**Proposed solution:**
- Assign a unique transaction reference.
- Maintain transaction status and history.
- Support pending transaction tracking.
- Retrieve the existing transaction result when a request is repeated.
- Implement reconciliation for unresolved transactions.
- Maintain a record of reversals.

### 2.2 Duplicate Transaction Processing

Repeated requests may accidentally result in the same operation being processed more than once.

**Proposed solution:**
- Implement idempotency keys.
- Store request processing records.
- Detect repeated requests.
- Ensure financial entries are posted only once.

### 2.3 Inconsistent Financial Records

Improper transaction handling may cause differences between account balances and transaction records.

**Proposed solution:**
- Implement double-entry bookkeeping.
- Maintain balanced debit and credit entries.
- Use atomic database operations.
- Maintain audit records.
- Reconcile account balances with ledger entries.

### 2.4 Suspicious Transaction Activity

Unusual transaction frequency, amounts or patterns may indicate potentially suspicious activity.

**Proposed solution:**
- Define configurable monitoring rules.
- Identify unusual transaction patterns.
- Generate alerts for administrator review.
- Maintain alert investigation records.

### 2.5 Lack of Spending Insights

A basic transaction list does not provide sufficient information about spending patterns.

**Proposed solution:**
- Categorise transactions.
- Generate spending summaries.
- Display income and expense trends.
- Support basic budget tracking.

### 2.6 Complaint Tracking

Customers need a structured mechanism to report unresolved transactions and follow their progress.

**Proposed solution:**
- Allow complaints against transactions.
- Generate complaint references.
- Track complaint status.
- Allow administrators to investigate and resolve complaints.

---

## 3. User Roles

### 3.1 Customer

A customer can:

- Register and log in.
- View their profile.
- View their accounts.
- View account balances.
- Deposit simulated funds where permitted.
- Withdraw simulated funds.
- Transfer funds.
- View transaction history.
- Track transaction status.
- View spending analytics.
- Create and monitor complaints.

### 3.2 Administrator

An administrator can:

- Monitor registered customers.
- Review account information.
- Monitor transaction activity.
- Investigate pending transactions.
- Review reconciliation exceptions.
- Review suspicious activity alerts.
- Manage complaints.
- View audit records.

Administrative privileges must be protected through role-based authorization.

---

## 4. Functional Requirements

### FR-01: User Authentication

- The system shall allow new users to register.
- The system shall authenticate registered users.
- The system shall support secure logout.
- The system shall protect customer-specific resources.
- The system shall restrict administrative operations to authorized administrators.

### FR-02: Account Management

- The system shall support multiple accounts per customer.
- Each account shall have a unique account identifier.
- Each account shall have an account type.
- Each account shall have an associated status.
- Customers shall only access accounts they own.
- Closed or blocked accounts shall not perform prohibited operations.

### FR-03: Deposit

- The system shall allow permitted deposits of simulated funds.
- Deposit amounts must be positive.
- Deposits shall generate transaction records.
- Deposits shall create corresponding ledger entries.
- Deposits shall update the account's financial position consistently.

### FR-04: Withdrawal

- The system shall allow withdrawals from eligible accounts.
- Withdrawal amounts must be positive.
- The system shall verify available funds.
- Insufficient-fund requests shall be rejected.
- Successful withdrawals shall create transaction and ledger records.

### FR-05: Fund Transfer

- The system shall support transfers between eligible accounts.
- Source and destination accounts must be valid.
- The sender must own or be authorized to use the source account.
- The source and destination accounts must be eligible for transfers.
- The transfer amount must be positive.
- The sender must have sufficient available funds.
- Successful transfers must produce balanced ledger entries.
- The same transfer must not be financially processed twice.

### FR-06: Transaction Management

- Each transaction shall have a unique reference.
- The system shall record transaction type, amount, accounts, timestamps and status.
- Customers shall be able to view their transaction history.
- Customers shall be able to retrieve transaction details.
- The system shall maintain transaction status history.
- Invalid status transitions shall be rejected.

### FR-07: Idempotency

- The system shall support idempotency keys for financial requests.
- Repeated requests using the same key and same request payload shall not repeat the financial operation.
- Reusing a key with a different payload shall be rejected.
- Idempotency records shall be associated with the appropriate customer and operation.
- Concurrent duplicate requests shall not create duplicate financial effects.

### FR-08: Transaction Reconciliation

- The system shall identify transactions that require reconciliation.
- Reconciliation shall inspect transaction records and ledger entries.
- The system shall distinguish unresolved transactions from confirmed failures.
- Reconciliation results shall be recorded.
- A transaction shall not be marked successful merely because a request was received.
- Financial corrections shall use reversal entries rather than editing posted ledger entries.

### FR-09: Ledger Management

- The system shall maintain debit and credit entries.
- Every posted financial operation shall balance.
- Ledger entries shall be associated with their corresponding transactions.
- Posted ledger entries shall be immutable.
- Corrections shall be represented through new reversal entries.
- Account balances shall be verifiable against ledger records.

### FR-10: Spending Analytics

- The system shall categorise eligible transactions.
- The system shall generate spending summaries.
- Customers shall be able to view monthly financial summaries.
- The system shall support basic budget creation.
- The system shall generate alerts when configured budget thresholds are reached.

### FR-11: Suspicious Activity Monitoring

- The system shall support configurable monitoring rules.
- The system shall flag transactions that match configured rules.
- Administrators shall be able to review flagged activity.
- The system shall maintain alert statuses and investigation history.

### FR-12: Complaint Management

- Customers shall be able to submit transaction-related complaints.
- Each complaint shall have a unique reference.
- Customers shall be able to view complaint status.
- Administrators shall be able to investigate complaints.
- Complaint updates shall be recorded.

### FR-13: Administrative Monitoring

- Administrators shall be able to view transaction summaries.
- Administrators shall be able to identify unresolved transactions.
- Administrators shall be able to review suspicious activity.
- Administrators shall be able to monitor complaints.
- Administrative actions shall be auditable.

---

## 5. Non-Functional Requirements

### NFR-01: Reliability
Financial operations must preserve consistency even when exceptions occur.

### NFR-02: Security
The application must implement authentication, authorization, input validation and secure password storage.

### NFR-03: Data Integrity
The system must maintain accurate account and ledger records.

### NFR-04: Maintainability
Business logic should be separated into reusable modules instead of placing all logic inside Django views.

### NFR-05: Testability
Important business operations must support automated unit and integration testing.

### NFR-06: Performance
Database queries and application operations should be designed efficiently for the expected demonstration workload.

### NFR-07: Usability
The interface should provide clear navigation, transaction details and understandable status information.

### NFR-08: Auditability
Important financial operations and administrative actions must be traceable.

---

## 6. Business Rules

1. Monetary values must use Python `Decimal`, never `float`.
2. Transaction amounts must be greater than zero.
3. A customer cannot transfer funds from an account they do not own or control.
4. An account cannot spend more than its available balance.
5. Every posted transfer must have balanced debit and credit entries.
6. A transaction reference must be unique.
7. Idempotency keys must prevent repeated financial effects.
8. Posted ledger entries must not be edited or deleted.
9. Reversals must be recorded as new financial entries.
10. Transaction status changes must follow permitted transitions.
11. A network timeout must not automatically be treated as a financial failure.
12. Customer data must not be accessible to unauthorized users.
13. Reconciliation must rely on recorded transaction and ledger evidence.
14. A transaction that has already been financially posted must not be posted again during reconciliation.

---

## 7. Transaction Status Definitions

| Status | Meaning |
|---|---|
| INITIATED | Request has been received and recorded |
| PROCESSING | The transaction is being processed |
| PENDING | Final outcome is not yet confirmed |
| SUCCESSFUL | Financial operation has been completed and recorded |
| FAILED | Transaction definitively failed without a completed financial effect |
| REVERSED | A previously posted financial operation has been compensated through a reversal |

The application will maintain status history with timestamps and reasons.

An uncertain client response is not itself a transaction status or proof of failure. The backend must determine the actual recorded outcome.

---

## 8. Important Transaction Scenarios

### Scenario 1: Successful Transfer
- Customer initiates a valid transfer.
- Source account has sufficient funds.
- Financial entries are posted.
- Transaction becomes successful.

### Scenario 2: Insufficient Balance
- Customer requests a transfer exceeding available funds.
- Validation rejects the operation.
- No financial ledger entries are posted.

### Scenario 3: Duplicate Request
- Customer submits the same request twice with the same idempotency key.
- The existing result is returned.
- No duplicate financial operation occurs.

### Scenario 4: Lost Response
- The transfer is successfully processed.
- The client loses its connection before receiving confirmation.
- The customer checks the transaction reference.
- The system retrieves the existing result without repeating the transfer.

### Scenario 5: Pending Transaction
- A simulated failure interrupts processing before its outcome is known.
- The transaction remains pending.
- Reconciliation investigates the recorded state.
- The transaction is resolved only after sufficient evidence is available.

### Scenario 6: Reversal
- A previously posted transaction is determined to require compensation.
- A reversal operation creates corresponding ledger entries.
- The original ledger records remain unchanged.
- The reversal is linked to the original transaction.

---

## 9. Acceptance Criteria for the MVP

The MVP will be considered complete when:

- Customers can register and authenticate.
- Customers can manage their own accounts.
- Deposits and withdrawals work correctly.
- Customers can transfer simulated funds.
- Invalid requests are rejected.
- Transaction references are generated.
- Transaction history is available.
- Double-entry ledger records remain balanced.
- Duplicate requests cannot cause duplicate financial effects.
- Pending transactions can be investigated through reconciliation.
- Reversals preserve the original financial history.
- Administrative monitoring is available.
- Automated tests cover important success and failure scenarios.

---

## 10. Project Scope and Priorities

### MVP – Priority 1

- Authentication.
- Account management.
- Deposits and withdrawals.
- Fund transfers.
- Transaction history.
- Double-entry ledger.
- Idempotency.
- Transaction status management.
- Pending transaction simulation.
- Reconciliation.
- Basic administrator dashboard.

### Advanced – Priority 2

- Spending analytics.
- Budget monitoring.
- Suspicious activity detection.
- Complaint and dispute management.
- Advanced audit and reporting.

---

## 11. Assumptions and Limitations

- All accounts and funds are fictional.
- No actual banking network is connected.
- Network disruptions will be simulated.
- Reconciliation will use the application's internal transaction and ledger records.
- The project is intended for educational and portfolio purposes.
- Production banking security and regulatory requirements are outside the initial project scope.

## 12. Conclusion

FinCore aims to demonstrate practical backend engineering through a banking application that prioritises transaction reliability, data consistency and maintainable software design.

The primary focus is to implement banking operations correctly and understand the engineering principles behind them.