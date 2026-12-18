# Quizify – Making Learning Interactive through Quizzes

Quizify is a full-stack MERN web application for creating, hosting and taking quizzes. Hosts build quizzes and run **live quiz sessions** that players join with a PIN, while learners take quizzes on their own and track their results. Admins manage hosts and monitor platform activity.

## Features

- **Authentication** – register and log in with JWT-based sessions and role-based access (`admin`, `host`, `user`)
- **Quiz builder** – hosts create, edit and delete quizzes
- **Quiz library** – browse quizzes, take them and see results instantly
- **Attempt history** – review past attempts and scores
- **Live quizzes** – hosts start a live session; participants join with a PIN and play in real time via Socket.IO
- **Host analytics** – see how participants performed on your quizzes
- **Admin dashboard** – platform stats, host management (create, enable/disable, delete) and global attempts

## Tech Stack

| Layer    | Technology                                              |
| -------- | ------------------------------------------------------- |
| Frontend | React 18, Vite, React Router, Tailwind CSS, Axios, Socket.IO Client |
| Backend  | Node.js, Express, Socket.IO, JWT, bcryptjs, Multer      |
| Database | MongoDB with Mongoose                                   |

## Project Structure

```
quiz/
├── client/                 # React frontend (Vite)
│   └── src/
│       ├── components/     # Reusable UI components
│       ├── pages/          # Route pages (Login, TakeQuiz, HostLiveRoom, ...)
│       ├── context/        # Auth context
│       ├── hooks/          # useSocket and other hooks
│       ├── layouts/        # Dashboard layout
│       └── services/       # API calls
└── server/                 # Express backend
    ├── config/             # Database connection
    ├── controllers/        # Request handlers
    ├── middleware/         # Auth and error handling
    ├── models/             # Mongoose models
    ├── routes/             # API routes
    ├── socket/             # Live quiz Socket.IO logic
    ├── seed.js             # Demo data seeder
    └── server.js           # Entry point
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- [MongoDB](https://www.mongodb.com/) running locally, or a MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/gundlurusameera590-hub/Quizzy.git
cd Quizzy
```

### 2. Set up the backend

```bash
cd server
npm install
cp .env.example .env     # then edit the values
npm run dev
```

`server/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/quizify
JWT_SECRET=replace_with_a_long_random_string
CLIENT_URL=http://localhost:5173
```

Optionally load demo data (an admin, a host and sample quizzes):

```bash
npm run seed
```

### 3. Set up the frontend

In a second terminal:

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

`client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

The app runs at **http://localhost:5173** and the API at **http://localhost:5000**.

## API Overview

| Base path        | Purpose                                                        |
| ---------------- | -------------------------------------------------------------- |
| `/api/auth`      | Register, login, current user profile                          |
| `/api/quizzes`   | Quiz CRUD, submit an attempt, view quiz attempts, host analytics |
| `/api/attempts`  | The current user's attempts and attempt details                |
| `/api/live`      | Create live sessions, look up by PIN, session results          |
| `/api/admin`     | Platform stats, host management, global attempts               |

Most routes require a `Bearer` token. Creating and editing quizzes and hosting live sessions require the `host` or `admin` role.

## Scripts

| Location | Command           | Description                   |
| -------- | ----------------- | ----------------------------- |
| server   | `npm run dev`     | Start with nodemon            |
| server   | `npm start`       | Start in production mode      |
| server   | `npm run seed`    | Seed the database             |
| client   | `npm run dev`     | Start the Vite dev server     |
| client   | `npm run build`   | Build for production          |
| client   | `npm run lint`    | Lint the source               |

## Team

Gundluru Sameera, Kothapalli Sai Sree, Nakkapalli Ruchitha, Sangaraju Sailaja, Nakka Guru Sreeja, Siddavatam Pavana
