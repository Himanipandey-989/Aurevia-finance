
# Aurevia - Requirements & Architecture

## 1. Project Overview

Aurevia is a Personal Finance Manager.

It helps users track their income, expenses, accounts, budgets and recurring financial activities.

The application will provide secure authentication and allow each user to access only their own financial data.

## 2. Sample Expense

Example: Recording a lunch expense.

- Transaction ID: 1001
- Amount: 100.00
- Type: EXPENSE
- Date: 2026-12-23
- Note: Lunch
- Payment Method: BANK
- Account ID: 101
- Category ID: 201
- User ID: 1

Money values will use Java BigDecimal and PostgreSQL DECIMAL.

All database IDs will use BIGINT.

## 3. Core Entities

### User
- id: BIGINT (Primary Key)
- name: String
- email: String (Unique)
- passwordHash: String
- createdAt: DateTime

### Account
- id: BIGINT (Primary Key)
- userId: BIGINT (Foreign Key)
- accountName: String
- balance: BigDecimal
- accountType: String
- createdAt: DateTime

### Category
- id: BIGINT (Primary Key)
- userId: BIGINT (Foreign Key)
- name: String
- type: String
- createdAt: DateTime

### Transaction
- id: BIGINT (Primary Key)
- userId: BIGINT (Foreign Key)
- accountId: BIGINT (Foreign Key)
- categoryId: BIGINT (Foreign Key)
- amount: BigDecimal
- type: String
- transactionDate: Date
- note: String
- paymentMethod: String
- createdAt: DateTime

### Budget
- id: BIGINT (Primary Key)
- userId: BIGINT (Foreign Key)
- categoryId: BIGINT (Foreign Key)
- monthlyLimit: BigDecimal
- startDate: Date
- endDate: Date
- createdAt: DateTime

### RecurringRule
- id: BIGINT (Primary Key)
- userId: BIGINT (Foreign Key)
- accountId: BIGINT (Foreign Key)
- categoryId: BIGINT (Foreign Key)
- amount: BigDecimal
- frequency: String
- nextDueDate: Date
- active: Boolean
- createdAt: DateTime

## 4. Entity Relationships

- One User can own multiple Accounts.
- One User can create multiple Categories.
- One User can record multiple Transactions.
- One User can create multiple Budgets.
- One User can create multiple RecurringRules.
- One Account can contain multiple Transactions.
- One Account can be associated with multiple RecurringRules.
- One Category can classify multiple Transactions.
- One Category can be associated with multiple Budgets.
- One Category can classify multiple RecurringRules.

## 5. Business Rules

- Every transaction belongs to one user.
- Every transaction must use an account.
- Every transaction must have a positive amount.
- Money values must use BigDecimal.
- Users can access only their own financial data.
- An account and category used in a transaction must belong to the same user as that transaction.
- Expense transactions increase budget spending.
- Income transactions increase account balance.
- Expense transactions decrease account balance.
- Passwords must be stored as secure password hashes, never as plain text.
- Budget startDate must be earlier than or equal to endDate.
- Recurring rules must have a valid frequency and next due date.

## 6. REST API Contract

### Create Expense Transaction

Method: POST

Endpoint: /api/v1/transactions

Authentication: Required

Content-Type: application/json

### Request Body

{
"accountId": 101,
"categoryId": 201,
"amount": "100.00",
"type": "EXPENSE",
"transactionDate": "2026-12-23",
"note": "Lunch",
"paymentMethod": "BANK"
}

### Success Response

Status: 201 Created

{
"id": 1001,
"accountId": 101,
"categoryId": 201,
"amount": "100.00",
"type": "EXPENSE",
"transactionDate": "2026-12-23",
"note": "Lunch",
"paymentMethod": "BANK"
}

### Error Responses

- 400 Bad Request: Invalid input or validation failure.
- 401 Unauthorized: User is not authenticated.
- 404 Not Found: Account or category does not exist or does not belong to the authenticated user.

## 7. Technology Stack

- Backend: Java 17
- Framework: Spring Boot 3
- Database: PostgreSQL
- ORM: Spring Data JPA / Hibernate
- Security: Spring Security
- API Style: REST APIs
- Build Tool: Maven
- Frontend: React 18 and TypeScript

## 8. Security Requirements

- Authentication will be required for protected APIs.
- Passwords will be securely hashed.
- User identity will be obtained from the authenticated security context.
- The backend will verify ownership before accessing or modifying financial records.
- Users must never access another user's accounts, categories, transactions or budgets.
