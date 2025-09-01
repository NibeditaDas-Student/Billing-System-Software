# Billing Software

This is a comprehensive desktop-based billing software application developed in Java. It provides a robust solution for managing business operations, including item management, employee registration, and customer records. The application is designed with different user roles, each having specific functionalities.

---
[GUI.pdf](https://github.com/user-attachments/files/22072324/GUI.pdf)
---
## Features

### Core Features
* **User Roles & Access Control**: The system supports three distinct user roles: Admin, Employee, and Customer, each with restricted access to specific modules.
* **Database Integration**: The application uses a MySQL database to securely store all data, including user credentials, item details, and transaction history.
* **Data Validation**: User inputs are automatically validated using a dedicated `RegValidation` class to ensure data integrity and prevent errors.
* **Password Encryption**: User passwords are encrypted before being stored in the database for enhanced security.
* **Login & Logout**: Secure login functionality allows users to authenticate before accessing the system.
* **Image Handling**: The software can store and retrieve images associated with items, which is useful for product management.

### Admin Panel
* **User Management**: Admins can register new employees and view, edit, or delete existing employee accounts.
* **Item Management**: Admins can add new items and view, edit, or delete existing items. Items can have an ID, name, price, category, brand, and description.
* **Password Reset**: Admins can change their password securely.

### Employee Panel
* **Billing System**: This is the core functionality for employees to handle customer transactions. It allows them to start a new bill, add items to a customer's cart, and remove items. The system calculates the total bill and processes payments.
* **Profile Management**: Employees can view their personal profile details and change their password.
* **View All Employees**: Employees have the ability to view a list of all other registered employees.

### Customer Panel
* **View Shopping History**: Customers can log in to view a history of their past purchases, including the items bought, date, time, and the employee who handled the transaction.

---

## Workflow of the Application

The application follows a structured workflow to guide the user from startup to their intended task.

### Main Workflow
1.  **Project Start**: The `StartProject.java` class initiates the application with a splash screen, providing a professional startup experience.
2.  **Login**: The user is then directed to the `Login.java` interface, where they can enter their credentials to access the system.
3.  **User Authentication**: The `DbOperation.java` class validates the credentials against the `register` table in the database.
4.  **Panel Redirection**: Based on the user's role (Admin, Employee, or Customer), the application redirects them to the corresponding main panel:
    * **Admin**: `AdminPanel.java`
    * **Employee**: `EmployeePanel.java`
    * **Customer**: `CustomerPanel.java`
5.  **Access Features**: After logging in, the user can perform work according to the features available on their respective panel.

---

## How to Run the Project

### Prerequisites
* **Java Development Kit (JDK)**: Version 8 or higher.
* **MySQL Server**: Ensure MySQL is installed and running on your system.
* **IDE**: A Java-friendly IDE like NetBeans or IntelliJ IDEA is recommended.

### Step-by-Step Instructions
1.  **Clone the Repository**:
    ```bash
    git clone [repository-url]
    ```
2.  **Database Setup**:
    * Open your MySQL command-line client or a GUI tool like MySQL Workbench.
    * Create a new database:
        ```sql
        CREATE DATABASE billing_software;
        ```
    * Select the database and import the provided SQL script to create the necessary tables and seed data:
        ```sql
        USE billing_software;
        SOURCE /path/to/your/downloaded/billing_software.sql;
        ```
3.  **Configure Database Connection**:
    * Open the `DbConnection.java` file in your IDE.
    * Modify the database URL, username, and password if they are different from the defaults.
4.  **Run the Project**:
    * Open the project in your IDE.
    * Locate the main class, `BillingSoftware.java`.
    * Right-click the file and select **Run** or use your IDE's run button. The application will start and the splash screen will appear first.

---

## Technology Stack
* **Programming Language**: Java
* **GUI Framework**: Swing (`javax.swing`) for the user interface.
* **Database**: The application uses MySQL to store all user and item data.
* **Database Connectivity**: JDBC is used to connect to the MySQL database. All database operations are handled in the `DbOperation` class.
* **Validation**: User inputs are validated using regular expressions within the `RegValidation` class.
* **Data Models**: The project uses getter/setter classes (`Customer.java`, `Employee.java`, `CustomerDetails.java`, and `Items.java`) to encapsulate data and facilitate data transfer throughout the application.

---

## Usage
* The application starts with a loading screen and then opens the login window.
* Enter your credentials to log in as an Admin, Employee, or Customer.
* **Admin**: Access the Admin Panel to manage users and items.
* **Employee**: Use the application for billing, customer management, and other employee-specific tasks.
* **Customer**: View your shopping history after logging in.
