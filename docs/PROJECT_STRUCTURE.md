# NotePay Marketplace - Project Structure

## 1. Repository Structure

```
notepay-marketplace/
├── docs/                              # Architecture documentation
│   ├── PRD.md                         # Product Requirements Document
│   ├── TECHNOLOGY_DECISIONS.md        # Technology choices and tradeoffs
│   ├── SYSTEM_ARCHITECTURE.md         # System design and architecture
│   ├── DATABASE_SCHEMA.md             # Database schemas and ERD
│   ├── API_CONTRACTS.md               # API specifications
│   ├── PROJECT_STRUCTURE.md           # This document
│   ├── FEATURE_SERVICE_MAPPING.md     # Feature to service mapping
│   ├── ROADMAP.md                     # Development roadmap
│   ├── IMPLEMENTATION_ORDER.md        # Service build order
│   ├── DEPLOYMENT_ARCHITECTURE.md     # Deployment design
│   ├── AI_IMPLEMENTATION_GUIDE.md     # AI agent handoff guide
│   ├── SERVICES/                      # Service documentation
│   │   ├── auth-service/
│   │   ├── user-service/
│   │   ├── project-service/
│   │   ├── order-service/
│   │   ├── payment-service/
│   │   ├── analytics-service/
│   │   ├── catalog-service/
│   │   ├── search-service/
│   │   ├── notification-service/
│   │   └── webhook-service/
│   └── FEATURES/                      # Feature specifications
│       ├── FEATURE_AUTHENTICATION.md
│       ├── FEATURE_PROJECT_MANAGEMENT.md
│       ├── FEATURE_MARKETPLACE_DISCOVERY.md
│       ├── FEATURE_ORDER_MANAGEMENT.md
│       ├── FEATURE_PAYMENT_PROCESSING.md
│       ├── FEATURE_DELIVERABLE_ACCESS.md
│       ├── FEATURE_ANALYTICS_DASHBOARD.md
│       ├── FEATURE_SEARCH.md
│       └── FEATURE_USER_MANAGEMENT.md
│
├── gateway/                           # API Gateway Service
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/notepay/gateway/
│   │       │       ├── GatewayApplication.java
│   │       │       ├── config/
│   │       │       │   ├── RouteConfig.java
│   │       │       │   ├── CorsConfig.java
│   │       │       │   └── SecurityConfig.java
│   │       │       └── filter/
│   │       │           ├── AuthenticationFilter.java
│   │       │           ├── RateLimitFilter.java
│   │       │           └── RequestLoggingFilter.java
│   │       └── resources/
│   │           ├── application.yml
│   │           └── bootstrap.yml
│   └── pom.xml
│
├── services/
│   ├── auth-service/                  # Authentication & Authorization
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/auth/
│   │   │       │       ├── AuthServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── user-service/                  # User Profile Management
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/user/
│   │   │       │       ├── UserServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── project-service/               # Project Management
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/project/
│   │   │       │       ├── ProjectServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       ├── event/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── order-service/                 # Order Management
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/order/
│   │   │       │       ├── OrderServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       ├── event/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── payment-service/               # Payment Processing
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/payment/
│   │   │       │       ├── PaymentServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       ├── event/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── analytics-service/             # Analytics & Reporting
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/analytics/
│   │   │       │       ├── AnalyticsServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── catalog-service/               # Categories & Tags
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/catalog/
│   │   │       │       ├── CatalogServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── search-service/                # Search Functionality
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/search/
│   │   │       │       ├── SearchServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   ├── notification-service/          # Notifications
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/notepay/notification/
│   │   │       │       ├── NotificationServiceApplication.java
│   │   │       │       ├── config/
│   │   │       │       ├── controller/
│   │   │       │       ├── dto/
│   │   │       │       ├── entity/
│   │   │       │       ├── repository/
│   │   │       │       ├── service/
│   │   │       │       └── exception/
│   │   │       └── resources/
│   │   │           ├── application.yml
│   │   │           └── db/migration/
│   │   └── pom.xml
│   │
│   └── webhook-service/               # External Webhooks
│       ├── src/
│       │   └── main/
│       │       ├── java/
│       │       │   └── com/notepay/webhook/
│       │       │       ├── WebhookServiceApplication.java
│       │       │       ├── config/
│       │       │       ├── controller/
│       │       │       ├── dto/
│       │       │       ├── entity/
│       │       │       ├── repository/
│       │       │       ├── service/
│       │       │       └── exception/
│       │       └── resources/
│       │           ├── application.yml
│       │           └── db/migration/
│       └── pom.xml
│
├── shared/                            # Shared Libraries
│   ├── common/                        # Common utilities
│   │   └── src/main/java/com/notepay/common/
│   │       ├── dto/
│   │       ├── exception/
│   │       ├── util/
│   │       └── config/
│   ├── security/                      # Security utilities
│   │   └── src/main/java/com/notepay/security/
│   │       ├── config/
│   │       ├── filter/
│   │       └── util/
│   └── events/                        # Event definitions
│       └── src/main/java/com/notepay/events/
│           ├── order/
│           ├── payment/
│           ├── project/
│           └── user/
│
├── infrastructure/                    # Infrastructure as Code
│   ├── terraform/                     # Terraform configurations
│   │   ├── modules/
│   │   │   ├── vpc/
│   │   │   ├── ecs/
│   │   │   ├── rds/
│   │   │   ├── elasticache/
│   │   │   └── s3/
│   │   ├── environments/
│   │   │   ├── dev/
│   │   │   ├── staging/
│   │   │   └── production/
│   │   └── main.tf
│   ├── docker/                        # Docker configurations
│   │   ├── Dockerfile.gateway
│   │   ├── Dockerfile.auth
│   │   ├── Dockerfile.user
│   │   ├── Dockerfile.project
│   │   ├── Dockerfile.order
│   │   ├── Dockerfile.payment
│   │   ├── Dockerfile.analytics
│   │   ├── Dockerfile.catalog
│   │   ├── Dockerfile.search
│   │   ├── Dockerfile.notification
│   │   └── Dockerfile.webhook
│   └── kubernetes/                    # Kubernetes manifests
│       ├── base/
│       └── overlays/
│
├── scripts/                           # Utility scripts
│   ├── database/
│   │   ├── init-db.sh
│   │   └── seed-data.sh
│   ├── deployment/
│   │   ├── deploy.sh
│   │   └── rollback.sh
│   └── development/
│       ├── start-local.sh
│       └── stop-local.sh
│
├── .github/                           # GitHub workflows
│   └── workflows/
│       ├── ci.yml
│       ├── cd-staging.yml
│       └── cd-production.yml
│
├── .gitignore
├── README.md
├── pom.xml                            # Parent POM
└── docker-compose.yml                 # Local development
```

---

## 2. Directory Responsibilities

### 2.1 Root Level

| Directory | Purpose | Ownership |
|-----------|---------|-----------|
| `docs/` | Architecture documentation | Architect |
| `gateway/` | API Gateway service | Platform Team |
| `services/` | Microservices | Service Teams |
| `shared/` | Common libraries | Platform Team |
| `infrastructure/` | IaC and deployment | DevOps Team |
| `scripts/` | Utility scripts | DevOps Team |
| `.github/` | CI/CD workflows | DevOps Team |

### 2.2 Services Directory

| Service | Purpose | Ownership |
|---------|---------|-----------|
| `auth-service/` | Authentication & authorization | Security Team |
| `user-service/` | User profile management | User Team |
| `project-service/` | Project CRUD & publishing | Content Team |
| `order-service/` | Order lifecycle management | Commerce Team |
| `payment-service/` | Razorpay integration | Commerce Team |
| `analytics-service/` | Reporting & dashboards | Analytics Team |
| `catalog-service/` | Categories & tags | Content Team |
| `search-service/` | Search functionality | Platform Team |
| `notification-service/` | Notifications | Platform Team |
| `webhook-service/` | External webhooks | Platform Team |

### 2.3 Shared Libraries

| Library | Purpose | Usage |
|---------|---------|-------|
| `common/` | DTOs, exceptions, utilities | All services |
| `security/` | JWT, RBAC, filters | All services |
| `events/` | Event definitions | Event producers/consumers |

---

## 3. Service Internal Structure

### 3.1 Standard Package Structure
```
com.notepay.{service}/
├── {Service}Application.java          # Main application class
├── config/                            # Configuration classes
│   ├── DatabaseConfig.java
│   ├── CacheConfig.java
│   ├── RabbitMQConfig.java
│   └── SecurityConfig.java
├── controller/                        # REST controllers
│   ├── {Entity}Controller.java
│   └── dto/                           # Request/Response DTOs
├── entity/                            # JPA entities
│   └── {Entity}.java
├── repository/                        # Data access layer
│   └── {Entity}Repository.java
├── service/                           # Business logic
│   ├── {Entity}Service.java
│   └── impl/
│       └── {Entity}ServiceImpl.java
├── event/                             # Event producers/consumers
│   ├── producer/
│   │   └── {Event}Producer.java
│   └── consumer/
│       └── {Event}Consumer.java
├── exception/                         # Custom exceptions
│   ├── {Entity}NotFoundException.java
│   └── GlobalExceptionHandler.java
└── mapper/                            # Object mappers
    └── {Entity}Mapper.java
```

### 3.2 Standard Resources Structure
```
resources/
├── application.yml                    # Main configuration
├── application-dev.yml                # Development profile
├── application-staging.yml            # Staging profile
├── application-production.yml         # Production profile
├── bootstrap.yml                      # Service discovery config
└── db/
    └── migration/                     # Flyway migrations
        ├── V1__init_schema.sql
        └── V2__add_indexes.sql
```

---

## 4. Configuration Files

### 4.1 Parent POM
- Java version management
- Spring Boot parent
- Dependency management
- Plugin configuration

### 4.2 Service POM
- Service-specific dependencies
- Common library dependencies
- Build plugins

### 4.3 Docker Compose
- Local development services
- Database instances
- Redis instance
- RabbitMQ instance
- Keycloak instance

---

## 5. Documentation Structure

### 5.1 Architecture Docs
- PRD
- System Architecture
- Database Schema
- API Contracts
- Technology Decisions

### 5.2 Service Docs
- Service Specification
- Development Guide
- Testing Guide
- Deployment Guide

### 5.3 Feature Docs
- Feature Specification
- User Flow
- Acceptance Criteria

---

## 6. Development Workflow

### 6.1 Branch Strategy
```
main
├── develop
│   ├── feature/{service}-{feature}
│   ├── bugfix/{service}-{issue}
│   └── hotfix/{service}-{issue}
├── staging
└── production
```

### 6.2 Commit Convention
```
{type}({scope}): {description}

Types: feat, fix, docs, style, refactor, test, chore
Scope: service name or component
Description: Short description of changes
```

### 6.3 PR Convention
```
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
```

---

## 7. Local Development Setup

### 7.1 Prerequisites
- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- Git

### 7.2 Quick Start
```bash
# Clone repository
git clone https://github.com/notepay/marketplace.git

# Start infrastructure
docker-compose up -d

# Build all services
mvn clean install

# Start a service
cd services/auth-service
mvn spring-boot:run
```

### 7.3 Service Ports
| Service | Port |
|---------|------|
| API Gateway | 8080 |
| Auth Service | 8081 |
| User Service | 8082 |
| Project Service | 8083 |
| Order Service | 8084 |
| Payment Service | 8085 |
| Analytics Service | 8086 |
| Catalog Service | 8087 |
| Search Service | 8088 |
| Notification Service | 8089 |
| Webhook Service | 8090 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| RabbitMQ | 5672 |
| Keycloak | 8080 (conflict with gateway) |

---

## 8. Testing Structure

### 8.1 Test Directory
```
src/test/
├── java/
│   └── com/notepay/{service}/
│       ├── controller/
│       │   └── {Controller}Test.java
│       ├── service/
│       │   └── {Service}Test.java
│       ├── repository/
│       │   └── {Repository}Test.java
│       └── integration/
│           └── {Feature}IntegrationTest.java
└── resources/
    ├── application-test.yml
    └── test-data.sql
```

### 8.2 Test Types
- **Unit Tests**: Service and repository layer
- **Integration Tests**: API endpoints with database
- **Contract Tests**: API contract validation
- **E2E Tests**: Full workflow testing

---

## 9. Monitoring Structure

### 9.1 Health Checks
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

### 9.2 Metrics
- Application metrics (Spring Actuator)
- Business metrics (custom)
- Infrastructure metrics (CloudWatch)

### 9.3 Logging
- Structured JSON logging
- Correlation IDs
- Centralized log aggregation
