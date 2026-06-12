# Full-Stack Personal Portfolio Website

A premium, fully featured personal portfolio website with a Node.js/Express backend, SQLite/PostgreSQL/MongoDB multi-database support, a React (Vite) frontend, and a secure admin dashboard to manage projects, skills, and contact form submissions.

## Features
- **Sleek Modern Design**: Dark-themed aesthetic featuring glassmorphism, responsive grids, and elegant hover micro-animations.
- **Project Filtering**: Browse projects by categories (e.g. Full-Stack, Frontend, Mobile) with detail modals.
- **Interactive Forms**: A responsive contact form with real-time feedback.
- **Admin Dashboard**:
  - Authenticate securely via JWT token.
  - View and delete messages sent from the contact form.
  - Create, edit, and delete projects (title, category, tags, links, description).
  - Create and delete skills (name, category, percentage).
- **Flexible Database Configuration**:
  - Runs out of the box with zero setup using **SQLite**.
  - Can be easily switched to **PostgreSQL** or **MongoDB** by editing `.env`.

---

## Setup & Run Instructions

### Prerequisites
- **Node.js** (v18 or higher recommended)
- **npm** (v9 or higher recommended)

### Quick Start (Local SQLite Mode)
1. **Install Dependencies**:
   From the root folder, run:
   ```bash
   npm run install:all
   ```
   This will install all root, backend, and frontend dependencies.

2. **Initialize Database and Credentials**:
   Seed the database with default projects, skills, and an admin user. Run:
   ```bash
   npm run seed
   ```
   *Note: This creates a local SQLite database (`backend/database.sqlite`) and logs the admin credentials.*

3. **Start Development Servers**:
   Run both the frontend Vite server and backend Express server concurrently:
   ```bash
   npm run dev
   ```
   - Frontend: [http://localhost:5173](http://localhost:5173)
   - Backend API: [http://localhost:5000](http://localhost:5000)
   - Admin Login: [http://localhost:5173/login](http://localhost:5173/login)

---

## Environment Variables Configuration

Check `backend/.env` to configure your server parameters:

| Variable | Description | Default |
|---|---|---|
| `PORT` | Backend server port | `5000` |
| `JWT_SECRET` | Secret key for signing JWT tokens | `super-secret-key-change-me` |
| `ADMIN_USERNAME` | Default admin username | `admin` |
| `ADMIN_PASSWORD` | Default admin password (must be >= 6 chars) | `admin123` |
| `DATABASE_URL` | PostgreSQL connection URL (e.g., `postgres://user:pass@host:port/db`) | *(Optional. If empty, falls back to SQLite)* |
| `MONGODB_URI` | MongoDB connection URL (e.g., `mongodb://localhost:27017/portfolio`) | *(Optional. If present, takes precedence over SQLite)* |

### Connecting to MongoDB or PostgreSQL
- **To use MongoDB**: Add `MONGODB_URI=mongodb+srv://...` (or local URI) to `backend/.env`.
- **To use PostgreSQL**: Add `DATABASE_URL=postgres://...` to `backend/.env`.
- **To use SQLite**: Leave both variables empty, and it will default to a local sqlite file.

---

## Folder Structure
- `/backend`: Node.js Express server + SQLite/Sequelize/MongoDB connections.
- `/frontend`: Vite React application + CSS styling.

## Deployment Guide

### Backend (Heroku/Render/etc.)
- Set environment variables (`MONGODB_URI` or `DATABASE_URL`, `JWT_SECRET`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`) on the host provider.
- Set server run script to `npm start` inside the `backend` folder.

### Frontend (Netlify/Vercel)
- Set up proxy or update API base URL to your deployed backend URL.
- Run `npm run build` to output build assets under `/frontend/dist`.
