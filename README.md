# 🔐 Complete Login & Signup System with Protected Routes  
### React.js + Node.js + MySQL Authentication System

A full-stack authentication system built using **React.js (Frontend)**, **Node.js & Express (Backend)**, and **MySQL (Database)**. This project demonstrates secure user authentication, protected routes, and session management for modern web applications.

---

## 🚀 Features

### 🔑 Authentication
- User Registration (Signup)
- User Login (JWT-based authentication)
- Password hashing using bcrypt
- Secure credential validation

### 🛡️ Security
- JSON Web Token (JWT) authentication
- Protected API routes
- Role-based access control (optional extension)
- Secure password storage

### 🔄 Session Management
- Persistent login using tokens
- Logout functionality
- Token verification middleware

### 📦 Backend (Node.js + Express)
- RESTful API structure
- Middleware for authentication & authorization
- MySQL database integration
- Error handling and validation

### 🎨 Frontend (React.js)
- Responsive UI
- Form validation
- Protected routes using React Router
- Axios for API communication

---

## 🏗️ Tech Stack

| Layer        | Technology             |
|--------------|------------------------|
| Frontend     | React.js, Axios        |
| Backend      | Node.js, Express.js    |
| Database     | MySQL                  |
| Auth         | JWT, bcrypt            |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```
#### 2️⃣ Backend Setup
```bash
cd server
npm install
npm run dev
```

#### 2️⃣ Frontend Setup
```bash
cd frontend
npm install
npm start
```

## 🗄️ Database Setup
Create a MySQL database (e.g., auth_db)
Import the SQL schema:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔐 Protected Routes Example
Backend Middleware
```javascript
const jwt = require("jsonwebtoken");

const verifyToken = (req, res, next) => {
  const token = req.headers["authorization"];

  if (!token) return res.status(403).json({ message: "No token provided" });

  jwt.verify(token, process.env.JWT_SECRET, (err, decoded) => {
    if (err) return res.status(401).json({ message: "Unauthorized" });

    req.user = decoded;
    next();
  });
};
```

## Frontend Route Protection
```javascript
import { Navigate } from "react-router-dom";

const ProtectedRoute = ({ children }) => {
  const token = localStorage.getItem("token");

  return token ? children : <Navigate to="/login" />;
};
```

# 📄 Project Summary
## 🔐 Authentication System Overview

The Complete Login & Signup System with Protected Routes is a full-stack web application designed to handle secure user authentication and authorization using:

Frontend: React.js
Backend: Node.js + Express.js
Database: MySQL
## 🎯 Purpose

This system ensures that only authenticated users can access protected resources while maintaining strong security practices such as password hashing and token-based authentication.

## ⚙️ How the System Works

1. **User Registration**
   - User submits name, email, and password
   - Password is hashed using bcrypt
   - Data is stored in MySQL database

2. **User Login**
   - Credentials are verified
   - If valid → JWT token is generated
   - Token is sent to client and stored (localStorage)

3. **Authentication Flow**
   - Client sends token with every request
   - Backend verifies the token
   - Access is granted only if token is valid

4. **Protected Routes**
   - Unauthorized users are redirected to login page
   - Only authenticated users can access dashboard or secure APIs
     
## 🔐 Key Security Concepts Used
Password Hashing (bcrypt)
Token-based Authentication (JWT)
Middleware Authorization
Input Validation & Error Handling
