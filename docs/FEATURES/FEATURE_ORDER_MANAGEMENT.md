# Feature: Order Management

## 1. Business Goal
Enable users to purchase projects and manage their order history in the NotePay Marketplace.

## 2. User Flow

### 2.1 Purchase Flow
```
1. User selects a project to purchase
2. User clicks "Buy Now"
3. System creates order
4. System creates Razorpay order
5. User completes payment on Razorpay
6. Razorpay sends payment confirmation
7. System verifies payment
8. System grants access to deliverables
9. User receives confirmation
```

### 2.2 Order History Flow
```
1. User navigates to Orders section
2. System displays list of orders
3. User selects an order
4. System displays order details
5. User can view deliverables (if paid)
```

### 2.3 Admin Order Management Flow
```
1. Admin navigates to order management
2. System displays all orders
3. Admin can search/filter orders
4. Admin selects an order
5. System displays order details
6. Admin can view customer purchases
```

## 3. Service Ownership
- **Primary Service**: Order Service
- **Supporting Services**: Payment Service, Project Service, User Service

## 4. Database Requirements

### 4.1 Tables
| Table | Purpose |
|-------|---------|
| orders | Store order information |
| order_items | Store order line items |
| order_status_history | Track order status changes |

### 4.2 Key Columns
| Table | Column | Type | Description |
|-------|--------|------|-------------|
| orders | id | UUID | Primary key |
| orders | order_number | VARCHAR(50) | Unique order number |
| orders | user_id | UUID | Customer ID |
| orders | status | VARCHAR(50) | Order status |
| orders | total_amount | DECIMAL(10,2) | Order total |

## 5. API Requirements

### 5.1 Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/v1/orders | Create order | User |
| GET | /api/v1/orders/{id} | Get order details | User |
| GET | /api/v1/orders | List user orders | User |
| GET | /api/v1/admin/orders | List all orders | Admin |
| GET | /api/v1/admin/orders/{id} | Get order details (Admin) | Admin |
| GET | /api/v1/admin/users/{userId}/orders | Get user orders | Admin |

## 6. Validation Requirements

### 6.1 Order Creation
| Field | Rules |
|-------|-------|
| projectId | Required, must exist, must be published |
| paymentMethod | Required, must be "razorpay" |

### 6.2 Business Rules
| Rule | Description |
|------|-------------|
| Duplicate purchase | User cannot purchase same project twice |
| Project availability | Project must be published |
| User authentication | User must be logged in |

## 7. Security Requirements

### 7.1 Authorization
| Action | Role Required |
|--------|---------------|
| Create order | USER |
| View own orders | USER |
| View all orders | ADMIN |
| View user orders | ADMIN |

### 7.2 Data Protection
- Users can only view their own orders
- Admin can view all orders
- Order data encrypted at rest
- Payment data never stored locally

## 8. Dependencies

### 8.1 Internal
| Service | Purpose |
|---------|---------|
| Project Service | Get project details |
| Payment Service | Process payment |
| User Service | Get user details |

### 8.2 External
| System | Purpose |
|--------|---------|
| Razorpay | Payment processing |
| PostgreSQL | Data storage |

## 9. Edge Cases

### 9.1 Order Status
| Case | Expected Behavior |
|------|-------------------|
| Payment timeout | Mark order as FAILED |
| Payment failure | Mark order as FAILED |
| Duplicate payment | Idempotent processing |
| Refund | Update order status to REFUNDED |

### 9.2 Business Logic
| Case | Expected Behavior |
|------|-------------------|
| Already purchased | Return 409 Conflict |
| Project not found | Return 404 Not Found |
| Project not published | Return 400 Bad Request |
| Invalid payment | Return 400 Bad Request |

## 10. Error Handling Expectations

### 10.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| ORDER_NOT_FOUND | 404 | Order not found |
| ORDER_ALREADY_EXISTS | 409 | Already purchased this project |
| PROJECT_NOT_FOUND | 404 | Project not found |
| PROJECT_NOT_PUBLISHED | 400 | Project not available |
| PAYMENT_FAILED | 400 | Payment processing failed |

## 11. Acceptance Criteria

### 11.1 Order Creation
- [ ] User can create order for published project
- [ ] System validates project availability
- [ ] System checks for duplicate purchases
- [ ] System creates order in PENDING status
- [ ] System returns Razorpay order details

### 11.2 Payment Processing
- [ ] System verifies payment signature
- [ ] System updates order status on success
- [ ] System updates order status on failure
- [ ] System handles webhook events
- [ ] System is idempotent for duplicate payments

### 11.3 Order History
- [ ] User can view all their orders
- [ ] User can view order details
- [ ] User can view deliverables for paid orders
- [ ] Admin can view all orders
- [ ] Admin can search/filter orders

### 11.4 Deliverable Access
- [ ] User can access deliverables after payment
- [ ] System validates purchase before granting access
- [ ] Deliverables only visible for paid orders
- [ ] Access persists across sessions

## 12. Success Criteria

### 12.1 Technical
- [ ] Order creation completes in < 500ms
- [ ] Payment verification completes in < 1s
- [ ] Order history loads in < 300ms
- [ ] System handles 100+ concurrent orders
- [ ] Zero duplicate orders

### 12.2 Business
- [ ] Payment success rate > 99%
- [ ] Order completion rate > 95%
- [ ] Customer satisfaction > 4.5/5
- [ ] Zero data loss

### 12.3 Quality
- [ ] Unit test coverage > 80%
- [ ] Integration test coverage > 70%
- [ ] All edge cases handled
- [ ] Documentation complete
