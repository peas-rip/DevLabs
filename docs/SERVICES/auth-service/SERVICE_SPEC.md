# Auth Service - Service Specification

## 1. Service Overview

### 1.1 Purpose
The Auth Service handles all authentication and authorization concerns for the NotePay Marketplace. It manages user registration, login, token generation, and password reset functionality.

### 1.2 Responsibilities
- User registration with email verification
- User login with credential validation
- JWT access token generation
- Refresh token management
- Password reset flow
- Role-based access control (RBAC)

### 1.3 Business Ownership
- Security Team

---

## 2. Service Boundaries

### 2.1 What It Owns
- User authentication
- Token generation and validation
- Password management
- Role assignment
- Session management

### 2.2 What It Must Never Own
- User profiles (User Service)
- Project data (Project Service)
- Order data (Order Service)
- Payment data (Payment Service)
- Any business logic outside authentication

---

## 3. Data Ownership

### 3.1 Entities Owned
| Entity | Description |
|--------|-------------|
| users | User credentials and account status |
| user_roles | User role assignments |
| refresh_tokens | Refresh token storage |

### 3.2 Relationships Owned
- users → user_roles (1:N)
- users → refresh_tokens (1:N)

### 3.3 Database
- **Name**: auth_db
- **Type**: PostgreSQL
- **Schema**: See DATABASE_SCHEMA.md

---

## 4. Dependencies

### 4.1 Internal Dependencies
| Service | Purpose | Type |
|---------|---------|------|
| User Service | Create user profile on registration | REST API |

### 4.2 External Dependencies
| System | Purpose | Type |
|--------|---------|------|
| Keycloak | OAuth2/OIDC provider | REST API |
| PostgreSQL | Data storage | JDBC |
| Redis | Session/cache storage | Redis client |

---

## 5. Communication

### 5.1 APIs Exposed

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/v1/auth/register | Register new user | No |
| POST | /api/v1/auth/login | User login | No |
| POST | /api/v1/auth/logout | User logout | Yes |
| POST | /api/v1/auth/refresh | Refresh access token | Yes |
| POST | /api/v1/auth/password/reset-request | Request password reset | No |
| POST | /api/v1/auth/password/reset-confirm | Confirm password reset | No |
| GET | /api/v1/auth/validate | Validate JWT token | Yes |

### 5.2 Events Produced
| Event | Payload | Consumers |
|-------|---------|-----------|
| UserRegistered | userId, email, timestamp | User Service, Notification Service, Analytics Service |
| UserLoggedIn | userId, timestamp | Analytics Service |
| PasswordResetRequested | userId, email, timestamp | Notification Service |

### 5.3 Events Consumed
None

---

## 6. Security Requirements

### 6.1 Authentication
- JWT access tokens (1 hour expiry)
- Refresh tokens (7 days expiry)
- Secure password hashing (bcrypt, 12 rounds)
- Email verification on registration

### 6.2 Authorization
- Role-based access control (RBAC)
- Roles: ADMIN, USER
- Token validation on all protected endpoints

### 6.3 Data Protection
- Passwords never stored in plain text
- Tokens hashed in database
- HTTPS required for all endpoints
- Input validation and sanitization

---

## 7. Observability Requirements

### 7.1 Logging
- Log all authentication attempts
- Log token generation and validation
- Log password reset requests
- Structured JSON format

### 7.2 Monitoring
- Authentication success/failure rate
- Token refresh rate
- Password reset rate
- Active sessions

### 7.3 Metrics
- Login attempts per minute
- Registration rate
- Token refresh rate
- Failed authentication rate

---

## 8. Development Guide

### 8.1 Setup
```bash
# Start dependencies
docker-compose up -d postgres redis keycloak

# Build service
mvn clean install

# Run service
mvn spring-boot:run
```

### 8.2 Configuration
- application.yml: Main configuration
- application-dev.yml: Development profile
- application-test.yml: Test profile

### 8.3 Testing
```bash
# Run unit tests
mvn test

# Run integration tests
mvn verify -P integration-test
```

---

## 9. Deployment

### 9.1 Environment Variables
| Variable | Description | Default |
|----------|-------------|---------|
| SPRING_PROFILES_ACTIVE | Active profile | dev |
| DATABASE_URL | PostgreSQL URL | jdbc:postgresql://localhost:5432/auth_db |
| REDIS_URL | Redis URL | redis://localhost:6379 |
| KEYCLOAK_URL | Keycloak URL | http://localhost:8080 |
| JWT_SECRET | JWT signing secret | - |
| JWT_EXPIRATION | Token expiry (seconds) | 3600 |

### 9.2 Health Check
```http
GET /actuator/health
```

### 9.3 Metrics Endpoint
```http
GET /actuator/metrics
```
