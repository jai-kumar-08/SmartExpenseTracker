# Database Design

## Users Table

| Column | Data Type | Description |
|----------|----------|-------------|
| Id | Integer | Primary Key |
| Name | Text | User Name |
| Email | Text | User Email |
| Password | Text | User Password |

---

## Expenses Table

| Column | Data Type | Description |
|----------|----------|-------------|
| Id | Integer | Primary Key |
| UserId | Integer | Foreign Key |
| Amount | Decimal | Expense Amount |
| Category | Text | Expense Category |
| Description | Text | Expense Description |
| ExpenseDate | Date | Expense Date |

---

## Relationship

One User can have Multiple Expenses.

Users (1) --------> (Many) Expenses
