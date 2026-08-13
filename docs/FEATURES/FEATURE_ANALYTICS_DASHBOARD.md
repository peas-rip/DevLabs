# Feature: Analytics Dashboard

## 1. Business Goal
Enable admins to view sales analytics, revenue reports, and business insights in the NotePay Marketplace.

## 2. User Flow

### 2.1 Dashboard Flow
```
1. Admin navigates to dashboard
2. System displays revenue metrics
3. System displays order metrics
4. System displays project metrics
5. System displays customer metrics
6. System displays recent activity
```

### 2.2 Revenue Report Flow
```
1. Admin navigates to revenue reports
2. Admin selects date range
3. Admin selects grouping (daily, weekly, monthly)
4. System displays revenue chart
5. System displays revenue summary
```

### 2.3 Project Analytics Flow
```
1. Admin navigates to project analytics
2. System displays top selling projects
3. System displays lowest selling projects
4. System displays revenue by project
5. Admin can filter by date range
```

## 3. Service Ownership
- **Primary Service**: Analytics Service
- **Supporting Services**: Order Service, User Service, Project Service

## 4. Database Requirements

### 4.1 Tables
| Table | Purpose |
|-------|---------|
| daily_revenue | Store daily revenue aggregations |
| project_analytics | Store project metrics |
| category_analytics | Store category metrics |
| user_activity | Store user activity |

### 4.2 Key Columns
| Table | Column | Type | Description |
|-------|--------|------|-------------|
| daily_revenue | date | DATE | Revenue date |
| daily_revenue | total_revenue | DECIMAL(12,2) | Total revenue |
| daily_revenue | order_count | INTEGER | Number of orders |
| project_analytics | project_id | UUID | Project ID |
| project_analytics | view_count | INTEGER | View count |
| project_analytics | purchase_count | INTEGER | Purchase count |

## 5. API Requirements

### 5.1 Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /api/v1/admin/analytics/dashboard | Get dashboard summary | Admin |
| GET | /api/v1/admin/analytics/revenue | Get revenue report | Admin |
| GET | /api/v1/admin/analytics/projects/top | Get top projects | Admin |
| GET | /api/v1/admin/analytics/projects/lowest | Get lowest projects | Admin |
| GET | /api/v1/admin/analytics/categories | Get category analytics | Admin |
| GET | /api/v1/admin/analytics/activity | Get recent activity | Admin |

## 6. Validation Requirements

### 6.1 Query Parameters
| Parameter | Rules |
|-----------|-------|
| startDate | Optional, valid date |
| endDate | Optional, valid date, after startDate |
| groupBy | Optional, daily/weekly/monthly |
| limit | Optional, min 1, max 100, default 10 |

### 6.2 Date Range
| Rule | Description |
|------|-------------|
| Maximum range | 1 year |
| Default range | Last 30 days |
| Invalid range | Use default |

## 7. Security Requirements

### 7.1 Authorization
| Action | Role Required |
|--------|---------------|
| View dashboard | ADMIN |
| View revenue reports | ADMIN |
| View project analytics | ADMIN |

### 7.2 Data Protection
- Only admins can access analytics
- Sensitive data masked in logs
- Audit logging enabled

## 8. Dependencies

### 8.1 Internal
| Service | Purpose |
|---------|---------|
| Order Service | Get order data |
| User Service | Get user data |
| Project Service | Get project data |

### 8.2 External
| System | Purpose |
|--------|---------|
| PostgreSQL | Data storage |
| RabbitMQ | Event consumption |

## 9. Edge Cases

### 9.1 Data Aggregation
| Case | Expected Behavior |
|------|-------------------|
| No data | Return zero values |
| Partial data | Aggregate available data |
| Large date range | Optimize queries |
| Real-time updates | Use event-driven updates |

### 9.2 Performance
| Case | Expected Behavior |
|------|-------------------|
| Large dataset | Use pagination |
| Slow queries | Use caching |
| High traffic | Use read replicas |

## 10. Error Handling Expectations

### 10.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| INVALID_DATE_RANGE | 400 | Invalid date range |
| ANALYTICS_UNAVAILABLE | 503 | Analytics service error |
| DATA_NOT_FOUND | 404 | No data available |

## 11. Acceptance Criteria

### 11.1 Dashboard
- [ ] Admin can view total revenue
- [ ] Admin can view daily/weekly/monthly revenue
- [ ] Admin can view total orders
- [ ] Admin can view successful/failed orders
- [ ] Admin can view total projects
- [ ] Admin can view published/draft/archived projects
- [ ] Admin can view total customers
- [ ] Admin can view new/returning customers

### 11.2 Revenue Reports
- [ ] Admin can view revenue by date range
- [ ] Admin can group by daily/weekly/monthly
- [ ] Admin can view revenue chart
- [ ] Admin can view revenue summary
- [ ] Admin can export data

### 11.3 Project Analytics
- [ ] Admin can view top selling projects
- [ ] Admin can view lowest selling projects
- [ ] Admin can view revenue by project
- [ ] Admin can filter by date range
- [ ] Admin can view project performance

### 11.4 Category Analytics
- [ ] Admin can view revenue by category
- [ ] Admin can view projects by category
- [ ] Admin can view purchases by category
- [ ] Admin can filter by date range

### 11.5 Recent Activity
- [ ] Admin can view recent orders
- [ ] Admin can view recent purchases
- [ ] Admin can view recent customers
- [ ] Activity updates in real-time

## 12. Success Criteria

### 12.1 Technical
- [ ] Dashboard loads in < 500ms
- [ ] Reports load in < 1s
- [ ] Charts render in < 2s
- [ ] System handles 10+ concurrent admins
- [ ] Data accuracy > 99%

### 12.2 Business
- [ ] Admin can make data-driven decisions
- [ ] Revenue tracking is accurate
- [ ] Project performance is visible
- [ ] Customer insights are available

### 12.3 Quality
- [ ] Unit test coverage > 80%
- [ ] Integration test coverage > 70%
- [ ] All edge cases handled
- [ ] Documentation complete
