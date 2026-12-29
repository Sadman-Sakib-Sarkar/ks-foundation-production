# Kasimuddin Sarkar Foundation (KSF) Platform

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.x-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-REST%20API-A30000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Styling-06B6D4?logo=tailwindcss&logoColor=white)

> **Deployment Note:** Previously deployed in production on DigitalOcean (`ksf.console.bd`); currently offline/archived. See the screenshots and architecture breakdown below.

A full-stack web application designed to digitize and manage the operations of the **Kasimuddin Sarkar Foundation (KSF)**—centralizing Library Services, Health Camps, Social Welfare programs, and Community Blogs for administrators, staff, and public members.

Built for scale, security, and performance using **React (Vite)** on the frontend and **Django REST Framework (DRF)** on the backend, architected for production deployment on **DigitalOcean**.

---

## Screenshots

| Home / Landing Page | Admin Dashboard |
| :---: | :---: |
| ![Homepage](screenshots/homepage.png) | ![Dashboard](screenshots/dashboard.png) |

| Library Catalog | Health Camps & Blog |
| :---: | :---: |
| ![Library](screenshots/library.png) | ![Health Camps](screenshots/health-camps.png) |

---

## Key Features

### Library Management System
* **Digital Catalog:** Manage thousands of books with author, category, and stock tracking.
* **Smart Search:** Real-time debounced search for instant catalog filtering.
* **Borrowing System:** Track borrowed books, due dates, and return history.
* **Exports:**
  * **PDF Generation:** Optimized for Bengali fonts to ensure accurate script rendering for print catalogs.
  * **Excel Export:** Download full inventory lists for offline management.

### Health & Wellbeing Wing
* **Camp Management:** Schedule and coordinate free health checkup camps (Eye, Dental, General).
* **Doctor Availability:** Track visiting doctors and schedules.
* **Event Gallery:** Showcase media from past health camps and community initiatives.

### Community Blog & CMS
* **Rich Text Editor:** Integrated `ReactQuill` editor with image resizing and formatting support.
* **Interactive Engagement:** Commenting system, read counters, and social sharing.
* **Role-Based Publishing:** Public reading access separated from Member/Staff authoring privileges.

### User Management & Security
* **Role-Based Access Control (RBAC):** Distinct permission tiers for Superusers, Admins, Staff, and General Members.
* **JWT Authentication:** Token-based auth with refresh rotation via `djangorestframework-simplejwt`.
* **Account Protection:** Email verification flow, password reset workflow, and Google reCAPTCHA v3 bot protection.
* **File Upload Security:**
  * **UUID Renaming:** All uploaded files are renamed to UUIDs to prevent enumeration attacks.
  * **Auto-Cleanup:** Orphaned media files are automatically purged via `django-cleanup`.
  * **Strict Validation:** File type and size enforcement (images under 5 MB).

### Admin Panel
* **Custom React Dashboard:** Bespoke analytics and quick-management interface.
* **Enhanced Django Admin:** Styled with `Django Jazzmin` for responsive backend administration.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS (Dark Mode), Zustand, React Router DOM v6, Lucide React, React Hot Toast |
| **Backend** | Python 3.10+, Django 5.x, Django REST Framework, SimpleJWT, Pillow, `django-cleanup` |
| **Database** | SQLite (Development), PostgreSQL 16 (Production) |
| **Infrastructure** | DigitalOcean Droplets (Ubuntu), Nginx, Gunicorn + Systemd, PgBouncer, Let's Encrypt (Certbot), DigitalOcean Spaces (S3), GitHub Actions |

---

## Production Infrastructure (DigitalOcean)

* **Web & App Tier:** **Nginx** reverse proxy and load balancer fronting **Gunicorn** (WSGI), supervised by **Systemd** for automatic restarts, secured with **Let's Encrypt (HTTPS)**.
* **Database Pooling:** **PgBouncer** configured in front of PostgreSQL 16 to reduce connection overhead under load.
* **Object Storage & Backups:** **DigitalOcean Spaces** (S3-compatible) for decoupled user media storage and automated scheduled PostgreSQL disaster-recovery backups.
* **CI/CD Pipeline:** **GitHub Actions** workflows automating testing, builds, and production deployments.

---

## Local Installation Guide

### Prerequisites
* Node.js 18+
* Python 3.10+
* Git

### 1. Clone the Repository
```bash
git clone [https://github.com/Sadman-Sakib-Sarkar/ks-foundation-production.git](https://github.com/Sadman-Sakib-Sarkar/ks-foundation-production.git)
cd ks-foundation-production
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Backend runs at `http://localhost:8000`.

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at `http://localhost:5173`.

### 4. Environment Variables
Rename `.env.example` to `.env` in both `backend/` and `frontend/`, then populate your database credentials, JWT secrets, and API keys.

---

## Developer & Maintainer

**Md. Sadman Sakib Sarkar** — Associate Machine Learning Engineer & Full-Stack Developer  
GitHub: [@Sadman-Sakib-Sarkar](https://github.com/Sadman-Sakib-Sarkar) | Email: `contact@sadman.uk`

© 2025–2026 Kasimuddin Sarkar Foundation. All rights reserved.
