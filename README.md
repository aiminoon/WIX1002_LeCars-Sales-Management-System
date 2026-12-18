# LeCars Sales Management System

A console-based sales management system for a second-hand car dealership, written in Java. It has separate menus for sales staff and management, and stores all records in CSV files.

Built by the IntLocJava team for WIX1002 Fundamentals of Programming, Faculty of Computer Science and Information Technology, Universiti Malaya.

## Features

**Accounts**
- Login for sales and management employees
- Self-registration for sales staff
- Change password

**Sales staff**
- Enter new customer, sales and vehicle records
- View their own customers and sales records
- View all vehicles

**Management**
- View records across the business, including sales insights
- Calculate salaries with sales commission, plus bonuses
- View the current profit margin
- Add new management employees
- Import customer, sales, vehicle and employee data from CSV files

## Data

Records are kept in four CSV files in the project root: `cust.csv`, `employee.csv`, `sales.csv` and `vehicle.csv`.

## How to run

1. Open the project in IntelliJ IDEA, NetBeans or VS Code (it is a Maven project).
2. Run `src/main/java/intlocjava/lecars_project/Main.java` from the project root, so the CSV files are found.
3. Follow the menu in the console.

## Tech

Java, Maven, file I/O with CSV, console interface

## Team

- Dennis Aimin Oon bin Jeffrey Oon
- Muhammad Imran bin Ilias
- Yoonseo Han
- Muhammad Azka Hasyim
- Mohammed A. I. Alselawe
