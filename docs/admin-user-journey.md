# FinCore – Admin User Journeys

## 1. Objective

Define how administrators monitor customers, accounts, transactions and complaints within FinCore.

The admin module must provide controlled access to operational information, support transaction investigation and maintain an auditable record of administrative activities.

## 2. Actors

- **Administrator:** Monitors the system and performs authorised administrative operations.
- **FinCore System:** Maintains transaction records, statuses, audit logs and account information.
- **Customer:** May submit complaints or request assistance regarding transactions.

## 3. Admin Authentication and Access

1. Administrator opens the admin login page.
2. Administrator enters valid credentials.
3. System authenticates the administrator.
4. System verifies the administrator's role and permissions.
5. Administrator is redirected to the admin dashboard.

### Business Rules

- Admin access must be separate from ordinary customer permissions.
- Only authorised administrators can access administrative operations.
- Sensitive operations must require appropriate permissions.
- Administrative actions must be recorded in audit logs.

## 4. Admin Dashboard Journey

1. Administrator logs in.
2. System displays the admin dashboard.
3. Dashboard displays:
   - Total registered customers.
   - Total active accounts.
   - Total transactions.
   - Successful transactions.
   - Failed transactions.
   - Pending transactions.
   - Open complaints.
4. Administrator can navigate to individual management sections.
5. Dashboard information must reflect the underlying system records.

## 5. Customer Management Journey

1. Administrator opens Customer Management.
2. System displays a list of registered customers.
3. Administrator searches using permitted customer details.
4. Administrator opens a customer's profile.
5. System displays relevant customer and account information.
6. Administrator can perform permitted administrative actions.

### Business Rules

- Customer information must be protected.
- Sensitive information must be masked where appropriate.
- Administrative access to customer records must be logged.
- Account restrictions must follow authorised procedures.

## 6. Account Monitoring Journey

1. Administrator opens Account Monitoring.
2. System displays available accounts.
3. Administrator searches for a particular account.
4. Administrator views account details and transaction history.
5. System displays the account's current status and relevant information.
6. Administrator can perform authorised account-related actions.

## 7. Transaction Monitoring Journey

1. Administrator opens Transaction Monitoring.
2. System displays a list of transactions.
3. Administrator filters transactions by:
   - Transaction reference.
   - Customer or account.
   - Transaction status.
   - Date range.
   - Transaction type.
4. Administrator selects a transaction.
5. System displays:
   - Transaction reference.
   - Sender and receiver.
   - Transaction amount.
   - Current status.
   - Creation and update timestamps.
   - Ledger entries.
   - Transaction event timeline.
6. Administrator reviews the transaction details.

## 8. Pending Transaction Investigation Journey

### Scenario

A customer reports that money was deducted, but the receiver has not received the amount.

### Workflow

1. Administrator opens Pending Transaction Monitoring.
2. System displays transactions requiring investigation.
3. Administrator searches using the transaction reference.
4. System displays the transaction details and event timeline.
5. Administrator examines the transaction's processing history and ledger entries.
6. Administrator checks available reconciliation information.
7. Administrator records investigation findings.
8. An authorised action is taken based on the available evidence.
9. System updates the transaction through a valid state transition.
10. System records the administrative action in the audit log.
11. Customer can view the updated transaction status.

### Important Rules

- An administrator must not mark an uncertain transaction as successful or failed without sufficient evidence.
- A pending transaction must not be blindly retried.
- Financial corrections must use the appropriate reversal process.
- Every investigation must have a traceable record.
- Reconciliation will use simulated transaction and provider records. FinCore will not connect to actual banking networks.

## 9. Complaint Management Journey

1. Customer submits a complaint regarding a transaction.
2. System creates a complaint with a unique reference.
3. Administrator opens Complaint Management.
4. Administrator views submitted complaints.
5. Administrator selects a complaint.
6. System displays complaint details and the associated transaction.
7. Administrator reviews the available information.
8. Administrator records investigation notes.
9. Administrator updates the complaint status.
10. Customer can view the complaint's progress.

### Proposed Complaint Statuses

- Submitted
- Under Review
- Awaiting Information
- Resolved
- Rejected
- Closed

## 10. Audit Log Management

The system must record important administrative activities, including:

- Administrative login events.
- Customer account restrictions.
- Transaction investigation activities.
- Reconciliation decisions.
- Reversal requests and approvals.
- Complaint status changes.

### Audit Record Information

Each audit record should contain:

- Administrator identifier.
- Action performed.
- Related entity or transaction reference.
- Timestamp.
- Relevant action details.

Audit records must not be silently modified or deleted through normal administrative operations.

## 11. Security and Business Rules

1. Administrative access must be role-based.
2. Customers must never access admin-only operations.
3. Administrators must only perform actions permitted by their roles.
4. Sensitive operations must be logged.
5. Transaction records must retain their history.
6. Posted ledger entries must not be directly edited.
7. Reconciliation decisions must be supported by available evidence.
8. Administrative operations must validate the current transaction state.
9. Customer information must be protected from unauthorised access.
10. All administrative actions must be traceable.

## 12. Acceptance Criteria

The admin module is considered correct when:

- Only authorised administrators can access it.
- Dashboard information is consistent with system records.
- Administrators can search and inspect transactions.
- Pending transactions can be investigated.
- Invalid transaction state changes are rejected.
- Complaint records can be tracked.
- Administrative activities are recorded.
- Unauthorised actions are prevented.
- Sensitive customer information is protected.

## 13. Testing Scenarios

| Test | Expected Result |
|---|---|
| Valid admin login | Dashboard displayed |
| Invalid admin login | Access denied |
| Customer accesses admin page | Access denied |
| Search valid transaction | Correct transaction displayed |
| Search invalid reference | Appropriate not-found response |
| Investigate pending transaction | Investigation recorded |
| Invalid status transition | Operation rejected |
| Unauthorised reversal | Operation rejected |
| Update complaint status | Status updated and logged |
| View audit history | Recorded actions displayed |
| Access another customer's restricted information | Access denied |