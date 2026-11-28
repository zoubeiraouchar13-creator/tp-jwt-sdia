# tp-jwt-sdia — Stateless JWT Authentication with Spring Boot

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-Stateless-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-jjwt%200.13.0-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![H2](https://img.shields.io/badge/H2-In--Memory%20DB-1021FF?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Lombok](https://img.shields.io/badge/Lombok-enabled-BC4521?style=for-the-badge)
![BCrypt](https://img.shields.io/badge/Passwords-BCrypt-4B32C3?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Tested with Postman](https://img.shields.io/badge/Tested%20with-Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![License](https://img.shields.io/badge/License-Educational-blue?style=for-the-badge)

A small REST API secured with **JSON Web Tokens (JWT)** and **Spring Security**, built as a lab for the *Distributed Systems Security* course.

Users can register (passwords are hashed with **BCrypt**) and log in to receive a signed **HS256** JWT. That token then grants access to the protected `/api/**` endpoints. The server keeps no HTTP session: every request carries its own proof of identity in the `Authorization: Bearer <token>` header.

## Tech stack

| Component | Version / tool |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.2.0 (Web MVC) |
| Security | Spring Security (stateless, BCrypt) |
| JWT library | jjwt 0.13.0 (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) |
| Persistence | Spring Data JPA / Hibernate |
| Database | H2 in-memory + H2 web console |
| Boilerplate | Lombok |
| Build | Maven (wrapper included) |

## Project structure

```
src/main/java/net/aouchar/tpjwtsdia
├── TpJwtSdiaApplication.java        # Application entry point
├── config
│   └── SecurityConfig.java          # Security filter chain, BCrypt encoder, AuthenticationManager
├── controller
│   ├── AuthController.java          # POST /auth/register, POST /auth/login (public)
│   └── UserController.java          # GET /api/hello, GET /api/profile (protected)
├── dto
│   ├── RegisterRequest.java         # { email, password }
│   ├── LoginRequest.java            # { email, password }
│   └── AuthResponse.java            # { token }
├── entity
│   └── AppUser.java                 # JPA entity mapped to the "users" table
├── repository
│   └── UserRepository.java          # findByEmail, existsByEmail
├── security
│   ├── JwtService.java              # Generates, parses and validates tokens
│   └── JwtFilter.java               # Reads the Bearer token and authenticates the request
└── service
    └── CustomUserDetailsService.java # Loads users from the database for Spring Security
src/main/resources
└── application.properties
```

## How it works

1. **Register**: `POST /auth/register` checks that the email is not already used, hashes the password with BCrypt, assigns the `USER` role and saves the user.
2. **Login**: `POST /auth/login` authenticates the credentials through the `AuthenticationManager`, then returns a JWT signed with HMAC-SHA256. The token contains `sub` (email), `iat` and `exp`, and is valid for 1 hour by default.
3. **Access protected routes**: `JwtFilter` runs once per request. If the `Authorization` header starts with `Bearer `, it verifies the signature and expiration and puts the user in the `SecurityContext`. Requests to `/api/**` without a valid token are rejected.

## Configuration

`src/main/resources/application.properties`:

```properties
spring.application.name=tp-jwt-sdia

# H2 in-memory database
spring.datasource.url=jdbc:h2:mem:securitydb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sdia
spring.datasource.password=sdia

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# JWT
jwt.secret=${JWT_SECRET}
jwt.expiration=3600000
```

### JWT secret

`jwt.secret` must be a **Base64-encoded key of at least 256 bits** (32 bytes). Otherwise jjwt refuses to sign HS256 tokens. Generate one with:

```bash
openssl rand -base64 32
```

Then provide it through an environment variable instead of committing it:

```bash
# Linux / macOS
export JWT_SECRET="<your-generated-key>"

# Windows (PowerShell)
$env:JWT_SECRET="<your-generated-key>"
```

> ⚠️ Never commit a real secret to the repository. Anyone who knows the key can forge valid tokens.

## Running the project

Prerequisites: **JDK 21**. Maven is not required because the wrapper is included.

```bash
git clone <repository-url>
cd tp-jwt-sdia

# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8080`.

> The database is in memory, so all users are lost when the application restarts. Register again after each restart.

## API endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Create an account. Returns `200 Utilisateur créé`, or `400 Email déjà utilisé` if the email exists |
| POST | `/auth/login` | Public | Returns `{ "token": "<jwt>" }` |
| GET | `/api/hello` | Bearer token | Returns a welcome message |
| GET | `/api/profile` | Bearer token | Returns the email of the authenticated user (read from the token) |
| GET | `/h2-console` | Public | H2 database web console |

## Usage examples (curl)

**Register**

```bash
curl -i -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "MyStrongPassword"}'
```

**Log in and get a token**

```bash
curl -s -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "MyStrongPassword"}'
# {"token":"eyJhbGciOiJIUzI1NiJ9...."}
```

**Call a protected endpoint**

```bash
TOKEN="<paste-the-token-here>"

curl -i http://localhost:8080/api/hello -H "Authorization: Bearer $TOKEN"
# 200 Bienvenue dans l'API sécurisée

curl -i http://localhost:8080/api/profile -H "Authorization: Bearer $TOKEN"
# 200 Utilisateur connecté : user@example.com
```

**Without a token, or with a modified or expired token**

```bash
curl -i http://localhost:8080/api/hello
# 403 Forbidden
```

> On Windows, use Git Bash or WSL for these commands, or send the same requests with Postman.

## H2 console

Open `http://localhost:8080/h2-console` and use:

| Field | Value |
|---|---|
| JDBC URL | `jdbc:h2:mem:securitydb` |
| User Name | `sdia` |
| Password | `sdia` |

Run `SELECT * FROM USERS;` to check that passwords are stored as BCrypt hashes (`$2a$10$...`), never in plain text.

You can also paste a token into [jwt.io](https://jwt.io) to see its header (`"alg": "HS256"`) and payload (`sub`, `iat`, `exp`). The payload is only encoded, not encrypted, so never put sensitive data in it.

## Possible improvements

- Return an explicit `401 Unauthorized` with a custom `AuthenticationEntryPoint` and log JWT errors instead of ignoring them.
- Validate input with `@Valid`, `@Email` and `@NotBlank` / `@Size`.
- Add refresh tokens and short-lived access tokens.
- Use role-based authorization (`hasRole`, `@PreAuthorize`).
- Add integration tests with `MockMvc` and `spring-security-test`.
- Disable the H2 console and enforce HTTPS in production.

## License

Educational project. Built as a university lab assignment.
