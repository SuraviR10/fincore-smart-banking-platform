# FinCore – System Design Document

## 1. Introduction

This document describes the high-level architecture, application modules, processing workflows and technical design of FinCore.

The initial implementation will use a modular monolithic architecture with Django and PostgreSQL.

## 2. Architecture Overview

### 2.1 Architecture Style

**Modular Monolith**

The application will be developed as one Django application with logically separated modules.

We will not introduce microservices in the initial version because they would add unnecessary deployment, communication and operational complexity.

### 2.2 High-Level Architecture

```text
                 CUSTOMER / ADMIN
                        |
                        v
                 FRONTEND LAYER
              HTML / CSS / JavaScript
                        |
                        v
                 DJANGO WEB LAYER
                URLs / Views / Forms
                        |
                        v
               BUSINESS LOGIC LAYER
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   Accounts         Transactions       Ledger
     Engine            Engine          Engine
       |                |                |
       +----------------+----------------+
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      Idempotency   Reconciliation  Monitoring
        Engine         Engine         Engine
          |             |             |
          +-------------+-------------+
                        |
                        v
                 DJANGO ORM
                        |
                        v
                  POSTGRESQL
```

Additional application modules will handle authentication, analytics, complaints and administrative operations.

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Backend | Django |
| Database | PostgreSQL |
| ORM | Django ORM |
| Frontend | HTML, CSS, JavaScript |
| Templates | Django Templates |
| API | Django REST Framework (planned) |
| Testing | pytest / Django Test Framework |
| Version Control | Git and GitHub |

## 4. Application Modules

### 4.1 Users Module

Responsibilities:
- User registration.
- Authentication.
- Profile management.
- Role management.
- Authorization.

Django's authentication system will be used instead of implementing password storage and authentication from scratch.

### 4.2 Accounts Module

Responsibilities:
- Account creation.
- Account ownership.
- Account types.
- Account status.
- Account balance retrieval.
- Account validation.

### 4.3 Transactions Module

Responsibilities:
- Deposits.
- Withdrawals.
- Transfers.
- Transaction references.
- Transaction status.
- Transaction history.
- Transaction validation.

Business logic will be implemented in dedicated service functions or classes, not directly inside views.

### 4.4 Ledger Module

Responsibilities:
- Debit entries.
- Credit entries.
- Ledger posting.
- Reversal entries.
- Ledger verification.
- Financial audit trail.

The ledger will be the authoritative financial record for posted operations.

### 4.5 Idempotency Module

Responsibilities:
- Generate or accept idempotency keys.
- Associate keys with customers and operations.
- Detect duplicate requests.
- Validate repeated request payloads.
- Return existing results for matching retries.
- Prevent concurrent duplicate processing.

### 4.6 Reconciliation Module

Responsibilities:
- Identify unresolved transactions.
- Inspect transaction and ledger records.
- Detect inconsistencies.
- Record reconciliation attempts.
- Resolve transactions when sufficient evidence exists.
- Maintain reconciliation history.

### 4.7 Analytics Module

Responsibilities:
- Transaction categorisation.
- Income summaries.
- Expense summaries.
- Monthly reports.
- Budget monitoring.

### 4.8 Monitoring Module

Responsibilities:
- Apply transaction monitoring rules.
- Detect unusual patterns.
- Generate alerts.
- Support administrative review.

### 4.9 Disputes Module

Responsibilities:
- Create complaints.
- Associate complaints with transactions.
- Track complaint statuses.
- Record investigation updates.
- Maintain resolution history.

### 4.10 Core Module

Responsibilities:
- Shared utilities.
- Common validators.
- Money-related helpers.
- Reusable exceptions.
- Common constants.

---

## 5. Transaction Processing Design

### 5.1 Fund Transfer Workflow

```text
Customer submits transfer
          |
          v
Validate request
          |
          v
Check idempotency key
          |
          v
Is this a duplicate?
       /       \
     Yes        No
      |          |
      v          v
Return existing  Validate accounts
result           and ownership
                    |
                    v
             Validate amount
                    |
                    v
             Check available funds
                    |
                    v
             Start DB transaction
                    |
                    v
             Lock required accounts
                    |
                    v
             Create transaction
                    |
                    v
             Create debit and credit
                 ledger entries
                    |
                    v
             Verify ledger balance
                    |
                    v
             Commit DB transaction
                    |
                    v
             Mark transaction successful
                    |
                    v
             Return transaction result
```

The exact implementation order will be refined during development to ensure idempotency, account locking and transaction creation are concurrency-safe.

### 5.2 Atomicity

A transfer must not debit the sender without also crediting the receiver.

We will use Django's `transaction.atomic()` to ensure that related database changes either commit together or roll back together.

### 5.3 Concurrency Control

Two transfers may attempt to use the same account balance simultaneously.

We will use appropriate database locking, such as Django's `select_for_update()` on PostgreSQL, when processing financial operations.

The system must recheck available funds while holding the necessary locks.

### 5.4 Idempotency

Each financial request will be associated with an idempotency key.

The system will:
1. Receive the request and key.
2. Identify the customer and operation.
3. Check whether the key has already been used.
4. Compare the stored request payload with the new payload.
5. Return the previous result for a matching completed request.
6. Reject a conflicting reuse of the key.
7. Process a genuinely new request exactly once.

Idempotency records and financial changes must be coordinated transactionally.

### 5.5 Transaction Status Management

The transaction status will be controlled by defined transition rules.

```text
INITIATED
    |
    v
PROCESSING
    |
    +--------> SUCCESSFUL
    |
    +--------> FAILED
    |
    +--------> PENDING
                    |
                    v
              RECONCILIATION
                    |
              +-----+------+
              |            |
              v            v
         SUCCESSFUL       FAILED

SUCCESSFUL
    |
    v
REVERSAL PROCESS
    |
    v
REVERSED
```

A reversal is a compensating financial operation. It does not erase the original transaction or ledger entries.

A pending transaction must not be declared failed merely because a simulated network timeout occurred.

### 5.6 Lost Response Simulation

We will simulate the following scenario:

1. The backend processes a transfer.
2. The database commits the transaction and ledger entries.
3. The simulated client response is interrupted.
4. The customer retries or checks the transaction.
5. The idempotency mechanism or transaction reference retrieves the original result.
6. No second transfer is processed.

We will also simulate an interruption before the financial operation commits. In that case, the database transaction must roll back, and the request must be safely handled on retry.

---

## 6. Ledger Design Principles

FinCore will implement double-entry bookkeeping.

For every posted financial operation:

**Total debit amount = Total credit amount**

Example: A transfer of ₹1,000 from Account A to Account B.

| Account | Entry | Amount |
|---|---|---:|
| Account A | Debit | ₹1,000 |
| Account B | Credit | ₹1,000 |

The ledger will maintain immutable posted records.

Corrections will be performed through reversal entries and new transactions rather than modifying historical records.

The system will use `Decimal` for money calculations.

---

## 7. Account Balance Strategy

The ledger will be the authoritative record of financial activity.

For efficient account access, the Account model may also maintain a materialized balance.

If we maintain both:
- Every posted financial operation must update the ledger and account balance atomically.
- Account balance must match the ledger-derived balance.
- Reconciliation must detect discrepancies.
- The balance cache must never become an independent source of truth.

The detailed balance calculation rules will be finalised during database implementation.

---

## 8. Frontend Design

The initial frontend will use Django Templates with HTML, CSS and JavaScript.

### Customer Pages

1. Registration and login.
2. Customer dashboard.
3. Account overview.
4. Deposit and withdrawal.
5. Transfer funds.
6. Transaction history.
7. Transaction details and tracking.
8. Spending analytics.
9. Complaint management.

### Admin Pages

1. Administrative dashboard.
2. Customer overview.
3. Account monitoring.
4. Transaction monitoring.
5. Pending transaction review.
6. Reconciliation exceptions.
7. Suspicious activity alerts.
8. Complaint management.

The frontend will communicate with backend views initially. REST APIs can be introduced where they provide a clear benefit.

---

## 9. Security Design

- Use Django's built-in authentication.
- Use password hashing rather than storing plain-text passwords.
- Enforce ownership checks for customer resources.
- Apply role-based permissions.
- Use Django CSRF protection for form submissions.
- Validate all input on the server.
- Keep credentials in environment variables.
- Avoid exposing sensitive information in error messages.
- Maintain audit logs.
- Protect administrative routes.
- Use database constraints in addition to application validation.

---

## 10. Testing Strategy

### Unit Testing

Test individual business logic components:
- Money validation.
- Account validation.
- Deposit and withdrawal calculations.
- Transfer validation.
- Transaction state transitions.
- Idempotency checks.
- Ledger balance verification.

### Integration Testing

Test combined operations:
- Account creation.
- Successful transfer.
- Database rollback.
- Duplicate request handling.
- Concurrent transfers.
- Reconciliation.
- Reversal processing.

### Edge Case Testing

- Zero transaction amount.
- Negative transaction amount.
- Insufficient balance.
- Invalid destination account.
- Unauthorized account access.
- Repeated requests.
- Concurrent transfers.
- Interrupted processing.
- Lost client response.
- Inconsistent ledger records.

---

## 11. Development Approach

Development will follow an incremental process:

1. Python core logic.
2. Business validation.
3. Unit testing.
4. Django integration.
5. Database implementation.
6. Financial transaction processing.
7. Reliability features.
8. Frontend integration.
9. Advanced monitoring and analytics.
10. Final testing and documentation.

Each milestone should be tested before it is committed to GitHub.

---

## 12. Future Improvements

Possible extensions after the MVP:

- REST API expansion.
- Improved monitoring rules.
- More detailed audit reporting.
- Real-time dashboard updates.
- Enhanced analytics.
- Containerised deployment.
- Cloud deployment.

These are future possibilities, not requirements for the initial implementation.

## 13. Conclusion

The FinCore architecture prioritises modularity, testability, financial consistency and maintainability.

The modular monolith approach allows us to develop and understand each component independently while keeping the overall application manageable.