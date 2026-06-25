# API Documentation

## Authentication APIs

### Register User

POST /api/auth/register

Request:

```json
{
  "name":"Jai Kumar",
  "email":"jaikumar.core@gmail.com",
  "password":"password123"
}
```

### Login User

POST /api/auth/login

Request:

```json
{
  "email":"jaikumar.core@gmail.com",
  "password":"password123"
}
```

---

## Expense APIs

### Get All Expenses

GET /api/expense

### Get Expense By Id

GET /api/expense/{id}

### Add Expense

POST /api/expense

```json
{
  "amount":500,
  "category":"Food",
  "description":"Lunch",
  "expenseDate":"2026-06-25"
}
```

### Update Expense

PUT /api/expense/{id}

### Delete Expense

DELETE /api/expense/{id}
