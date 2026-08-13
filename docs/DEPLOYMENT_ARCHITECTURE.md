# NotePay Marketplace - Deployment Architecture

## 1. Deployment Overview

### 1.1 Deployment Strategy
- **Cloud Provider**: AWS
- **Container Orchestration**: ECS Fargate
- **Infrastructure as Code**: Terraform
- **CI/CD**: GitHub Actions
- **Environment Strategy**: Dev → Staging → Production

### 1.2 Design Principles
- **Immutable Infrastructure**: No manual changes to production
- **Infrastructure as Code**: All infrastructure defined in Terraform
- **Zero-Downtime Deployments**: Blue/green deployment strategy
- **Automated Rollbacks**: Automatic rollback on failure
- **Monitoring First**: Comprehensive observability

---

## 2. AWS Infrastructure

### 2.1 AWS Services

| Service | Purpose | Configuration |
|---------|---------|---------------|
| **ECS Fargate** | Container orchestration | Serverless containers |
| **RDS PostgreSQL** | Primary database | Multi-AZ, db.t3.medium |
| **ElastiCache Redis** | Caching layer | cache.t3.micro |
| **Amazon MQ** | Message broker | RabbitMQ engine |
| **S3** | Object storage | Thumbnails, screenshots |
| **CloudFront** | CDN | Static assets, API caching |
| **Route 53** | DNS management | Domain routing |
| **ACM** | SSL certificates | HTTPS enforcement |
| **CloudWatch** | Monitoring | Logs, metrics, alarms |
| **X-Ray** | Distributed tracing | Request tracking |
| **Secrets Manager** | Secrets storage | API keys, credentials |
| **VPC** | Networking | Isolated network |
| **ALB** | Load balancing | Application load balancer |
| **NAT Gateway** | Outbound internet | Private subnet access |

### 2.2 AWS Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AWS Cloud                                       │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                              VPC (10.0.0.0/16)                          │ │
│  │                                                                         │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐   │ │
│  │  │                      Public Subnets                              │   │ │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │ │
│  │  │  │     ALB     │  │  NAT GW     │  │  Bastion    │             │   │ │
│  │  │  │  (Internet) │  │ (Outbound)  │  │   Host      │             │   │ │
│  │  │  └─────────────┘  └─────────────┘  └─────────────┘             │   │ │
│  │  └─────────────────────────────────────────────────────────────────┘   │ │
│  │                                                                         │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐   │ │
│  │  │                     Private Subnets                              │   │ │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │ │
│  │  │  │ ECS Fargate │  │     RDS     │  │ ElastiCache │             │   │ │
│  │  │  │  (Services) │  │ (PostgreSQL)│  │   (Redis)   │             │   │ │
│  │  │  └─────────────┘  └─────────────┘  └─────────────┘             │   │ │
│  │  │  ┌─────────────┐  ┌─────────────┐                              │   │ │
│  │  │  │ Amazon MQ   │  │     S3      │                              │   │ │
│  │  │  │ (RabbitMQ)  │  │ (Storage)   │                              │   │ │
│  │  │  └─────────────┘  └─────────────┘                              │   │ │
│  │  └─────────────────────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Networking Design

### 3.1 VPC Configuration
- **CIDR Block**: 10.0.0.0/16
- **Public Subnets**: 10.0.1.0/24, 10.0.2.0/24 (2 AZs)
- **Private Subnets**: 10.0.3.0/24, 10.0.4.0/24 (2 AZs)
- **Internet Gateway**: Attached to VPC
- **NAT Gateway**: In public subnet for private subnet outbound

### 3.2 Security Groups

| Security Group | Inbound Rules | Outbound Rules |
|----------------|---------------|----------------|
| **ALB SG** | HTTP (80), HTTPS (443) from 0.0.0.0/0 | All traffic to ECS SG |
| **ECS SG** | Port 8080-8090 from ALB SG | All traffic to RDS SG, ElastiCache SG, MQ SG |
| **RDS SG** | Port 5432 from ECS SG | None |
| **ElastiCache SG** | Port 6379 from ECS SG | None |
| **MQ SG** | Port 5672 from ECS SG | None |

### 3.3 Network Flow
```
Internet → Route 53 → CloudFront → ALB → ECS Fargate → RDS/ElastiCache/MQ
                                          ↓
                                    NAT Gateway → Internet (outbound)
```

---

## 4. Container Architecture

### 4.1 ECS Cluster
- **Cluster Name**: notepay-marketplace
- **Capacity Provider**: Fargate
- **Launch Type**: Fargate

### 4.2 Task Definitions

| Service | CPU | Memory | Port |
|---------|-----|--------|------|
| API Gateway | 256 | 512 MB | 8080 |
| Auth Service | 256 | 512 MB | 8081 |
| User Service | 256 | 512 MB | 8082 |
| Project Service | 512 | 1024 MB | 8083 |
| Order Service | 256 | 512 MB | 8084 |
| Payment Service | 256 | 512 MB | 8085 |
| Analytics Service | 512 | 1024 MB | 8086 |
| Catalog Service | 256 | 512 MB | 8087 |
| Search Service | 512 | 1024 MB | 8088 |
| Notification Service | 256 | 512 MB | 8089 |
| Webhook Service | 256 | 512 MB | 8090 |

### 4.3 Service Auto Scaling

| Service | Min Tasks | Max Tasks | Target CPU |
|---------|-----------|-----------|------------|
| API Gateway | 2 | 10 | 70% |
| Auth Service | 2 | 5 | 70% |
| User Service | 2 | 5 | 70% |
| Project Service | 2 | 5 | 70% |
| Order Service | 2 | 5 | 70% |
| Payment Service | 2 | 5 | 70% |
| Analytics Service | 2 | 5 | 70% |
| Catalog Service | 1 | 3 | 70% |
| Search Service | 2 | 5 | 70% |
| Notification Service | 1 | 3 | 70% |
| Webhook Service | 2 | 5 | 70% |

---

## 5. Database Architecture

### 5.1 RDS PostgreSQL

| Setting | Value |
|---------|-------|
| Engine | PostgreSQL 15 |
| Instance Class | db.t3.medium |
| Storage | 100 GB gp3 |
| Multi-AZ | Yes |
| Backup Retention | 30 days |
| Auto Minor Upgrade | Yes |

### 5.2 Database per Service

| Service | Database | Allocated Storage |
|---------|----------|-------------------|
| Auth Service | auth_db | 10 GB |
| User Service | user_db | 10 GB |
| Project Service | project_db | 20 GB |
| Order Service | order_db | 20 GB |
| Payment Service | payment_db | 10 GB |
| Analytics Service | analytics_db | 20 GB |
| Catalog Service | catalog_db | 5 GB |
| Search Service | search_db | 10 GB |
| Notification Service | notification_db | 5 GB |

### 5.3 ElastiCache Redis

| Setting | Value |
|---------|-------|
| Engine | Redis 7.x |
| Node Type | cache.t3.micro |
| Cluster Mode | Disabled |
| Backup Retention | 1 day |

### 5.4 Amazon MQ

| Setting | Value |
|---------|-------|
| Engine | RabbitMQ |
| Instance Type | mq.t3.micro |
| Deployment Mode | Single Instance |

---

## 6. Storage Architecture

### 6.1 S3 Buckets

| Bucket | Purpose | Lifecycle |
|--------|---------|-----------|
| notepay-thumbnails | Project thumbnails | None |
| notepay-screenshots | Project screenshots | None |
| notepay-logs | Application logs | 90 days |
| notepay-backups | Database backups | 365 days |

### 6.2 CloudFront Distribution

| Setting | Value |
|---------|-------|
| Origin | ALB, S3 |
| Price Class | All Edge Locations |
| SSL | ACM Certificate |
| Cache Policy | Custom (API, Static) |

---

## 7. Security Architecture

### 7.1 SSL/TLS
- **Certificate**: AWS ACM
- **Protocol**: TLS 1.2+
- **Enforcement**: HTTPS only

### 7.2 Authentication
- **Provider**: Keycloak (self-hosted on ECS)
- **Protocol**: OAuth2/OIDC
- **Token Type**: JWT

### 7.3 Secrets Management
- **Service**: AWS Secrets Manager
- **Secrets**: Database credentials, API keys, JWT secrets
- **Rotation**: Automatic for database credentials

### 7.4 WAF (Web Application Firewall)
- **AWS WAF**: Protect against common attacks
- **Rules**: Rate limiting, SQL injection, XSS protection

---

## 8. Monitoring & Observability

### 8.1 CloudWatch Logs

| Log Group | Retention |
|-----------|-----------|
| /ecs/gateway | 30 days |
| /ecs/auth-service | 30 days |
| /ecs/user-service | 30 days |
| /ecs/project-service | 30 days |
| /ecs/order-service | 30 days |
| /ecs/payment-service | 30 days |
| /ecs/analytics-service | 30 days |
| /ecs/catalog-service | 30 days |
| /ecs/search-service | 30 days |
| /ecs/notification-service | 30 days |
| /ecs/webhook-service | 30 days |

### 8.2 CloudWatch Metrics

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU Utilization | > 80% | Scale up |
| Memory Utilization | > 80% | Scale up |
| 5xx Error Rate | > 1% | Alert |
| Latency (p95) | > 500ms | Alert |
| Database Connections | > 80% | Alert |

### 8.3 X-Ray Tracing
- **Sampling Rate**: 5% in production
- **Services**: All services instrumented
- **Annotations**: Service name, user ID, order ID

### 8.4 Alarms

| Alarm | Metric | Threshold | Action |
|-------|--------|-----------|--------|
| High Error Rate | 5xx Errors | > 1% | SNS Notification |
| High Latency | Latency p95 | > 500ms | SNS Notification |
| Low CPU | CPU Utilization | < 20% | Scale down |
| High Memory | Memory Utilization | > 80% | Scale up |
| Database CPU | RDS CPU | > 80% | SNS Notification |

---

## 9. CI/CD Pipeline

### 9.1 Pipeline Stages

```
Code Commit → Build → Test → Security Scan → Deploy to Staging → Deploy to Production
```

### 9.2 GitHub Actions Workflow

| Stage | Action | Duration |
|-------|--------|----------|
| Build | Maven build, Docker build | 5 min |
| Test | Unit tests, Integration tests | 10 min |
| Security | SAST, Dependency scan | 5 min |
| Deploy Staging | Deploy to ECS staging | 5 min |
| Test Staging | E2E tests | 10 min |
| Deploy Production | Deploy to ECS production | 5 min |
| Verify Production | Health checks | 5 min |

### 9.3 Deployment Strategy

| Strategy | When to Use |
|----------|-------------|
| **Blue/Green** | Normal deployments |
| **Canary** | High-risk changes |
| **Rollback** | On failure |

---

## 10. Disaster Recovery

### 10.1 Backup Strategy

| Resource | Backup Method | Frequency | Retention |
|----------|---------------|-----------|-----------|
| RDS | Automated snapshots | Daily | 30 days |
| S3 | Versioning + Cross-region replication | Real-time | 365 days |
| ElastiCache | Daily snapshots | Daily | 7 days |
| Secrets | Automatic rotation | Real-time | Always |

### 10.2 Recovery Objectives

| Metric | Target |
|--------|--------|
| RPO (Recovery Point Objective) | 1 hour |
| RTO (Recovery Time Objective) | 4 hours |

### 10.3 Recovery Procedures

| Scenario | Procedure |
|----------|-----------|
| Database failure | Promote read replica, restore from snapshot |
| Service failure | Auto-scaling replaces task |
| AZ failure | Multi-AZ RDS, ECS tasks in multiple AZs |
| Region failure | Restore from cross-region backups |

---

## 11. Cost Estimation

### 11.1 Monthly Cost Breakdown (Estimate)

| Service | Configuration | Monthly Cost |
|---------|---------------|--------------|
| ECS Fargate | 11 services × 256-512 MB | $150 |
| RDS PostgreSQL | db.t3.medium, Multi-AZ | $130 |
| ElastiCache Redis | cache.t3.micro | $15 |
| Amazon MQ | mq.t3.micro | $15 |
| S3 | 100 GB | $3 |
| CloudFront | 100 GB transfer | $10 |
| Route 53 | 1 hosted zone | $1 |
| NAT Gateway | 1 NAT GW | $33 |
| ALB | 1 ALB | $20 |
| Secrets Manager | 10 secrets | $4 |
| CloudWatch | Logs + Metrics | $20 |
| **Total** | | **~$400/month** |

### 11.2 Cost Optimization

| Strategy | Savings |
|----------|---------|
| Reserved Instances (RDS) | 30-40% |
| Fargate Spot | 50-70% |
| S3 Intelligent-Tiering | 20-30% |
| Right-sizing | 10-20% |

---

## 12. Environment Comparison

| Aspect | Development | Staging | Production |
|--------|-------------|---------|------------|
| ECS Tasks | 1 per service | 1 per service | 2+ per service |
| RDS Instance | db.t3.micro | db.t3.small | db.t3.medium |
| ElastiCache | cache.t3.micro | cache.t3.small | cache.t3.micro |
| Auto Scaling | No | No | Yes |
| Multi-AZ | No | No | Yes |
| Backups | No | Daily | Daily |
| Monitoring | Basic | Full | Full + Alerts |
| SSL | Self-signed | ACM | ACM |

---

## 13. Operational Procedures

### 13.1 Deployment Procedure
1. Merge to main branch
2. GitHub Actions triggers build
3. Tests run automatically
4. Docker images built and pushed to ECR
5. ECS service updated with new task definition
6. Health checks verify deployment
7. Rollback if health checks fail

### 13.2 Rollback Procedure
1. Identify failing deployment
2. Trigger rollback in ECS
3. Previous task definition restored
4. Health checks verify rollback
5. Notify team of rollback
6. Investigate root cause

### 13.3 Scaling Procedure
1. CloudWatch detects high utilization
2. Auto Scaling adds new tasks
3. Load balancer distributes traffic
4. Utilization normalizes
5. Auto Scaling removes excess tasks

---

## 14. Compliance & Security

### 14.1 Security Checklist
- [ ] HTTPS enforced everywhere
- [ ] Secrets stored in Secrets Manager
- [ ] Database encrypted at rest
- [ ] VPC isolation
- [ ] Security groups configured
- [ ] WAF enabled
- [ ] Audit logging enabled
- [ ] Penetration testing completed

### 14.2 Compliance Requirements
- **PCI DSS**: Payment data handling
- **GDPR**: User data protection
- **SOC 2**: Security controls
