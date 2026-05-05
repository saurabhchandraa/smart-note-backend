# SmartNote Backend

SmartNote Backend is the Spring Boot REST API for SmartNote, a full-stack note taking and vocabulary building application. It provides user registration, JWT-based authentication, vocabulary management, and personal notepad persistence backed by MySQL.

Frontend repository: https://github.com/saurabhchandraa/smart-note-react

Live frontend: https://smart-note-react.netlify.app/

## Project Snapshot

The backend was built as a Java/Spring Boot service powering a React frontend. It exposes REST endpoints for authentication, vocabulary entries, and notepad data, and uses Spring Security, JWT, JPA, and MySQL for persistence and access control.

## Features

- User signup and signin
- BCrypt password hashing
- JWT token generation and validation
- Role model for user/admin authorization
- Vocabulary create, fetch, and delete APIs
- Personal notepad fetch and update APIs
- DTO and mapper layer between API and persistence models
- MySQL persistence through Spring Data JPA
- CORS configured for local React and deployed Netlify frontend

## Tech Stack

- Java 11
- Spring Boot 2.6.3
- Spring Web
- Spring Security
- Spring Data JPA
- MySQL
- JWT (`jjwt`)
- Lombok
- ModelMapper
- Maven

## Architecture

```text
React frontend
      |
      | HTTPS / JSON
      v
Spring Boot REST API
      |
      | Spring Security + JWT
      v
Service layer
      |
      v
Spring Data JPA repositories
      |
      v
MySQL database
```

## Repository Structure

```text
src/main/java/com/smartnote/smartnotebackend
|-- controller              # Vocabulary and notepad REST controllers
|-- dto                     # API request/response data transfer objects
|-- entity                  # JPA entities for app data
|-- mapper                  # DTO/entity mapping
|-- repository              # Spring Data repositories
|-- service                 # Business logic layer
`-- usermanagement          # Auth, JWT, roles, users, and security config
```

## API Overview

### Authentication

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/signup` | Register a new user |
| `POST` | `/api/auth/signin` | Authenticate and return JWT user info |
| `POST` | `/api/auth/signout` | Sign out response flow |

### Vocabulary

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/vocabulary/{userId}` | Fetch vocabulary entries for a user |
| `POST` | `/api/vocabulary` | Create a vocabulary entry |
| `DELETE` | `/api/vocabulary/{id}` | Delete a vocabulary entry |

### Notepad

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/notepad/{userId}` | Fetch a user's saved note |
| `PUT` | `/api/notepad` | Update a user's saved note |

## Getting Started

### Prerequisites

- Java 11
- Maven or included Maven wrapper
- MySQL 8 compatible database

### Configure Database

Update `src/main/resources/application.properties` with local credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smartnote
spring.datasource.username=<your_mysql_username>
spring.datasource.password=<your_mysql_password>
spring.jpa.hibernate.ddl-auto=update
```

For local development, create the database before running the app:

```sql
CREATE DATABASE smartnote;
```

### Run Locally

Using the Maven wrapper:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

By default, the app is configured to run on:

```text
http://localhost:5000
```

### Run Tests

```bash
./mvnw test
```

## Frontend Integration

The API is consumed by the SmartNote React frontend:

https://github.com/saurabhchandraa/smart-note-react

The backend CORS configuration allows:

- `http://localhost:3000/`
- `https://smart-note-react.netlify.app/`

## What This Project Demonstrates

- Designing REST APIs with Spring Boot
- Adding authentication and authorization with Spring Security
- Generating and validating JWTs
- Modeling user, role, vocabulary, and notepad data with JPA
- Separating controller, service, repository, DTO, and mapper responsibilities
- Connecting a Java backend to a React frontend
- Deploying a backend service with managed MySQL infrastructure

## Modernization Ideas

This project was originally built as a learning/full-stack portfolio project. If revisiting it today, the next improvements would be:

- Move database credentials and JWT configuration fully into environment variables or secret storage
- Upgrade Spring Boot and Spring Security to current versions
- Replace `WebSecurityConfigurerAdapter`, which is deprecated in newer Spring Security versions
- Tighten security rules so public and authenticated endpoints are separated more clearly
- Add OpenAPI/Swagger documentation
- Add controller and service-layer tests
- Add Docker Compose for local MySQL + API startup
- Add CI for Maven test/build checks

## Related Repositories

- Frontend: https://github.com/saurabhchandraa/smart-note-react
- Asset repository: https://github.com/saurabhchandraa/assets

---

Documentation footnote: this README was created by Codex.
