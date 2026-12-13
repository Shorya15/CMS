# Crime Management System (CMS)

A Spring Boot REST API for recording and tracking crime incidents, built during the Hexaware Java Full Stack training program (2024).

## Features

- Manage **users**, **officers**, **station heads** and **incidents** through REST endpoints
- Layered design: controller, service, repository, DTO and entity packages
- Global exception handling with clear error responses (resource not found, already exists)
- Persistence with Spring Data JPA and MySQL
- Unit tests for the service layer with JUnit

## Tech stack

Java, Spring Boot, Spring Data JPA, Hibernate, MySQL, Maven, JUnit

## Run locally

1. Create a MySQL database named `cms`.
2. Set your database username and password in `src/main/resources/application.properties`.
3. Start the app:

```bash
./mvnw spring-boot:run
```

The API runs on `http://localhost:8082`.
