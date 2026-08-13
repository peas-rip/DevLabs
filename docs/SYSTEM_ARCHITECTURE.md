# NotePay Marketplace - System Architecture

## 1. Architecture Overview

### 1.1 Architecture Style
**Microservices Architecture** using Java Spring Boot

### 1.2 Design Principles
- **Single Responsibility**: Each service owns one business capability
- **Independent Deployment**: Services can be deployed independently
- **Loose Coupling**: Services communicate via APIs and events
- **High Cohesion**: Related functionality grouped within services
- **Database per Service**: Each service owns its data store

---

## 2. Service Decomposition

### 2.1 Service Inventory

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API Gateway                                     │
│                         (Spring Cloud Gateway)                               │
│                            Port: 8080                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────┬───────────────┼───────────────┬─────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Auth      │ │   User      │ │  Project    │ │   Order     │ │  Payment    │
│   Service   │ │   Service   │ │  Service    │ │   Service   │ │  Service    │
│   :8081     │ │   :8082     │ │  :8083      │ │   :8084     │ │  :8085      │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Analytics  │ │  Catalog    │ │  Search     │ │ Notification│ │  Webhook    │
│  Service    │ │  Service    │ │  Service    │ │  Service    │ │  Service    │
│  :8086      │ │  :8087      │ │  :8088      │ │  :8089      │ │  :8090      │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
```

### 2.2 Service Responsibilities

| Service | Responsibility | Port |
|---------|---------------|------|
| **API Gateway** | Routing, rate limiting, authentication | 8080 |
| **Auth Service** | Authentication, authorization, tokens | 8081 |
| **User Service** | User profiles, account management | 8082 |
| **Project Service** | Project CRUD, publishing, metadata | 8083 |
| **Order Service** | Order creation, status tracking | 8084 |
| **Payment Service** | Razorpay integration, payment processing | 8085 |
| **Analytics Service** | Reports, dashboards, aggregations | 8086 |
| **Catalog Service** | Categories, tags management | 8087 |
| **Search Service** | Full-text search, filtering | 8088 |
| **Notification Service** | Email, in-app notifications | 8089 |
| **Webhook Service** | External webhook processing | 8090 |

---

## 3. Communication Patterns

### 3.1 Synchronous Communication
```
Client → API Gateway → Service → Service (REST APIs)
```
- **Protocol**: HTTP/HTTPS
- **Format**: JSON
- **Authentication**: JWT tokens
- **Use Case**: Real-time queries, CRUD operations

### 3.2 Asynchronous Communication
```
Service → RabbitMQ → Service (Events)
```
- **Protocol**: AMQP
- **Broker**: RabbitMQ
- **Use Case**: Order processing, notifications, analytics

### 3.3 Event Types

| Event | Producer | Consumers |
|-------|----------|-----------|
| `OrderCreated` | Order Service | Payment Service, Notification Service |
| `PaymentCompleted` | Payment Service | Order Service, Notification Service, Analytics Service |
| `PaymentFailed` | Payment Service | Order Service, Notification Service |
| `ProjectPublished` | Project Service | Search Service, Analytics Service |
| `UserRegistered` | User Service | Notification Service, Analytics Service |

---

## 4. Data Architecture

### 4.1 Database per Service

| Service | Database | Type |
|---------|----------|------|
| Auth Service | auth_db | PostgreSQL |
| User Service | user_db | PostgreSQL |
| Project Service | project_db | PostgreSQL |
| Order Service | order_db | PostgreSQL |
| Payment Service | payment_db | PostgreSQL |
| Analytics Service | analytics_db | PostgreSQL |
| Catalog Service | catalog_db | PostgreSQL |
| Search Service | search_db | PostgreSQL |

### 4.2 Shared Cache
- **Redis**: Session storage, hot data caching
- **Use Cases**: User sessions, project cache, search results cache

---

## 5. Security Architecture

### 5.1 Authentication Flow
```
1. Client → Auth Service: Login request
2. Auth Service → Keycloak: Validate credentials
3. Keycloak → Auth Service: JWT token
4. Auth Service → Client: JWT token
5. Client → API Gateway: Request with JWT
6. API Gateway → Auth Service: Validate JWT
7. API Gateway → Target Service: Forward request
```

### 5.2 Authorization Flow
```
1. API Gateway extracts user info from JWT
2. API Gateway forwards request with user context
3. Service checks permissions
4. Service returns response or 403
```

### 5.3 Security Layers
- **Network**: VPC, Security Groups, SSL/TLS
- **Application**: JWT validation, RBAC, Input validation
- **Data**: Encryption at rest, Encryption in transit
- **API**: Rate limiting, CORS, Request validation

---

## 6. Infrastructure Architecture

### 6.1 AWS Services

| Component | AWS Service | Purpose |
|-----------|-------------|---------|
| Compute | ECS Fargate | Container orchestration |
| Database | RDS PostgreSQL | Managed database |
| Cache | ElastiCache Redis | Managed cache |
| Queue | Amazon MQ (RabbitMQ) | Message broker |
| Storage | S3 | Object storage |
| CDN | CloudFront | Content delivery |
| DNS | Route 53 | DNS management |
| SSL | Certificate Manager | SSL certificates |
| Monitoring | CloudWatch | Logs and metrics |

### 6.2 Network Design
```
┌─────────────────────────────────────────────────────────────────┐
│                         VPC (10.0.0.0/16)                        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Public Subnets                            │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │ │
│  │  │   ALB       │  │   NAT GW    │  │  Bastion    │         │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘         │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Private Subnets                           │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │ │
│  │  │  ECS Tasks  │  │  RDS        │  │  ElastiCache│         │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘         │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Monitoring & Observability

### 7.1 Logging
- **Centralized Logging**: CloudWatch Logs
- **Log Format**: JSON structured logs
- **Log Levels**: ERROR, WARN, INFO, DEBUG

### 7.2 Metrics
- **Application Metrics**: Request count, response time, error rate
- **Business Metrics**: Orders, revenue, active users
- **Infrastructure Metrics**: CPU, memory, disk, network

### 7.3 Tracing
- **Distributed Tracing**: AWS X-Ray
- **Correlation IDs**: Request tracing across services

### 7.4 Alerting
- **Error Rate Alert**: > 1% error rate
- **Latency Alert**: > 500ms p95
- **Availability Alert**: Service health check failure

---

## 8. Deployment Architecture

### 8.1 Deployment Strategy
- **Blue/Green Deployment**: Zero-downtime deployments
- **Canary Releases**: Gradual rollout for critical changes
- **Rollback**: Automated rollback on failure

### 8.2 CI/CD Pipeline
```
Code Commit → Build → Test → Security Scan → Deploy to Staging → Deploy to Production
```

---

## 9. Scalability Design

### 9.1 Horizontal Scaling
- **Stateless Services**: Scale out by adding instances
- **Load Balancing**: Application Load Balancer
- **Auto Scaling**: CPU/Memory-based scaling

### 9.2 Vertical Scaling
- **Database**: Scale up RDS instance
- **Cache**: Scale up ElastiCache node

### 9.3 Caching Strategy
- **L1 Cache**: In-memory (Caffeine)
- **L2 Cache**: Redis (distributed)
- **Cache TTL**: Configurable per data type

---

## 10. Disaster Recovery

### 10.1 Backup Strategy
- **Database**: Daily automated backups, 30-day retention
- **S3**: Versioning enabled, cross-region replication
- **Configuration**: Infrastructure as Code (Terraform)

### 10.2 Recovery Objectives
- **RPO (Recovery Point Objective)**: 1 hour
- **RTO (Recovery Time Objective)**: 4 hours

---

## 11. Service Dependencies

### 11.1 Dependency Graph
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

### 11.2 Circular Dependency Prevention
- Services communicate via APIs or events, not both
- No direct database access between services
- Event-driven async communication preferred

---

## 12. Technology Stack Summary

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
