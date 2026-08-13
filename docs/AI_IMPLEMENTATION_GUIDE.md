# NotePay Marketplace - AI Implementation Guide

## 1. Project Overview

### 1.1 Project Name
NotePay Marketplace

### 1.2 Project Type
Digital Project Marketplace - Backend System

### 1.3 Business Goal
Enable users to browse, purchase, and access software projects, source code projects, project blueprints, starter kits, SaaS templates, and learning projects.

### 1.4 Scope
- **Backend Only**: All APIs, services, databases, and infrastructure
- **Frontend Excluded**: UI/UX implementation is out of scope
- **Focus**: Backend architecture, service design, API contracts, data models

---

## 2. Architecture Overview

### 2.1 Architecture Style
**Microservices Architecture** using Java Spring Boot

### 2.2 Technology Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.x |
| Architecture | Microservices |
| API Gateway | Spring Cloud Gateway |
| Authentication | Keycloak (OAuth2/OIDC) |
| Database | PostgreSQL |
| Cache | Redis |
| Queue | RabbitMQ |
| Search | PostgreSQL FTS |
| Object Storage | AWS S3 |
| Container | Docker |
| Orchestration | ECS Fargate |
| Cloud | AWS |
| Monitoring | CloudWatch + X-Ray |

---

## 3. Service List

### 3.1 Service Inventory

| Service | Port | Database | Purpose |
|---------|------|----------|---------|
| API Gateway | 8080 | None | Routing, rate limiting, authentication |
| Auth Service | 8081 | auth_db | Authentication & authorization |
| User Service | 8082 | user_db | User profile management |
| Project Service | 8083 | project_db | Project CRUD & publishing |
| Order Service | 8084 | order_db | Order lifecycle management |
| Payment Service | 8085 | payment_db | Razorpay integration |
| Analytics Service | 8086 | analytics_db | Reporting & dashboards |
| Catalog Service | 8087 | catalog_db | Categories & tags |
| Search Service | 8088 | search_db | Search functionality |
| Notification Service | 8089 | notification_db | Notifications |
| Webhook Service | 8090 | payment_db | External webhooks |

### 3.2 Service Dependencies

```
API Gateway → Auth Service
API Gateway → User Service
API Gateway → Project Service
API Gateway → Order Service
API Gateway → Analytics Service
API Gateway → Catalog Service

Order Service → Payment Service (API)
Order Service → Project Service (API)
Order Service → User Service (API)

Payment Service → Webhook Service (Events)

Analytics Service → Order Service (Events)
Analytics Service → User Service (Events)
Analytics Service → Project Service (Events)

Search Service → Project Service (Events)
Search Service → Catalog Service (Events)

Notification Service → Order Service (Events)
Notification Service → User Service (Events)
```

---

## 4. Feature List

### 4.1 Authentication Features
| Feature | Service | Priority |
|---------|---------|----------|
| User Registration | Auth Service | P0 |
| User Login | Auth Service | P0 |
| User Logout | Auth Service | P0 |
| Password Reset | Auth Service | P0 |
| Token Refresh | Auth Service | P0 |

### 4.2 User Features
| Feature | Service | Priority |
|---------|---------|----------|
| View Profile | User Service | P0 |
| Update Profile | User Service | P0 |
| User List (Admin) | User Service | P0 |

### 4.3 Project Features
| Feature | Service | Priority |
|---------|---------|----------|
| Project CRUD | Project Service | P0 |
| Project Publishing | Project Service | P0 |
| Project Archiving | Project Service | P1 |
| Deliverable Management | Project Service | P0 |

### 4.4 Catalog Features
| Feature | Service | Priority |
|---------|---------|----------|
| Category Management | Catalog Service | P0 |
| Tag Management | Catalog Service | P0 |

### 4.5 Order Features
| Feature | Service | Priority |
|---------|---------|----------|
| Order Creation | Order Service | P0 |
| Order Status Tracking | Order Service | P0 |
| Order History | Order Service | P0 |

### 4.6 Payment Features
| Feature | Service | Priority |
|---------|---------|----------|
| Payment Processing | Payment Service | P0 |
| Razorpay Webhook | Webhook Service | P0 |
| Payment Verification | Payment Service | P0 |

### 4.7 Search Features
| Feature | Service | Priority |
|---------|---------|----------|
| Search Projects | Search Service | P0 |
| Search Suggestions | Search Service | P1 |

### 4.8 Analytics Features
| Feature | Service | Priority |
|---------|---------|----------|
| Analytics Dashboard | Analytics Service | P0 |
| Revenue Reports | Analytics Service | P0 |
| Project Analytics | Analytics Service | P1 |

### 4.9 Deliverable Features
| Feature | Service | Priority |
|---------|---------|----------|
| Deliverable Access | Project Service | P0 |
| Deliverable Management | Project Service | P0 |

---

## 5. Development Order

### 5.1 Phase 1: Foundation (Week 1-2)
1. Set up project structure
2. Implement Auth Service
3. Configure Keycloak
4. Set up Docker Compose

### 5.2 Phase 2: Core Services (Week 3-4)
1. Implement User Service
2. Implement Catalog Service
3. Set up RabbitMQ

### 5.3 Phase 3: Content (Week 5-7)
1. Implement Project Service
2. Implement deliverable management
3. Implement event publishing

### 5.4 Phase 4: Commerce (Week 8-10)
1. Implement Order Service
2. Implement Payment Service
3. Implement Webhook Service

### 5.5 Phase 5: Intelligence (Week 11-12)
1. Implement Search Service
2. Implement Analytics Service

### 5.6 Phase 6: Communication (Week 13-14)
1. Implement Notification Service

### 5.7 Phase 7: Integration (Week 15)
1. Implement API Gateway
2. End-to-end testing
3. Performance testing

---

## 6. Constraints

### 6.1 Technical Constraints
- Java 17 (LTS version)
- Spring Boot 3.x
- PostgreSQL as primary database
- RabbitMQ for messaging
- Razorpay for payments
- AWS for cloud infrastructure

### 6.2 Business Constraints
- Backend only - no frontend
- Single admin role
- Single user role
- English language only initially

### 6.3 Security Constraints
- OAuth2/OIDC authentication
- JWT token-based authorization
- Role-based access control (RBAC)
- Data encryption at rest and in transit
- PCI compliance for payment data

---

## 7. Security Requirements

### 7.1 Authentication
- OAuth2/OIDC with Keycloak
- JWT access tokens (1 hour expiry)
- Refresh tokens (7 days expiry)
- Secure password hashing (bcrypt)

### 7.2 Authorization
- Role-based access control (RBAC)
- Admin and User roles
- Resource-level permissions
- API endpoint protection

### 7.3 Data Protection
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.2+)
- Input validation and sanitization
- SQL injection prevention
- XSS prevention

### 7.4 API Security
- Rate limiting (100 requests/minute)
- CORS configuration
- Request validation
- Response sanitization

---

## 8. Quality Requirements

### 8.1 Code Quality
- Unit test coverage > 80%
- Integration test coverage > 70%
- Code review for all changes
- Static code analysis (SonarQube)

### 8.2 Performance
- API response time < 200ms (p95)
- Search response time < 500ms
- Concurrent users support: 1000+
- Database query time < 50ms

### 8.3 Reliability
- System availability > 99.9%
- Zero data loss
- Graceful degradation
- Automatic recovery

### 8.4 Maintainability
- Clean code principles
- SOLID principles
- DRY (Don't Repeat Yourself)
- Comprehensive documentation

---

## 9. Non-Functional Requirements

### 9.1 Scalability
- Horizontal scaling for all services
- Database read replicas
- Cache layer for hot data
- CDN for static assets

### 9.2 Monitoring
- Centralized logging (CloudWatch)
- Distributed tracing (X-Ray)
- Health check endpoints
- Custom business metrics

### 9.3 Deployment
- Zero-downtime deployments
- Automated CI/CD pipeline
- Blue/green deployment strategy
- Automatic rollback on failure

### 9.4 Disaster Recovery
- Daily database backups
- 30-day backup retention
- Cross-region replication
- 4-hour RTO, 1-hour RPO

---

## 10. Important Decisions

### 10.1 Architecture Decisions
| Decision | Choice | Rationale |
|----------|--------|-----------|
| Architecture Style | Microservices | Independent deployment, scaling |
| Database Strategy | Database per service | Service isolation, independent scaling |
| Communication | REST + Events | Sync for queries, async for events |
| Authentication | Keycloak | OAuth2/OIDC, self-hosted |

### 10.2 Technology Decisions
| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Java 17 | Enterprise-grade, strong typing |
| Framework | Spring Boot 3.x | Mature ecosystem, microservices support |
| Database | PostgreSQL | ACID, JSON support, full-text search |
| Cache | Redis | Industry standard, Spring integration |
| Queue | RabbitMQ | Reliable messaging, easy setup |
| Cloud | AWS | Best Java support, comprehensive services |

### 10.3 Design Decisions
| Decision | Choice | Rationale |
|----------|--------|-----------|
| API Style | REST | Standard, easy to understand |
| API Versioning | Path-based | Clear versioning, easy routing |
| Error Handling | Global exception handler | Consistent error responses |
| Logging | Structured JSON | Easy parsing, centralized logging |

---

## 11. Service Ownership Summary

| Service | Owner | Primary Responsibility |
|---------|-------|------------------------|
| API Gateway | Platform Team | Routing, security |
| Auth Service | Security Team | Authentication |
| User Service | User Team | User profiles |
| Project Service | Content Team | Project management |
| Order Service | Commerce Team | Order processing |
| Payment Service | Commerce Team | Payment processing |
| Analytics Service | Analytics Team | Reporting |
| Catalog Service | Content Team | Categories, tags |
| Search Service | Platform Team | Search functionality |
| Notification Service | Platform Team | Notifications |
| Webhook Service | Platform Team | External webhooks |

---

## 12. Feature Ownership Summary

| Feature | Owning Service | Supporting Services |
|---------|---------------|---------------------|
| User Registration | Auth Service | User Service, Notification Service |
| User Login | Auth Service | - |
| User Profile | User Service | - |
| Project CRUD | Project Service | Catalog Service |
| Project Publishing | Project Service | Search Service |
| Category Management | Catalog Service | - |
| Tag Management | Catalog Service | - |
| Order Creation | Order Service | Project Service, Payment Service |
| Payment Processing | Payment Service | Order Service |
| Search | Search Service | Project Service, Catalog Service |
| Analytics | Analytics Service | Order Service, User Service, Project Service |
| Notifications | Notification Service | Auth Service, Order Service, Payment Service |

---

## 13. Implementation Checklist

### 13.1 For Each Service
- [ ] Create Spring Boot project
- [ ] Configure database
- [ ] Implement entities
- [ ] Implement repositories
- [ ] Implement services
- [ ] Implement controllers
- [ ] Implement DTOs
- [ ] Implement exception handling
- [ ] Write unit tests
- [ ] Write integration tests
- [ ] Update API documentation
- [ ] Deploy to local environment

### 13.2 For Each Feature
- [ ] Review feature specification
- [ ] Review API contracts
- [ ] Review database schema
- [ ] Implement business logic
- [ ] Implement API endpoints
- [ ] Implement validation
- [ ] Implement error handling
- [ ] Write tests
- [ ] Update documentation
- [ ] Test with other services

---

## 14. Testing Strategy

### 14.1 Unit Tests
- Test business logic in isolation
- Mock external dependencies
- Aim for > 80% coverage

### 14.2 Integration Tests
- Test API endpoints
- Test database operations
- Test service interactions

### 14.3 Contract Tests
- Validate API contracts
- Ensure backward compatibility
- Test error responses

### 14.4 E2E Tests
- Test complete workflows
- Test payment flows
- Test user journeys

---

## 15. Common Patterns

### 15.1 REST Controller Pattern
```java
@RestController
@RequestMapping("/api/v1/{resource}")
@RequiredArgsConstructor
public class ResourceController {
    
    private final ResourceService service;
    
    @GetMapping
    public ResponseEntity<ApiResponse<List<ResourceDTO>>> getAll() {
        return ResponseEntity.ok(ApiResponse.success(service.getAll()));
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<ResourceDTO>> getById(@PathVariable UUID id) {
        return ResponseEntity.ok(ApiResponse.success(service.getById(id)));
    }
    
    @PostMapping
    public ResponseEntity<ApiResponse<ResourceDTO>> create(@RequestBody CreateResourceRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(ApiResponse.success(service.create(request)));
    }
}
```

### 15.2 Service Pattern
```java
@Service
@RequiredArgsConstructor
@Transactional
public class ResourceServiceImpl implements ResourceService {
    
    private final ResourceRepository repository;
    private final ResourceMapper mapper;
    
    @Override
    public List<ResourceDTO> getAll() {
        return repository.findAll().stream()
            .map(mapper::toDTO)
            .collect(Collectors.toList());
    }
    
    @Override
    public ResourceDTO getById(UUID id) {
        Resource entity = repository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException(id));
        return mapper.toDTO(entity);
    }
}
```

### 15.3 Exception Handling Pattern
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ErrorResponse.of("NOT_FOUND", ex.getMessage()));
    }
    
    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ErrorResponse.of("VALIDATION_ERROR", ex.getMessage()));
    }
}
```

---

## 16. Getting Started

### 16.1 Prerequisites
- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- Git

### 16.2 Quick Start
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

### 16.3 Development Workflow
1. Pick a service from the implementation order
2. Review the service specification
3. Review the API contracts
4. Review the database schema
5. Implement the service
6. Write tests
7. Deploy to local environment
8. Test with other services
9. Update documentation
10. Move to next service
