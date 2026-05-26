# Task Manager REST API

A RESTful backend application built with Spring Boot for managing tasks with user authentication.

## Tech Stack

- Java 17
- Spring Boot 3.2
- Spring Security + JWT
- Spring Data JPA
- MySQL
- Gradle
- Lombok

## Features

- User Registration & Login with JWT Authentication
- Create, Read, Update, Delete Tasks
- DTO-based request/response handling
- Layered Architecture (Controller → Service → Repository)
- Custom Exception Handling
- Role-based access control

## Project Structure
src/main/java/com/avez/taskmanager/
├── controller/
├── service/
├── repository/
├── entity/
├── dto/
├── security/
└── exception/
## API Endpoints

### Auth
- `POST /api/auth/register` — Register new user
- `POST /api/auth/login` — Login and get JWT token

### Tasks
- `GET /api/tasks` — Get all tasks
- `POST /api/tasks` — Create a task
- `PUT /api/tasks/{id}` — Update a task
- `DELETE /api/tasks/{id}` — Delete a task

## Setup

1. Clone the repo
2. Configure MySQL in `application.properties`
3. Run the application
