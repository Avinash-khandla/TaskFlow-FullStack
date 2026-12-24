# TaskFlow — Full-Stack Task Management Application

[![Live Website](https://img.shields.io/badge/Live%20Demo-Vercel-2563eb?style=for-the-badge)](https://taskflow-fullstack-six.vercel.app/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Avinash%20Khandla-0f172a?style=for-the-badge)](https://avinash-khandla.vercel.app/)

> **Live Website:** https://taskflow-fullstack-six.vercel.app/  
> **Author Portfolio:** https://avinash-khandla.vercel.app/  
> **Showcase Repository:** This public repository showcases the live TaskFlow application, its architecture, and verified UI screenshots. *(Full source code is maintained in a private repository.)*

---

## Overview

**TaskFlow** is a full-stack SaaS-style task management web application built to help registered users organize, prioritize, schedule, and track daily tasks with persistent cloud database storage.

## Key Features

- **User Authentication & Security**: Registration and login powered by JWT bearer tokens, `bcrypt` password hashing, rate-limited auth endpoints, and strict per-user authorization isolation.
- **Analytics Dashboard**: Live summary of Total, Completed, Pending, In Progress, and Overdue tasks, overall completion percentage, priority distribution, recent tasks, and upcoming deadlines.
- **Task Management (CRUD)**: Create, edit, complete, and delete tasks (with confirmation modal), assign custom color-coded categories, priority levels (`LOW`, `MEDIUM`, `HIGH`), statuses (`PENDING`, `IN_PROGRESS`, `COMPLETED`), and due dates.
- **Search, Filter, Sort & Pagination**: Filter tasks by status, priority, or category, search across titles and descriptions, sort by due date or title, and paginate results.
- **Categories & Interactive Calendar**: Manage color-coded categories, filter tasks by category, and view scheduled deadlines on an interactive monthly calendar grid.
- **Profile & Adaptive Theme**: Update user profile, securely change password, and switch between Light and Dark themes persisted in PostgreSQL.

## Technology Stack

- **Frontend**: React 19, Vite, React Router DOM, Lucide React, CSS3 (hosted on **Vercel**)
- **Backend**: Node.js, Express.js, Zod validation, `bcrypt`, `jsonwebtoken`, `helmet`, `cors`, `express-rate-limit` (hosted on **Render**)
- **Database**: PostgreSQL with Prisma ORM (hosted on **Neon**)

## Architecture Summary

```text
User Browser (HTTPS)
   │
   ▼
Vercel CDN — React + Vite SPA (https://taskflow-fullstack-six.vercel.app/)
   │  REST JSON + Authorization: Bearer <JWT>
   ▼
Render Web Service — Express REST API + Zod + Auth Middleware
   │  Parameterized Prisma ORM Queries (SSL)
   ▼
Neon Serverless PostgreSQL (users, categories, tasks)
```

1. **Client Layer**: A responsive React single-page application manages authentication state via React Context and communicates with the REST API using a centralized `fetch` wrapper.
2. **API & Security Layer**: Express middleware validates inputs with Zod, verifies JWT signatures on protected routes, and enforces `userId === req.user.id` ownership checks on every task and category query.
3. **Database Layer**: PostgreSQL stores `users`, `categories`, and `tasks` with foreign-key cascades (`SetNull` when deleting categories, `Cascade` when deleting users) and composite indexes on `(user_id, status)`, `(user_id, priority)`, and `(user_id, due_date)`.

---

## Screenshots

### Landing Page
![TaskFlow Landing Page](./screenshots/01-landing.png)

### Dashboard (Light & Dark Mode)
![TaskFlow Dashboard Light Mode](./screenshots/02-dashboard.png)
![TaskFlow Dashboard Dark Mode](./screenshots/07-dashboard-dark.png)

### My Tasks, Categories & Calendar
![TaskFlow My Tasks](./screenshots/03-tasks.png)
![TaskFlow Categories](./screenshots/04-categories.png)
![TaskFlow Calendar](./screenshots/05-calendar.png)

### Mobile Responsive Layout
![TaskFlow Mobile Dashboard](./screenshots/08-mobile-dashboard.png)

---

## Links

- **Live Application:** https://taskflow-fullstack-six.vercel.app/
- **Developer Portfolio:** https://avinash-khandla.vercel.app/
- **GitHub Profile:** https://github.com/Avinash-khandla
