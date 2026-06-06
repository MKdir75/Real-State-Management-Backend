# Real State Management Backend 🏠

## Overview
This is a Django REST Framework backend project for managing real estate properties, agents, and bookings.  
It includes JWT authentication for secure user signup and login.

---

## Features
- Property CRUD API
- Agent CRUD API
- JWT Authentication (Signup, Login, Refresh)
- Django Admin Panel
- CORS support for frontend integration

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/MKdir75/Real-State-Management-Backend.git
   cd real_state_management_backend

2. Create and activate virtual environment:
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

3. Install dependencies:
pip install -r requirements.txt

4. Run migrations:
python manage.py migrate

5. Create superuser:
python manage.py createsuperuser

6. Start development server:
python manage.py runserver


API Endpoints:
Signup → POST /api/auth/signup/
Login → POST /api/auth/login/
Refresh Token → POST /api/auth/refresh/
Properties → /api/properties/
Agents → /api/agents/

Deployment:
gunicorn real_state_management_backend.wsgi:application
