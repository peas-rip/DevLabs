# NotePay Marketplace - API Contracts

## 1. API Overview

### 1.1 Base URL
- **Production**: https://api.notepay.com
- **Staging**: https://staging-api.notepay.com
- **Local**: http://localhost:8080

### 1.2 API Versioning
- **Path-based**: `/api/v1/...`
- **Header**: `Accept-Version: 1.0`

### 1.3 Common Headers
```http
Content-Type: application/json
Authorization: Bearer {jwt_token}
X-Request-ID: {uuid}
X-Correlation-ID: {uuid}
```

### 1.4 Response Format
```json
{
    "success": true,
    "data": {},
    "message": "Success",
    "timestamp": "2026-08-13T14:30:00Z",
    "path": "/api/v1/projects"
}
```

### 1.5 Error Response Format
```json
{
    "success": false,
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Invalid input",
        "details": [
            {
                "field": "email",
                "message": "Email is required"
            }
        ]
    },
    "timestamp": "2026-08-13T14:30:00Z",
    "path": "/api/v1/auth/register"
}
```

---

## 2. Auth Service APIs

### 2.1 Register User
```http
POST /api/v1/auth/register
```

**Request:**
```json
{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "firstName": "John",
    "lastName": "Doe"
}
```

**Response (201):**
```json
{
    "success": true,
    "data": {
        "userId": "uuid",
        "email": "user@example.com",
        "message": "Registration successful. Please verify your email."
    }
}
```

### 2.2 Login
```http
POST /api/v1/auth/login
```

**Request:**
```json
{
    "email": "user@example.com",
    "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIs...",
        "refreshToken": "dGhpcyBpcyBhIHJlZnJl...",
        "expiresIn": 3600,
        "tokenType": "Bearer",
        "user": {
            "id": "uuid",
            "email": "user@example.com",
            "role": "USER"
        }
    }
}
```

### 2.3 Refresh Token
```http
POST /api/v1/auth/refresh
```

**Request:**
```json
{
    "refreshToken": "dGhpcyBpcyBhIHJlZnJl..."
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIs...",
        "expiresIn": 3600
    }
}
```

### 2.4 Logout
```http
POST /api/v1/auth/logout
Authorization: Bearer {jwt_token}
```

**Response (200):**
```json
{
    "success": true,
    "message": "Logged out successfully"
}
```

### 2.5 Reset Password Request
```http
POST /api/v1/auth/password/reset-request
```

**Request:**
```json
{
    "email": "user@example.com"
}
```

**Response (200):**
```json
{
    "success": true,
    "message": "If the email exists, a reset link has been sent"
}
```

### 2.6 Reset Password Confirm
```http
POST /api/v1/auth/password/reset-confirm
```

**Request:**
```json
{
    "token": "reset-token",
    "newPassword": "NewSecurePass123!"
}
```

**Response (200):**
```json
{
    "success": true,
    "message": "Password reset successful"
}
```

---

## 3. User Service APIs

### 3.1 Get Profile
```http
GET /api/v1/users/profile
Authorization: Bearer {jwt_token}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "email": "user@example.com",
        "firstName": "John",
        "lastName": "Doe",
        "avatarUrl": "https://...",
        "phone": "+1234567890",
        "bio": "Software developer",
        "createdAt": "2026-01-15T10:00:00Z"
    }
}
```

### 3.2 Update Profile
```http
PUT /api/v1/users/profile
Authorization: Bearer {jwt_token}
```

**Request:**
```json
{
    "firstName": "John",
    "lastName": "Doe",
    "phone": "+1234567890",
    "bio": "Senior Software Developer"
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "firstName": "John",
        "lastName": "Doe",
        "message": "Profile updated successfully"
    }
}
```

### 3.3 Get User by ID (Admin)
```http
GET /api/v1/users/{userId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "email": "user@example.com",
        "firstName": "John",
        "lastName": "Doe",
        "isActive": true,
        "createdAt": "2026-01-15T10:00:00Z",
        "lastLoginAt": "2026-08-13T14:30:00Z"
    }
}
```

### 3.4 List Users (Admin)
```http
GET /api/v1/users?page=1&size=20&search=john
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "content": [
            {
                "id": "uuid",
                "email": "user@example.com",
                "firstName": "John",
                "lastName": "Doe",
                "isActive": true,
                "createdAt": "2026-01-15T10:00:00Z"
            }
        ],
        "page": 1,
        "size": 20,
        "totalElements": 150,
        "totalPages": 8
    }
}
```

---

## 4. Project Service APIs

### 4.1 List Projects (Public)
```http
GET /api/v1/projects?page=1&size=20&category=java&tag=spring-boot&sort=latest
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "content": [
            {
                "id": "uuid",
                "title": "Spring Boot E-Commerce",
                "slug": "spring-boot-ecommerce",
                "shortDescription": "Full-stack e-commerce solution",
                "price": 999.00,
                "currency": "INR",
                "thumbnailUrl": "https://...",
                "hasDemoVideo": true,
                "categories": [
                    {"id": "uuid", "name": "Java", "slug": "java"}
                ],
                "tags": [
                    {"id": "uuid", "name": "Spring Boot", "slug": "spring-boot"}
                ],
                "purchaseCount": 150,
                "createdAt": "2026-01-15T10:00:00Z"
            }
        ],
        "page": 1,
        "size": 20,
        "totalElements": 500,
        "totalPages": 25
    }
}
```

### 4.2 Get Project by Slug (Public)
```http
GET /api/v1/projects/{slug}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "title": "Spring Boot E-Commerce",
        "slug": "spring-boot-ecommerce",
        "description": "Full description of the project...",
        "shortDescription": "Full-stack e-commerce solution",
        "price": 999.00,
        "currency": "INR",
        "status": "PUBLISHED",
        "thumbnailUrl": "https://...",
        "demoVideoUrl": "https://youtube.com/watch?v=...",
        "deliveryInstructions": "Download from Google Drive link provided...",
        "metadata": {
            "techStack": ["Java", "Spring Boot", "PostgreSQL"],
            "difficulty": "Intermediate"
        },
        "categories": [
            {"id": "uuid", "name": "Java", "slug": "java"}
        ],
        "tags": [
            {"id": "uuid", "name": "Spring Boot", "slug": "spring-boot"}
        ],
        "screenshots": [
            {"id": "uuid", "imageUrl": "https://...", "caption": "Dashboard"}
        ],
        "viewCount": 1500,
        "purchaseCount": 150,
        "createdAt": "2026-01-15T10:00:00Z"
    }
}
```

### 4.3 Create Project (Admin)
```http
POST /api/v1/projects
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "title": "Spring Boot E-Commerce",
    "description": "Full description...",
    "shortDescription": "Full-stack e-commerce solution",
    "price": 999.00,
    "currency": "INR",
    "categoryIds": ["uuid1", "uuid2"],
    "tagIds": ["uuid3", "uuid4"],
    "demoVideoUrl": "https://youtube.com/watch?v=...",
    "deliveryInstructions": "Download from Google Drive...",
    "metadata": {
        "techStack": ["Java", "Spring Boot"],
        "difficulty": "Intermediate"
    }
}
```

**Response (201):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "title": "Spring Boot E-Commerce",
        "slug": "spring-boot-ecommerce",
        "status": "DRAFT",
        "message": "Project created successfully"
    }
}
```

### 4.4 Update Project (Admin)
```http
PUT /api/v1/projects/{projectId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "title": "Spring Boot E-Commerce Updated",
    "price": 1299.00,
    "description": "Updated description..."
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "title": "Spring Boot E-Commerce Updated",
        "message": "Project updated successfully"
    }
}
```

### 4.5 Delete Project (Admin)
```http
DELETE /api/v1/projects/{projectId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "message": "Project deleted successfully"
}
```

### 4.6 Publish Project (Admin)
```http
POST /api/v1/projects/{projectId}/publish
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "status": "PUBLISHED",
        "publishedAt": "2026-08-13T14:30:00Z",
        "message": "Project published successfully"
    }
}
```

### 4.7 Unpublish Project (Admin)
```http
POST /api/v1/projects/{projectId}/unpublish
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "status": "DRAFT",
        "message": "Project unpublished successfully"
    }
}
```

### 4.8 Archive Project (Admin)
```http
POST /api/v1/projects/{projectId}/archive
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "status": "ARCHIVED",
        "archivedAt": "2026-08-13T14:30:00Z",
        "message": "Project archived successfully"
    }
}
```

---

## 5. Category Service APIs

### 5.1 List Categories (Public)
```http
GET /api/v1/categories
```

**Response (200):**
```json
{
    "success": true,
    "data": [
        {
            "id": "uuid",
            "name": "Java",
            "slug": "java",
            "description": "Java projects",
            "projectCount": 150,
            "isActive": true
        }
    ]
}
```

### 5.2 Create Category (Admin)
```http
POST /api/v1/categories
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "name": "Java",
    "description": "Java projects"
}
```

**Response (201):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "name": "Java",
        "slug": "java",
        "message": "Category created successfully"
    }
}
```

### 5.3 Update Category (Admin)
```http
PUT /api/v1/categories/{categoryId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "name": "Java Updated",
    "description": "Updated description"
}
```

### 5.4 Delete Category (Admin)
```http
DELETE /api/v1/categories/{categoryId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

---

## 6. Tag Service APIs

### 6.1 List Tags (Public)
```http
GET /api/v1/tags?page=1&size=50
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "content": [
            {
                "id": "uuid",
                "name": "Spring Boot",
                "slug": "spring-boot",
                "usageCount": 100
            }
        ],
        "page": 1,
        "size": 50,
        "totalElements": 200,
        "totalPages": 4
    }
}
```

### 6.2 Create Tag (Admin)
```http
POST /api/v1/tags
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "name": "Spring Boot"
}
```

### 6.3 Update Tag (Admin)
```http
PUT /api/v1/tags/{tagId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

### 6.4 Delete Tag (Admin)
```http
DELETE /api/v1/tags/{tagId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

---

## 7. Order Service APIs

### 7.1 Create Order
```http
POST /api/v1/orders
Authorization: Bearer {jwt_token}
```

**Request:**
```json
{
    "projectId": "uuid",
    "paymentMethod": "razorpay"
}
```

**Response (201):**
```json
{
    "success": true,
    "data": {
        "orderId": "uuid",
        "orderNumber": "ORD-2026-0001",
        "totalAmount": 999.00,
        "currency": "INR",
        "razorpayOrderId": "order_xxxxx",
        "status": "PENDING"
    }
}
```

### 7.2 Get Order by ID
```http
GET /api/v1/orders/{orderId}
Authorization: Bearer {jwt_token}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "id": "uuid",
        "orderNumber": "ORD-2026-0001",
        "status": "COMPLETED",
        "totalAmount": 999.00,
        "currency": "INR",
        "items": [
            {
                "id": "uuid",
                "projectId": "uuid",
                "projectTitle": "Spring Boot E-Commerce",
                "projectPrice": 999.00,
                "quantity": 1
            }
        ],
        "payment": {
            "id": "uuid",
            "razorpayPaymentId": "pay_xxxxx",
            "status": "CAPTURED"
        },
        "createdAt": "2026-08-13T14:30:00Z",
        "completedAt": "2026-08-13T14:31:00Z"
    }
}
```

### 7.3 List User Orders
```http
GET /api/v1/orders?page=1&size=20
Authorization: Bearer {jwt_token}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "content": [
            {
                "id": "uuid",
                "orderNumber": "ORD-2026-0001",
                "status": "COMPLETED",
                "totalAmount": 999.00,
                "items": [
                    {
                        "projectTitle": "Spring Boot E-Commerce",
                        "projectPrice": 999.00
                    }
                ],
                "createdAt": "2026-08-13T14:30:00Z"
            }
        ],
        "page": 1,
        "size": 20,
        "totalElements": 5,
        "totalPages": 1
    }
}
```

### 7.4 List All Orders (Admin)
```http
GET /api/v1/admin/orders?page=1&size=20&status=COMPLETED&startDate=2026-01-01&endDate=2026-12-31
Authorization: Bearer {jwt_token}
Role: ADMIN
```

### 7.5 Get Order Details (Admin)
```http
GET /api/v1/admin/orders/{orderId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

### 7.6 Get User Purchase History (Admin)
```http
GET /api/v1/admin/users/{userId}/orders
Authorization: Bearer {jwt_token}
Role: ADMIN
```

---

## 8. Payment Service APIs

### 8.1 Create Razorpay Order
```http
POST /api/v1/payments/create-order
Authorization: Bearer {jwt_token}
```

**Request:**
```json
{
    "orderId": "uuid",
    "amount": 999.00,
    "currency": "INR"
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "razorpayOrderId": "order_xxxxx",
        "amount": 99900,
        "currency": "INR",
        "key": "rzp_test_xxxxx"
    }
}
```

### 8.2 Verify Payment
```http
POST /api/v1/payments/verify
Authorization: Bearer {jwt_token}
```

**Request:**
```json
{
    "razorpayOrderId": "order_xxxxx",
    "razorpayPaymentId": "pay_xxxxx",
    "razorpaySignature": "xxxxx"
}
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "paymentId": "uuid",
        "status": "CAPTURED",
        "message": "Payment verified successfully"
    }
}
```

### 8.3 Get Payment Status
```http
GET /api/v1/payments/{paymentId}
Authorization: Bearer {jwt_token}
```

### 8.4 Razorpay Webhook
```http
POST /api/v1/webhooks/razorpay
X-Razorpay-Signature: xxxxx
```

**Request:**
```json
{
    "event": "payment.captured",
    "payload": {
        "payment": {
            "entity": {
                "id": "pay_xxxxx",
                "order_id": "order_xxxxx",
                "amount": 99900,
                "status": "captured"
            }
        }
    }
}
```

---

## 9. Deliverable Service APIs

### 9.1 Get Project Deliverables
```http
GET /api/v1/projects/{projectId}/deliverables
Authorization: Bearer {jwt_token}
```

**Precondition:** User must have purchased the project

**Response (200):**
```json
{
    "success": true,
    "data": {
        "project": {
            "id": "uuid",
            "title": "Spring Boot E-Commerce",
            "deliveryInstructions": "Download all files from the links below..."
        },
        "deliverables": [
            {
                "id": "uuid",
                "title": "Source Code",
                "description": "Complete source code",
                "googleDriveLink": "https://drive.google.com/...",
                "fileType": "zip",
                "fileSize": 1024000
            }
        ]
    }
}
```

### 9.2 Add Deliverable (Admin)
```http
POST /api/v1/admin/projects/{projectId}/deliverables
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Request:**
```json
{
    "title": "Source Code",
    "description": "Complete source code",
    "googleDriveLink": "https://drive.google.com/...",
    "fileType": "zip"
}
```

### 9.3 Update Deliverable (Admin)
```http
PUT /api/v1/admin/projects/{projectId}/deliverables/{deliverableId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

### 9.4 Delete Deliverable (Admin)
```http
DELETE /api/v1/admin/projects/{projectId}/deliverables/{deliverableId}
Authorization: Bearer {jwt_token}
Role: ADMIN
```

---

## 10. Analytics Service APIs

### 10.1 Get Dashboard Summary (Admin)
```http
GET /api/v1/admin/analytics/dashboard
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "revenue": {
            "total": 150000.00,
            "today": 5000.00,
            "thisWeek": 35000.00,
            "thisMonth": 120000.00,
            "thisYear": 150000.00
        },
        "orders": {
            "total": 500,
            "successful": 480,
            "failed": 15,
            "pending": 5
        },
        "projects": {
            "total": 100,
            "published": 80,
            "draft": 15,
            "archived": 5
        },
        "customers": {
            "total": 350,
            "new": 50,
            "returning": 300
        }
    }
}
```

### 10.2 Get Revenue Report (Admin)
```http
GET /api/v1/admin/analytics/revenue?startDate=2026-01-01&endDate=2026-12-31&groupBy=month
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "period": {
            "startDate": "2026-01-01",
            "endDate": "2026-12-31",
            "groupBy": "month"
        },
        "data": [
            {
                "date": "2026-01",
                "revenue": 12000.00,
                "orders": 40
            },
            {
                "date": "2026-02",
                "revenue": 15000.00,
                "orders": 50
            }
        ],
        "summary": {
            "totalRevenue": 150000.00,
            "totalOrders": 500,
            "averageOrderValue": 300.00
        }
    }
}
```

### 10.3 Get Top Selling Projects (Admin)
```http
GET /api/v1/admin/analytics/projects/top?limit=10&startDate=2026-01-01&endDate=2026-12-31
Authorization: Bearer {jwt_token}
Role: ADMIN
```

**Response (200):**
```json
{
    "success": true,
    "data": [
        {
            "projectId": "uuid",
            "title": "Spring Boot E-Commerce",
            "totalSales": 150,
            "totalRevenue": 149850.00,
            "category": "Java"
        }
    ]
}
```

### 10.4 Get Revenue by Category (Admin)
```http
GET /api/v1/admin/analytics/categories?startDate=2026-01-01&endDate=2026-12-31
Authorization: Bearer {jwt_token}
Role: ADMIN
```

### 10.5 Get Recent Activity (Admin)
```http
GET /api/v1/admin/analytics/activity?limit=20
Authorization: Bearer {jwt_token}
Role: ADMIN
```

---

## 11. Search Service APIs

### 11.1 Search Projects
```http
GET /api/v1/search?q=spring+boot&category=java&tag=spring-boot&minPrice=100&maxPrice=1000&page=1&size=20
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "query": "spring boot",
        "filters": {
            "category": "java",
            "tag": "spring-boot",
            "minPrice": 100,
            "maxPrice": 1000
        },
        "results": {
            "content": [
                {
                    "id": "uuid",
                    "title": "Spring Boot E-Commerce",
                    "slug": "spring-boot-ecommerce",
                    "shortDescription": "Full-stack e-commerce solution",
                    "price": 999.00,
                    "thumbnailUrl": "https://...",
                    "relevanceScore": 0.95
                }
            ],
            "page": 1,
            "size": 20,
            "totalElements": 50,
            "totalPages": 3
        }
    }
}
```

### 11.2 Get Search Suggestions
```http
GET /api/v1/search/suggestions?q=spring
```

**Response (200):**
```json
{
    "success": true,
    "data": {
        "suggestions": [
            "spring boot",
            "spring security",
            "spring cloud"
        ],
        "categories": [
            {"name": "Java", "count": 150}
        ],
        "tags": [
            {"name": "Spring Boot", "count": 100}
        ]
    }
}
```

---

## 12. HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

---

## 13. Rate Limiting

| Endpoint | Limit | Window |
|----------|-------|--------|
| Public APIs | 100 requests | 1 minute |
| Auth APIs | 10 requests | 1 minute |
| Admin APIs | 60 requests | 1 minute |
| Payment APIs | 30 requests | 1 minute |

---

## 14. Pagination

### Query Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | integer | 1 | Page number |
| size | integer | 20 | Items per page |
| sort | string | createdAt | Sort field |
| direction | string | DESC | Sort direction |
