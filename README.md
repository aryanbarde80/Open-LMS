# VeoLMS

VeoLMS is a production-grade Learning Management System backend skeleton built with Java 17, Spring Boot 3, Maven, PostgreSQL, Flyway, and enterprise-oriented package boundaries.

This repository currently contains only the initial architecture scaffold. It intentionally does not include business logic, authentication implementation, APIs, database entities, UI, payments, or temporary/demo code.

## Architecture

The project uses a Maven multi-module layout with a root aggregator and a dedicated `backend` Spring Boot module. The backend is organized by shared technical layers and future LMS domains so the codebase can grow without mixing infrastructure, application services, and feature areas.

## Folder Structure

```text
.
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/veolms/
│       │   └── resources/
│       └── test/java/
├── docker/
│   └── Dockerfile
├── docker-compose.yml
├── .github/workflows/
├── .env.example
├── .gitignore
├── pom.xml
└── README.md
```

### Backend Packages

- `config`: application and framework configuration classes.
- `common`: shared cross-cutting primitives and reusable application types.
- `constants`: centralized constants that are safe to share across packages.
- `controller`: future REST controllers.
- `service`: service contracts for application use cases.
- `service/impl`: service implementations.
- `repository`: future persistence repositories.
- `entity`: future JPA entities.
- `dto`: future request and response data transfer objects.
- `mapper`: MapStruct mapper interfaces.
- `security`: security-related configuration and components.
- `exception`: exception types and future global error handling.
- `validation`: custom validation annotations and validators.
- `util`: small stateless utility classes.
- `filter`: servlet filters.
- `interceptor`: Spring MVC or application interceptors.
- `event`: application event payloads.
- `listener`: application event listeners.
- `scheduler`: scheduled jobs.
- `audit`: audit-related infrastructure.
- `storage`: file/object storage integrations.
- `payment`: future payment integration boundary.
- `video`: future video processing and delivery boundary.
- `course`: course-domain package.
- `student`: student-domain package.
- `admin`: administration-domain package.
- `enrollment`: enrollment-domain package.
- `progress`: learning progress-domain package.
- `analytics`: reporting and analytics boundary.
- `notification`: notification boundary.
- `auth`: future authentication domain boundary.

### Resource Folders

- `db/migration`: Flyway migration scripts.
- `static`: static resources served by Spring when needed.
- `templates`: server-side templates if ever required.
- `application.yml`: shared application configuration.
- `application-dev.yml`: development profile overrides.
- `application-prod.yml`: production profile overrides.
- `logback-spring.xml`: profile-aware logging configuration.

## Tech Stack

- Java 17
- Spring Boot 3.x
- Maven
- PostgreSQL
- Spring Data JPA
- Spring Security dependency
- Bean Validation
- Lombok
- MapStruct
- Flyway
- OpenAPI / Swagger
- Docker and Docker Compose
- GitHub Actions

## Prerequisites

- Java 17
- Maven 3.9+
- Docker Desktop or compatible Docker runtime
- Git

## Run Instructions

Build the project:

```bash
mvn clean install
```

Run the backend with Docker Compose:

```bash
docker compose up --build
```

Swagger UI will be available at:

```text
http://localhost:8080/swagger-ui.html
```

## Future Milestones

1. Define database schema and Flyway migrations.
2. Add domain entities and repositories.
3. Implement authentication and authorization.
4. Add course, enrollment, student progress, and admin APIs.
5. Add validation, exception handling, and audit events.
6. Integrate storage, video, notification, analytics, and payment boundaries.
7. Expand automated tests and deployment workflows.
