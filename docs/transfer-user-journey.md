# FinCore – Money Transfer User Journey

## 1. Objective

Define how a customer transfers money between two accounts within FinCore.

The system must process transfers reliably, prevent duplicate transactions and provide accurate transaction status even when network interruptions occur.

## 2. Actors

- **Customer:** Initiates and monitors a money transfer.
- **FinCore System:** Validates and processes the transfer.
- **Administrator:** Monitors transactions and investigates unresolved cases.

## 3. Preconditions

- Customer must be authenticated.
- Sender account must exist and be active.
- Receiver account must exist and be eligible to receive transfers.
- Sender must have sufficient available balance.
- Transfer amount must be greater than zero.

## 4. Normal Transfer Flow

1. Customer logs into FinCore.
2. Customer navigates to the Transfer Money page.
3. Customer selects the source account.
4. Customer enters the receiver account details.
5. Customer enters the transfer amount.
6. System validates the entered details.
7. System displays a transfer review page.
8. Customer confirms the transfer.
9. System creates and processes the transaction.
10. System records the corresponding ledger entries.
11. System displays the final transaction status.
12. Customer can view the transaction in transaction history.

## 5. Alternative and Failure Flows

### 5.1 Insufficient Balance

- Customer enters an amount greater than the available balance.
- System rejects the transfer.
- No financial entries are posted.
- Customer receives an appropriate error message.

### 5.2 Invalid Receiver

- Customer enters an invalid or inactive destination account.
- System rejects the transfer.
- No financial entries are posted.

### 5.3 Invalid Transfer Amount

- Customer enters zero, a negative amount or an amount exceeding the permitted transfer limit.
- System rejects the request.

### 5.4 Network Interruption

- Customer confirms a transfer.
- The server may process the transfer successfully.
- The response may not reach the customer's browser.
- The customer must be able to retrieve the original transaction status.
- Retrying the request must not create a duplicate transfer.

### 5.5 Pending Transaction

- System cannot immediately confirm the final outcome.
- Transaction is marked as pending or processing.
- Customer can track its status.
- System must not incorrectly display it as successful or failed.
- An authorised reconciliation process determines the appropriate next action.

## 6. Transaction Statuses

- Initiated
- Processing
- Pending
- Successful
- Failed
- Reversed

Only valid state transitions should be permitted.

## 7. Important Business Rules

1. A transfer must never debit an account without the corresponding credit being accounted for.
2. Total debit entries must equal total credit entries for a balanced transaction.
3. A transaction must not be processed twice because of repeated requests.
4. Money values must use decimal precision.
5. Posted ledger entries must not be edited or deleted.
6. Corrections must be recorded through appropriate reversal entries.
7. Financial updates must be atomic.
8. Every transaction must have a unique reference.
9. Customers must only access their own authorised account and transaction information.
10. Pending transactions must be handled separately from confirmed failures.

## 8. Acceptance Criteria

The transfer feature is considered correct when:

- A valid transfer updates both accounts correctly.
- An invalid transfer is rejected without changing account balances.
- Insufficient balance is handled safely.
- Duplicate requests do not create duplicate transfers.
- Every successful transfer has balanced ledger entries.
- Transaction history displays accurate details.
- Network interruption does not result in accidental duplicate payments.
- Pending transactions remain identifiable and traceable.
- Reversals are recorded without modifying original posted entries.

## 9. Testing Scenarios

| Test | Expected Result |
|---|---|
| Valid transfer | Transfer succeeds |
| Insufficient balance | Transfer rejected |
| Zero amount | Transfer rejected |
| Negative amount | Transfer rejected |
| Invalid receiver | Transfer rejected |
| Duplicate request | Original transaction reused |
| Network interruption after processing | Original transaction retrievable |
| Database failure before commit | Financial changes rolled back |
| Concurrent transfers | No overspending |
| Reversal | Original entries preserved and reversal recorded |