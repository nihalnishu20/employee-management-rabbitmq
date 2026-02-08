# Employee Management System with RabbitMQ

## Overview
This project is a Spring Boot–based Employee Management System developed as part of a technical assessment.

The application manages:
- Employees
- Departments
- Leave Requests
- Asynchronous notifications using RabbitMQ

The system is fully containerized using Docker and Docker Compose and secured using Spring Security with role-based access.

---

## Architecture

Client (Postman / UI)
        |
Spring Security (Basic Auth)
        |
REST Controllers
        |
Service Layer
        |
JPA Repositories
        |
PostgreSQL Database
        |
RabbitMQ (Event Queue)
        |
Notification Consumer (Email Simulation)

---

## Tech Stack
- Java 11+
- Spring Boot
- Spring Data JPA
- Spring Security
- PostgreSQL
- RabbitMQ
- Docker & Docker Compose
- Maven

---

## Features

### Employee Management
- Create, update, delete, and view employees
- Pagination and sorting
- Filter employees by department

### Department Management
- Create and list departments
- View employees by department

### Leave Management
- Submit leave requests
- Approve or reject leave requests
- View leave history per employee

### Notification System (RabbitMQ)
- Welcome notification on employee creation
- Leave status update notification on approval/rejection
- Asynchronous message processing

---

## Security

Authentication:
- HTTP Basic Authentication

Authorization:
- ADMIN
  - Full access
  - Manage employees, departments, and leave requests
- USER
  - View own information
  - Apply for leave
  - View own leave status

---

## Running the Application (Docker)

### Prerequisites
- Docker
- Docker Compose

### Steps
```bash
docker compose up --build
