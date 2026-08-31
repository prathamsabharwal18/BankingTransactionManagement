# Banking Transaction Management System

A **MySQL-based Banking Transaction Management System** designed to simulate core banking operations with a focus on **transaction integrity, secure fund transfers, stored procedures, access control, and audit logging**.

The project demonstrates how relational databases can be structured to handle financial transactions while maintaining **data consistency, atomicity, and traceability**.

---

## Overview

The system models basic banking operations such as account management, fund transfers, deposits, withdrawals, and transaction reporting.

It uses **MySQL stored procedures and transactions** to ensure that fund transfers are executed safely, with validation checks and rollback mechanisms in case of failures.

The system also supports **batch transaction processing using cursors** and implements database-level access control and auditing mechanisms.

---

## Key Features

### Account Management

* Maintains customer account information and account balances.
* Supports balance updates through controlled transaction procedures.
* Preserves consistency between account balances and transaction records.

### Secure Fund Transfers

* Transfers funds between accounts using MySQL transactions.
* Validates account existence and available balance before executing transfers.
* Uses **COMMIT/ROLLBACK** to maintain atomicity.
* Prevents incomplete transactions from leaving inconsistent account balances.

### Transaction Logging

* Records deposits, withdrawals, and fund transfers.
* Maintains transaction timestamps for auditing and reporting.
* Provides traceability of financial operations.

### Batch Transaction Processing

* Processes multiple transfer requests using **SQL cursors**.
* Automates sequential execution of transactions from the transfer instruction dataset.
* Applies transaction validation to individual transfer operations.

### Access Control

* Supports multiple database users with different privileges.
* Demonstrates MySQL's **GRANT/REVOKE** mechanisms.
* Restricts database operations according to user permissions.

### Reporting

Generates analytical reports including:

* Deposits per account
* Withdrawals per account
* Transaction history
* Recalculated account balances
* Balance verification against transaction records

---

## Database Architecture

The project uses a relational database structure to represent accounts and transaction operations.

```text
                    ┌──────────────────┐
                    │     Account      │
                    ├──────────────────┤
                    │ Account ID       │
                    │ Balance          │
                    │ ...              │
                    └────────┬─────────┘
                             │
                             │
                    ┌────────▼─────────┐
                    │   Transactions   │
                    ├──────────────────┤
                    │ Transaction ID   │
                    │ Account ID       │
                    │ Amount           │
                    │ Transaction Type │
                    │ Timestamp        │
                    └──────────────────┘

Transfer Instructions
        │
        ▼
┌─────────────────────┐
│  Batch Processing   │
│      Cursor         │
└──────────┬──────────┘
           │
           ▼
   Stored Procedures
           │
           ▼
   Transaction Control
   ┌───────┴────────┐
   ▼                ▼
 COMMIT           ROLLBACK
```

---

## Stored Procedures

The system implements stored procedures to encapsulate banking operations at the database level.

### `transfer_funds_1`

Performs a basic fund transfer between two accounts.

Key operations include:

* Validating account information
* Checking available balance
* Deducting funds from the sender
* Crediting the receiver
* Recording the transaction
* Committing or rolling back the operation

### `transfer_funds_2`

Implements an enhanced version of the transfer procedure with additional validation rules and transaction checks.

### `main_transfer_2`

Processes multiple transfer instructions using a **cursor-based batch processing mechanism**.

This allows multiple transactions to be read from the transfer instruction table and processed sequentially.

---

## Transaction Management

Financial transactions require strong consistency guarantees. The system therefore uses MySQL transaction control mechanisms.

```text
BEGIN TRANSACTION
       │
       ▼
Validate Accounts
       │
       ▼
Check Available Balance
       │
       ▼
Debit Source Account
       │
       ▼
Credit Destination Account
       │
       ▼
Record Transaction
       │
       ├── Success ──► COMMIT
       │
       └── Failure ──► ROLLBACK
```

This ensures that a transfer does not partially execute.

For example, if the sender's account is debited successfully but the receiver cannot be credited, the transaction can be rolled back to preserve database consistency.

---

## ACID Properties

The implementation demonstrates the practical application of **ACID transaction properties**:

| Property        | Implementation                                      |
| --------------- | --------------------------------------------------- |
| **Atomicity**   | Transactions use `COMMIT` and `ROLLBACK`            |
| **Consistency** | Balance validation and integrity checks             |
| **Isolation**   | Database transactions isolate concurrent operations |
| **Durability**  | Committed transactions persist in the database      |

---

## Batch Processing

Multiple transfers can be processed using **SQL cursors**.

The batch-processing workflow is:

```text
Transfer Instruction Table
          │
          ▼
       Cursor
          │
          ▼
   Read Transaction
          │
          ▼
   Validate Transfer
          │
          ▼
 Execute Stored Procedure
          │
          ▼
 Record Result / Update Balance
          │
          ▼
     Next Transaction
```

This demonstrates how procedural database logic can be used to automate repetitive transaction processing.

---

## Auditing & Data Integrity

The system maintains transaction records to provide an auditable history of account activity.

Audit information can be used to:

* Track deposits and withdrawals.
* Analyze account activity.
* Recalculate balances from transaction history.
* Detect discrepancies between stored and calculated balances.
* Support transaction-level reporting.

---

## Project Files

```text
Banking-Transaction-Management/
│
├── account.csv
├── trnx.csv
├── week14.sql
├── week14.pdf
└── README.md
```

### File Description

| File          | Description                                                            |
| ------------- | ---------------------------------------------------------------------- |
| `account.csv` | Sample account and balance data                                        |
| `trnx.csv`    | Sample fund-transfer instructions                                      |
| `week14.sql`  | Database schema, procedures, transactions, access control, and reports |
| `week14.pdf`  | Project documentation/reference material                               |
| `README.md`   | Project documentation                                                  |

---

## How to Run

### 1. Create the Database

Open MySQL and create the database:

```sql
CREATE DATABASE Bank;
USE Bank;
```

### 2. Execute the SQL Script

Run the provided SQL script:

```sql
SOURCE week14.sql;
```

Alternatively, the script can be executed through **MySQL Workbench** or another MySQL client.

### 3. Load the Sample Data

Import the CSV datasets into their respective tables:

```text
account.csv  →  account
trnx.csv     →  move_funds
```

Ensure that the CSV column structure matches the corresponding table schema defined in `week14.sql`.

### 4. Execute Transfer Procedures

The following procedures can be used:

```text
transfer_funds_1
```

Performs an individual fund transfer.

```text
transfer_funds_2
```

Performs a transfer with additional validation rules.

```text
main_transfer_2
```

Processes multiple transfers using cursor-based batch processing.

### 5. Generate Reports

The SQL script includes queries for generating:

* Deposits by account
* Withdrawals by account
* Transaction history
* Recalculated account balances
* Balance verification reports

---

## Technologies & Concepts

### Database

* **MySQL**
* Relational Database Design
* SQL Queries
* Data Integrity

### Advanced SQL

* Stored Procedures
* Transactions
* Cursors
* Conditional Logic
* Temporary/Derived Data
* Aggregation Queries

### Database Security

* User Management
* `GRANT`
* `REVOKE`
* Access Control
* Privilege Management

### Transaction Processing

* `COMMIT`
* `ROLLBACK`
* ACID Properties
* Validation
* Auditing

---

## Skills Demonstrated

* **MySQL Database Design**
* **Advanced SQL Programming**
* **Stored Procedure Development**
* **Transaction Management**
* **ACID Compliance**
* **Cursor-Based Batch Processing**
* **Database Access Control**
* **Data Integrity & Validation**
* **Financial Transaction Modeling**
* **Auditing & Reporting**

---

## Future Enhancements

The system can be extended with additional banking functionality:

* **Interest calculation** and automated monthly statements
* **Role-based access control** for Admin, Manager, and Cashier users
* Automated **fraud detection**
* Database triggers for suspicious transaction monitoring
* Transaction rollback and recovery mechanisms
* Customer authentication and authorization
* Loan and credit management
* Account statement generation
* REST API integration with a frontend banking application
* Interactive dashboard for transaction and account analytics

---

## Conclusion

The **Banking Transaction Management System** demonstrates the use of MySQL to build a transaction-oriented application with an emphasis on **data consistency, transaction safety, security, and auditing**.

By combining stored procedures, ACID transactions, cursor-based batch processing, access control, and reporting, the project provides a practical implementation of database concepts commonly used in financial transaction systems.
