# EduCore Learning Management System — AI Context

> **Read this document before starting every task.** All code, tests, and PRs must follow the architecture, design patterns, and coding rules defined here.

## 1. Project Summary

**EduCore Learning Management System (LMS)** is a role-based backend REST API for managing courses, enrollments, learning materials, assignments, submissions, quizzes, notices, discussion forums, notifications, and student progress tracking.

- **Group ID:** `com.educore`
- **Artifact ID:** `lms`
- **Base Package:** `com.educore.lms`

## 2. Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 3.5.x (Web, Data JPA, Security, Validation, Actuator)
- **Build Tool:** Maven (with Maven Wrapper `./mvnw`)
- **Database:** PostgreSQL (production/development), H2 in-memory with `MODE=PostgreSQL` (tests)
- **Authentication:** Stateless JWT via JJWT (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`)
- **API Documentation:** OpenAPI 3 / Swagger UI (`springdoc-openapi-starter-webmvc-ui`)
- **Utilities:** Lombok
- **Testing:** JUnit 5, Mockito, Spring Boot Test (`MockMvc`), Spring Security Test
  - Unit tests (`**/*Test.java`) run via `maven-surefire-plugin`
  - Integration tests (`**/*IT.java`) run via `maven-failsafe-plugin`

## 3. User Roles

| Role | Description |
| --- | --- |
| `ADMIN` | Manages users, roles, system configuration, notices, and administrative oversight. |
| `TEACHER` | Creates and manages courses, materials, assignments, quizzes, grades, and course notices. |
| `STUDENT` | Enrolls in courses, accesses materials, submits assignments, takes quizzes, participates in forums, and tracks progress. |

## 4. Package-by-Feature Layout

All code lives under `com.educore.lms`:

```text
com.educore.lms
├── common
│   ├── dto          # Shared API responses, pagination wrappers
│   ├── exception    # Shared domain exceptions & GlobalExceptionHandler
│   └── util         # Shared helpers & GradeScale enum
├── config           # Application & bean configuration
├── security         # SecurityConfig (lead only), JWT filter & token provider
├── auth             # Registration, login, token refresh
├── user             # User accounts & profiles
├── admin            # Administrative endpoints & operations
├── dashboard        # Role-specific dashboards & DashboardFactory
├── course           # Course CRUD & catalog
├── material         # Course materials, MaterialAccessProxy & FileTypeFlyweightFactory
├── enrollment       # Student enrollments & course rosters
├── assignment       # Course assignments & deadlines
├── submission       # Student submissions & grading
├── quiz             # Quizzes, questions, attempts & QuestionGraderFactory
├── notice           # System & course announcements
├── forum            # Discussion threads & replies
├── notification     # Notification domain & delivery channels (Bridge)
├── progress         # Student learning progress & analytics
└── storage          # File storage abstraction & adapters
```

## 5. Design Patterns

Six core design patterns are intentionally used across the codebase. Every class participating in a pattern must declare it in its top-level Javadoc.

| Pattern | Location | Classes / Components | Purpose |
| --- | --- | --- | --- |
| **Singleton** | `common.util` & Spring services | `GradeScale` enum + Spring singleton `@Service` beans | Single shared grading scale definition and stateless service instances. |
| **Factory** | `dashboard`, `quiz` | `DashboardFactory`, `QuestionGraderFactory` | Creates role-specific dashboard builders and question-type graders without coupling callers to concrete classes. |
| **Adapter** | `storage` | `StorageService` with `LocalFileStorageAdapter` and `CloudinaryStorageAdapter` | Adapts local filesystem and Cloudinary APIs behind a unified `StorageService` interface. |
| **Bridge** | `notification` | `Notification` x `NotificationChannel` | Decouples notification types from delivery channels (e.g., in-app, email) so both vary independently. |
| **Proxy** | `material` | `MaterialAccessProxy` | Enforces enrollment/role access checks before delegating material retrieval/download. |
| **Flyweight** | `material` | `FileTypeFlyweightFactory` | Shares immutable file-type metadata (MIME types, icons, size limits) across material instances. |

## 6. Mandatory Coding Rules

1. **DTOs Only in Controllers:** Controllers never return JPA entities—only DTOs (Java `record`s) mapped via a dedicated `XxxMapper` class.
2. **Constructor Injection Only:** Use `@RequiredArgsConstructor` (or explicit constructor injection); never use field `@Autowired`.
3. **REST Conventions:** Use plural nouns under `/api` (e.g., `/api/courses`), correct HTTP verbs, and return `ResponseEntity` with accurate status codes: `200`, `201` (with `Location` header), `204`, `400`, `401`, `403`, `404`, `409`.
4. **Shared Exceptions Only:** Throw only the shared exceptions in `common.exception` (`ResourceNotFoundException`, `BadRequestException`, `ConflictException`, `ForbiddenOperationException`). Never catch-and-print (`e.printStackTrace()` or `System.out.println`).
5. **Endpoint Security:** Protect endpoints with `@PreAuthorize` on controller methods. Never edit `SecurityConfig` (lead only).
6. **Design Pattern Javadoc:** Every design-pattern class must start with the Javadoc comment:
   ```java
   /** Design Pattern: <Name> - <one-line reason> */
   ```
7. **Testing Standards:**
   - **Service unit tests:** JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`), class names end in `Test`, test methods named `methodName_condition_expectedResult`.
   - **Controller integration tests:** Class names end in `IT`, annotated with `@SpringBootTest`, `@AutoConfigureMockMvc`, and `@ActiveProfiles("test")`, authenticated via `@WithMockUser` or a real JWT.
8. **No Hardcoded Secrets:** Never hardcode credentials, URLs, API keys, or secrets anywhere in code or config. Read from environment variables.
9. **Lead-Only Files:** Do not modify `pom.xml`, `application.yml`, `Dockerfile`, `docker-compose.yml`, or `.github/` (lead only). List any needed changes in the PR description instead.
10. **Git Workflow:** Create one branch per task from `develop` (e.g., `feature/<task>` or `fix/<task>`). Never push directly to `main` or `develop`.
