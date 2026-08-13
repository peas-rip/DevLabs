# Feature: Deliverable Access

## 1. Business Goal
Enable users to access purchased project deliverables securely in the NotePay Marketplace.

## 2. User Flow

### 2.1 Access Deliverables Flow
```
1. User navigates to Orders section
2. System displays list of purchased projects
3. User selects a project
4. System validates purchase
5. System displays deliverables
6. User clicks on deliverable link
7. User accesses Google Drive content
```

### 2.2 View Delivery Instructions Flow
```
1. User selects a purchased project
2. System displays delivery instructions
3. User reads instructions
4. User follows instructions to access content
```

## 3. Service Ownership
- **Primary Service**: Project Service
- **Supporting Services**: Order Service

## 4. Database Requirements

### 4.1 Tables
| Table | Purpose |
|-------|---------|
| project_deliverables | Store deliverable links |
| orders | Verify purchase status |
| order_items | Link orders to projects |

### 4.2 Key Columns
| Table | Column | Type | Description |
|-------|--------|------|-------------|
| project_deliverables | id | UUID | Primary key |
| project_deliverables | project_id | UUID | Associated project |
| project_deliverables | title | VARCHAR(255) | Deliverable title |
| project_deliverables | google_drive_link | VARCHAR(500) | Google Drive URL |
| orders | status | VARCHAR(50) | Order status |

## 5. API Requirements

### 5.1 Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /api/v1/projects/{id}/deliverables | Get project deliverables | User (purchased) |
| GET | /api/v1/orders | List purchased projects | User |

## 6. Validation Requirements

### 6.1 Access Control
| Rule | Description |
|------|-------------|
| Purchase required | User must have purchased project |
| Order completed | Order status must be COMPLETED |
| User match | User must be order owner |

### 6.2 Deliverable Access
| Rule | Description |
|------|-------------|
| Valid link | Google Drive link must be valid |
| Link active | Link must not be expired |
| Access granted | User has access to content |

## 7. Security Requirements

### 7.1 Access Control
- Validate purchase before granting access
- Users can only access their own purchases
- Deliverables not exposed publicly
- Audit logging for access

### 7.2 Data Protection
- Google Drive links encrypted at rest
- Access tokens not logged
- Secure link generation

### 7.3 Link Security
- Use Google Drive sharing settings
- Restrict access to specific users
- Set appropriate expiry dates

## 8. Dependencies

### 8.1 Internal
| Service | Purpose |
|---------|---------|
| Order Service | Verify purchase status |

### 8.2 External
| System | Purpose |
|--------|---------|
| Google Drive | Content storage |
| PostgreSQL | Data storage |

## 9. Edge Cases

### 9.1 Access Control
| Case | Expected Behavior |
|------|-------------------|
| Not purchased | Return 403 Forbidden |
| Order pending | Return 403 Forbidden |
| Order failed | Return 403 Forbidden |
| Expired link | Return error message |

### 9.2 Deliverables
| Case | Expected Behavior |
|------|-------------------|
| No deliverables | Return empty array |
| Invalid link | Log error, return message |
| Link expired | Notify admin |

## 10. Error Handling Expectations

### 10.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| NOT_PURCHASED | 403 | Project not purchased |
| ORDER_NOT_COMPLETED | 403 | Order not completed |
| DELIVERABLE_NOT_FOUND | 404 | Deliverable not found |
| INVALID_LINK | 400 | Invalid Google Drive link |

## 11. Acceptance Criteria

### 11.1 Access Control
- [ ] System validates purchase before granting access
- [ ] Users can only access their own purchases
- [ ] Deliverables not exposed publicly
- [ ] Access logged for audit

### 11.2 Deliverables
- [ ] System displays all deliverables for project
- [ ] System displays delivery instructions
- [ ] System displays Google Drive links
- [ ] Links open correct content

### 11.3 Error Handling
- [ ] System returns appropriate errors
- [ ] System provides clear error messages
- [ ] System logs all access attempts

### 11.4 User Experience
- [ ] Deliverables load quickly
- [ ] Links open in new tab
- [ ] Instructions are clear
- [ ] Navigation is intuitive

## 12. Success Criteria

### 12.1 Technical
- [ ] Deliverables load in < 300ms
- [ ] Link validation completes in < 100ms
- [ ] System handles 100+ concurrent accesses
- [ ] Zero unauthorized access

### 12.2 Business
- [ ] Users can access all purchased content
- [ ] No content leaks
- [ ] Customer satisfaction > 4.5/5
- [ ] Zero support tickets for access issues

### 12.3 Quality
- [ ] Unit test coverage > 80%
- [ ] Integration test coverage > 70%
- [ ] All edge cases handled
- [ ] Documentation complete
