# Student Management - MERN app

A full-stack web app to manage students, built with **MongoDB, Express, React and Node.js**.
It has a REST API (CRUD) and a sign up / login system with hashed passwords.

Built for the CMS course at ESISA (3rd year, Software Engineering).

## Features

- **Student CRUD**: create, list, edit and delete a student (name, email, age)
- **Sign up and login** for users
- **Password security**: hashing with **bcrypt** (12 rounds); the password is never sent back by the API, not even hashed
- **Input validation**: required fields, passwords of at least 8 characters, normalized and unique emails
- **Generic error messages** at login ("Wrong credentials") so the app doesn't reveal whether an account exists
- **Proper HTTP status codes**: 200, 201, 400, 401, 404, 409, 500
- **API tests** with a Postman collection
- **Secrets kept out of the repo**: variables in `.env` (ignored by Git), only `.env.example` is published

## Technologies

| Part | Tools |
|---|---|
| Backend | Node.js, Express, Mongoose, bcryptjs, dotenv, CORS |
| Database | MongoDB Atlas |
| Frontend | React 18, Vite |
| Tests and tools | Postman, Git, nodemon |

## API

| Method | Route | Description |
|---|---|---|
| GET | `/api/test` | Checks that the API is up |
| GET | `/api/etudiants` | Lists the students |
| POST | `/api/etudiants` | Creates a student |
| PUT | `/api/etudiants/:id` | Updates a student |
| DELETE | `/api/etudiants/:id` | Deletes a student |
| POST | `/api/auth/register` | Sign up (hashed password) |
| POST | `/api/auth/login` | Login |

## Structure

```
backend/
  models/Etudiant.js      Mongoose schema for students
  models/Utilisateur.js   user schema (password hash)
  server.js               Express server, routes and MongoDB connection
  .env.example            config template
frontend/                 React interface (Vite)
postman/                  API test collection
```

## Run the project

Requirements: Node.js (LTS) and a MongoDB database (Atlas or local).

```bash
# Backend
cd backend
npm install
cp .env.example .env      # then fill in MONGO_URI
npm run dev               # http://localhost:5000

# Frontend (in another terminal)
cd frontend
npm install
npm run dev               # http://localhost:5173
```

To test the API, import `postman/gestion-etudiants.postman_collection.json` into Postman.

## Planned improvements

- Limit the number of login attempts (brute force protection)
- JWT authentication and protected routes
- CORS restricted to the frontend domain and security headers (Helmet)

## Author

**Ilyas Sahmoudi** - Software Engineering student at ESISA (Fès)
[GitHub](https://github.com/ilyas-sahmoudi) · [LinkedIn](https://www.linkedin.com/in/ilyas-sahmoudi)
