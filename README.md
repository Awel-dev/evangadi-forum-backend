# Evangadi Forum — Backend

A RESTful backend API for the Evangadi Forum application. It provides user authentication, question management, and answer management using Node.js, Express.js, and MySQL.

## Overview

The Evangadi Forum backend powers the forum application by handling API requests, managing user accounts, protecting routes, and interacting with a MySQL database.

## Features

- User registration and login
- Password hashing with bcrypt
- JWT-based authentication
- Protected API routes
- Create and retrieve questions
- Retrieve individual questions
- Post and retrieve answers
- MySQL database integration

## Technologies

- **Runtime:** Node.js
- **Backend Framework:** Express.js
- **Database:** MySQL
- **Authentication:** JSON Web Token (JWT)
- **Password Security:** bcrypt
- **Database Driver:** mysql2
- **Other Tools:** dotenv, CORS, UUID

## API Endpoints

Base URL:

```text
http://localhost:5500/api
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/users/register` | Register a new user |
| POST | `/users/login` | Authenticate a user |
| GET | `/users/check` | Verify authentication |

### Questions

| Method | Endpoint | Description |
|---|---|---|
| GET | `/questions/all-questions` | Retrieve all questions |
| GET | `/questions/:questionid` | Retrieve a specific question |
| POST | `/questions/ask` | Create a new question |

### Answers

| Method | Endpoint | Description |
|---|---|---|
| POST | `/answers/:questionId` | Submit an answer |
| GET | `/answers/get/:questionId` | Retrieve answers for a question |

**Authentication:** Protected endpoints require a valid JWT access token in the request header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MySQL

### 1. Clone the repository

```bash
git clone https://github.com/Awel-dev/evangadi-forum-backend.git
```

### 2. Navigate to the project directory

```bash
cd evangadi-forum-backend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root and configure the required values:

```env
USER=your_mysql_username
DATABASE=your_database_name
PASSWORD=your_mysql_password
JWT_SECRET=your_secret_key
```

Make sure your MySQL database and required tables are created before starting the server.

Keep your actual `.env` file private. Never commit database passwords or JWT secrets to GitHub.

### 5. Start the backend server

```bash
node app.js
```

The backend server runs on:

```text
http://localhost:5500
```

## Related Repository

**Frontend:** [Evangadi Forum Frontend](https://github.com/Awel-dev/Evangadi-forum-frontend)

## Author

**Awel Suda**

Electrical and Computer Engineering Student | Backend & Full-Stack Developer

- GitHub: [Awel-dev](https://github.com/Awel-dev)
- LinkedIn: [Awel Suda](https://www.linkedin.com/in/awel-suda-a6a481397/)
- Email: awelsuda278@gmail.com

---

*Built as a full-stack web development project to practice backend engineering, REST API development, database integration, and authentication.*
