# Feature: Project Management

## 1. Business Goal
Enable admins to create, manage, and publish software projects in the NotePay Marketplace.

## 2. User Flow

### 2.1 Create Project Flow
```
1. Admin navigates to project management
2. Admin clicks "Create Project"
3. Admin enters project details (title, description, price, etc.)
4. Admin selects category and tags
5. Admin adds deliverables (Google Drive links)
6. Admin saves project as draft
7. Project is created in DRAFT status
```

### 2.2 Publish Project Flow
```
1. Admin selects draft project
2. Admin reviews project details
3. Admin clicks "Publish"
4. System validates project completeness
5. System changes status to PUBLISHED
6. Project appears in marketplace
7. Project is indexed for search
```

### 2.3 Archive Project Flow
```
1. Admin selects published project
2. Admin clicks "Archive"
3. System changes status to ARCHIVED
4. Project is removed from marketplace
5. Project is removed from search index
6. Existing purchasers retain access
```

## 3. Service Ownership
- **Primary Service**: Project Service
- **Supporting Services**: Catalog Service, Search Service, Analytics Service

## 4. Database Requirements

### 4.1 Tables
| Table | Purpose |
|-------|---------|
| projects | Store project metadata |
| project_categories | Map projects to categories |
| project_tags | Map projects to tags |
| project_deliverables | Store deliverable links |
| project_screenshots | Store screenshot metadata |

### 4.2 Key Columns
| Table | Column | Type | Description |
|-------|--------|------|-------------|
| projects | id | UUID | Primary key |
| projects | title | VARCHAR(255) | Project title |
| projects | slug | VARCHAR(255) | URL-friendly identifier |
| projects | price | DECIMAL(10,2) | Project price |
| projects | status | VARCHAR(50) | DRAFT, PUBLISHED, ARCHIVED |
| projects | visibility | VARCHAR(50) | PUBLIC, PRIVATE |

## 5. API Requirements

### 5.1 Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/v1/projects | Create project | Admin |
| PUT | /api/v1/projects/{id} | Update project | Admin |
| DELETE | /api/v1/projects/{id} | Delete project | Admin |
| POST | /api/v1/projects/{id}/publish | Publish project | Admin |
| POST | /api/v1/projects/{id}/unpublish | Unpublish project | Admin |
| POST | /api/v1/projects/{id}/archive | Archive project | Admin |
| POST | /api/v1/projects/{id}/restore | Restore project | Admin |
| GET | /api/v1/projects | List projects | Public |
| GET | /api/v1/projects/{slug} | Get project by slug | Public |

## 6. Validation Requirements

### 6.1 Project Creation
| Field | Rules |
|-------|-------|
| title | Required, 3-255 chars |
| description | Required, min 50 chars |
| price | Required, min 0 |
| categoryIds | Required, at least one |
| tagIds | Optional |

### 6.2 Publishing
| Rule | Description |
|------|-------------|
| title | Must be set |
| description | Must be set |
| price | Must be > 0 |
| categoryIds | Must have at least one |
| deliverables | Must have at least one |

## 7. Security Requirements

### 7.1 Authorization
| Action | Role Required |
|--------|---------------|
| Create project | ADMIN |
| Update project | ADMIN |
| Delete project | ADMIN |
| Publish project | ADMIN |
| View projects | PUBLIC |

### 7.2 Data Protection
- Only admins can modify projects
- Draft projects not visible to public
- Archived projects not visible to public
- Deliverables only accessible after purchase

## 8. Dependencies

### 8.1 Internal
| Service | Purpose |
|---------|---------|
| Catalog Service | Get categories and tags |
| Search Service | Index published projects |
| Analytics Service | Track project metrics |

### 8.2 External
| System | Purpose |
|--------|---------|
| S3 | Store thumbnails and screenshots |
| PostgreSQL | Data storage |

## 9. Edge Cases

### 9.1 Project Status
| Case | Expected Behavior |
|------|-------------------|
| Publish incomplete project | Return 400 Bad Request |
| Archive project with orders | Allow archive, orders remain accessible |
| Delete project with orders | Return 409 Conflict |
| Restore archived project | Change status to DRAFT |

### 9.2 Content
| Case | Expected Behavior |
|------|-------------------|
| Duplicate title | Generate unique slug |
| Invalid category ID | Return 400 Bad Request |
| Invalid tag ID | Return 400 Bad Request |
| Invalid Google Drive link | Return 400 Bad Request |

## 10. Error Handling Expectations

### 10.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| PROJECT_NOT_FOUND | 404 | Project not found |
| PROJECT_INVALID | 400 | Invalid project data |
| PROJECT_NOT_PUBLISHABLE | 400 | Project cannot be published |
| CATEGORY_NOT_FOUND | 404 | Category not found |
| TAG_NOT_FOUND | 404 | Tag not found |

## 11. Acceptance Criteria

### 11.1 Create Project
- [ ] Admin can create project with valid data
- [ ] System validates all required fields
- [ ] System generates unique slug from title
- [ ] System saves project in DRAFT status
- [ ] System returns created project

### 11.2 Update Project
- [ ] Admin can update any project field
- [ ] System validates updated data
- [ ] System updates slug if title changes
- [ ] System updates updated_at timestamp

### 11.3 Publish Project
- [ ] Admin can publish complete project
- [ ] System validates all required fields
- [ ] System changes status to PUBLISHED
- [ ] System publishes ProjectPublished event
- [ ] Project appears in marketplace

### 11.4 Archive Project
- [ ] Admin can archive any project
- [ ] System changes status to ARCHIVED
- [ ] System publishes ProjectArchived event
- [ ] Project removed from marketplace
- [ ] Existing purchasers retain access

### 11.5 Deliverables
- [ ] Admin can add multiple deliverables
- [ ] Admin can update deliverable details
- [ ] Admin can remove deliverables
- [ ] System validates Google Drive links
- [ ] Deliverables only accessible after purchase

## 12. Success Criteria

### 12.1 Technical
- [ ] Project creation completes in < 500ms
- [ ] Project update completes in < 300ms
- [ ] Project publish completes in < 1s
- [ ] Search indexing completes in < 5s
- [ ] System handles 100+ concurrent admin operations

### 12.2 Business
- [ ] Admin can create project in < 5 minutes
- [ ] Project appears in search within 5s of publishing
- [ ] Zero data loss on updates
- [ ] All deliverables accessible after purchase

### 12.3 Quality
- [ ] Unit test coverage > 80%
- [ ] Integration test coverage > 70%
- [ ] All edge cases handled
- [ ] Documentation complete
