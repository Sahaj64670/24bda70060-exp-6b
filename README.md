# 🔐 Auth API (Express + JWT + MongoDB)

A simple authentication API built using **Node.js, Express, MongoDB, and JWT**.
This project implements user registration, login, password hashing, and protected routes using JSON Web Tokens.

---

## 🚀 Features

* User Registration
* User Login
* Password Hashing using **Argon2**
* JWT-based Authentication
* Protected Routes
* Error Handling Middleware
* Request Logging Middleware
* MongoDB Database Connection

---

## 🛠 Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB + Mongoose**
* **JWT (jsonwebtoken)**
* **Argon2 (password hashing)**
* **Cors**
* **Dotenv**

---

## 📂 Project Structure

```
project-root
│
├── config
│   └── db.js
│
├── controllers
│   └── auth.controller.js
│
├── middleware
│   ├── logger.middleware.js
│   └── error.middleware.js
│
├── models
│   └── user.model.js
│
├── routes
│   └── auth.routes.js
│
├── .env
├── index.js
└── package.json
```

---

## ⚙️ Installation

Clone the repository

```
git clone <repository-url>
cd project-folder
```

Install dependencies

```
pnpm install
```

or

```
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory.

```
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## ▶️ Running the Server

```
node index.js
```

or with nodemon

```
nodemon index.js
```

Server will start on:

```
http://localhost:3000
```

---

## 📡 API Endpoints

### 1️⃣ Register User

**POST**

```
/users/register
```

Body:

```json
{
  "fullName": "Jaskirat Singh",
  "email": "jaskirat@gmail.com",
  "password": "123456"
}
```

---

### 2️⃣ Login User

**POST**

```
/users/login
```

Body:

```json
{
  "email": "jaskirat@gmail.com",
  "password": "123456"
}
```

Returns a **JWT Token**.

---

### 3️⃣ Protected Route

**GET**

```
/users/me
```

Header:

```
Authorization: Bearer <token>
```

---

## 🔐 Authentication Flow

1. User registers with name, email, and password.
2. Password is hashed using **Argon2** before saving to the database.
3. User logs in with email and password.
4. Server verifies credentials.
5. A **JWT token** is generated and sent to the client.
6. Client uses this token to access protected routes.

---

## 🧪 Testing

You can test the API using:

* **Postman**
* **Thunder Client**
* **cURL**

Example:

```
POST http://localhost:3000/users/register
```

---

## 📜 License

This project is for educational purposes.
