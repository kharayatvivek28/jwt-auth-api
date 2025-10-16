# JWT Auth API

This is a **Node.js** and **Express** backend API for handling **user authentication** using **JSON Web Tokens (JWT)**.  
It allows users to **sign up**, **log in**, and access **protected routes** securely. User passwords are hashed with **bcrypt**, and JWTs are used to authorize API requests.

## Features

- User **signup** with email, name, and password
- User **login** with JWT generation
- Passwords are **securely hashed** using bcrypt
- **Protected routes** accessible only with a valid JWT
- Easy integration with **frontend applications** (React, Angular, Vue, etc.)
- MongoDB Atlas or local MongoDB support

## Tech Stack

- Node.js
- Express.js
- MongoDB / Mongoose
- bcryptjs for password hashing
- JSON Web Tokens (JWT) for authentication
- dotenv for environment variable management

## Installation

1. Clone the repository

```bash
git clone https://github.com/kharayatvivek28/jwt-auth-api
```

2. Install dependencies

```bash
npm install
```

3. Create a .env file with

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=1d

```

4.Run the server

```
npm run dev
OR
node server.js
```

## Usage

- POST /api/auth/signup → Create a new user
- POST /api/auth/login → Login and receive JWT
- GET /api/protected → Access a protected route (requires JWT in Authorization header)
