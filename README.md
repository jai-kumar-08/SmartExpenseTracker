# Smart Expense Tracker

## Overview

Smart Expense Tracker is a cross-platform expense management application designed to help users manage daily expenses, monitor spending habits, and analyze financial activities efficiently.

The application enables users to record expenses, categorize transactions, track monthly spending, and view expense history through an intuitive user interface.

---

## Features

* User Registration
* User Login Authentication
* Add New Expenses
* Update Existing Expenses
* Delete Expenses
* View Expense History
* Expense Categorization
* Dashboard Analytics
* Monthly Expense Reports
* SQLite Database Integration

---

## Technology Stack

### Frontend

* .NET MAUI
* XAML

### Backend

* ASP.NET Core Web API
* C#

### Database

* SQLite

### Architecture

* MVVM (Model-View-ViewModel)

### Tools

* Visual Studio 2022
* Git
* GitHub

---

## Project Architecture

User

↓

.NET MAUI Mobile Application

↓

ASP.NET Core Web API

↓

SQLite Database

---

## Database Design

### Users Table

| Column   | Data Type |
| -------- | --------- |
| Id       | Integer   |
| Name     | Text      |
| Email    | Text      |
| Password | Text      |

### Expenses Table

| Column      | Data Type |
| ----------- | --------- |
| Id          | Integer   |
| UserId      | Integer   |
| Amount      | Decimal   |
| Category    | Text      |
| Description | Text      |
| ExpenseDate | Date      |

---

## API Endpoints

### Authentication

POST /api/auth/register

POST /api/auth/login

### Expense Management

GET /api/expense

GET /api/expense/{id}

POST /api/expense

PUT /api/expense/{id}

DELETE /api/expense/{id}

---

## Folder Structure

SmartExpenseTracker

├── Backend

├── Frontend

├── Database

├── Documentation

├── Screenshots

└── README.md

---

## Future Enhancements

* Budget Planning
* Expense Forecasting
* Cloud Synchronization
* Export Reports to PDF
* Multi-User Support
* Dark Mode

---

## Project Status

Currently under active development.

Backend API development and database design are in progress.

---

## Author

Jai Kumar

Computer Science Engineering Graduate

Java Full Stack Developer

Currently Upskilling In:

* C#
* ASP.NET Core
* .NET MAUI
