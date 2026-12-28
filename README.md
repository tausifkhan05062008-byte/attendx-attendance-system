# AttendX — Attendance Management System

AttendX is a full-stack attendance, leave, and reporting web application with role-based access control for **Admin**, **Teacher**, and **Student** accounts.

## Overview

- **Admin**: Manage teachers, students, classes, student enrollments, attendance views, day-leave approvals, and PDF reports. Includes single-admin registration (`/register`).
- **Teacher**: View assigned classes, mark attendance (Present / Absent / Late / Excused), review student lecture-leave requests, and download PDF reports.
- **Student**: View enrolled classes, track attendance statistics and percentages, and submit day-leave or lecture-leave requests.
- **Notifications & Profiles**: Optional Gmail absence alerts via Nodemailer and user avatar uploads stored under `backend/uploads/avatars`.

## Tech Stack

- **Frontend**: React 18 (`react-scripts`), React Router v6, Axios, Recharts, React Hot Toast
- **Backend**: Node.js, Express, Sequelize ORM, JWT (`jsonwebtoken`), `bcryptjs`, `multer`, `pdfkit`, `nodemailer`
- **Database**: MySQL 8

---

## Local Setup

### Prerequisites

- Node.js 18+
- MySQL 8+ (local installation or Docker)

### 1. Database Setup

**Option A — Local MySQL:**
Create the database in MySQL:
```sql
CREATE DATABASE attendance_db;
```

**Option B — Docker MySQL (`docker-compose.yml`):**
`docker-compose.yml` runs a MySQL 8.0 container preconfigured with database `attendance_db`:
```bash
docker compose up -d
```
If using the Docker container, set `DB_USER=attendance_user` and `DB_PASSWORD=attendance_pass` (or `root` / `rootpassword`) in `backend/.env`.

### 2. Backend Setup

```bash
cd backend
cp .env.example .env
```
Edit `backend/.env` with your MySQL credentials, a strong `JWT_SECRET`, and (optionally) `GMAIL_USER` / `GMAIL_PASS` (Gmail App Password) for absence notification emails.

Then install dependencies and start the API server:
```bash
npm install
npm start
```
The backend runs on `http://localhost:5000` (health check: `GET /health`).

### 3. Frontend Setup

In a separate terminal:
```bash
cd frontend
npm install
npm start
```
The React development server runs on `http://localhost:3000` and proxies `/api` requests to `http://localhost:5000`.

### 4. First-Time Usage

1. Open `http://localhost:3000/register` to create the Admin account (only one admin account can be registered).
2. Log in at `http://localhost:3000/login` as Admin to add teachers, students, and classes, and enroll students.

---

## Project Structure

```text
.
├── backend/
│   ├── config/         # Sequelize MySQL connection
│   ├── controllers/    # Auth, users, classes, attendance, leaves, PDF, profile
│   ├── middleware/     # JWT auth & Multer avatar upload config
│   ├── models/         # Sequelize models (User, Class, Enrollment, Attendance, Leave)
│   ├── routes/         # Express API routes
│   ├── uploads/        # Uploaded user avatars (ignored by git except .gitkeep)
│   ├── utils/          # Email service & cron helper
│   ├── .env.example    # Environment variable template
│   └── server.js       # Express entry point
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/ # ProtectedRoute, Sidebar
│       ├── context/    # AuthContext
│       ├── pages/      # Login, Register, Admin / Teacher / Student pages
│       └── utils/      # Axios API client
├── docker-compose.yml  # Local MySQL 8.0 container
└── README.md
```

---

## Credits

Adapted from [hiral-0910/attendance-management-system](https://github.com/hiral-0910/attendance-management-system).
