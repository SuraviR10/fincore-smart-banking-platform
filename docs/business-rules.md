# FinCore – Business Rules

## 1. Objective

Define the business rules governing customers, accounts, deposits, withdrawals, transfers, transaction statuses and the financial ledger.

All financial operations must be validated by the backend. Frontend validation alone is never sufficient.

## 2. Customer Rules

1. Each customer must have a unique internal identifier.
2. Customer registration must validate required information.
3. Authentication credentials must be stored securely.
4. Customers must only access their own authorised information.
5. Customer accounts must be associated with the correct customer.

## 3. Account Rules

1. Each account must have a unique account identifier.
2. Each account must belong to a customer.
3. Accounts must have a defined status.
4. Only eligible active accounts can perform financial transactions.
5. An account must not be used by an unauthorised customer.
6. Account balances must remain consistent with recorded financial activity.
7. Monetary values must use decimal precision, never floating-point arithmetic.

Proposed account statuses:

- Active
- Frozen
- Closed

## 4. Deposit Rules

1. Deposit amount must be greater than zero.
2. Deposit amount must satisfy applicable limits.
3. Deposit must be associated with a valid eligible account.
4. A successful deposit must create appropriate ledger entries.
5. Duplicate deposit requests must not create duplicate deposits.
6. The transaction must be recorded in transaction history.

## 5. Withdrawal Rules

1. Withdrawal amount must be greater than zero.
2. Account must be active and eligible.
3. Available balance must be sufficient.
4. Withdrawal limits must be enforced.
5. A successful withdrawal must create balanced ledger entries.
6. Duplicate requests must not cause multiple withdrawals.
7. A failed withdrawal must not change the account balance.

## 6. Money Transfer Rules

1. Sender and receiver accounts must exist.
2. Both accounts must be eligible for the transfer.
3. Transfer amount must be greater than zero.
4. Sender must have sufficient available balance.
5. Sender and receiver must not be the same account.
6. Transfer limits must be enforced.
7. A successful transfer must debit the sender and credit the receiver.
8. Both sides of a transfer must be recorded atomically.
9. Every transfer must have a unique transaction reference.
10. Repeated requests with the same idempotency key must not create duplicate transfers.
11. Every successful transfer must have balanced ledger entries.
12. The customer must be able to retrieve the original transaction status.

## 7. Double-Entry Ledger Rules

FinCore must use a double-entry ledger for financial operations.

For every posted financial transaction:

- At least one debit entry must exist.
- At least one corresponding credit entry must exist.
- Total debits must equal total credits.
- Each entry must reference its transaction.
- Entries must record the account, amount, direction and timestamp.

Example:

A customer transfers ₹1,000 from Account A to Account B.

| Account | Debit | Credit |
|---|---:|---:|
| Account A | ₹1,000 | ₹0 |
| Account B | ₹0 | ₹1,000 |
| Total | ₹1,000 | ₹1,000 |

Ledger rules:

1. Posted entries must not be edited or deleted.
2. Corrections must be made through reversal entries.
3. Ledger records must remain traceable.
4. Ledger operations must be atomic.
5. Ledger entries must use consistent decimal precision.

## 8. Transaction Status Rules

Proposed transaction statuses:

- Initiated
- Processing
- Pending
- Successful
- Failed
- Reversed

A transaction must follow explicitly permitted state transitions.

General rules:

1. A transaction must not skip required processing stages.
2. A pending transaction must not be treated as a confirmed failure.
3. A transaction must not be marked successful without satisfying its processing conditions.
4. A failed transaction must not have posted financial effects unless those effects are explicitly corrected.
5. A successful transaction must not be silently changed to failed.
6. A reversal must preserve the original transaction history.

The exact transition table will be defined and enforced in the transaction service.

## 9. Idempotency Rules

1. Financial requests must support idempotency.
2. Each idempotency key must be associated with the authenticated customer and operation.
3. Repeated requests with the same key and same request details must return the original result.
4. Reuse of a key with different request details must be rejected.
5. Idempotency records must be stored persistently.
6. Idempotency must be enforced on the backend and protected against concurrent requests.

## 10. Transaction Reliability Rules

1. Financial changes must be performed within appropriate database transactions.
2. Database failures before commit must roll back all related financial changes.
3. A lost HTTP response must not automatically imply transaction failure.
4. Customers must be able to retrieve transactions using their references.
5. Uncertain outcomes must remain identifiable.
6. Reconciliation must use available authoritative records.
7. FinCore will simulate reconciliation using internal and simulated provider records.
8. A retry must never blindly repeat a financial side effect.

## 11. Reversal Rules

1. Reversals must reference the original transaction.
2. Original ledger entries must remain unchanged.
3. Reversal entries must be recorded separately.
4. A transaction must not be reversed more than permitted by its business state.
5. Reversal operations must be authorised.
6. Every reversal must be traceable.
7. Reversal amounts must follow the original transaction's financial rules.

## 12. Complaint Rules

1. Every complaint must have a unique reference.
2. A complaint may be linked to a transaction.
3. Only authorised users may update complaint records.
4. Complaint status changes must be recorded.
5. Investigation notes must be traceable.
6. Customers must be able to view their own complaint progress.

## 13. Security and Audit Rules

1. Authentication is required for protected operations.
2. Role-based permissions must be enforced.
3. Customers must not access other customers' accounts or transactions.
4. Administrative actions must be logged.
5. Sensitive information must be protected.
6. Important financial changes must be auditable.

## 14. General Financial Integrity Rules

1. Use Decimal for all monetary calculations.
2. Apply consistent currency precision.
3. Validate amounts on the backend.
4. Prevent negative or zero financial operations where prohibited.
5. Enforce database constraints where appropriate.
6. Handle concurrent operations safely.
7. Preserve transaction and ledger history.
8. Verify account and ledger consistency through reconciliation.