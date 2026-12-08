# FinCore – Database Design Document

## 1. Introduction

This document describes the initial relational database design for FinCore.

The application will use PostgreSQL as its primary database and Django ORM for database operations.

The database will store customer information, accounts, transactions, ledger entries, idempotency records, reconciliation records and monitoring information.

## 2. Database Design Principles

1. Maintain referential integrity through foreign keys.
2. Use appropriate unique constraints.
3. Store monetary values using fixed-precision decimal fields.
4. Avoid duplicate financial records.
5. Maintain immutable posted ledger entries.
6. Use database transactions for related financial changes.
7. Maintain auditability.
8. Enforce customer ownership.
9. Use indexes for frequently queried fields.
10. Store timestamps consistently using timezone-aware datetimes.

## 3. Entity Overview

The initial database will contain the following entities:

| Entity | Purpose |
|---|---|
| User | Customer and administrator identity |
| Account | Bank account information |
| Transaction | Financial operation details |
| LedgerEntry | Debit and credit records |
| IdempotencyRecord | Duplicate request prevention |
| TransactionStatusHistory | Transaction status changes |
| ReconciliationRecord | Reconciliation attempts and outcomes |
| FraudAlert | Suspicious activity records |
| Complaint | Customer complaints |
| ComplaintUpdate | Complaint investigation history |
| Budget | Customer budget information |
| TransactionCategory | Transaction categorisation |
| AuditLog | Important system activities |

## 4. Entity Relationships

```text
                  USER
                   |
          +--------+--------+
          |                 |
          v                 v
        ACCOUNT          COMPLAINT
          |
          |
    TRANSACTION
      /       \
     v         v
 SOURCE      DESTINATION
 ACCOUNT      ACCOUNT
     |
     v
 LEDGER ENTRY
     |
     +-------------------+
     |                   |
     v                   v
STATUS HISTORY      RECONCILIATION

USER
 |
 +----------> IDEMPOTENCY RECORD
 |
 +----------> BUDGET
 |
 +----------> FRAUD ALERT

TRANSACTION
 |
 +----------> COMPLAINT
 |
 +----------> FRAUD ALERT

USER
 |
 +----------> AUDIT LOG
```

A transaction can reference two accounts: the source account and destination account. Some operations, such as deposits and withdrawals, may have only one customer account.

---

## 5. Table Definitions

### 5.1 User

Stores authentication and identity information.

Django's custom user model or built-in user model will be used. We should decide on a custom user model before the first migration because changing it later can be difficult.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| username | CharField | Unique username |
| email | EmailField | User email |
| password | Django-managed | Hashed password |
| role | CharField | CUSTOMER / ADMIN |
| is_active | BooleanField | Account activation |
| date_joined | DateTimeField | Registration timestamp |

**Relationships:**
- One user can own multiple accounts.
- One user can create multiple complaints.
- One user can create multiple budgets.
- One user can have multiple idempotency records.

### 5.2 Account

Stores customer bank account information.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| account_number | CharField | Unique account number |
| user_id | ForeignKey | Account owner |
| account_type | CharField | SAVINGS / CURRENT |
| balance | DecimalField | Materialized account balance |
| status | CharField | ACTIVE / BLOCKED / CLOSED |
| currency | CharField | Account currency |
| created_at | DateTimeField | Creation timestamp |
| updated_at | DateTimeField | Last update |

**Constraints:**
- Account number must be unique.
- Balance must not be negative in the initial model.
- Account must belong to a valid user.
- Balance must use decimal precision.

**Note:** The ledger is the authoritative financial record. The account balance is a maintained value for efficient access and must be reconciled against ledger entries.

### 5.3 Transaction

Stores financial operation details.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| reference | CharField | Unique transaction reference |
| source_account | ForeignKey | Sender account, nullable for deposits |
| destination_account | ForeignKey | Receiver account, nullable for withdrawals |
| transaction_type | CharField | DEPOSIT / WITHDRAWAL / TRANSFER / REVERSAL |
| amount | DecimalField | Transaction amount |
| currency | CharField | Currency code |
| status | CharField | Transaction status |
| description | TextField | Optional description |
| created_at | DateTimeField | Creation timestamp |
| updated_at | DateTimeField | Last update |

**Constraints and rules:**
- Transaction reference must be unique.
- Amount must be positive.
- Source and destination accounts must be valid for the operation.
- Source and destination must not be the same for transfers.
- A transaction's financial effect must be applied only once.
- Reversals must reference the original transaction through an explicit relationship.

### 5.4 LedgerEntry

Stores individual financial debit and credit records.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| transaction_id | ForeignKey | Related transaction |
| account_id | ForeignKey | Associated account |
| entry_type | CharField | DEBIT / CREDIT |
| amount | DecimalField | Entry amount |
| currency | CharField | Currency code |
| created_at | DateTimeField | Posting timestamp |

**Rules:**
- Every posted financial operation must have balanced debit and credit entries.
- Amount must be positive.
- Ledger entries must be immutable after posting.
- Reversal operations must create new entries.
- Entries must be associated with their transaction.

For an internal transfer of ₹1,000:

| Account | Entry type | Amount |
|---|---|---:|
| Sender | DEBIT | ₹1,000 |
| Receiver | CREDIT | ₹1,000 |

The total debit amount must equal the total credit amount.

**Important accounting note:** In this educational design, customer account ledger entries represent changes in customer account balances. A production accounting system would also model the corresponding bank control, settlement and general-ledger accounts.

### 5.5 IdempotencyRecord

Stores request identifiers to prevent duplicate processing.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| user_id | ForeignKey | Request owner |
| key | CharField | Idempotency key |
| operation | CharField | Operation type |
| request_hash | CharField | Hash of canonical request payload |
| transaction_id | ForeignKey | Associated transaction, nullable initially |
| status | CharField | PROCESSING / COMPLETED / FAILED |
| created_at | DateTimeField | Creation timestamp |
| expires_at | DateTimeField | Optional expiry timestamp |

**Constraints:**
- Key must be unique within its defined user and operation scope.
- The same key with a different request payload must be rejected.
- Repeated matching requests must return the existing result.
- Concurrent requests must not create duplicate financial effects.

### 5.6 TransactionStatusHistory

Maintains a history of transaction status changes.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| transaction_id | ForeignKey | Related transaction |
| previous_status | CharField | Previous status |
| new_status | CharField | New status |
| reason | TextField | Reason for change |
| changed_at | DateTimeField | Change timestamp |

**Purpose:**
- Track transaction progress.
- Preserve historical status changes.
- Support transaction investigation.

### 5.7 ReconciliationRecord

Stores reconciliation attempts and their outcomes.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| transaction_id | ForeignKey | Related transaction |
| status | CharField | PENDING / RESOLVED / NEEDS_REVIEW |
| result | TextField | Investigation result |
| attempted_at | DateTimeField | Reconciliation timestamp |
| resolved_at | DateTimeField | Resolution timestamp, nullable |

**Purpose:**
- Record unresolved transaction investigations.
- Identify inconsistencies.
- Maintain a history of reconciliation attempts.

### 5.8 FraudAlert

Stores suspicious activity alerts.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| user_id | ForeignKey | Related customer |
| transaction_id | ForeignKey | Related transaction, nullable |
| alert_type | CharField | Alert category |
| description | TextField | Alert explanation |
| severity | CharField | LOW / MEDIUM / HIGH |
| status | CharField | OPEN / UNDER_REVIEW / RESOLVED |
| created_at | DateTimeField | Creation timestamp |

### 5.9 Complaint

Stores customer complaints.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| reference | CharField | Unique complaint reference |
| user_id | ForeignKey | Customer |
| transaction_id | ForeignKey | Related transaction |
| subject | CharField | Complaint subject |
| description | TextField | Complaint details |
| status | CharField | OPEN / IN_PROGRESS / RESOLVED / REJECTED |
| created_at | DateTimeField | Creation timestamp |
| updated_at | DateTimeField | Last update |

### 5.10 ComplaintUpdate

Maintains complaint investigation history.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| complaint_id | ForeignKey | Related complaint |
| updated_by | ForeignKey | Administrator or authorized user |
| message | TextField | Investigation update |
| status | CharField | Updated complaint status |
| created_at | DateTimeField | Update timestamp |

### 5.11 TransactionCategory

Stores transaction categories.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| name | CharField | Category name |
| description | TextField | Category description |

Examples:
- Food
- Shopping
- Transport
- Bills
- Salary
- Other

### 5.12 Budget

Stores customer budget information.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| user_id | ForeignKey | Customer |
| category_id | ForeignKey | Transaction category |
| amount_limit | DecimalField | Budget amount |
| period | CharField | MONTHLY |
| start_date | DateField | Budget start date |
| created_at | DateTimeField | Creation timestamp |

### 5.13 AuditLog

Maintains important system activity records.

| Field | Type | Description |
|---|---|---|
| id | UUID / BigAutoField | Primary key |
| user_id | ForeignKey | Actor, nullable for system events |
| action | CharField | Action type |
| entity_type | CharField | Affected entity |
| entity_id | CharField | Affected record identifier |
| details | JSONField | Relevant event details |
| created_at | DateTimeField | Event timestamp |

Audit records should not store passwords, authentication secrets or unnecessary sensitive data.

---

## 6. Relationship Summary

| Relationship | Type |
|---|---|
| User → Account | One-to-Many |
| User → Complaint | One-to-Many |
| User → Budget | One-to-Many |
| User → IdempotencyRecord | One-to-Many |
| User → FraudAlert | One-to-Many |
| User → AuditLog | One-to-Many |
| Account → Source Transactions | One-to-Many |
| Account → Destination Transactions | One-to-Many |
| Transaction → LedgerEntry | One-to-Many |
| Transaction → StatusHistory | One-to-Many |
| Transaction → ReconciliationRecord | One-to-Many |
| Transaction → Complaint | One-to-Many |
| Transaction → FraudAlert | One-to-Many |
| Complaint → ComplaintUpdate | One-to-Many |
| TransactionCategory → Budget | One-to-Many |

---

## 7. Important Database Constraints

### 7.1 Unique Constraints
- User email or username, according to the authentication design.
- Account number.
- Transaction reference.
- Complaint reference.
- Idempotency key within its defined scope.
- Transaction category name, if categories are global.

### 7.2 Check Constraints
- Transaction amount must be greater than zero.
- Ledger entry amount must be greater than zero.
- Account balance must not be negative under the initial account rules.
- Budget limit must be greater than zero.

### 7.3 Foreign Key Constraints
- Every account must reference an existing owner.
- Every ledger entry must reference a valid transaction and account.
- Every complaint must reference an existing customer.
- Every reconciliation record must reference a transaction.

Financial records should use protective deletion rules. Posted transactions and ledger history must not disappear when a user or account is deactivated.

---

## 8. Indexing Strategy

Indexes will be considered for frequently queried fields.

| Table | Candidate indexed fields |
|---|---|
| Account | account_number, user_id |
| Transaction | reference, source_account, destination_account, status, created_at |
| LedgerEntry | transaction_id, account_id, created_at |
| IdempotencyRecord | user_id, key |
| TransactionStatusHistory | transaction_id, changed_at |
| ReconciliationRecord | transaction_id, status |
| Complaint | reference, user_id, status |
| FraudAlert | user_id, status, created_at |

Unique constraints may automatically create indexes in PostgreSQL.

Indexes will be added based on actual query requirements rather than indiscriminately.

---

## 9. Monetary Data Handling

All monetary values will use Django's `DecimalField`.

Initial proposed configuration:

- Maximum digits: 18
- Decimal places: 2
- Currency: INR (initial demonstration currency)

Python calculations must use `Decimal`.

Example:

```python
from decimal import Decimal

amount = Decimal("1000.00")
```

Never use:

```python
amount = 1000.50
```

Binary floating-point values can introduce precision errors in financial calculations.

---

## 10. Transaction and Ledger Consistency

The following operations must be performed atomically:

### Deposit
- Create transaction.
- Create corresponding ledger entries.
- Update materialized account balance.
- Update transaction status.
- Commit all changes together.

### Withdrawal
- Lock and validate account.
- Check available funds.
- Create transaction.
- Create ledger entries.
- Update account balance.
- Commit all changes together.

### Transfer
- Lock both accounts in a consistent order.
- Validate ownership and account status.
- Verify sufficient funds.
- Create transaction.
- Create debit and credit ledger entries.
- Update both materialized balances.
- Commit all changes together.

If an operation fails before commit, all associated changes must roll back.

For a transfer, the ledger must balance before the operation is considered successfully posted.

---

## 11. Deletion and Historical Records

Financial records must be preserved.

- Posted ledger entries must not be deleted or edited.
- Completed transactions must remain available for audit.
- Reversals must preserve original transaction records.
- Closed accounts should be deactivated rather than physically deleted when financial history exists.
- User deactivation must not remove associated financial history.

---

## 12. Future Database Improvements

After the MVP, possible improvements include:

- Separate currency support.
- More detailed accounting accounts.
- Database partitioning for large transaction volumes.
- Advanced audit event storage.
- Reporting optimisation.
- Improved reconciliation scheduling.

These improvements are not required for the initial version.

---

## 13. Conclusion

The FinCore database design prioritises referential integrity, transaction consistency, accurate monetary calculations and auditability.

The ledger will act as the authoritative financial record, while the other tables will support account management, transaction processing, monitoring and reporting.