# User Registration & Email Confirmation

A Java Spring Boot application implementing a user registration workflow with email confirmation, password encryption, and account activation.

Credits to [Amigos code](https://www.youtube.com/watch?v=QwQuro7ekvc
)

This project explores the fundamentals of building a secure registration system, including user persistence, authentication-related security configurations, token-based email verification, and asynchronous email delivery.

## Features

- User registration through a REST API
- Email address validation
- Password hashing with BCrypt
- Email confirmation using unique tokens
- Token expiration (15 minutes)
- Account activation after email confirmation
- Asynchronous email delivery
- PostgreSQL persistence

## Tech Stack

| Technology | Purpose |
|---|---|
| Java 15 | Programming language |
| Spring Boot 2.4.1 | Application framework |
| Spring Web | REST API |
| Spring Security | Security configuration |
| Spring Data JPA | Data persistence |
| PostgreSQL | Relational database |
| Spring Mail | Email delivery |
| BCrypt | Password hashing |
| Maven | Build and dependency management |
| Lombok | Boilerplate reduction |

## Registration Flow

```mermaid
flowchart TD
    A[Client submits registration] --> B[Validate registration data]
    B --> C{Email already registered?}
    C -->|Yes| D[Reject registration]
    C -->|No| E[Hash password]
    E --> F[Create disabled user]
    F --> G[Generate confirmation token]
    G --> H[Send confirmation email]
    H --> I[User accesses confirmation link]
    I --> J{Token valid and not expired?}
    J -->|No| K[Reject confirmation]
    J -->|Yes| L[Enable user account]
```

## Account Lifecycle

New accounts are created in a disabled state. A confirmation token is generated and sent to the registered email address.

The token is valid for 15 minutes. Once successfully confirmed, the user account is enabled and can proceed with the application's authentication flow.

| State | Description |
|---|---|
| Pending confirmation | Account registered but not enabled |
| Confirmed | Email successfully verified |
| Enabled | Account activated after confirmation |

## API Endpoints

### Register a user

`POST /api/v1/registration`

Creates a user account and initiates the email confirmation process.

**Request body**

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "password": "your-password"
}
```

### Confirm email

`GET /api/v1/registration/confirm?token={token}`

Validates the confirmation token and activates the account if the token is valid and has not expired.

## Architecture

The application follows a layered structure separating HTTP requests, business logic, persistence, and email delivery.

```text
src/main/java/com/example/demo/
├── registration/
│   ├── RegistrationController
│   ├── RegistrationService
│   ├── RegistrationRequest
│   └── RegistrationServiceImpl
├── security/
│   └── WebSecurityConfig
├── user/
│   ├── AppUser
│   ├── AppUserService
│   ├── AppUserRepository
│   └── EmailValidator
└── email/
    └── EmailService
```

<sub>The directory tree above represents the main application components and their responsibilities.</sub>

## Running Locally

### Requirements

- Java 15
- PostgreSQL
- Maven (or the included Maven Wrapper)
- A local SMTP testing server

### 1. Configure the database

Create a PostgreSQL database named `registration`.

```sql
CREATE DATABASE registration;
```

### 2. Configure application properties

Update `src/main/resources/application.yml` with your database credentials and email server configuration.

The project is configured to use a local SMTP server for email testing.

### 3. Start the application

Using the Maven Wrapper:

**Windows**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

The application will start on port `8080`.

## Testing the API

Example registration request:

```bash
curl -X POST http://localhost:8080/api/v1/registration \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "password": "your-password"
  }'
```

After registering, check your local email testing server for the confirmation message and follow the link to activate the account.

## Learning Objectives

This project was developed as a practical study of:

- User registration workflows
- Spring Security configuration
- Password hashing and credential handling
- Token generation, validation, and expiration
- Email verification
- Asynchronous service execution
- Database integration with Spring Data JPA
- Separation of responsibilities within a Spring Boot application

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) for details.


