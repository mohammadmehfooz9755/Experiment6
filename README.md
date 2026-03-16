# Experiment 6 — JWT Authentication with Spring Boot

## Overview
This project implements JWT (JSON Web Token) authentication in a Spring Boot backend application.

## Tech Stack
- Java 25 / Spring Boot 3.5.11
- Spring Security
- Spring Data JPA
- H2 In-Memory Database
- JJWT 0.12.6

## Project Structure
src/
├── controller/    → AuthController.java (login, register, protected route)
├── filter/        → JwtAuthFilter.java (intercepts and validates JWT)
├── config/        → SecurityConfig.java (security rules and beans)
├── service/       → JwtService.java, UserDetailsServiceImpl.java
├── model/         → User.java (user entity)
├── repository/    → UserRepository.java (database access)
└── resources/     → application.properties

## How JWT Authentication Works
1. User registers with username and password
2. User logs in → server validates credentials → returns a JWT token
3. Client sends the token in the Authorization header for protected routes
4. Server validates the token → grants or denies access

## API Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/auth/register | Register new user | No |
| POST | /api/auth/login | Login and get JWT token | No |
| GET | /api/auth/protected | Access protected route | Yes (Bearer token) |

## Postman Screenshots
All screenshots are in the `/screenshots` folder.

1. **Register** - POST request creating a new user
2. **Login** - POST request returning a JWT token
3. **Protected Access** - GET request with valid token returns 200 OK
4. **Forbidden Access** - GET request without token returns 403 Forbidden