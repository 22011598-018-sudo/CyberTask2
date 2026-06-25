# Week 2 – Security Measures Implementation

## Project Overview

This project demonstrates the implementation of basic cybersecurity controls in a web application. The goal is to mitigate common security risks identified during the security assessment phase and apply secure coding practices.

The application consists of a frontend interface and a backend API developed using Node.js and Express.js.

---

## Security Features Implemented

### 1. Input Validation

User inputs are validated before processing.

Implemented checks include:

* Email format validation
* Required field validation
* Minimum password length enforcement
* Prevention of invalid or empty submissions

Purpose:

* Reduce malicious input
* Prevent application misuse
* Improve data integrity

---

### 2. Password Hashing

Passwords are not stored in plain text.

Implementation:

* bcrypt library is used
* Passwords are hashed before storage
* Password verification is performed using bcrypt.compare()

Purpose:

* Protect user credentials
* Reduce risk of password disclosure in case of data compromise

---

### 3. JWT Authentication

JSON Web Tokens (JWT) are used for authentication.

Implementation:

* Token generated after successful login
* Token contains authenticated user information
* Token expiration set to 1 hour

Purpose:

* Secure user authentication
* Stateless session management

---

### 4. Route Protection

Protected routes require a valid JWT token.

Implementation:

* Authentication middleware verifies token
* Unauthorized users cannot access protected resources

Protected Endpoint:

* /profile

Purpose:

* Prevent unauthorized access
* Enforce access control

---

### 5. Security Headers

Helmet middleware is implemented.

Security benefits include:

* Protection against clickjacking
* MIME-type sniffing protection
* Improved browser security controls

Purpose:

* Reduce common web application attacks
* Strengthen HTTP security configuration

---

## Technologies Used

Frontend:

* HTML
* CSS
* JavaScript

Backend:

* Node.js
* Express.js

Security Libraries:

* bcrypt
* jsonwebtoken (JWT)
* helmet
* dotenv
* cors

---

## Project Structure

Week2-Security-Task/

├── frontend/

│ └── index.html

├── backend/

│ ├── middleware/

│ │ └── auth.js

│ ├── server.js

│ ├── package.json

│ └── .env

---

## Learning Outcomes

Through this project, the following cybersecurity concepts were implemented and understood:

* Secure password storage
* Authentication and authorization
* Input validation
* Security headers
* JWT-based access control
* Basic web application hardening


This project demonstrates the implementation of essential security controls that help protect web applications against common attacks. By using password hashing, JWT authentication, input validation, protected routes, and security headers, the application follows secure development practices and improves overall system security.
