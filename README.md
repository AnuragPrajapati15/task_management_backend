# Task Management Backend

This is the backend service for the Task Management application, built with [FastAPI](https://fastapi.tiangolo.com/).

## Requirements
- Python 3.8+
- [uvicorn](https://www.uvicorn.org/)

## Features
- User registration and login (JWT Authentication)
- Task management (Create, Read, Update, Delete)
- Built with standard dependencies like `sqlalchemy`, `bcrypt`, `jose`

## Setup Instructions

1. **Activate your virtual environment** (if not already activated):
   ```bash
   # From the root directory:
   source venv/bin/activate
   ```

2. **Install dependencies** (make sure you have your requirements installed):
   ```bash
   pip install fastapi uvicorn sqlalchemy bcrypt "python-jose[cryptography]"
   ```

3. **Run the application**:
   ```bash
   # Run the uvicorn development server
   uvicorn app.main:app --reload
   ```

   The API will be available at: http://127.0.0.1:8000

## API Documentation

FastAPI automatically generates comprehensive API documentation for the endpoints.
Once the server is running, you can access:

- **Swagger UI**: http://127.0.0.1:8000/docs
- **ReDoc**: http://127.0.0.1:8000/redoc
