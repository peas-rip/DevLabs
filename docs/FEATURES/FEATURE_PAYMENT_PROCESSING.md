# Feature: Payment Processing

## 1. Business Goal
Enable secure payment processing for project purchases using Razorpay in the NotePay Marketplace.

## 2. User Flow

### 2.1 Payment Flow
```
1. User initiates purchase
2. System creates order
3. System creates Razorpay order
4. User redirected to Razorpay
5. User completes payment
6. Razorpay processes payment
7. Razorpay sends webhook to system
8. System verifies payment
9. System updates order status
10. System grants access to deliverables
```

### 2.2 Payment Verification Flow
```
1. Frontend receives payment confirmation
2. Frontend sends payment details to backend
3. Backend verifies payment signature
4. Backend updates payment status
5. Backend updates order status
6. Backend returns success response
```

### 2.3 Webhook Processing Flow
```
1. Razorpay sends webhook event
2. Webhook Service receives event
3. Webhook Service validates signature
4. Webhook Service processes event
5. Webhook Service updates payment status
6. Webhook Service updates order status
```

## 3. Service Ownership
- **Primary Service**: Payment Service
- **Supporting Services**: Webhook Service, Order Service

## 4. Database Requirements

### 4.1 Tables
| Table | Purpose |
|-------|---------|
| payments | Store payment information |
| payment_refunds | Store refund information |
| webhook_logs | Store webhook events |

### 4.2 Key Columns
| Table | Column | Type | Description |
|-------|--------|------|-------------|
| payments | id | UUID | Primary key |
| payments | order_id | UUID | Associated order |
| payments | razorpay_order_id | VARCHAR(100) | Razorpay order ID |
| payments | razorpay_payment_id | VARCHAR(100) | Razorpay payment ID |
| payments | amount | DECIMAL(10,2) | Payment amount |
| payments | status | VARCHAR(50) | Payment status |

## 5. API Requirements

### 5.1 Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/v1/payments/create-order | Create Razorpay order | User |
| POST | /api/v1/payments/verify | Verify payment | User |
| GET | /api/v1/payments/{id} | Get payment status | User |
| POST | /api/v1/webhooks/razorpay | Razorpay webhook | None |

## 6. Validation Requirements

### 6.1 Payment Creation
| Field | Rules |
|-------|-------|
| orderId | Required, must exist |
| amount | Required, must match order total |
| currency | Required, must be "INR" |

### 6.2 Payment Verification
| Field | Rules |
|-------|-------|
| razorpayOrderId | Required, must match |
| razorpayPaymentId | Required, must exist |
| razorpaySignature | Required, must be valid |

## 7. Security Requirements

### 7.1 Payment Security
- Never store card details
- Verify payment signatures
- Use HTTPS for all communications
- Validate webhook signatures

### 7.2 Data Protection
- Payment data encrypted at rest
- PCI compliance requirements
- Secure key management
- Audit logging

### 7.3 Razorpay Integration
- Use test mode for development
- Use live mode for production
- Store API keys in Secrets Manager
- Validate all webhook events

## 8. Dependencies

### 8.1 Internal
| Service | Purpose |
|---------|---------|
| Order Service | Get order details, update status |
| Webhook Service | Process webhook events |

### 8.2 External
| System | Purpose |
|--------|---------|
| Razorpay | Payment processing |
| PostgreSQL | Data storage |

## 9. Edge Cases

### 9.1 Payment Status
| Case | Expected Behavior |
|------|-------------------|
| Payment timeout | Mark as FAILED |
| Payment failure | Mark as FAILED |
| Duplicate payment | Idempotent processing |
| Refund requested | Create refund record |

### 9.2 Webhook Events
| Case | Expected Behavior |
|------|-------------------|
| Invalid signature | Reject webhook |
| Duplicate event | Idempotent processing |
| Event out of order | Process in order |
| Unknown event | Log and ignore |

## 10. Error Handling Expectations

### 10.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| PAYMENT_FAILED | 400 | Payment processing failed |
| INVALID_SIGNATURE | 400 | Invalid payment signature |
| PAYMENT_NOT_FOUND | 404 | Payment not found |
| ORDER_NOT_FOUND | 404 | Order not found |
| RAZORPAY_ERROR | 500 | Razorpay API error |

## 11. Acceptance Criteria

### 11.1 Payment Creation
- [ ] System creates Razorpay order
- [ ] System returns order details to frontend
- [ ] System stores payment record
- [ ] System handles Razorpay errors

### 11.2 Payment Verification
- [ ] System verifies payment signature
- [ ] System updates payment status
- [ ] System updates order status
- [ ] System grants access to deliverables
- [ ] System handles verification failures

### 11.3 Webhook Processing
- [ ] System receives webhook events
- [ ] System validates webhook signature
- [ ] System processes events idempotently
- [ ] System updates payment status
- [ ] System updates order status
- [ ] System logs all webhook events

### 11.4 Error Handling
- [ ] System handles payment failures gracefully
- [ ] System provides clear error messages
- [ ] System logs all errors
- [ ] System notifies admin of failures

## 12. Success Criteria

### 12.1 Technical
- [ ] Payment creation completes in < 1s
- [ ] Payment verification completes in < 1s
- [ ] Webhook processing completes in < 2s
- [ ] System handles 100+ concurrent payments
- [ ] Zero payment data loss

### 12.2 Business
- [ ] Payment success rate > 99%
- [ ] Webhook processing success rate > 99%
- [ ] Customer satisfaction > 4.5/5
- [ ] Zero fraudulent transactions

### 12.3 Quality
- [ ] Unit test coverage > 80%
- [ ] Integration test coverage > 70%
- [ ] All edge cases handled
- [ ] Documentation complete
