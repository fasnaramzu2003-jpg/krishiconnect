  
# KrishiConnect AI

A full-stack web platform for Kerala's farmers. It brings farmers, buyers and agricultural experts together in one place. Built as a self-learning project.

**Live demo:** https://krishiconnect-fawn.vercel.app

> Market prices are **demo data**. AI answers are guidance only. Please confirm with your local Krishi Bhavan or KAU.

## Features

- Farm and crop records
- Marketplace with listings and photos
- Group selling (farmers pool produce for one buyer)
- AI farming assistant (English and Malayalam)
- Crop health check from a leaf photo
- Market price trends (demo data)
- Community Q&A with expert answers
- Notifications and an admin panel

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React, Vite, React Router |
| Backend | Python, Django, Django REST Framework |
| Database | PostgreSQL |
| AI | Groq API (text and vision models) |
| Image storage | Cloudinary |
| Hosting | Vercel (frontend), Render (backend) |

## Project structure

    krishiconnect/
      backend/ Django API
      frontend/ React app

## Run locally

Backend:

    cd backend
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py runserver

Frontend:

    cd frontend
    npm install
    npm run dev

## Environment variables

Create `backend/.env` (never commit it). Variable names only:

    DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT
    GROQ_API_KEY, GROQ_MODEL, GROQ_VISION_MODEL
    CLOUDINARY_URL

For production, set `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, `DATABASE_URL`, `CORS_EXTRA_ORIGINS` and `CSRF_EXTRA_ORIGINS` on Render, and `VITE_API_URL` on Vercel.
## Design notes

- Mobile-friendly layout and keyboard-friendly navigation
- Accessible forms (labels, error messages, text alternatives)
- AI prompts forbid invented prices and medicine doses

## Limitations

- Market prices are sample data, not real mandi prices
- Free hosting sleeps after inactivity, so the first load can take about 50 seconds
- No private expert consultations yet

## Author

Fasna Fathima
