# DBMS Laboratory Practical

**Subject:** Database Management Systems

## Experiment 1: College Faculty Database

### Objective
To create and perform SQL queries on a College Faculty Database.

### Table Structure
FACULTY(FacNo, FacName, Gender, DOB, DOJ, Salary, DeptNo)

### Queries Performed
1. Display faculty details in ascending order of name.
2. Display faculty details in descending order of salary.
3. Display the number of faculty members in each department.
4. Display departments having more than three faculty members.
5. Display the oldest faculty member.

### Output
The SQL queries were executed successfully, and the corresponding outputs are attached.

**Status:** Completed

# Library Management System – SQL

## Aim
To create a Library Management System using SQL to maintain book details, member information, and book issuing records using relational database tables and JOIN operations.

## Description
This project demonstrates the use of SQL queries in a Library Management System. It consists of three tables: BOOK, MEMBER, and ISSUE.

The system stores book information, library member details, and records of books issued to members. SQL JOIN operations are used to retrieve information from multiple tables.

## Database Tables

### 1. BOOK
- BookID – Primary Key
- Title
- Author
- Category
- Price

### 2. MEMBER
- MemberID – Primary Key
- MemberName
- Phone

### 3. ISSUE
- IssueID – Primary Key
- BookID – Foreign Key
- MemberID – Foreign Key
- IssueDate

## SQL Concepts Used
- CREATE DATABASE and CREATE TABLE
- INSERT INTO
- Primary Key
- Foreign Key
- INNER JOIN
- LEFT JOIN
- DISTINCT
- SELECT statements
- GROUP BY

## Queries Performed

1. Display book and member details using INNER JOIN.
2. Display all books, including books that have never been issued.
3. Display members who have borrowed books.
4. Display book title, member name, and issue date.

## Software Used
- Microsoft SQL Server
- Online SQL Compiler
- GitHub

## Expected Results
The program successfully retrieves:
- Book and member details.
- All available book records.
- Members who have borrowed books.
- Book titles with member names and issue dates.

## Conclusion
The Library Management System demonstrates the practical implementation of SQL database concepts and JOIN operations. It helps in organizing library records and retrieving related information efficiently.

## Author
**Sreelakshmi N J**
