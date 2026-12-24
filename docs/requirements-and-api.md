# Aurevia - Requirements & Architecture

## 1. Project Overview

Aurevia is a Personal Finance Manager.
It helps users track income, expenses,
budgets and financial activity.

## 2. Sample Expense

Transaction ID: txn_001
Amount: 100.00
Type: EXPENSE
Date: 2026-12-23
Note: Lunch
Payment Method: BANK
Account ID: acc_001
Category ID: cat_001
User ID: user_001

Money values will use BigDecimal.

## 3. Core Entities

### User
- id
- name
- email
- password

### Account
- id
- userId
- accountName
- balance

### Category
- id
- userId
- name
- type

### Transaction
- id
- userId
- accountId
- categoryId
- amount
- type
- date
- note
- paymentMethod

### Budget
- id
- userId
- categoryId
- monthlyLimit
- month

### RecurringRule
- id
- userId
- accountId
- categoryId
- amount
- frequency
- nextDueDate

## 4. Business Rules

- Every transaction belongs to a user.
- Every transaction uses an account.
- Money values use BigDecimal.
- Transaction amount must be positive.
- Users can access only their own financial data.
- Expense transactions increase budget spending.
- Income and expense affect account balance.

## 5. REST API Contract

### Create Expense

Method: POST

Endpoint: /api/v1/transactions

Request:

{
"accountId": "acc_001",
"categoryId": "cat_001",
"amount": "100.00",
"type": "EXPENSE",
"date": "2026-12-23",
"note": "Lunch",
"paymentMethod": "BANK"
}

Success: 201 Created

Errors:
- 400 Bad Request
- 401 Unauthorized
- 404 Not Found