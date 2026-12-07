# Movie Ticket Booking System – GUI Version

A Java-based desktop application developed using **Java Swing, JDBC, and MySQL**. The system provides a graphical interface for user registration, login, movie selection, theatre and show-time selection, ticket booking, fare calculation, payment-method selection, and booking confirmation.

This project demonstrates the practical implementation of Object-Oriented Programming (OOP) concepts through a multi-window Java desktop application integrated with a MySQL relational database.

---

## 1. Project Overview

The **Movie Ticket Booking System** is designed to simplify the movie ticket booking process through an interactive graphical user interface.

Users can register for an account, log in, select available movies, choose a theatre and show time, enter the number of tickets, calculate the total fare, select a payment method, and view their booking confirmation.

The application uses Java Swing for its graphical interface and JDBC (Java Database Connectivity) to communicate with the MySQL database.

### Main Workflow

1. User Registration
2. User Login
3. Movie Selection
4. Theatre Selection
5. Show-Time Selection
6. Date Selection
7. Ticket Quantity Selection
8. Fare Calculation
9. Payment Method Selection
10. Booking Confirmation

---

## 2. Features

### 2.1 User Registration

- New user registration interface.
- Input fields for name, email address, phone number, and password.
- Registration information is submitted to the MySQL database.
- After registration, the application returns the user to the login interface.

**Note:** The current registration implementation stores the name, email, and password. Although a phone number field is displayed, it is not currently included in the database insertion operation.

### 2.2 User Login

- Login interface with username and password fields.
- Database-based credential verification.
- Successful login opens the movie selection window.
- Registration option for new users.

### 2.3 Movie Selection

Users can select from the movie options configured in the application:

- Robo 2
- Sahoo
- Arvandi Sametha

### 2.4 Theatre Selection

The application provides theatre selection options, including:

- Srivishnu
- Asscars
- Galaxy
- PVR

### 2.5 Show-Time Selection

Users can select from the configured show timings:

- 7:00 AM
- 11:00 AM
- 2:00 PM
- 6:00 PM
- 9:00 PM

### 2.6 Date Selection

Users can select a movie date through the graphical booking interface.

### 2.7 Ticket Booking and Availability

- Users enter the required number of tickets.
- The application retrieves ticket availability from the MySQL database.
- The available ticket count is updated during the booking process.
- The selected booking information is transferred to the receipt interface.

### 2.8 Fare Calculation

The application calculates the total ticket fare based on the number of tickets.

**Fare Calculation Formula:**

Total Fare = Number of Tickets × 100

The ticket price is 100 per ticket according to the current implementation.

### 2.9 Payment Method Selection

The application provides four payment-method options:

1. Credit Card
2. Debit Card
3. Net Banking
4. Paytm Wallet

Users can select a payment option through radio buttons and proceed to the payment interface.

### 2.10 Payment Information

The payment interface contains fields for:

- Card Number
- Card Holder Name
- CVV
- Expiry Date

This functionality is intended for academic demonstration. It does not integrate with a real payment gateway or process actual financial transactions.

### 2.11 Booking Receipt

The application displays booking information, including:

- Selected Movie
- Theatre
- Booking Date
- Show Time
- Number of Tickets
- Total Fare

### 2.12 Booking Confirmation

After proceeding through the payment interface, the application displays a final booking confirmation screen with the selected booking details.

### 2.13 Booking Cancellation Screen

The application includes a cancellation screen that displays a booking-cancelled message.

The current implementation does not fully implement database-level ticket restoration when a booking is cancelled.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Graphical User Interface |
| JDBC | Database connectivity |
| MySQL | Relational database |
| NetBeans IDE | Development environment |
| MySQL Connector/J | Java–MySQL communication |
| rs2xml | Included supporting library |

### Development Compatibility

- Java source compatibility: Java 8
- Java target compatibility: Java 8
- IDE: Apache NetBeans
- Database Server: MySQL

---

## 4. Object-Oriented Programming Concepts

This project demonstrates several fundamental Object-Oriented Programming concepts.

### 4.1 Encapsulation

Encapsulation is implemented by organizing data and related methods within Java classes.

The GUI components, including buttons, labels, text fields, and password fields, are declared using private access modifiers.

Example:

```java
private javax.swing.JButton jButton1;
private javax.swing.JTextField jTextField1;
private javax.swing.JLabel jLabel1;
```

This restricts direct access to these components from other classes.

### 4.2 Inheritance

Inheritance is demonstrated through the Java Swing JFrame class.

The application windows extend `javax.swing.JFrame` to reuse its window-management and graphical interface functionality.

Example:

```java
public class login extends javax.swing.JFrame {
```

Other GUI classes, including `register`, `movie`, `payment`, and `CANCEL`, also extend JFrame.

### 4.3 Polymorphism

Polymorphism is demonstrated through Java event handling and method overriding.

The application uses the `ActionListener` interface and overrides its `actionPerformed()` method to handle button-click events.

Example:

```java
public void actionPerformed(
    java.awt.event.ActionEvent evt) {

    submitActionPerformed(evt);
}
```

Different GUI components can respond to their respective actions through this event-handling mechanism.

### 4.4 Abstraction

Abstraction is demonstrated through the use of Java Swing and JDBC APIs.

The application uses high-level methods such as:

```java
DriverManager.getConnection();
```

This allows the application to establish database connections without implementing the underlying database communication protocol.

**Note:** The current project primarily uses framework/API-based abstraction. It does not define its own abstract classes or custom interfaces.

---

## 5. Database Design

The application uses MySQL to store user registration information and theatre ticket availability.

### Database Name

`java_dbmovies`

### Table 1: register

Stores user registration information.

| Column | Data Type | Description |
|---|---|---|
| name | VARCHAR(30) | User name |
| email | VARCHAR(30) | User email |
| password | VARCHAR(30) | User password |

### Table 2: table3

Stores theatre and show-time ticket availability.

| Column | Data Type | Description |
|---|---|---|
| theatre | VARCHAR(30) | Theatre name |
| shows | VARCHAR(30) | Show time |
| tickets | INT | Available ticket count |

### Database Operations

The application performs the following database operations:

- Establishing database connections.
- Inserting user registration information.
- Retrieving login credentials.
- Retrieving available ticket counts.
- Updating ticket availability after booking.

### Database Connection

The project uses JDBC to connect Java with MySQL.

Example:

```java
Class.forName("com.mysql.jdbc.Driver");

Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost/java_dbmovies",
    "root",
    ""
);
```

The database connection functionality is implemented in `JavaApplication4.java`.

### Database Setup

The project includes a SQL database script named `db.sql`.

To configure the database:

1. Install and start MySQL Server.
2. Open phpMyAdmin or MySQL Command Line.
3. Create a database named `java_dbmovies`.
4. Import the supplied `db.sql` file into that database.
5. Ensure that the MySQL username and password match the database connection configuration in the Java source code.

**Important:** The SQL dump contains the table definitions and sample records. It does not automatically create the `java_dbmovies` database. Create the database before importing the SQL file.

---

## 6. Project Structure

```text
movie-ticket-booking-system-gui/
│
├── README.md
│
├── db.sql
│   └── MySQL database structure and sample data
│
├── movieticket.pdf
│   └── Project-related PDF document
│
├── mysql-connector-java-5.1.37-bin.jar
│   └── MySQL JDBC driver
│
├── rs2xml.jar
│   └── Supporting Java library
│
└── movieticketbooking/
    │
    ├── build.xml
    ├── manifest.mf
    │
    ├── nbproject/
    │   ├── project.properties
    │   └── project.xml
    │
    ├── src/
    │   │
    │   ├── login.java
    │   ├── login.form
    │   │
    │   ├── register.java
    │   ├── register.form
    │   │
    │   ├── movie.java
    │   ├── movie.form
    │   │
    │   ├── recepit.java
    │   ├── recepit.form
    │   │
    │   ├── cardselection.java
    │   ├── cardselection.form
    │   │
    │   ├── payment.java
    │   ├── payment.form
    │   │
    │   ├── recepit1.java
    │   ├── recepit1.form
    │   │
    │   ├── CANCEL.java
    │   ├── CANCEL.form
    │   │
    │   └── javaapplication4/
    │       └── JavaApplication4.java
    │
    └── test/
        └── ticketbooking/
```

### Main Class Responsibilities

| Class | Responsibility |
|---|---|
| JavaApplication4 | Establishes MySQL database connection |
| login | Handles user authentication |
| register | Handles new user registration |
| movie | Manages movie, theatre, date, show and ticket selection |
| recepit | Displays selected booking information |
| cardselection | Provides payment-method selection |
| payment | Displays payment information fields |
| recepit1 | Displays booking confirmation |
| CANCEL | Displays booking cancellation message |

---

## 7. Installation and Setup

### Prerequisites

Before running the project, ensure that the following software is installed:

- JDK 8 or a compatible newer JDK
- Apache NetBeans IDE
- MySQL Server
- phpMyAdmin (optional)
- MySQL Connector/J library

### Step 1: Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/tanvirs08/movie-ticket-booking-system-gui.git
```

### Step 2: Open the NetBeans Project

1. Launch Apache NetBeans.
2. Select File → Open Project.
3. Navigate to the downloaded repository.
4. Open the `movieticketbooking` folder.
5. Wait for NetBeans to load the project.

### Step 3: Configure the Libraries

The project requires the MySQL Connector/J library.

If NetBeans cannot locate the included JAR files:

1. Right-click the project.
2. Select Properties.
3. Open Libraries.
4. Add the MySQL Connector JAR.
5. Add the rs2xml JAR if required by the project configuration.

The original NetBeans configuration contains absolute library paths from the original development computer. These may need to be updated on another computer.

### Step 4: Configure MySQL

1. Start MySQL Server.
2. Create the database `java_dbmovies`.
3. Import `db.sql`.
4. Verify the database connection settings in `JavaApplication4.java` and other database-using classes.
5. Ensure that the MySQL credentials are correct.

### Step 5: Configure the Main Class

The current NetBeans project configuration specifies `CANCEL` as the main class.

To start the complete booking workflow:

1. Right-click the project.
2. Select Properties.
3. Select Run.
4. Set the Main Class to `login`.
5. Save the configuration.

### Step 6: Run the Application

Click the Run Project button in NetBeans.

The login window should appear when the required Java libraries and MySQL connection are configured correctly.

---

## 8. Testing

The application should be evaluated using the following functional test scenarios.

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-01 | Open the application | Login window appears |
| TC-02 | Open registration | Registration window appears |
| TC-03 | Submit valid registration details | User information is submitted |
| TC-04 | Enter valid login credentials | Movie selection window opens |
| TC-05 | Select a movie | Movie selection is accepted |
| TC-06 | Select a theatre and show | Selected details are processed |
| TC-07 | Enter ticket quantity | Fare is calculated |
| TC-08 | Select a payment method | Payment interface opens |
| TC-09 | Proceed through payment interface | Booking confirmation window opens |
| TC-10 | Select cancellation | Cancellation message appears |

These are proposed functional test cases. Actual test results should be recorded after executing the application with a working MySQL database.

---

## 9. Limitations

The current implementation has some limitations:

1. Passwords are stored as plain text rather than securely hashed passwords.
2. SQL queries are constructed using string concatenation, which can expose the application to SQL injection.
3. The phone number field is displayed during registration but is not currently saved in the database.
4. The application does not integrate with a real payment gateway.
5. The cancellation screen does not fully restore ticket inventory in the database.
6. The database inventory structure does not maintain separate ticket counts for each movie and booking date.
7. Input validation and error handling can be improved.
8. The application does not provide a comprehensive automated testing suite.
9. The database connection configuration uses local MySQL credentials and requires adjustment for other environments.

---

## 10. Future Enhancements

The project can be improved through the following additions:

- Secure password hashing and authentication.
- PreparedStatement-based database queries.
- Complete user profile management.
- Improved movie catalogue with posters and descriptions.
- Seat selection and seat-level availability management.
- Unique booking IDs.
- Complete booking history.
- Database-level booking cancellation and ticket restoration.
- Real payment gateway integration.
- Improved input validation and exception handling.
- Better database normalization.
- Improved graphical design and user experience.
- Automated unit and integration testing.

---

## 11. Repository Information

**Project Name:** Movie Ticket Booking System – GUI Version

**Programming Language:** Java

**Interface:** Java Swing

**Database:** MySQL

**IDE:** Apache NetBeans

**GitHub Repository:**

https://github.com/tanvirs08/movie-ticket-booking-system-gui

---

## 12. Academic Purpose

This project was developed as an academic demonstration of Object-Oriented Programming concepts using Java.

It demonstrates the development of a graphical desktop application, database connectivity, event-driven programming, user authentication, and a basic movie ticket booking workflow.

The project provides practical exposure to Java Swing, JDBC, MySQL, class-based programming, inheritance, encapsulation, and polymorphism.

**Disclaimer:** This is an academic demonstration project. It is not a production-ready commercial ticket booking platform. Payment options are demonstrational and no real financial transactions are processed.

---

## 13. Author and Contribution

**Project:** Movie Ticket Booking System – GUI Version

**Course:** Object-Oriented Programming

**Repository:** [Movie Ticket Booking System – GUI](https://github.com/tanvirs08/movie-ticket-booking-system-gui)

**Developer:** [Add your name here]

**Student ID:** [Add your student ID here]

**Institution:** [Add your university name here]

---

*Thank you for visiting the Movie Ticket Booking System – GUI repository.* 


