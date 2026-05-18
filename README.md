# Online Quiz Game

MERN stack single-player online quiz game for COMP5347/COMP4347 Assignment 2. The system provides a player interface for taking quizzes and viewing scores, plus a protected admin interface for managing quiz content.

## Table of Contents

- [System Overview](#system-overview)
- [Approved Variation](#approved-variation)
- [Architecture Diagram](#architecture-diagram)
- [Technology Stack](#technology-stack)
- [Setup Instructions](#setup-instructions)
- [Environment Variables](#environment-variables)
- [Core Game Rules](#core-game-rules)
- [Team Role Breakdown](#team-role-breakdown)
- [Member 3 Deliverables](#member-3-deliverables)
- [Main Workflows](#main-workflows)
- [Data Models](#data-models)
- [Git Workflow](#git-workflow)
- [Self-hosted API Documentation](#self-hosted-api-documentation)
- [Testing Checklist](#testing-checklist)
- [Project Structure](#project-structure)

## System Overview

This project is a full-stack online quiz game with two main areas:

- Player interface: users register, log in, take quizzes, submit attempts, review previous attempts, and view leaderboards.
- Admin interface: admin users manage quizzes and questions, including create, edit, delete, active/inactive toggles, and bulk question import.

The backend follows a clean routes/controllers/models structure. The frontend is a React single-page application with route guards for authenticated users and admin-only pages. MongoDB stores users, quizzes, questions, score attempts, selected answers, and timing metadata.

## Approved Variation

The approved variation for this group is **Timed Questions**.

Each question is intended to have an individual countdown timer. Correctness remains the main scoring rule: each correct answer gives +1 point. Remaining time may add only a small bonus, capped at **+1 total bonus point per quiz**, as required by the assignment specification.

### Justification

Timed questions add pressure and replay value without changing the core multiple-choice quiz structure. This variation still keeps the system fair and simple because:

- the primary score is still based on correctness;
- the timer bonus is small and capped, so it does not overpower quiz knowledge;
- `Score` records include `timeSpent`, `timeBonus`, and `selectedAnswers`, which supports attempt review and leaderboard ranking;
- the leaderboard can compare both accuracy and speed while preserving the assignment rule that complex alternative scoring is not allowed.

## Architecture Diagram

```mermaid
flowchart LR
    User[Player/Admin Browser] --> React[React + Vite Frontend]
    React --> Router[React Router<br/>ProtectedRoute / AdminRoute]
    React --> Axios[Axios API Layer<br/>JWT Interceptor]
    Axios --> Express[Express Backend API]

    Express --> Security[Helmet, CORS,<br/>Rate Limiting]
    Express --> Auth[JWT Auth Middleware]
    Express --> Admin[Admin Role Middleware]
    Express --> Controllers[Controllers<br/>Auth, Admin, Leaderboard]
    Controllers --> Models[Mongoose Models<br/>User, Quiz, Question, Score]
    Models --> Mongo[(MongoDB)]

    subgraph Frontend
        React
        Router
        Axios
        UI[Pages and Components<br/>Quiz, Attempts, Leaderboard, Admin]
        React --> UI
    end

    subgraph Backend
        Express
        Security
        Auth
        Admin
        Controllers
    end
```

## Technology Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | React + Vite | Player/admin interface. |
| Routing | React Router | Page navigation and protected routes. |
| Forms | React Hook Form + Zod | Form state and validation. |
| State | React Context + `useReducer` | Auth, quiz, and theme state management. |
| API Client | Axios | Backend requests with JWT bearer token injection. |
| Backend | Node.js + Express | REST API and middleware pipeline. |
| Database | MongoDB + Mongoose | Persistent users, quizzes, questions, and attempts. |
| Auth | JWT + bcryptjs | Login sessions and password hashing. |
| Security | Helmet, CORS, rate limiting | Basic API hardening. |

## Setup Instructions

### Prerequisites

- Node.js 18 or later
- npm
- MongoDB running locally, or a MongoDB Atlas connection string
- Git

### 1. Clone the Repository

```bash
git clone https://github.sydney.edu.au/sran0111/online-quiz-game.git
cd online-quiz-game
```

If your repository URL is different, replace the URL above with your group repository URL.

### 2. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

The backend starts at:

```text
http://127.0.0.1:5000
```

Health check:

```text
http://127.0.0.1:5000/api/health
```

### 3. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The frontend starts at:

```text
http://localhost:5173
```

### 4. Create an Admin Account

Set `ADMIN_REGISTER_CODE` in `backend/.env`, then register using the same code:

```json
{
  "username": "admin1",
  "email": "admin1@example.com",
  "password": "password123",
  "role": "admin",
  "adminRegisterCode": "your_admin_code"
}
```

## Environment Variables

Do not commit real `.env` files. Commit only `.env.example`.

### `backend/.env`

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/quiz_game
JWT_SECRET=dev_secret_change_me
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
ADMIN_REGISTER_CODE=admin
```

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Backend server port. |
| `MONGO_URI` | Yes | MongoDB connection string. |
| `JWT_SECRET` | Yes | Secret used to sign JWT tokens. Use a strong value outside development. |
| `JWT_EXPIRES_IN` | No | JWT expiry period, such as `7d`. |
| `CLIENT_URL` | Yes | Frontend URL allowed by CORS. |
| `ADMIN_REGISTER_CODE` | Yes for admin creation | Code used to create admin users. |

### `frontend/.env`

```env
VITE_API_URL=http://localhost:5000/api
```

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | Yes | Base URL for backend API requests. |

## Core Game Rules

The implementation is designed around the assignment's fixed mechanics:

- Each quiz contains 6 to 10 multiple-choice questions.
- Each question has exactly four answer options.
- Each question has exactly one correct answer.
- Questions are retrieved from the backend through REST API endpoints.
- Users select one answer per question.
- Once an answer is submitted, it cannot be changed.
- Base scoring is +1 point per correct answer.
- For the timed-question variation, remaining time may contribute only a small bonus, capped at +1 total bonus point per quiz.
- After the final question, the score attempt is saved to MongoDB.
- Score attempts store the user, score, timestamp, and full selected answer list.
- Leaderboards display usernames and scores in descending order.

## Team Role Breakdown

The project uses the updated 3-member team division plan to reduce file overlap and Git conflicts.

> Note: the supplied ZIP archive does not include `.git` history, so exact commit links cannot be recovered from the archive. After pushing to GitHub Enterprise, replace the placeholder links with real commit URLs.

| Member | Main Area | Branch | Responsibilities | Key Commit Links |
| --- | --- | --- | --- | --- |
| Member 1 | Authentication & User Access | `feature/auth` | User model, auth controller/routes, JWT middleware, role middleware, auth validation, token helper, login/register UI, AuthContext, authReducer, useAuth, ProtectedRoute, AdminRoute, authApi. | `[auth commit](https://github.sydney.edu.au/sran0111/online-quiz-game/commit/<hash>)` |
| Member 2 | Quiz Flow & Score Submission | `feature/quiz-score` | Question model, Score model, quiz controller/routes, score controller/routes, score validation, shuffle utility, QuizPage, ResultPage, QuizContext, quizReducer, useQuiz, quiz components, quizApi, scoreApi. | `[quiz-score commit](https://github.sydney.edu.au/sran0111/online-quiz-game/commit/<hash>)` |
| Member 3 | Admin Panel, Leaderboard, Integration & Docs | `feature/admin-integration` | Admin question controller/routes, leaderboard controller/routes, question validation, rate limiting, error handling, admin pages, question form/table/bulk import, LeaderboardPage, AttemptsPage, Navbar, Layout, dark mode, README and docs. | `[admin-integration commit](https://github.sydney.edu.au/sran0111/online-quiz-game/commit/<hash>)` |

Suggested command for finding each member's commits:

```bash
git log --oneline --author="Member Name"
```

### Shared File Ownership

The updated 3-member plan assigns shared files to Member 3 to avoid merge conflicts.

| Shared File | Owner | Rule |
| --- | --- | --- |
| `backend/src/app.js` | Member 3 | Registers backend routes. Other members should ask before adding route imports. |
| `frontend/src/App.jsx` | Member 3 | Registers frontend pages and routes. Other members should ask before adding new routes. |
| `frontend/src/components/common/Navbar.jsx` | Member 3 | Shared navigation used by all pages. |
| `README.md` | Member 3 | Project setup, features, team roles, diagrams, and run instructions. |
| `docs/` | Member 3 | API plan, diagrams, individual reflection placeholders, and team notes. |

## Member 3 Deliverables

Member 3 is responsible for the Admin Panel, Leaderboard, Integration, and Documentation work. The following features are covered by this subsystem.

### Admin Panel

| Feature | Status | Description |
| --- | --- | --- |
| Create Quiz | Complete | Admin can create quizzes with title and description. |
| Edit Quiz | Complete | Admin can update quiz details. |
| Delete Quiz | Complete | Admin can delete quizzes and associated questions. |
| Toggle Quiz Status | Complete | Admin can activate or deactivate quizzes. |
| Add Question | Complete | Admin can add questions to quizzes. |
| Edit Question | Complete | Admin can modify existing questions. |
| Delete Question | Complete | Admin can remove questions. |
| Toggle Question Status | Complete | Admin can enable or disable questions. |
| Bulk Import | Complete | Admin can import multiple questions using a JSON array. |

### Leaderboard and Attempts

| Feature | Status | Description |
| --- | --- | --- |
| Global Leaderboard | Complete | Displays users ranked by total score. |
| Quiz-specific Leaderboard | Complete | Displays scores for a selected quiz. |
| User Rank | Complete | Shows individual user ranking. |
| User Percentile | Complete | Calculates a user's percentile. |
| View Attempts | Complete | Users can view their quiz history. |
| Attempt Details | Complete | Users can review selected answers for a previous attempt. |
| Score History | Complete | Score attempts are stored for later review. |

### Integration Fixes

During integration, Member 3 resolved several cross-feature issues:

- Fixed quiz list loading by adding a home-page endpoint that returns all active quizzes, including quizzes with no attempts.
- Fixed admin question page routing by separating player-facing quiz questions from admin question management.
- Fixed disabled answer options by passing the selected answer state into the quiz option component.
- Fixed stale question counts after question changes by refreshing quiz/question data after admin operations.
- Standardized API response handling through the shared `{ success, data, error }` envelope.

## Main Workflows

### Quiz Creation and Management

```text
1. Admin logs in.
2. Admin opens the dashboard.
3. Admin creates a quiz with title and description.
4. Admin adds questions one by one or bulk imports a JSON array.
5. Admin toggles questions active/inactive as needed.
6. Admin makes the quiz active.
7. Registered users can take the quiz from the home page.
```

### Quiz Taking

```text
1. User logs in.
2. User selects an available quiz from the home page.
3. Questions are shown one at a time.
4. User selects one answer per question.
5. The selected answer is locked and immediate feedback is shown.
6. The quiz auto-advances to the next question.
7. The final score is shown and the attempt is saved.
```

### Leaderboard

```text
1. User completes a quiz.
2. Score is submitted with selected answers and timing fields.
3. User opens the leaderboard page.
4. System displays global rankings and quiz-specific rankings.
5. User can review personal attempts and attempt details.
```

## Data Models

### Quiz

```javascript
{
  title: String,
  description: String,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Question

```javascript
{
  quizId: ObjectId,
  questionText: String,
  options: [String],
  correctAnswer: Number,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

Rules:

- `quizId` references a `Quiz`.
- `options` must contain exactly four choices.
- `correctAnswer` is the zero-based index of the correct option, from `0` to `3`.

### Score

```javascript
{
  user: ObjectId,
  username: String,
  quizId: ObjectId,
  quizTitle: String,
  score: Number,
  totalQuestions: Number,
  timeSpent: Number,
  timeBonus: Number,
  selectedAnswers: [
    {
      questionId: ObjectId,
      selectedOption: Number,
      isCorrect: Boolean
    }
  ],
  completedAt: Date
}
```

Rules:

- `user` references a `User`.
- `quizId` references a `Quiz`.
- `selectedAnswers` stores the full answer list required by the assignment.

## Git Workflow

Team members should not push directly to `main`.

```bash
git checkout main
git pull origin main
git checkout -b feature/auth
git add .
git commit -m "Implement auth feature"
git push -u origin feature/auth
```

Then create a Pull Request into `main`. Another teammate should review before merging.

Recommended merge order:

1. `feature/auth`
2. `feature/quiz-score`
3. `feature/admin-integration`

Conflict avoidance rules:

- Pull the latest `main` before starting work.
- Edit mainly your assigned files.
- Ask Member 3 before editing shared files such as `backend/src/app.js`, `frontend/src/App.jsx`, `frontend/src/components/common/Navbar.jsx`, `README.md`, or `docs/`.
- Discuss first before editing package files or shared API setup files such as `frontend/src/api/axios.js`.
- Run backend and frontend before opening a Pull Request.
- Do not commit `.env` files, `node_modules`, or IDE folders such as `.idea`.

## Self-hosted API Documentation

Base URL:

```text
http://127.0.0.1:5000/api
```

All responses use a consistent envelope:

Success:

```json
{
  "success": true,
  "data": {}
}
```

Error:

```json
{
  "success": false,
  "error": "Error message"
}
```

Protected endpoints require:

```http
Authorization: Bearer <jwt_token>
```

Admin endpoints require a JWT token for a user with `role: "admin"`.

### Health

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Check backend status. |

Example response:

```json
{
  "success": true,
  "data": {
    "status": "ok"
  }
}
```

### Authentication

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Register a user or admin. |
| `POST` | `/auth/login` | Public | Log in and receive JWT token. |
| `GET` | `/auth/profile` | User | Get current user profile. |
| `PUT` | `/auth/profile` | User | Update current user profile. |

Register request:

```json
{
  "username": "student1",
  "email": "student1@example.com",
  "password": "password123"
}
```

Login request:

```json
{
  "email": "student1@example.com",
  "password": "password123"
}
```

### Player Quiz, Attempts, and Leaderboard

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/leaderboard/quizzes` | Public | Get quizzes that have score attempts. |
| `GET` | `/leaderboard/quizzes/all` | Public | Get all active quizzes for the home page. |
| `GET` | `/leaderboard` | User | Get global leaderboard. |
| `GET` | `/leaderboard/quiz/:quizId` | User | Get leaderboard for one quiz. |
| `GET` | `/leaderboard/rank/:userId` | User | Get a user's rank and percentile. |
| `GET` | `/leaderboard/attempts` | User | Get current user's previous attempts. |
| `GET` | `/leaderboard/attempts/:id` | User | Get details for one attempt. |
| `POST` | `/leaderboard/submit` | User | Submit a completed timed quiz attempt. |

Leaderboard query parameters:

| Parameter | Default | Description |
| --- | --- | --- |
| `page` | `1` | Page number. |
| `limit` | `20` | Results per page. |

Submit score request:

```json
{
  "quizId": "quizObjectId",
  "quizTitle": "JavaScript Basics",
  "score": 8,
  "totalQuestions": 10,
  "timeSpent": 95,
  "timeBonus": 1,
  "selectedAnswers": [
    {
      "questionId": "questionObjectId",
      "selectedOption": 2,
      "isCorrect": true
    }
  ]
}
```

### Admin Quizzes

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/quizzes` | Admin | List quizzes. |
| `POST` | `/admin/quizzes` | Admin | Create quiz. |
| `GET` | `/admin/quizzes/:id` | Admin | Get one quiz. |
| `PUT` | `/admin/quizzes/:id` | Admin | Update quiz. |
| `DELETE` | `/admin/quizzes/:id` | Admin | Delete quiz and its questions. |
| `PATCH` | `/admin/quizzes/:id/toggle` | Admin | Toggle quiz active/inactive status. |
| `GET` | `/admin/quizzes/:id/questions` | Admin | Get active quiz questions. |
| `GET` | `/admin/quizzes/:id/admin-questions` | Admin | Get all quiz questions for admin management. |

Create quiz request:

```json
{
  "title": "JavaScript Basics",
  "description": "A quiz covering JavaScript fundamentals."
}
```

### Admin Questions

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/questions` | Admin | List questions. |
| `POST` | `/admin/questions` | Admin | Create question. |
| `GET` | `/admin/questions/:id` | Admin | Get one question. |
| `PUT` | `/admin/questions/:id` | Admin | Update question. |
| `DELETE` | `/admin/questions/:id` | Admin | Delete question. |
| `PATCH` | `/admin/questions/:id/toggle` | Admin | Toggle active/inactive status. |
| `POST` | `/admin/questions/bulk` | Admin | Bulk import questions. |
| `GET` | `/admin/stats` | Admin | Get quiz/question counts. |

Create question request:

```json
{
  "quizId": "quizObjectId",
  "questionText": "Which keyword declares a constant in JavaScript?",
  "options": ["var", "let", "const", "function"],
  "correctAnswer": 2
}
```

Bulk import request:

```json
{
  "quizId": "quizObjectId",
  "questions": [
    {
      "questionText": "What does HTML stand for?",
      "options": [
        "HyperText Markup Language",
        "HighText Machine Language",
        "HyperTool Multi Language",
        "Home Tool Markup Language"
      ],
      "correctAnswer": 0
    }
  ]
}
```

### Postman Collection Guide

Create a Postman collection named `Online Quiz Game API` with these variables:

| Variable | Value |
| --- | --- |
| `baseUrl` | `http://127.0.0.1:5000/api` |
| `token` | JWT returned from `/auth/login` |

For protected routes, set Authorization to `Bearer Token` and use:

```text
{{token}}
```

Example request URL:

```text
{{baseUrl}}/auth/login
```

Recommended Postman folders:

- Health
- Authentication
- Player Quiz and Leaderboard
- Admin Quizzes
- Admin Questions

## Testing Checklist

Before final submission and demo, verify:

- Admin can create a new quiz.
- Admin can add questions to a quiz.
- Admin can bulk import questions via JSON.
- Admin can toggle question active/inactive status.
- Admin can delete questions.
- User can view available active quizzes on the home page.
- User can take a quiz one question at a time.
- User can select answers and cannot change an answer after submission.
- User sees a final score after completing a quiz.
- Score attempt is saved to MongoDB with selected answers.
- Leaderboard displays rankings correctly.
- Attempts page shows the user's previous attempts.
- Attempt details show selected answers.
- Dark/light mode toggle works and persists in localStorage.

## Project Structure

```text
.
|-- backend
|   |-- src
|   |   |-- config
|   |   |-- controllers
|   |   |-- middleware
|   |   |-- models
|   |   |-- routes
|   |   |-- utils
|   |   |-- validations
|   |   |-- app.js
|   |   `-- server.js
|   |-- .env.example
|   `-- package.json
|-- frontend
|   |-- src
|   |   |-- api
|   |   |-- components
|   |   |-- context
|   |   |-- hooks
|   |   |-- pages
|   |   |-- reducers
|   |   |-- routes
|   |   |-- schemas
|   |   |-- utils
|   |   |-- App.jsx
|   |   `-- main.jsx
|   |-- .env.example
|   `-- package.json
`-- README.md
```

## Final Submission Notes

- Submit the Git repository on the University of Sydney GitHub Enterprise.
- Do not include `node_modules` in the submission ZIP.
- Include the signed group assignment coversheet.
- Each student must submit a two-page individual contribution reflection with subsystem explanation, technical challenge, diagram, and commit evidence.
- Be ready to demonstrate the timed-question variation during the Week 12 demo.
