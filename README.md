# JDBC Maven Payroll Project

This project demonstrates JDBC CRUD operations using Maven and MySQL.

> **Note:**  
> The complete source code for this project is available in the `dev` branch.  
> The `main` branch contains only project overview and documentation.

---

## Technologies Used
Java
Maven
JDBC
MySQL

## Database Setup

Run the following SQL commands:

CREATE DATABASE payroll_service;

USE payroll_service;

CREATE TABLE employee(
 id INT AUTO_INCREMENT PRIMARY KEY,
 name VARCHAR(100),
 salary DOUBLE
);

## Features
Insert employee
Update employee salary
Delete employee
Retrieve employees

## How to Run
1. Clone the repository
2. Update MySQL username and password in DBConnection.java
3. Run Main.java
