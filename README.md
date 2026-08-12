🛒 JananiMART – User Authentication System

📌 Project Overview

JananiMART is a simple C++-based user authentication system designed as the account-management component of an online shopping application.

The project provides basic functionality for:

- User registration
- Username and password validation
- Existing-user checking
- Login authentication
- User profile viewing
- Logout
- File-based user data storage

The application uses C++ Object-Oriented Programming (OOP) concepts and file handling to store user credentials locally in a file named "users.txt".

This project is suitable for students who want to understand how a basic authentication module can be implemented using C++.

---

🎯 Project Objectives

The main objectives of the JananiMART project are:

1. To develop a simple user authentication system using C++.
2. To implement user registration functionality.
3. To validate username and password requirements.
4. To prevent duplicate usernames.
5. To authenticate registered users during login.
6. To store user information using file handling.
7. To demonstrate Object-Oriented Programming concepts.
8. To provide a simple account session after successful login.
9. To implement profile viewing and logout functionality.
10. To create a foundation for a larger online shopping application.

---

✨ Features

1. 👤 User Registration

New users can create an account by entering:

- Username
- Password

The program checks whether the entered information satisfies the validation requirements.

Username Requirement

The username must contain at least 3 characters.

Example:

Username: karthika

Password Requirement

The password must contain at least 6 characters.

Example:

Password: abc123

If the username or password does not satisfy the requirements, registration is rejected.

---

2. 🔍 Duplicate User Checking

Before creating a new account, the program checks the "users.txt" file to determine whether the username already exists.

If the username is already registered, the program displays:

User already exists!

This prevents multiple accounts from being created using the same username.

---

3. 🔐 Login Authentication

Registered users can log in using their:

Username
Password

The program reads the stored credentials from "users.txt" and compares them with the entered information.

If both match:

Login successful!
Welcome to jananiMart, username!

If the credentials do not match:

Invalid username or password!

---

4. 👨‍💼 Seed Admin Account

When the program is executed for the first time, it automatically creates an initial account in "users.txt".

The default demonstration account is:

Username: admin
Password: admin123

This is useful for testing the login functionality without registering a new account first.

---

5. 👤 User Session

After a successful login, the user enters the account session.

The session menu provides:

====================================
          JananiMART ACCOUNT
====================================

Logged in as: username

1. View Profile
2. Logout

The user can select an option to manage their account session.

---

6. 📋 View Profile

The profile option displays basic account information.

Example:

---------- PROFILE ----------
Username: admin
Status: Active
-----------------------------

The current implementation displays:

- Username
- Account status

---

7. 🚪 Logout

Users can safely exit their current account session by selecting:

2. Logout

The program displays:

Logout successful!

After logout, the user is returned to the main JananiMART menu.

---

💾 File-Based Data Storage

JananiMART uses a simple text file named:

users.txt

The file stores usernames and passwords.

Example:

admin admin123
karthika karthi123
student student123

Each line represents one user.

The program uses:

#include <fstream>

to read from and write to the file.

---

🧩 Project Modules

The application can be divided into the following modules:

JananiMART
│
├── User Registration
│
├── Input Validation
│
├── Existing User Checking
│
├── Login Authentication
│
├── User Session
│
├── Profile Management
│
├── Logout
│
└── File Storage

---

🏗️ Class Structure

The project contains a main class called:

class User

The "User" class contains private data members and public member functions.

Private Data Members

string username;
string password;

These variables store the user's username and password.

They are declared as "private", which demonstrates encapsulation.

---

🔧 Constructors

The program contains two constructors.

Default Constructor

User()
{
    username = "";
    password = "";
}

It creates an empty user object.

Parameterized Constructor

User(string u, string p)
{
    username = u;
    password = p;
}

It creates a user object with a given username and password.

Example:

User user(username, password);

---

✅ Validation Function

The "validate()" function checks whether the username and password satisfy the minimum requirements.

bool validate()

Conditions

Username:

Minimum length = 3 characters

Password:

Minimum length = 6 characters

If the requirements are satisfied, the function returns:

true

Otherwise:

false

---

🔎 Exists Function

The "exists()" function checks whether a username is already present in "users.txt".

It reads the file using:

ifstream file("users.txt");

The function compares the stored username with the username entered by the user.

If a match is found:

return true;

Otherwise:

return false;

---

📝 Registration Function

The registration functionality is implemented using:

bool registerUser()

The process is:

Enter Username
       ↓
Enter Password
       ↓
Validate Input
       ↓
Check Existing User
       ↓
If New User
       ↓
Save to users.txt
       ↓
Registration Successful

The user information is appended using:

ofstream file("users.txt", ios::app);

The "ios::app" mode ensures that new users are added without deleting existing users.

---

🔑 Login Function

The login process is implemented using:

bool loginUser()

The program:

1. Opens "users.txt".
2. Reads stored usernames and passwords.
3. Compares them with the entered credentials.
4. Displays an appropriate message.
5. Starts the user session if authentication succeeds.

Workflow:

Enter Username
       ↓
Enter Password
       ↓
Open users.txt
       ↓
Read Stored Credentials
       ↓
Compare Credentials
       ↓
   Match?
   /    \
 Yes     No
 ↓       ↓
Login   Invalid
Success Credentials
 ↓
Session

---

👤 Session Function

The session is implemented using:

void session()

It displays the account menu continuously until the user chooses logout.

The program uses a "do-while" loop:

do
{
    ...
} while (choice != 2);

This ensures that the session menu appears at least once.

---

🌱 Seed Data Function

The function:

void createSeedData()

checks whether "users.txt" exists.

If the file does not exist, it creates the file and adds:

admin admin123

This gives the application a default demonstration account.

---

🔄 Complete Application Flow

The complete application works as follows:

START
  ↓
Create Seed Data
  ↓
Display Main Menu
  ↓
┌───────────────────────┐
│ 1. Register           │
│ 2. Login              │
│ 3. Exit               │
└───────────────────────┘
  ↓
Select Option
  │
  ├── Register
  │      ↓
  │   Enter Details
  │      ↓
  │   Validate
  │      ↓
  │   Check Existing User
  │      ↓
  │   Save User
  │
  ├── Login
  │      ↓
  │   Enter Credentials
  │      ↓
  │   Verify Credentials
  │      ↓
  │   Login Successful
  │      ↓
  │   Account Session
  │      ↓
  │   View Profile / Logout
  │
  └── Exit
         ↓
        END

---

🖥️ Sample Main Menu

When the program starts, it displays:

====================================
          WELCOME TO Janani MART
====================================

1. Register
2. Login
3. Exit

Enter your choice:

---

📝 Sample Registration

Enter your choice: 1

Enter username: karthika
Enter password: karthi123

Registration successful!

The new account is saved in:

users.txt

---

🔐 Sample Login

Enter your choice: 2

Enter username: karthika
Enter password: karthi123

Login successful!
Welcome to jananiMart, karthika!

The account session is then displayed.

---

👤 Sample Profile

====================================
          JananiMART ACCOUNT
====================================

Logged in as: karthika

1. View Profile
2. Logout

Enter choice: 1

---------- PROFILE ----------
Username: karthika
Status: Active
-----------------------------

---

🚪 Sample Logout

Enter choice: 2

Logout successful!

The user returns to the main menu.

---

🛠️ Technologies Used

Programming Language

C++

Concepts Used

- Classes and Objects
- Encapsulation
- Constructors
- Member Functions
- Conditional Statements
- Switch Case
- Loops
- Strings
- File Handling
- Boolean Functions

Header Files

The program uses:

#include <iostream>
#include <fstream>
#include <string>

"iostream"

Used for:

- "cin"
- "cout"

"fstream"

Used for:

- Reading files
- Writing files
- Checking file existence

"string"

Used for:

- Username
- Password
- String operations

---

📂 Project Structure

A simple project structure can be:

JananiMART/
│
├── main.cpp
├── users.txt
└── README.md

"main.cpp"

Contains the complete C++ source code.

"users.txt"

Stores registered user credentials.

"README.md"

Contains project documentation and instructions.

---

💻 System Requirements

Hardware

- Computer or laptop
- Minimum 4 GB RAM
- Basic storage space

Software

- Windows, Linux, or macOS
- Visual Studio Code
- C++ compiler
- Terminal/Command Prompt

---

⚙️ Installation and Setup

Step 1: Install a C++ Compiler

Install a C++ compiler such as GCC/MinGW.

Check the installation using:

g++ --version

---

Step 2: Open the Project

Open Visual Studio Code.

Open the JananiMART project folder.

File → Open Folder → JananiMART

---

Step 3: Create the Source File

Create:

main.cpp

Paste the JananiMART C++ source code into the file.

---

Step 4: Compile

Open the VS Code terminal and execute:

g++ main.cpp -o JananiMART

If compilation succeeds, an executable file will be created.

---

Step 5: Run

Windows

JananiMART.exe

Linux/macOS

./JananiMART

---

🧪 Testing

The following test cases can be used to verify the application.

Test Case| Input| Expected Result
New registration| Valid username/password| Registration successful
Short username| Less than 3 characters| Validation error
Short password| Less than 6 characters| Validation error
Duplicate username| Existing username| User already exists
Valid login| Correct credentials| Login successful
Invalid login| Wrong credentials| Invalid username/password
Profile| Select option 1| Profile displayed
Logout| Select option 2| Logout successful
Exit| Select option 3| Program terminates

---

🔒 Security Considerations

This project is intended for educational purposes.

The current implementation stores passwords as plain text inside "users.txt".

For a real-world application, this should not be used.

A production system should use:

- Password hashing
- Secure authentication
- Encryption where appropriate
- Input validation
- Secure database storage
- Access control
- HTTPS for network communication
- Protection against unauthorized access

The demonstration credentials should also not be used for real accounts.

---

⚠️ Current Limitations

The current version is a basic authentication module and has some limitations:

1. Passwords are stored as plain text.
2. There is no database connectivity.
3. There is no password recovery feature.
4. There is no email verification.
5. There is no OTP verification.
6. There is no real payment system.
7. There is no product catalogue yet.
8. There is no shopping cart functionality yet.
9. There is no real order tracking.
10. The application is primarily console-based.

---

🚀 Future Enhancements

The project can be expanded into a complete online shopping system by adding:

🛍️ Product Management

- Add products
- Delete products
- Update products
- Search products
- Product categories
- Product pricing

🛒 Shopping Cart

- Add to cart
- Remove from cart
- Change quantity
- Calculate total price

📦 Order Management

- Create order
- Generate order ID
- View order history
- Order status
- Cancel order

👨‍💼 Admin Module

An admin can manage:

- Users
- Products
- Inventory
- Orders

🗄️ Database

The file-based storage can be replaced with a database such as MySQL.

🌐 Web Interface

The C++ authentication logic can eventually be connected to a web-based frontend.

---

📚 OOP Concepts Demonstrated

1. Class

The project defines:

class User

A class provides the structure for creating user objects.

2. Object

An object is created using:

User user(username, password);

3. Encapsulation

The user information is declared as private:

private:
    string username;
    string password;

The data is accessed through public member functions.

4. Constructor

The project uses constructors to initialize objects.

5. Abstraction

Functions such as:

registerUser()
loginUser()
validate()
exists()
session()

hide the internal implementation from the main function.

---

📈 Learning Outcomes

After completing this project, a student can understand:

- How classes and objects work in C++.
- How constructors initialize objects.
- How private and public access modifiers work.
- How to use "string".
- How to read and write files.
- How to validate user input.
- How to implement basic login authentication.
- How loops work in menu-driven applications.
- How switch-case statements work.
- How multiple functions can work together in an application.

---

🎓 Academic Use

JananiMART can be used as a mini-project for demonstrating:

Project Domain: E-Commerce / Online Shopping

Programming Language: C++

Project Type: Console-Based Application

Main Concept: User Authentication and Account Management

Storage Method: Text File

---

📌 Project Summary

JananiMART is a simple C++ application that demonstrates the fundamental features of an online shopping account system.

The application allows users to:

Register
   ↓
Validate Account
   ↓
Save User
   ↓
Login
   ↓
Authenticate
   ↓
View Profile
   ↓
Logout

The project combines Object-Oriented Programming, file handling, input validation, loops, conditions, and menu-driven programming to create a functional authentication system.

It can later be extended into a complete e-commerce application by adding products, categories, cart management, orders, inventory, database connectivity, and a graphical/web interface.

---

👩‍💻 Project Name

JananiMART – Online Shopping User Authentication System

Domain

E-Commerce / Online Shopping

Language

C++

Storage

File Handling ("users.txt")

Main Modules

User Registration
User Validation
Duplicate User Checking
Login Authentication
Profile Management
Logout
File Storage

---

📄 License

This project is intended for educational and academic purposes. It can be modified and extended according to project requirements.
