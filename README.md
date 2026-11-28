# 🔐 Caesar Cipher – Encryption & Decryption

A Python-based GUI application built using **Tkinter**, combining user registration, login authentication, and text encryption and decryption using the Caesar Cipher algorithm.

The project demonstrates a simple authentication system implemented **without SQL or any external database**, using Python dictionaries for temporary in-memory data storage.

## 📌 Project Overview

This application provides two main functionalities:

- **User Authentication:** Users can register, create credentials, and log in through a graphical interface.
- **Text Encryption & Decryption:** Authenticated users can encrypt and decrypt text using a Caesar Cipher with a shift of 3 positions.

An interesting aspect of this project is its non-SQL approach to user management. Instead of using MySQL, SQLite, or another database management system, it uses Python dictionaries to store and manage user information.

## ✨ Features

- User login and credential verification.
- New user registration with personal details.
- Duplicate username detection.
- Basic input validation.
- Password masking during entry.
- Caesar Cipher-based text encryption.
- Text decryption using reverse character shifting.
- Interactive GUI using Tkinter.
- Dictionary-based user data management without SQL.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| Tkinter | Graphical User Interface |
| Messagebox | Alerts and notifications |
| Dictionaries | User credential storage |
| Lists | Character mapping |
| Nested Loops | Character comparison and transformation |
| Caesar Cipher | Encryption and decryption |

## 🗄️ Data Management – A Non-SQL Approach

Unlike conventional authentication systems that rely on databases, this project uses Python dictionaries for managing user information.

Two dictionaries are maintained:

**1. `dict_user`**

Stores usernames and their corresponding passwords.

**2. `dict_complete_user`**

Stores complete user registration details, including:
- Name
- Age
- Email ID
- Username
- Password

### How it works

1. When a new user registers, their information is added to the dictionaries.
2. During login, the entered username is searched in `dict_user`.
3. The corresponding password is verified.
4. Upon successful authentication, the user gains access to the encryption and decryption interface.

**Note:** All information is stored in RAM during program execution. No SQL queries, database servers, or external databases are required. User registrations are not permanently saved and are lost when the application closes.

## 🔄 Working Principle

### 1. Login Authentication

- Users enter their username and password.
- The application checks the credentials against the stored dictionary.
- Successful authentication grants access to the main menu.
- Incorrect credentials generate error messages.

### 2. New User Registration

- Users enter their name, age, email, username, and password.
- The application checks essential fields.
- Duplicate usernames are rejected.
- Valid registration details are stored in dictionaries.

### 3. Encryption – Caesar Cipher

The Caesar Cipher is a substitution-based encryption technique in which each alphabet is shifted by a fixed number of positions.

This project uses a shift value of **3**.

| Original Text | Encrypted Text |
|---|---|
| ABC | DEF |
| HELLO | KHOOR |
| XYZ | ABC |

### 4. Decryption

Decryption reverses the encryption process by shifting each alphabet backwards by 3 positions.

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

**1. Clone the repository**

```bash
git clone https://github.com/suhasgt1/Caesar-Cipher-Encryption-Decryption.git
```

**2. Navigate to the project directory**

```bash
cd Caesar-Cipher-Encryption-Decryption
```

**3. Run Version 2 (recommended)**

```bash
python "Enc&DecV2.py"
```

You can also run the first version:

```bash
python "Enc&DecV1.py"
```

**4. Start using the application**

Use the preloaded demo credentials or register a new account.

## 🔑 Demo Credentials

| Username | Password |
|---|---|
| test_user | Test@123 |
| demo_user | Demo@123 |

These are sample demonstration credentials.

## 📂 Project Structure

```text
Caesar-Cipher-Encryption-Decryption/
│
├── Enc&DecV1.py       # First version
├── Enc&DecV2.py       # Updated version
└── README.md          # Project documentation
```

## ⚠️ Limitations

- No SQL or external database integration.
- User information is stored temporarily in memory.
- Registered data is lost when the application closes.
- Passwords are stored as plain text in memory.
- Caesar Cipher is a basic encryption technique and is not suitable for protecting sensitive information.
- Special characters and certain inputs are not fully supported.

## 🔮 Future Scope

- Integrate MySQL or SQLite for permanent data storage.
- Implement password hashing for improved security.
- Support numbers, lowercase letters, and special characters.
- Explore advanced encryption algorithms such as AES.
- Improve GUI design and user experience.
- Introduce user profile management and password recovery.

## 👨‍💻 Author

**Suhas G T**

*Developer and Learner*

GitHub: [@suhasgt1](https://github.com/suhasgt1)

**Project Repository:** [Caesar-Cipher-Encryption-Decryption](https://github.com/suhasgt1/Caesar-Cipher-Encryption-Decryption)

---

*Built to explore Python GUI development, user authentication, dictionary-based data management, nested loops, and fundamental cryptographic concepts without relying on an SQL database.*
