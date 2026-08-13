# Auth Service - Deployment Guide

## 1. Deployment Overview

### 1.1 Deployment Strategy
- **Container**: Docker
- **Orchestration**: ECS Fargate
- **Environment**: Dev → Staging → Production
- **Pipeline**: GitHub Actions

### 1.2 Environment Configuration

| Environment | Instances | CPU | Memory | Auto Scale |
|-------------|-----------|-----|--------|------------|
| Development | 1 | 256 | 512 MB | No |
| Staging | 1 | 256 | 512 MB | No |
| Production | 2+ | 256 | 512 MB | Yes (2-5) |

---

## 2. Docker Configuration

### 2.1 Dockerfile
```dockerfile
# Build stage
FROM maven:3.8-openjdk-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 2.2 Docker Compose (Local Development)
```yaml
version: '3.8'
services:
  auth-service:
    build: .
    ports:
      - "8081:8081"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - DATABASE_URL=jdbc:postgresql://postgres:5432/auth_db
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
```

---

## 3. AWS Deployment

### 3.1 ECS Task Definition
```json
{
  "family": "auth-service",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "auth-service",
      "image": "notepay-auth-service:latest",
      "portMappings": [
        {
          "containerPort": 8081,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {"name": "SPRING_PROFILES_ACTIVE", "value": "production"},
        {"name": "DATABASE_URL", "value": "jdbc:postgresql://..."},
        {"name": "REDIS_URL", "value": "redis://..."}
      ],
      "secrets": [
        {"name": "JWT_SECRET", "valueFrom": "arn:aws:secretsmanager:..."}
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/auth-service",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8081/actuator/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

### 3.2 ECS Service
```json
{
  "serviceName": "auth-service",
  "cluster": "notepay-marketplace",
  "taskDefinition": "auth-service",
  "loadBalancers": [
    {
      "targetGroupArn": "arn:aws:elasticloadbalancing:...",
      "containerName": "auth-service",
      "containerPort": 8081
    }
  ],
  "desiredCount": 2,
  "deploymentConfiguration": {
    "maximumPercent": 200,
    "minimumHealthyPercent": 100
  },
  "schedulingStrategy": "REPLICA",
  "launchType": "FARGATE"
}
```

### 3.3 Auto Scaling
```json
{
  "scalableTarget": {
    "minCapacity": 2,
    "maxCapacity": 5,
    "resourceId": "service/notepay-marketplace/auth-service"
  },
  "scalingPolicies": [
    {
      "policyType": "TargetTrackingScaling",
      "targetTrackingScalingPolicyConfiguration": {
        "targetValue": 70,
        "predefinedMetricSpecification": {
          "predefinedMetricType": "ECSServiceAverageCPUUtilization"
        }
      }
    }
  ]
}
```

---

## 4. Environment Variables

### 4.1 Required Variables

| Variable | Description | Dev | Staging | Production |
|----------|-------------|-----|---------|------------|
| SPRING_PROFILES_ACTIVE | Active profile | dev | staging | production |
| DATABASE_URL | PostgreSQL URL | jdbc:postgresql://... | jdbc:postgresql://... | jdbc:postgresql://... |
| DATABASE_USERNAME | DB username | postgres | - | - |
| DATABASE_PASSWORD | DB password | postgres | - | - |
| REDIS_URL | Redis URL | redis://localhost:6379 | redis://... | redis://... |
| KEYCLOAK_URL | Keycloak URL | http://localhost:8080 | https://... | https://... |
| JWT_SECRET | JWT signing secret | - | - | - |
| JWT_EXPIRATION | Token expiry (seconds) | 3600 | 3600 | 3600 |

### 4.2 Secrets Management
- **AWS Secrets Manager**: JWT_SECRET, DATABASE_PASSWORD
- **Environment Variables**: Non-sensitive configuration
- **Parameter Store**: Feature flags

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflow

```yaml
name: Auth Service CI/CD

on:
  push:
    branches: [main]
    paths:
      - 'services/auth-service/**'
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'
          
      - name: Build with Maven
        run: cd services/auth-service && mvn clean package
        
      - name: Run tests
        run: cd services/auth-service && mvn test
        
      - name: Build Docker image
        run: |
          cd services/auth-service
          docker build -t notepay-auth-service:${{ github.sha }} .
          
      - name: Push to ECR
        if: github.ref == 'refs/heads/main'
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker tag notepay-auth-service:${{ github.sha }} $ECR_REGISTRY/notepay-auth-service:${{ github.sha }}
          docker push $ECR_REGISTRY/notepay-auth-service:${{ github.sha }}
          
      - name: Deploy to Staging
        if: github.ref == 'refs/heads/main'
        run: |
          aws ecs update-service \
            --cluster notepay-marketplace-staging \
            --service auth-service \
            --force-new-deployment
```

---

## 6. Health Checks

### 6.1 Health Endpoint
```http
GET /actuator/health
```

**Response (Healthy):**
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "redis": {
      "status": "UP"
    },
    "diskSpace": {
      "status": "UP"
    }
  }
}
```

**Response (Unhealthy):**
```json
{
  "status": "DOWN",
  "components": {
    "db": {
      "status": "DOWN",
      "details": {
        "error": "Connection refused"
      }
    }
  }
}
```

### 6.2 Readiness Endpoint
```http
GET /actuator/health/readiness
```

### 6.3 Liveness Endpoint
```http
GET /actuator/health/liveness
```

---

## 7. Monitoring

### 7.1 CloudWatch Logs
- **Log Group**: /ecs/auth-service
- **Retention**: 30 days
- **Format**: JSON structured logs

### 7.2 CloudWatch Metrics
| Metric | Description | Threshold |
|--------|-------------|-----------|
| CPUUtilization | CPU usage | > 80% alert |
| MemoryUtilization | Memory usage | > 80% alert |
| RequestCount | Number of requests | - |
| TargetResponseTime | Response time | > 500ms alert |
| HTTPCode_Target_5XX | 5xx errors | > 1% alert |

### 7.3 Alarms
```json
{
  "AlarmName": "AuthService-HighErrorRate",
  "MetricName": "HTTPCode_Target_5XX",
  "Namespace": "AWS/ApplicationELB",
  "Statistic": "Sum",
  "Period": 300,
  "EvaluationPeriods": 2,
  "Threshold": 10,
  "ComparisonOperator": "GreaterThanThreshold"
}
```

---

## 8. Rollback Procedure

### 8.1 Automatic Rollback
- Health check fails after deployment
- ECS automatically rolls back to previous task definition

### 8.2 Manual Rollback
```bash
# List task definitions
aws ecs list-task-definitions --family-prefix auth-service

# Update service to use previous task definition
aws ecs update-service \
  --cluster notepay-marketplace \
  --service auth-service \
  --task-definition auth-service:XX
```

### 8.3 Rollback Checklist
- [ ] Identify issue from logs
- [ ] Rollback to previous version
- [ ] Verify service health
- [ ] Notify team
- [ ] Create incident report
- [ ] Fix issue and redeploy

---

## 9. Scaling

### 9.1 Manual Scaling
```bash
# Scale up
aws ecs update-service \
  --cluster notepay-marketplace \
  --service auth-service \
  --desired-count 5

# Scale down
aws ecs update-service \
  --cluster notepay-marketplace \
  --service auth-service \
  --desired-count 2
```

### 9.2 Auto Scaling Triggers
| Trigger | Scale Up | Scale Down |
|---------|----------|------------|
| CPU > 70% | +1 task | - |
| CPU < 30% | - | -1 task |
| Memory > 80% | +1 task | - |
| Request count > 1000/min | +1 task | - |

---

## 10. Troubleshooting

### 10.1 Common Issues

| Issue | Symptom | Solution |
|-------|---------|----------|
| Database connection | Health check fails | Check DATABASE_URL, security groups |
| Redis connection | Session issues | Check REDIS_URL, ElastiCache status |
| High latency | Response time > 500ms | Check database queries, scale up |
| Memory issues | OOM kills | Increase memory, check for leaks |

### 10.2 Logs
```bash
# View logs
aws logs tail /ecs/auth-service --follow

# Filter errors
aws logs filter-log-events \
  --log-group-name /ecs/auth-service \
  --filter-pattern "ERROR"
```

### 10.3 Debug Mode
```yaml
logging:
  level:
    com.notepay.auth: DEBUG
    org.springframework.security: DEBUG
    org.springframework.web: DEBUG
```

---

## 11. Security Checklist

### 11.1 Pre-Deployment
- [ ] Secrets stored in Secrets Manager
- [ ] No hardcoded credentials
- [ ] HTTPS enabled
- [ ] Security groups configured
- [ ] IAM roles least privilege

### 11.2 Post-Deployment
- [ ] Health checks passing
- [ ] Logs flowing to CloudWatch
- [ ] Metrics being collected
- [ ] Alarms configured
- [ ] Monitoring dashboard updated
