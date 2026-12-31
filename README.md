# CourseAdvisor Backend

Backend REST API for **CourseAdvisor** (Assistente de Orientação Formativa), built with Spring Boot, JPA, Flyway, PostgreSQL, and OpenAPI/Swagger.

## Prerequisites

- **Java 21+** (or JDK 25 if matching your local IDE setup)
- **Maven Wrapper** (`./mvnw` or `mvnw.cmd`)
- **Docker Desktop** running (for PostgreSQL via `compose.yaml`)

## Configuration

Current `src/main/resources/application.properties` sets:

- `spring.application.name=CourseAdvisor`
- `spring.jpa.open-in-view=false`[cite: 1]

When running outside Docker Compose auto-configuration (or in tests), provide `spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` via environment variables or a local profile.

## Running Locally

```bash
./mvnw spring-boot:run