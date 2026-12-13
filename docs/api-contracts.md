# FinCore – API Contracts

## 1. Objective

Define the proposed API endpoints, request structures, response structures and error-handling conventions for FinCore.

The backend will validate every request and enforce all business rules.

## 2. API Conventions

- Base path: /api/v1/
- Data format: JSON
- Authentication: Django-supported secure authentication.
- HTTP methods: GET, POST, PUT, PATCH and DELETE where appropriate.
- Monetary values: Decimal values represented as JSON strings.
- Dates and timestamps: ISO 8601 format.
- All protected endpoints require authentication.
- Customer ownership and role permissions must be checked on the backend.

## 3. Authentication APIs

### Register Customer

POST /api/v1/auth/register/

Purpose:
Create a customer account.

Example request:

{
  "full_name": "Sample Customer",
  "email": "customer@example.com",
  "password": "example-password"
}

Expected response:

{
  "message": "Registration successful",
  "customer_id": "CUS001"
}

### Login

POST /api/v1/auth/login/

Purpose:
Authenticate a customer.

Example request:

{
  "email": "customer@example.com",
  "password": "example-password"
}

Expected response:

{
  "message": "Login successful"
}

### Logout

POST /api/v1/auth/logout/

Purpose:
End the authenticated session.

## 4. Customer APIs

### Get Customer Profile

GET /api/v1/customers/me/

Purpose:
Retrieve the authenticated customer's profile.

### Update Customer Profile

PATCH /api/v1/customers/me/

Purpose:
Update permitted profile information.

## 5. Account APIs

### List Accounts

GET /api/v1/accounts/

Purpose:
Retrieve accounts belonging to the authenticated customer.

### Get Account Details

GET /api/v1/accounts/{account_id}/

Purpose:
Retrieve details of an authorised account.

Expected response:

{
  "account_id": "ACC001",
  "account_type": "Savings",
  "currency": "INR",
  "balance": "10000.00",
  "status": "Active"
}

### Get Account Transactions

GET /api/v1/accounts/{account_id}/transactions/

Purpose:
Retrieve transaction history for an authorised account.

## 6. Deposit API

POST /api/v1/transactions/deposit/

Purpose:
Simulate depositing funds into an eligible account.

Example request:

{
  "account_id": "ACC001",
  "amount": "1000.00"
}

The request must include an idempotency key.

Expected response:

{
  "transaction_reference": "TXN001",
  "status": "Successful",
  "amount": "1000.00"
}

## 7. Withdrawal API

POST /api/v1/transactions/withdraw/

Purpose:
Simulate withdrawing funds from an eligible account.

Example request:

{
  "account_id": "ACC001",
  "amount": "500.00"
}

The request must include an idempotency key.

## 8. Transfer API

POST /api/v1/transactions/transfer/

Purpose:
Transfer simulated funds between two eligible accounts.

Example request:

{
  "source_account_id": "ACC001",
  "destination_account_id": "ACC002",
  "amount": "1500.00"
}

The request must include an idempotency key.

Expected response:

{
  "transaction_reference": "TXN002",
  "status": "Successful",
  "amount": "1500.00",
  "currency": "INR"
}

## 9. Transaction APIs

### Transaction History

GET /api/v1/transactions/

Purpose:
Retrieve the authenticated customer's transactions.

Supported filters:

- status
- transaction_type
- start_date
- end_date
- account_id

### Transaction Details

GET /api/v1/transactions/{reference}/

Purpose:
Retrieve details of a transaction the customer is authorised to access.

### Transaction Timeline

GET /api/v1/transactions/{reference}/timeline/

Purpose:
Retrieve chronological transaction events.

The timeline may contain:

- Transaction initiated.
- Processing started.
- Ledger entries posted.
- Transaction marked pending.
- Reconciliation performed.
- Final status recorded.

## 10. Complaint APIs

### Create Complaint

POST /api/v1/complaints/

Purpose:
Create a complaint associated with a transaction.

Example request:

{
  "transaction_reference": "TXN002",
  "subject": "Transfer status clarification",
  "description": "The transfer status is still pending."
}

### List Complaints

GET /api/v1/complaints/

Purpose:
Retrieve complaints belonging to the authenticated customer.

### Complaint Details

GET /api/v1/complaints/{complaint_reference}/

Purpose:
Retrieve an authorised complaint and its status.

## 11. Admin APIs

Admin endpoints require appropriate administrative permissions.

### Dashboard

GET /api/v1/admin/dashboard/

Purpose:
Retrieve operational summary statistics.

### Customer Management

GET /api/v1/admin/customers/

Purpose:
List and search customers.

### Transaction Monitoring

GET /api/v1/admin/transactions/

Purpose:
Search and monitor transactions.

### Pending Transaction Monitoring

GET /api/v1/admin/transactions/pending/

Purpose:
Retrieve transactions requiring investigation.

### Reconciliation

POST /api/v1/admin/transactions/{reference}/reconcile/

Purpose:
Perform an authorised reconciliation operation using available simulated evidence.

### Reversal

POST /api/v1/admin/transactions/{reference}/reverse/

Purpose:
Initiate an authorised reversal where business rules permit it.

### Complaint Management

GET /api/v1/admin/complaints/

PATCH /api/v1/admin/complaints/{complaint_reference}/

Purpose:
Review and update complaint status.

## 12. Standard Error Responses

All APIs should return consistent error structures.

Example:

{
  "error": {
    "code": "INSUFFICIENT_BALANCE",
    "message": "Insufficient available balance."
  }
}

Important HTTP status codes:

| Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Conflict or duplicate operation |
| 422 | Business validation failure, if adopted |
| 500 | Internal server error |

## 13. API Security Rules

1. Validate all request data.
2. Never trust customer IDs supplied by the frontend for ownership checks.
3. Verify permissions for every protected operation.
4. Never expose passwords or authentication secrets.
5. Protect financial operations against duplicate requests.
6. Avoid revealing sensitive account information.
7. Use appropriate pagination for large result sets.
8. Ensure error responses do not expose internal implementation details.

## 14. Important Note

These are proposed contracts. Exact serializers, authentication mechanisms, endpoint permissions and status codes will be finalised during implementation.

No API endpoint will process real bank payments. All financial operations are simulated within FinCore.