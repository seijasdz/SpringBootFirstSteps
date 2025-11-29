# SpringBootFirstSteps Demo

A Spring Boot REST API application that manages Software Engineer records using PostgreSQL database.

## Overview

This is a beginner-friendly Spring Boot project demonstrating core concepts:
- **REST API** endpoints for CRUD operations
- **Entity modeling** with JPA/Hibernate
- **Data persistence** with PostgreSQL
- **Spring Web** and **Spring Data JPA** integration

## Project Structure

```
src/main/java/com/example/
├── DemoApplication.java              # Spring Boot entry point
├── SoftwareEngineer.java            # JPA Entity (model)
├── SoftwareEngineerRepository.java  # Data access layer (Spring Data JPA)
├── SoftwareEngineerService.java     # Business logic layer
└── SoftwareEngineerController.java  # REST API endpoints
```

## Features

### Data Model
The `SoftwareEngineer` entity has three fields:
- **id** — Unique identifier (auto-generated)
- **name** — Engineer's full name
- **techStack** — Technology stack (skills/technologies)

### API Endpoints

All endpoints are prefixed with `/api/v1/software-engineers`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Retrieve all software engineers |
| `GET` | `/{id}` | Retrieve engineer by ID |
| `POST` | `/` | Create a new engineer |

### Request/Response Examples

**GET all engineers:**
```bash
curl http://localhost:8080/api/v1/software-engineers
```

**GET engineer by ID:**
```bash
curl http://localhost:8080/api/v1/software-engineers/1
```

**POST new engineer:**
```bash
curl -X POST http://localhost:8080/api/v1/software-engineers \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","techStack":"Java, Spring Boot, PostgreSQL"}'
```

## Technology Stack

- **Java** 21
- **Spring Boot** 3.5.8
  - spring-boot-starter-web
  - spring-boot-starter-data-jpa
- **PostgreSQL** (database)
- **Maven** (build tool)

## Prerequisites

- **Java 21** (or later)
- **Maven** 3.6+
- **PostgreSQL** running on `192.168.0.9:5432`

## Configuration

Update database credentials in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://192.168.0.9:5432/jose
spring.datasource.username=jose
spring.datasource.password=password123
```

**Note:** The default DDL mode is `create-drop`, which recreates the schema on every startup.

## Building & Running

### Using Maven

```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run
```

### Using Maven Wrapper (Windows)

```bash
mvnw clean package
mvnw spring-boot:run
```

The application starts on **http://localhost:8080** by default.

## Testing

Run unit tests with:

```bash
mvn test
```

## Notes

- **DDL Mode:** `create-drop` means tables are created on startup and dropped on shutdown. For production, use `validate` or `update`.
- **SQL Logging:** JPA SQL queries are logged to the console (`spring.jpa.show-sql=true`).
- **Repository Pattern:** `SoftwareEngineerRepository` extends `JpaRepository` for database operations.

## Author

Jose

## Repository

[SpringBootFirstSteps](https://github.com/seijasdz/SpringBootFirstSteps)
