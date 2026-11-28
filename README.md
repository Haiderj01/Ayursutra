# AyurSutra

> AI-Enabled Panchakarma Patient Management & Smart Therapy Scheduling System

A full-stack healthcare management platform designed specifically for Panchakarma and Ayurvedic treatment centres. AyurSutra streamlines patient registration, electronic medical records, therapy scheduling, appointment management, billing workflows, and AI-powered assistance.

---

## Overview

AyurSutra digitizes the complete workflow of a Panchakarma centre by connecting patients, therapists, receptionists, and administrators on a single platform.

The system reduces manual paperwork, minimizes scheduling conflicts, improves patient record management, and enhances operational efficiency through intelligent scheduling recommendations and AI assistance.

---

## Key Features

### Authentication

- Secure login using Clerk Authentication
- Role-based access control
- Protected routes
- Session management

---

### Patient Module

- Patient registration
- Complete patient profile
- Medical history
- EMR (Electronic Medical Record)
- Therapy history
- Appointment history
- Follow-up records

---

### Therapist Module

- View assigned patients
- Update therapy progress
- Treatment notes
- Manage therapy sessions
- Patient EMR access
- Daily schedule

---

### Receptionist Module

- Register patients
- Book appointments
- Manage therapy schedules
- Check-in/check-out patients
- Billing management
- Follow-up scheduling

---

### Administrator Module

- Full system access
- Manage therapists
- Manage receptionists
- Manage therapy masters
- Manage rooms
- Dashboard analytics
- Update homepage banners/posters

---

### AI Features

- AI-powered healthcare assistant
- Smart therapy scheduling recommendations
- Appointment optimization
- Context-aware assistance using Groq API

---

### Scheduling

- Therapy booking
- Therapist availability
- Room availability
- Appointment rescheduling
- Cancellation management
- Schedule conflict prevention

---

## System Architecture

```
Frontend (React + Vite)
            │
            │ REST API
            ▼
Backend (FastAPI)
            │
            ▼
SQLAlchemy ORM
            │
            ▼
MySQL Database
```

Authentication is handled using **Clerk**, while AI capabilities are powered by **Groq API**.

---

# Tech Stack

## Frontend

- React 19
- Vite
- Tailwind CSS
- React Router
- Clerk Authentication
- Lucide Icons

## Backend

- FastAPI
- SQLAlchemy
- Alembic
- Pydantic
- JWT Authentication
- Python

## Database

- MySQL

## AI

- Groq API

## Testing

- Vitest
- React Testing Library

---

# Project Structure

```
Ayursutra/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── app/
│   ├── alembic/
│   ├── requirements.txt
│   └── alembic.ini
│
├── docs/
│
├── render.yaml
├── vercel.json
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/Haiderj01/Ayursutra

cd Ayursutra
```

---

## Environment Variables

Copy the example file.

```bash
cp .env.example .env
```

Configure:

```
VITE_CLERK_PUBLISHABLE_KEY=

VITE_GROQ_API_KEY=

DATABASE_URL=

JWT_SECRET=
```

---

# Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

---

# Backend Setup

Create a virtual environment.

```bash
cd backend

python -m venv venv
```

Activate the environment.

### Windows

```bash
venv\Scripts\activate
```

### macOS/Linux

```bash
source venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Run the server.

```bash
uvicorn app.main:app --reload
```

---

# Testing

Frontend tests

```bash
cd frontend

npm test
```

Coverage

```bash
npm run test:coverage
```

---

# Deployment

## Frontend

- Vercel
- Render Static Site

## Backend

- Render Web Service

---

# User Roles

| Role | Permissions |
|-------|-------------|
| Patient | Book consultations, view records, manage appointments |
| Therapist | Therapy sessions, EMR updates, treatment notes |
| Receptionist | Registration, appointments, billing |
| Administrator | Full system management |

---

# Security Features

- Clerk Authentication
- Protected Routes
- JWT Support
- Role-Based Authorization
- Input Validation
- Secure API Design

---

# Future Enhancements

- Payment Gateway Integration
- SMS & Email Reminders
- Report & Analytics Dashboard
- AI Therapy Recommendation Improvements
- Multi-Branch Support
- Inventory Management
- Mobile Application

---

# Project Team

This project was developed as a **Final Year Capstone Project** by a team of Computer Science Engineering students at **Karnavati University**.

The project focuses on digitizing Panchakarma centre operations through AI-assisted patient management, smart therapy scheduling, and role-based healthcare workflows.

---

# License

This project is developed for academic purposes as a final-year capstone project.