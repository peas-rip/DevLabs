# NotePay Marketplace - Feature to Service Mapping

## 1. Overview

This document maps every feature to exactly one owning service. Each feature has clear ownership to avoid ambiguity and ensure independent development.

---

## 2. Feature Ownership Matrix

| Feature | Owning Service | Supporting Services |
|---------|---------------|---------------------|
| User Registration | Auth Service | User Service, Notification Service |
| User Login | Auth Service | - |
| User Logout | Auth Service | - |
| Password Reset | Auth Service | Notification Service |
| Token Refresh | Auth Service | - |
| User Profile Management | User Service | - |
| User List (Admin) | User Service | - |
| Project CRUD | Project Service | Search Service, Catalog Service |
| Project Publishing | Project Service | Search Service, Analytics Service |
| Project Archiving | Project Service | Search Service |
| Category Management | Catalog Service | - |
| Tag Management | Catalog Service | - |
| Order Creation | Order Service | Project Service, Payment Service |
| Order Status Tracking | Order Service | - |
| Order History | Order Service | - |
| Order List (Admin) | Order Service | - |
| Payment Processing | Payment Service | Order Service, Notification Service |
| Razorpay Webhook | Webhook Service | Payment Service |
| Payment Verification | Payment Service | Order Service |
| Search Projects | Search Service | Project Service, Catalog Service |
| Search Suggestions | Search Service | Project Service, Catalog Service |
| Analytics Dashboard | Analytics Service | Order Service, User Service, Project Service |
| Revenue Reports | Analytics Service | Order Service |
| Project Analytics | Analytics Service | Project Service, Order Service |
| Deliverable Access | Project Service | Order Service |
| Deliverable Management | Project Service | - |

---

## 3. Detailed Feature Mapping

### 3.1 Authentication Features

#### FEATURE: User Registration
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Auth Service |
| **Business Goal** | Allow users to create accounts |
| **User Flow** | Register → Email Verification → Login |
| **API Endpoint** | POST /api/v1/auth/register |
| **Database** | auth_db (users, user_roles) |
| **Events Produced** | UserRegistered |
| **Events Consumed** | None |
| **Dependencies** | User Service (create profile), Notification Service (send verification) |

#### FEATURE: User Login
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Auth Service |
| **Business Goal** | Authenticate users and issue tokens |
| **User Flow** | Login → Receive JWT → Access APIs |
| **API Endpoint** | POST /api/v1/auth/login |
| **Database** | auth_db (users, refresh_tokens) |
| **Events Produced** | UserLoggedIn |
| **Events Consumed** | None |
| **Dependencies** | Keycloak (OAuth2 provider) |

#### FEATURE: Password Reset
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Auth Service |
| **Business Goal** | Allow users to reset forgotten passwords |
| **User Flow** | Request Reset → Email Link → Set New Password |
| **API Endpoint** | POST /api/v1/auth/password/reset-request |
| **Database** | auth_db (users) |
| **Events Produced** | PasswordResetRequested |
| **Events Consumed** | None |
| **Dependencies** | Notification Service (send reset email) |

---

### 3.2 User Features

#### FEATURE: User Profile Management
| Attribute | Value |
|-----------|-------|
| **Owning Service** | User Service |
| **Business Goal** | Allow users to manage their profiles |
| **User Flow** | View Profile → Edit → Save |
| **API Endpoint** | GET/PUT /api/v1/users/profile |
| **Database** | user_db (user_profiles) |
| **Events Produced** | UserProfileUpdated |
| **Events Consumed** | UserRegistered |
| **Dependencies** | None |

#### FEATURE: User List (Admin)
| Attribute | Value |
|-----------|-------|
| **Owning Service** | User Service |
| **Business Goal** | Allow admins to view all users |
| **User Flow** | Admin Dashboard → Users → View/List |
| **API Endpoint** | GET /api/v1/admin/users |
| **Database** | user_db (user_profiles) |
| **Events Produced** | None |
| **Events Consumed** | None |
| **Dependencies** | Auth Service (role verification) |

---

### 3.3 Project Features

#### FEATURE: Project CRUD
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Project Service |
| **Business Goal** | Allow admins to manage projects |
| **User Flow** | Create → Edit → Publish |
| **API Endpoint** | POST/PUT/DELETE /api/v1/projects |
| **Database** | project_db (projects, project_deliverables, project_screenshots) |
| **Events Produced** | ProjectCreated, ProjectUpdated, ProjectDeleted |
| **Events Consumed** | None |
| **Dependencies** | Catalog Service (categories, tags) |

#### FEATURE: Project Publishing
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Project Service |
| **Business Goal** | Make projects visible in marketplace |
| **User Flow** | Draft → Publish → Live |
| **API Endpoint** | POST /api/v1/projects/{id}/publish |
| **Database** | project_db (projects) |
| **Events Produced** | ProjectPublished |
| **Events Consumed** | None |
| **Dependencies** | Search Service (index project), Analytics Service (track) |

#### FEATURE: Project Archiving
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Project Service |
| **Business Goal** | Hide projects from marketplace |
| **User Flow** | Published → Archive → Hidden |
| **API Endpoint** | POST /api/v1/projects/{id}/archive |
| **Database** | project_db (projects) |
| **Events Produced** | ProjectArchived |
| **Events Consumed** | None |
| **Dependencies** | Search Service (remove from index) |

---

### 3.4 Catalog Features

#### FEATURE: Category Management
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Catalog Service |
| **Business Goal** | Organize projects by category |
| **User Flow** | Create Category → Assign to Projects |
| **API Endpoint** | POST/PUT/DELETE /api/v1/categories |
| **Database** | catalog_db (categories) |
| **Events Produced** | CategoryCreated, CategoryUpdated, CategoryDeleted |
| **Events Consumed** | None |
| **Dependencies** | None |

#### FEATURE: Tag Management
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Catalog Service |
| **Business Goal** | Enable project tagging for discovery |
| **User Flow** | Create Tag → Assign to Projects |
| **API Endpoint** | POST/PUT/DELETE /api/v1/tags |
| **Database** | catalog_db (tags) |
| **Events Produced** | TagCreated, TagUpdated, TagDeleted |
| **Events Consumed** | None |
| **Dependencies** | None |

---

### 3.5 Order Features

#### FEATURE: Order Creation
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Order Service |
| **Business Goal** | Process project purchases |
| **User Flow** | Select Project → Create Order → Payment |
| **API Endpoint** | POST /api/v1/orders |
| **Database** | order_db (orders, order_items) |
| **Events Produced** | OrderCreated |
| **Events Consumed** | PaymentCompleted, PaymentFailed |
| **Dependencies** | Project Service (get project details), Payment Service (process payment) |

#### FEATURE: Order Status Tracking
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Order Service |
| **Business Goal** | Track order lifecycle |
| **User Flow** | View Order → See Status |
| **API Endpoint** | GET /api/v1/orders/{id} |
| **Database** | order_db (orders, order_status_history) |
| **Events Produced** | OrderStatusChanged |
| **Events Consumed** | PaymentCompleted, PaymentFailed |
| **Dependencies** | None |

#### FEATURE: Order History
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Order Service |
| **Business Goal** | Allow users to view purchase history |
| **User Flow** | Orders → View History → Details |
| **API Endpoint** | GET /api/v1/orders |
| **Database** | order_db (orders, order_items) |
| **Events Produced** | None |
| **Events Consumed** | None |
| **Dependencies** | None |

---

### 3.6 Payment Features

#### FEATURE: Payment Processing
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Payment Service |
| **Business Goal** | Process payments via Razorpay |
| **User Flow** | Create Order → Razorpay → Verify → Complete |
| **API Endpoint** | POST /api/v1/payments/create-order, POST /api/v1/payments/verify |
| **Database** | payment_db (payments) |
| **Events Produced** | PaymentCompleted, PaymentFailed |
| **Events Consumed** | OrderCreated |
| **Dependencies** | Razorpay SDK, Order Service |

#### FEATURE: Razorpay Webhook
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Webhook Service |
| **Business Goal** | Handle Razorpay webhook events |
| **User Flow** | Razorpay Event → Webhook → Process |
| **API Endpoint** | POST /api/v1/webhooks/razorpay |
| **Database** | payment_db (webhook_logs) |
| **Events Produced** | WebhookReceived |
| **Events Consumed** | None |
| **Dependencies** | Payment Service |

#### FEATURE: Payment Verification
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Payment Service |
| **Business Goal** | Verify payment authenticity |
| **User Flow** | Receive Payment → Verify Signature → Confirm |
| **API Endpoint** | POST /api/v1/payments/verify |
| **Database** | payment_db (payments) |
| **Events Produced** | PaymentCompleted, PaymentFailed |
| **Events Consumed** | None |
| **Dependencies** | Razorpay SDK |

---

### 3.7 Search Features

#### FEATURE: Search Projects
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Search Service |
| **Business Goal** | Enable project discovery |
| **User Flow** | Enter Query → View Results → Filter |
| **API Endpoint** | GET /api/v1/search |
| **Database** | search_db (search_index) |
| **Events Produced** | None |
| **Events Consumed** | ProjectPublished, ProjectArchived, CategoryCreated, TagCreated |
| **Dependencies** | Project Service, Catalog Service |

#### FEATURE: Search Suggestions
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Search Service |
| **Business Goal** | Provide search autocomplete |
| **User Flow** | Type → See Suggestions → Select |
| **API Endpoint** | GET /api/v1/search/suggestions |
| **Database** | search_db (search_index) |
| **Events Produced** | None |
| **Events Consumed** | None |
| **Dependencies** | None |

---

### 3.8 Analytics Features

#### FEATURE: Analytics Dashboard
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Analytics Service |
| **Business Goal** | Provide sales insights to admin |
| **User Flow** | Admin Dashboard → View Metrics |
| **API Endpoint** | GET /api/v1/admin/analytics/dashboard |
| **Database** | analytics_db (daily_revenue, project_analytics, category_analytics) |
| **Events Produced** | None |
| **Events Consumed** | OrderCreated, PaymentCompleted, UserRegistered, ProjectPublished |
| **Dependencies** | Order Service, User Service, Project Service |

#### FEATURE: Revenue Reports
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Analytics Service |
| **Business Goal** | Track revenue over time |
| **User Flow** | Reports → Select Period → View Data |
| **API Endpoint** | GET /api/v1/admin/analytics/revenue |
| **Database** | analytics_db (daily_revenue) |
| **Events Produced** | None |
| **Events Consumed** | PaymentCompleted |
| **Dependencies** | None |

#### FEATURE: Project Analytics
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Analytics Service |
| **Business Goal** | Track project performance |
| **User Flow** | Analytics → Projects → View Stats |
| **API Endpoint** | GET /api/v1/admin/analytics/projects/top |
| **Database** | analytics_db (project_analytics) |
| **Events Produced** | None |
| **Events Consumed** | ProjectPublished, PaymentCompleted |
| **Dependencies** | None |

---

### 3.9 Deliverable Features

#### FEATURE: Deliverable Access
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Project Service |
| **Business Goal** | Provide access to purchased deliverables |
| **User Flow** | Orders → Select Project → View Links |
| **API Endpoint** | GET /api/v1/projects/{id}/deliverables |
| **Database** | project_db (project_deliverables) |
| **Events Produced** | None |
| **Events Consumed** | None |
| **Dependencies** | Order Service (verify purchase) |

#### FEATURE: Deliverable Management
| Attribute | Value |
|-----------|-------|
| **Owning Service** | Project Service |
| **Business Goal** | Allow admins to manage deliverables |
| **User Flow** | Edit Project → Add/Update Deliverables |
| **API Endpoint** | POST/PUT/DELETE /api/v1/admin/projects/{id}/deliverables |
| **Database** | project_db (project_deliverables) |
| **Events Produced** | None |
| **Events Consumed** | None |
| **Dependencies** | None |

---

## 4. Event Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Event Flow                                      │
└─────────────────────────────────────────────────────────────────────────────┘

User Registration Flow:
Auth Service ──(UserRegistered)──► User Service
Auth Service ──(UserRegistered)──► Notification Service
Auth Service ──(UserRegistered)──► Analytics Service

Project Publishing Flow:
Project Service ──(ProjectPublished)──► Search Service
Project Service ──(ProjectPublished)──► Analytics Service

Order Creation Flow:
Order Service ──(OrderCreated)──► Payment Service
Order Service ──(OrderCreated)──► Notification Service

Payment Completion Flow:
Payment Service ──(PaymentCompleted)──► Order Service
Payment Service ──(PaymentCompleted)──► Notification Service
Payment Service ──(PaymentCompleted)──► Analytics Service

Payment Failure Flow:
Payment Service ──(PaymentFailed)──► Order Service
Payment Service ──(PaymentFailed)──► Notification Service
```

---

## 5. Service Dependencies Summary

| Service | Depends On |
|---------|------------|
| Auth Service | Keycloak |
| User Service | Auth Service |
| Project Service | Catalog Service, Search Service |
| Order Service | Project Service, Payment Service |
| Payment Service | Razorpay SDK |
| Analytics Service | Order Service, User Service, Project Service |
| Catalog Service | None |
| Search Service | Project Service, Catalog Service |
| Notification Service | Auth Service, Order Service, Payment Service |
| Webhook Service | Payment Service |

---

## 6. Independent Development Enablement

### 6.1 Service Independence
Each service can be developed independently because:
- Clear API contracts
- Event-driven communication
- Database per service
- No shared database access

### 6.2 Parallel Development
Services can be developed in parallel:
- **Phase 1**: Auth, User, Catalog (no interdependencies)
- **Phase 2**: Project (depends on Catalog)
- **Phase 3**: Order, Payment (depends on Project)
- **Phase 4**: Analytics, Search, Notification (depends on events)

### 6.3 Testing Independence
Each service can be tested independently:
- Unit tests for business logic
- Integration tests for API endpoints
- Contract tests for API validation
- Mock external dependencies
