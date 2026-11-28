# ENCRYPTION-AND-DECRYPTION
# 🔐 GUI-Based Login & Text Encryption/Decryption System

A Python-based desktop application developed using **Tkinter**, featuring user registration, login authentication, and text encryption and decryption using the Caesar Cipher algorithm.

The project demonstrates how a basic user authentication system can be implemented **without SQL or any external database**, using Python dictionaries for storing and managing user information during program execution.

## 📌 Project Overview

This application combines two primary functionalities:

1. **User Authentication:** Allows existing users to log in and new users to register through a graphical interface.
2. **Text Encryption & Decryption:** Allows authenticated users to encrypt and decrypt text using a Caesar Cipher with a shift of 3 positions.

An interesting aspect of this project is that it implements user registration and credential verification without relying on SQL, MySQL, SQLite, or any database management system.

Instead, Python dictionaries are used to store user credentials and registration details dynamically in memory.

## ✨ Features

- **Login Authentication:** Verifies usernames and passwords against stored credentials.
- **New User Registration:** Collects name, age, email ID, username, and password.
- **Duplicate Username Validation:** Prevents registration with an already existing username.
- **Input Validation:** Checks for essential details before registration.
- **Password Masking:** Hides passwords while entering them.
- **Text Encryption:** Encrypts text using a Caesar Cipher with a forward shift of 3.
- **Text Decryption:** Reverses the encryption using a backward shift of 3.
- **Graphical User Interface:** Interactive windows designed using Python Tkinter.
- **Non-SQL Data Management:** Uses Python dictionaries instead of a relational database.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python 3 | Core programming language |
| Tkinter | Graphical User Interface |
| Messagebox | Alerts and notifications |
| Dictionaries | User credential and registration storage |
| Lists | Character mapping for encryption |
| Nested Loops | Character comparison and transformation |
| Caesar Cipher | Basic text encryption and decryption |

## 🗄️ Data Management – Without SQL

Unlike conventional login systems that use databases such as MySQL or SQLite, this project uses Python dictionaries to manage user information.

Two dictionaries are maintained:

**1. `dict_user`**

Stores usernames and their corresponding passwords.

**2. `dict_complete_user`**

Stores complete registration details, including name, age, email, username, and password.

### How does it work?

- When a new user registers, their credentials are added to the dictionaries.
- During login, the entered username is searched in the credential dictionary.
- The corresponding password is checked for authentication.
- The registered user's details are maintained in the second dictionary.

**Important:** This is an in-memory storage approach. The application does not require SQL, a database server, or an external storage system. However, registered information is temporary and is lost when the application terminates.

## 🔄 Working Principle

### 1. User Login
- The user enters their username and password.
- The application searches the stored credentials.
- Correct credentials grant access to the main menu.
- Incorrect credentials generate an error notification.

### 2. User Registration
- New users select the registration option.
- They provide their personal and login details.
- The application checks for empty fields and duplicate usernames.
- Valid information is stored in Python dictionaries.

### 3. Encryption – Caesar Cipher

The Caesar Cipher is a substitution-based encryption technique in which each alphabet is shifted by a fixed number of positions.

This project uses a shift value of **3**.

Example:

| Original Text | Encrypted Text |
|---|---|
| ABC | DEF |
| HELLO | KHOOR |
| XYZ | ABC |

### 4. Decryption

Decryption reverses the encryption process by shifting each alphabet backward by 3 positions.

Example:

| Encrypted Text | Decrypted Text |
|---|---|
| DEF | ABC |
| KHOOR | HELLO |
| ABC | XYZ |

## 🚀 Installation & Execution

### Prerequisites
- Python 3.x
- Tkinter (usually included with Python)

### Steps to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repository.git
   ```

2. Navigate to the project folder:

   ```bash
   cd your-repository
   ```

3. Execute the Python program:

   ```bash
   python main.py
   ```

4. Use the preloaded demo credentials or register a new account.

## 🔑 Demo Credentials

| Username | Password |
|---|---|
| test_user | Test@123 |
| demo_user | Demo@123 |

These are demonstration credentials and not real user accounts.

## 📂 Project Structure

```text
GUI-Login-Encryption-System/
│
├── main.py
└── README.md
```

## ⚠️ Limitations

- No SQL or external database integration.
- User information is stored only during the current program execution.
- Data is lost when the application closes.
- Passwords are stored as plain text in memory.
- Caesar Cipher is a basic encryption technique and is not suitable for securing sensitive information.
- The current character mapping has limited support for special characters and lowercase input.

## 🔮 Future Scope

- Integrate MySQL or SQLite for permanent user data storage.
- Implement password hashing and improved authentication security.
- Expand encryption support to numbers and special characters.
- Implement advanced encryption algorithms such as AES.
- Improve the graphical interface and user experience.
- Add user profile management and password reset functionality.

## 👨‍💻 Author

**Suhas G T**

Computer Science and Engineering (Data Science)

BMS College of Engineering

---

*This project was developed to explore Python GUI development, user authentication, dictionary-based data management, nested loops, and fundamental cryptographic concepts without depending on an SQL database.*
