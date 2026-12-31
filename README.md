# 🏦 Bank Management System

A desktop banking application built with **Java Swing** and **MySQL**. A user can create an account, log in with a card number and PIN, and do everyday banking tasks.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Swing](https://img.shields.io/badge/Java%20Swing-GUI-6366f1?style=for-the-badge)
## 📸 Screenshots

| Login | Main menu | Deposit |
|---|---|---|
| ![Login](images/login.png) | ![Main menu](images/main-menu.png) | ![Deposit](images/deposit-page.png) |

| Withdraw | Balance enquiry | PIN change |
|---|---|---|
| ![Withdraw](images/withdraw.png) | ![Balance](images/balance.png) | ![PIN change](images/pinchange.png) |

| Receipt slip |
|---|
| ![Slip](images/slip.png) |
## ✨ Features

- Sign up in 3 steps (personal details, extra details, account details)
- Login with card number and PIN
- Deposit and withdraw money
- Fast cash for quick withdrawals
- Balance enquiry
- PIN change
- Mini statement

<!-- CHANGE ME: delete any line that your app does not really do -->

## 🧰 Tech stack

| Part | Technology |
|---|---|
| Language | Java |
| Interface | Java Swing (AWT) |
| Database | MySQL |
| Connection | JDBC (MySQL Connector/J 8.0.28) |
| Editor | VS Code |

## 🚀 How to run

**You need:** Java (JDK 17 or newer), MySQL Server, and VS Code with the Java extension pack.

1. Clone the project:
   ```bash
   git clone https://github.com/HVKG8/Bank-Management-System.git
   ```
2. Start MySQL and create the database:
   ```sql
   CREATE DATABASE bankSystem;
   ```
   Then create the tables the app uses. <!-- CHANGE ME: add your CREATE TABLE commands here -->
3. Open `Conn.java` and set your own MySQL username and password.
4. Add the jar files from the `lib` folder to the project: in VS Code open **Java Projects → Referenced Libraries → ➕** and select the jars.
5. Run `Login.java` (or `main_Class.java`).

## ⚠️ Notes

- This is a learning project. It is not a real banking system and should not be used with real money or real card data.
- Passwords and PINs are for practice only.

## 👤 Author

Built by [HVKG8](https://github.com/HVKG8).
