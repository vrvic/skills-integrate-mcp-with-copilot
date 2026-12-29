# Mergington High School Activities API

A simple FastAPI application for viewing activities. Teacher credentials are
required to register or unregister students.

## Features

- View all available extracurricular activities
- Teacher-only student registration and removal

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Run the application:

   ```
   ADMIN_USERNAME=teacher ADMIN_PASSWORD='replace-with-a-unique-secret' uvicorn src.app:app --reload
   ```

3. Open your browser and go to:
   - Activities page: http://localhost:8000
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

Set `ADMIN_USERNAME` and `ADMIN_PASSWORD` in the server environment before
starting the app. Do not commit credentials to source control. Use HTTPS when
deploying outside a trusted local development environment.

## API Endpoints

| Method | Endpoint                                                              | Description                                                         |
| ------ | --------------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                         | Get all activities with their details and current participant count |
| POST   | `/admin/login`                                                        | Verify teacher credentials                                          |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`     | Teacher-only student registration                                   |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Teacher-only student removal                                        |

## Data Model

Activity data is stored in memory and resets when the server restarts.
