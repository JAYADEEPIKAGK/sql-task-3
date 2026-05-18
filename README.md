# SQL Task 3 - Contacts Database

## 📌 Project Overview
This project demonstrates basic SQL operations using a simple contacts table. It includes creating a table, inserting data, and retrieving data using SQLite.

---

## 🗂️ Table Structure

### Table Name: contacts

| Column | Type | Description |
|--------|------|-------------|
| id     | INTEGER | Unique ID (Primary Key, Auto Increment) |
| name   | TEXT    | Contact name |
| phone  | TEXT    | Phone number |
| email  | TEXT    | Email address |

---

## 🧾 SQL Queries Used

### 1. Create Table
```sql
CREATE TABLE IF NOT EXISTS contacts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    phone TEXT,
    email TEXT
);
