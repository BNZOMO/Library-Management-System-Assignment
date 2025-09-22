# Library-Management-System-Assignment

📚 Library Management System – Relational Database
Overview

This project is a Library Management System built using MySQL. It demonstrates a complete relational database design, including tables, constraints, and relationships. The system is designed to track members, books, staff, loans, and book categories.

🎯 Objectives

Showcase a full-featured relational database.

Apply primary keys, foreign keys, and constraints.

Model one-to-one, one-to-many, and many-to-many relationships.

Ensure data integrity with constraints like NOT NULL, UNIQUE, and CHECK.

🗂️ Database Schema
Tables:

Members – stores library member details.

Books – contains book records.

Staff – tracks library staff.

Loans – manages borrowing transactions between members and books.

Categories – groups books by category.

BookCategories – a junction table for many-to-many relationships between Books and Categories.

Relationships:

One-to-Many: A member can borrow many books (Members → Loans).

One-to-Many: A staff member issues many loans (Staff → Loans).

Many-to-Many: A book can belong to multiple categories (Books ↔ Categories).

⚙️ How to Run

Open MySQL Workbench (or any MySQL client).

Run the SQL script:

mysql -u your_username -p < librarydb.sql


Verify database creation:

SHOW DATABASES;
USE LibraryDB;
SHOW TABLES;

✅ Features

Uses PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, and CHECK constraints.

Implements ON DELETE CASCADE and ON DELETE SET NULL for referential integrity.

Supports real-world queries such as:

Checking which books a member has borrowed.

Listing books by category.

Tracking overdue loans.

📌 Example Query
-- Find all books borrowed by a specific member
SELECT m.first_name, m.last_name, b.title, l.loan_date, l.return_date
FROM Loans l
JOIN Members m ON l.member_id = m.member_id
JOIN Books b ON l.book_id = b.book_id
WHERE m.member_id = 1;

📝 Deliverables

librarydb.sql – database schema with constraints.

README.md – documentation for the project.
