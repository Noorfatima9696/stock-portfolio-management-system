# 📈 Stock Portfolio Management System

A Python-based **Stock Portfolio Management System** that allows users to create accounts, log in securely, view simulated stock prices, buy and sell stocks, manage their portfolio, view transaction history, and export portfolio reports as CSV files.

This project was developed to practice **Python, Object-Oriented Programming, SQLite databases, authentication, transactions, and file handling**.

## ✨ Features

* 👤 User Registration
* 🔐 User Login
* 🔒 Password Hashing using SHA-256
* 📊 Simulated Stock Market
* 📈 Dynamic Stock Price Updates
* 💰 Buy Stocks
* 💵 Sell Stocks
* 📁 Portfolio Management
* 📊 Portfolio Value & Profit/Loss
* 🧾 Transaction History
* 📄 CSV Portfolio Report
* 🗄️ SQLite Database
* 🧩 Object-Oriented Programming

## 🏦 Available Stocks

The system currently includes simulated prices for:

| Stock | Starting Price |
| ----- | -------------: |
| AAPL  |           $180 |
| TSLA  |           $250 |
| GOOGL |           $140 |
| MSFT  |           $330 |
| AMZN  |           $150 |
| META  |           $300 |

Stock prices are simulated and can change randomly when the market is displayed.

## 🛠️ Technologies Used

* **Python 3**
* **SQLite3**
* **CSV**
* **Hashlib**
* **Random**
* **Datetime**
* Object-Oriented Programming (OOP)

## 📂 Project Structure

```text
stock-portfolio-management-system/
│
├── stock_manager.py
├── README.md
├── stock_manager.db
└── portfolio_report.csv
```

> `stock_manager.db` and `portfolio_report.csv` are generated/used by the application and may not need to be uploaded to GitHub.

## 🗄️ Database

The project uses **SQLite** to store application data.

The database contains three main tables:

### Users

Stores user account information.

* ID
* Username
* Password

### Portfolio

Stores users' stock holdings.

* ID
* Username
* Stock
* Quantity
* Buy Price

### Transactions

Stores buying and selling activity.

* ID
* Username
* Action
* Stock
* Quantity
* Price
* Date

These tables are created automatically when the program starts.

## 🔐 User Authentication

Users can:

1. Create a new account
2. Log in using their username and password
3. Access their personal portfolio after successful login

Passwords are processed using SHA-256 hashing before being stored in the database.

## 📊 Main Menu

After login, users can choose:

```text
================================
 STOCK PORTFOLIO SYSTEM
================================

1. View Stock Market
2. Buy Stock
3. Sell Stock
4. My Portfolio
5. Transaction History
6. Export CSV Report
7. Logout
```

The menu provides access to all major portfolio management features.

## 💰 Buy & Sell Stocks

Users can select a stock and enter the quantity they want to buy.

When a stock is purchased, the portfolio and transaction records are updated in the SQLite database.

Users can also sell stocks they already own. The system checks whether the user has enough shares before completing the transaction.

## 📈 Portfolio Analytics

The portfolio section displays:

* Stock symbol
* Quantity owned
* Current value
* Profit/Loss
* Total portfolio value

The system calculates the current value using the simulated market price and compares it with the original buy price.

## 🧾 Transaction History

Users can view their previous **BUY** and **SELL** transactions, including:

* Action
* Stock
* Quantity
* Price
* Date

## 📄 CSV Report

The system can export portfolio information into:

```text
portfolio_report.csv
```

The CSV file contains:

* Stock
* Quantity
* Buy Price

## 🚀 How to Run

### 1. Install Python

Make sure **Python 3** is installed on your computer.

### 2. Clone the Repository

```bash
git clone https://github.com/Noorfatima9696/stock-portfolio-management-system.git
```

### 3. Open the Project Folder

```bash
cd stock-portfolio-management-system
```

### 4. Run the Program

```bash
python stock_manager.py
```

## 🖥️ How to Use

### Step 1 — Register

Select:

```text
1. Register
```

Create a username and password.

### Step 2 — Login

Select:

```text
2. Login
```

Enter your username and password.

### Step 3 — Manage Portfolio

After login, you can:

* View the market
* Buy stocks
* Sell stocks
* View your portfolio
* View transaction history
* Export your portfolio report
* Logout

The registration and login flow is handled through the main program menu.

## 🎯 Learning Objectives

This project helped me practice:

* Python programming
* Object-Oriented Programming
* Classes and objects
* SQLite database management
* SQL queries
* User authentication
* Password hashing
* CRUD-style database operations
* File handling
* CSV generation
* Exception handling
* Portfolio calculations
* Menu-driven applications

## 🔮 Future Improvements

Possible future improvements include:

* 🌐 Real-time stock market API
* 📊 Graphical portfolio charts
* 🖥️ GUI interface
* 🌍 Web-based dashboard
* 💳 Virtual cash balance
* 📈 Advanced investment analytics
* 🔔 Price alerts
* 📱 Responsive web interface
* 👨‍💼 Admin dashboard
* 🔎 Search and filter functionality

## ⚠️ Disclaimer

This project uses **simulated stock prices** for educational purposes. It is not connected to a real stock market and should not be used for actual investment decisions.

## 👩‍💻 Author

### Noor Fatima

🎓 **BSCS Student**
🐍 **Python Learner**
💻 **Aspiring Software Developer**

### 🔗 GitHub

https://github.com/Noorfatima9696

---

⭐ If you found this project useful, consider giving it a **star**!

**Keep Learning • Keep Building • Keep Growing 🚀**
