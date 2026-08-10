🏧 ATM Interface – Java

A simple console-based ATM Interface developed using Java. This project simulates basic ATM banking operations such as checking balance, depositing money, and withdrawing money.

The project demonstrates fundamental Object-Oriented Programming (OOP) concepts in Java through separate BankAccount and ATM classes.

✨ Features

* 💰 Check account balance
* ➕ Deposit money
* 💸 Withdraw money
* ⚠️ Prevent withdrawal when the balance is insufficient
* ❌ Validate invalid deposit and withdrawal amounts
* 🔄 Interactive ATM menu
* 🚪 Exit the application safely

🛠️ Technologies Used

* Java
* Scanner for user input
* Object-Oriented Programming (OOP)

📂 Project Structure

ATM-Interface/
│
└── ATM Interface.java

🧠 OOP Concepts Used

1. Encapsulation

The account balance is kept private inside the BankAccount class and accessed through the getBalance() method.

2. Classes and Objects

The project contains:

* BankAccount – manages the account balance, deposits, and withdrawals.
* ATM – manages the ATM menu and user interaction.
* Main – starts the application.

3. Methods

Separate methods are used for operations such as:

* deposit()
* withdraw()
* getBalance()
* showMenu()

🚀 How to Run

Prerequisites

Make sure Java JDK is installed on your system.

Check your Java installation:

java -version
javac -version

Compile

Because the public class is named Main, save the file as:

Main.java

Then compile it:

javac Main.java

Run

java Main

💻 Sample Menu

========== ATM MENU ==========
1. Check Balance
2. Deposit
3. Withdraw
4. Exit
Enter your choice:

The program starts with an initial account balance of ₹10,000.

📌 Example Operations

Enter your choice: 1
Current Balance: ₹10000.0
Enter your choice: 2
Enter amount to deposit: ₹5000
₹5000.0 deposited successfully.
Enter your choice: 3
Enter amount to withdraw: ₹2000
₹2000.0 withdrawn successfully.

🔮 Future Improvements

Possible improvements for future versions:

* 🔐 Add PIN authentication
* 👤 Support multiple bank accounts
* 🧾 Add transaction history
* 💳 Add account/card management
* 🏦 Connect the application to a database
* 🖥️ Create a graphical user interface (GUI)
* 💾 Store account information persistently

📄 License

This project is created for educational and learning purposes
