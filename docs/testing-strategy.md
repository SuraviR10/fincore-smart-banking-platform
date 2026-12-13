# FinCore – Testing Strategy

## 1. Objective

Define the testing approach used to verify the correctness, reliability, security and performance of FinCore.

Testing will be performed continuously throughout development.

## 2. Testing Principles

1. Every major feature must have corresponding tests.
2. Business logic should be tested independently.
3. Financial operations must be tested for correctness and consistency.
4. Invalid inputs must be tested.
5. Edge cases must be considered.
6. Database operations must be tested.
7. Existing functionality must be checked after changes.
8. Security and permission checks must be tested.

## 3. Unit Testing

Purpose:

Test individual functions and business logic independently.

Areas to test:

- Amount validation.
- Account eligibility.
- Available balance validation.
- Deposit calculations.
- Withdrawal calculations.
- Transfer validation.
- Transaction state transitions.
- Idempotency checks.
- Ledger balancing.
- Reversal calculations.

Example scenarios:

| Test | Expected Result |
|---|---|
| Positive amount | Accepted |
| Zero amount | Rejected |
| Negative amount | Rejected |
| Valid account | Accepted |
| Inactive account | Rejected |
| Sufficient balance | Accepted |
| Insufficient balance | Rejected |

## 4. Integration Testing

Purpose:

Verify that multiple application components work together correctly.

Areas to test:

- Customer and account integration.
- Account and transaction integration.
- Transaction and ledger integration.
- Authentication and authorisation.
- Complaint and transaction integration.
- Reconciliation and transaction integration.

Example:

When a transfer succeeds, verify that:

1. The transaction record is created.
2. The sender's account is debited correctly.
3. The receiver's account is credited correctly.
4. Ledger entries are balanced.
5. Transaction history is updated.
6. The final transaction status is correct.

## 5. API Testing

Purpose:

Verify API requests, responses, validation and permissions.

Test cases:

- Valid registration.
- Duplicate registration.
- Valid login.
- Invalid login.
- Unauthenticated API request.
- Invalid request body.
- Invalid account identifier.
- Invalid transaction amount.
- Successful transfer.
- Duplicate transfer request.
- Unauthorized customer access.
- Invalid admin operation.

Verify:

- HTTP status code.
- Response structure.
- Returned data.
- Error messages.
- Database changes.
- Permission enforcement.

## 6. Database Testing

Purpose:

Verify data integrity and correct database behaviour.

Test cases:

- Unique customer identifiers.
- Unique account identifiers.
- Account ownership relationships.
- Valid foreign-key relationships.
- Transaction reference uniqueness.
- Ledger debit-credit equality.
- Transaction atomicity.
- Rollback after database failure.
- Concurrent account updates.

## 7. Negative Testing

Purpose:

Verify that the system handles invalid operations safely.

Scenarios:

- Negative deposit amount.
- Zero withdrawal amount.
- Transfer to an invalid account.
- Transfer from a frozen account.
- Withdrawal exceeding available balance.
- Duplicate transaction submission.
- Invalid transaction state transition.
- Unauthorised reversal.
- Access to another customer's account.
- Invalid complaint update.

Expected behaviour:

Invalid operations must be rejected without unintended financial changes.

## 8. Edge-Case Testing

Important scenarios:

1. Transfer the smallest permitted amount.
2. Transfer the maximum permitted amount.
3. Transfer the exact available balance.
4. Attempt two concurrent withdrawals.
5. Submit the same request multiple times.
6. Disconnect the client after the server commits a transfer.
7. Simulate a database failure during processing.
8. Attempt a reversal more than once.
9. Attempt to reconcile an already resolved transaction.
10. Retrieve a transaction that does not belong to the customer.

## 9. Transaction Reliability Testing

This is a critical testing area for FinCore.

### Scenario 1: Duplicate Request

- Submit a transfer.
- Submit the same request again using the same idempotency key.
- Verify that only one transfer is created.

### Scenario 2: Lost Response

- Submit a transfer.
- Allow the server to commit the transaction.
- Simulate loss of the response.
- Retrieve the original transaction.
- Verify that retrying does not duplicate the transfer.

### Scenario 3: Database Failure

- Begin a transfer.
- Simulate a database failure before commit.
- Verify that all financial changes roll back.

### Scenario 4: Concurrent Transfers

- Submit multiple withdrawals or transfers against the same account.
- Verify that concurrent operations cannot overspend the account.

### Scenario 5: Reversal

- Complete a valid transaction.
- Perform an authorised reversal.
- Verify that original ledger entries remain unchanged.
- Verify that separate reversal entries are created.

## 10. Security Testing

Test cases:

- Unauthenticated access.
- Customer accessing another customer's data.
- Customer accessing admin endpoints.
- Administrator performing unauthorised actions.
- Invalid authentication credentials.
- Session handling.
- Input validation.
- Sensitive information exposure.
- CSRF protection where applicable.
- Permission checks on financial operations.

## 11. User Interface Testing

Verify:

- Navigation between pages.
- Form validation.
- Error messages.
- Loading states.
- Success messages.
- Pending transaction display.
- Transaction history.
- Responsive desktop layout.
- Responsive mobile layout.
- Empty states.
- Accessibility and keyboard navigation.

## 12. Regression Testing

Whenever existing functionality is modified:

1. Run relevant existing tests.
2. Run the complete automated test suite.
3. Verify that previous features still work.
4. Fix regressions before merging changes.

## 13. Testing Tools

Planned tools:

- pytest or Django's built-in testing framework.
- Django REST Framework API testing utilities.
- PostgreSQL for database integration testing.
- Postman for manual API testing.
- Browser developer tools for frontend debugging.
- GitHub Actions for automated test execution.

The exact testing stack will be finalised during implementation.

## 14. Continuous Testing Workflow

For every feature:

1. Understand the requirements.
2. Implement the business logic.
3. Write unit tests.
4. Test database integration.
5. Test API behaviour.
6. Test invalid and edge-case scenarios.
7. Review the implementation.
8. Commit changes to a feature branch.
9. Run automated tests.
10. Merge only after successful review and testing.

## 15. Definition of Done

A feature is considered complete only when:

- Functional requirements are satisfied.
- Business rules are enforced.
- Relevant tests pass.
- Invalid inputs are handled safely.
- Permissions are verified.
- No unintended financial changes occur.
- Existing functionality remains intact.
- Code has been reviewed.