# FinCore – Admin User Journeys

## 1. Objective

Define how administrators monitor customers, accounts, transactions and complaints.

The admin module must provide controlled access to operational information, support transaction investigation and maintain an auditable record of administrative activities.

## 2. Actors

- Administrator: Monitors the system and performs authorised operations.
- FinCore System: Maintains transaction records, statuses and audit logs.
- Customer: May submit complaints or request assistance.

## 3. Admin Authentication

1. Administrator opens the admin login page.
2. Administrator enters valid credentials.
3. System authenticates the administrator.
4. System verifies the administrator's role and permissions.
5. Administrator is redirected to the admin dashboard.

Business rules:
- Admin access must be separate from customer permissions.
- Only authorised administrators can access administrative operations.
- Sensitive operations must require appropriate permissions.
- Administrative actions must be recorded in audit logs.

## 4. Admin Dashboard

The dashboard should display:

- Total registered customers.
- Total active accounts.
- Total transactions.
- Successful transactions.
- Failed transactions.
- Pending transactions.
- Open complaints.

Administrators should be able to navigate to individual management sections.

Dashboard information must reflect actual system records.

## 5. Customer Management

1. Administrator opens Customer Management.
2. System displays registered customers.
3. Administrator searches using permitted customer details.
4. Administrator opens a customer profile.
5. System displays relevant customer and account information.
6. Administrator performs permitted administrative actions.

Rules:
- Customer information must be protected.
- Sensitive information must be masked where appropriate.
- Access to customer records must be logged.
- Account restrictions must follow authorised procedures.

## 6. Account Monitoring

1. Administrator opens Account Monitoring.
2. System displays available accounts.
3. Administrator searches for an account.
4. Administrator views account details and transaction history.
5. System displays account status and relevant information.
6. Administrator performs authorised account-related actions.

## 7. Transaction Monitoring

1. Administrator opens Transaction Monitoring.
2. System displays transactions.
3. Administrator filters by:
   - Transaction reference.
   - Customer or account.
   - Transaction status.
   - Date range.
   - Transaction type.
4. Administrator selects a transaction.
5. System displays:
   - Transaction reference.
   - Sender and receiver.
   - Amount.
   - Current status.
   - Creation and update timestamps.
   - Ledger entries.
   - Transaction event timeline.

## 8. Pending Transaction Investigation

### Scenario

A customer reports that money was deducted, but the receiver has not received the amount.

### Workflow

1. Administrator opens Pending Transaction Monitoring.
2. System displays transactions requiring investigation.
3. Administrator searches using the transaction reference.
4. System displays transaction details and event history.
5. Administrator examines processing records and ledger entries.
6. Administrator checks available reconciliation information.
7. Administrator records investigation findings.
8. An authorised action is taken based on available evidence.
9. System updates the transaction through a valid state transition.
10. System records the administrative action in the audit log.
11. Customer can view the updated transaction status.

Important rules:
- Uncertain transactions must not be marked successful or failed without sufficient evidence.
- Pending transactions must not be blindly retried.
- Financial corrections must use the appropriate reversal process.
- Every investigation must be traceable.
- Reconciliation will use simulated transaction and provider records. FinCore will not connect to actual banking networks.

## 9. Complaint Management

1. Customer submits a complaint.
2. System creates a complaint with a unique reference.
3. Administrator opens Complaint Management.
4. Administrator views submitted complaints.
5. Administrator selects a complaint.
6. System displays complaint details and associated transaction.
7. Administrator reviews the information.
8. Administrator records investigation notes.
9. Administrator updates the complaint status.
10. Customer can view complaint progress.

Proposed complaint statuses:

- Submitted
- Under Review
- Awaiting Information
- Resolved
- Rejected
- Closed

## 10. Audit Logs

The system must record important administrative activities:

- Administrative login events.
- Customer account restrictions.
- Transaction investigations.
- Reconciliation decisions.
- Reversal requests and approvals.
- Complaint status changes.

Each audit record should contain:

- Administrator identifier.
- Action performed.
- Related entity or transaction reference.
- Timestamp.
- Relevant action details.

Audit records must not be silently modified or deleted through normal administrative operations.

## 11. Acceptance Criteria

- Only authorised administrators can access admin operations.
- Dashboard information reflects system records.
- Administrators can search and inspect transactions.
- Pending transactions can be investigated.
- Invalid transaction state changes are rejected.
- Complaints can be tracked.
- Administrative activities are recorded.
- Unauthorised operations are prevented.
- Sensitive customer information is protected.

## 12. Testing Scenarios

| Test | Expected Result |
|---|---|
| Valid admin login | Dashboard displayed |
| Invalid admin login | Access denied |
| Customer accesses admin page | Access denied |
| Search valid transaction | Correct transaction displayed |
| Search invalid reference | Not-found response |
| Investigate pending transaction | Investigation recorded |
| Invalid status transition | Operation rejected |
| Unauthorised reversal | Operation rejected |
| Update complaint status | Updated and logged |
| View audit history | Recorded actions displayed |