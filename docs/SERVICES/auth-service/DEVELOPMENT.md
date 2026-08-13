# Auth Service - Development Guide

## 1. Development Setup

### 1.1 Prerequisites
- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- IDE (IntelliJ IDEA recommended)

### 1.2 Local Development

#### Start Infrastructure
```bash
# From project root
docker-compose up -d postgres redis keycloak
```

#### Verify Services
```bash
# PostgreSQL
docker-compose ps postgres

# Redis
docker-compose ps redis

# Keycloak
docker-compose ps keycloak
```

#### Build Service
```bash
cd services/auth-service
mvn clean install
```

#### Run Service
```bash
mvn spring-boot:run
```

#### Verify Service
```bash
curl http://localhost:8081/actuator/health
```

---

## 2. Project Structure

```
auth-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/notepay/auth/
│   │   │       ├── AuthServiceApplication.java
│   │   │       ├── config/
│   │   │       │   ├── DatabaseConfig.java
│   │   │       │   ├── RedisConfig.java
│   │   │       │   ├── SecurityConfig.java
│   │   │       │   └── KeycloakConfig.java
│   │   │       ├── controller/
│   │   │       │   ├── AuthController.java
│   │   │       │   └── dto/
│   │   │       │       ├── RegisterRequest.java
│   │   │       │       ├── LoginRequest.java
│   │   │       │       ├── TokenResponse.java
│   │   │       │       └── RefreshTokenRequest.java
│   │   │       ├── entity/
│   │   │       │   ├── User.java
│   │   │       │   ├── UserRole.java
│   │   │       │   └── RefreshToken.java
│   │   │       ├── repository/
│   │   │       │   ├── UserRepository.java
│   │   │       │   └── RefreshTokenRepository.java
│   │   │       ├── service/
│   │   │       │   ├── AuthService.java
│   │   │       │   ├── TokenService.java
│   │   │       │   └── impl/
│   │   │       │       ├── AuthServiceImpl.java
│   │   │       │       └── TokenServiceImpl.java
│   │   │       ├── event/
│   │   │       │   └── producer/
│   │   │       │       └── AuthEventProducer.java
│   │   │       └── exception/
│   │   │           ├── InvalidCredentialsException.java
│   │   │           ├── UserAlreadyExistsException.java
│   │   │           ├── TokenValidationException.java
│   │   │           └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       └── db/
│   │           └── migration/
│   │               ├── V1__init_schema.sql
│   │               └── V2__add_indexes.sql
│   └── test/
│       ├── java/
│       │   └── com/notepay/auth/
│       │       ├── controller/
│       │       │   └── AuthControllerTest.java
│       │       ├── service/
│       │       │   ├── AuthServiceTest.java
│       │       │   └── TokenServiceTest.java
│       │       └── integration/
│       │           └── AuthIntegrationTest.java
│       └── resources/
│           ├── application-test.yml
│           └── test-data.sql
└── pom.xml
```

---

## 3. Coding Standards

### 3.1 Package Structure
- Follow standard Spring Boot package structure
- Use DTOs for API requests/responses
- Use entities for database models
- Separate service interfaces and implementations

### 3.2 Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Classes | PascalCase | AuthService |
| Methods | camelCase | validateToken |
| Variables | camelCase | accessToken |
| Constants | UPPER_SNAKE_CASE | JWT_EXPIRATION |
| Tables | snake_case | users |
| Columns | snake_case | created_at |

### 3.3 Code Style
- Use Lombok for boilerplate reduction
- Use @RequiredArgsConstructor for dependency injection
- Use records for DTOs (Java 16+)
- Use Optional for null handling
- Use streams for collection operations

---

## 4. API Implementation

### 4.1 Controller Pattern
```java
@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
@Slf4j
public class AuthController {
    
    private final AuthService authService;
    
    @PostMapping("/register")
    public ResponseEntity<ApiResponse<TokenResponse>> register(
            @Valid @RequestBody RegisterRequest request) {
        log.info("Registration attempt for email: {}", request.getEmail());
        TokenResponse response = authService.register(request);
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(ApiResponse.success(response));
    }
    
    @PostMapping("/login")
    public ResponseEntity<ApiResponse<TokenResponse>> login(
            @Valid @RequestBody LoginRequest request) {
        log.info("Login attempt for email: {}", request.getEmail());
        TokenResponse response = authService.login(request);
        return ResponseEntity.ok(ApiResponse.success(response));
    }
}
```

### 4.2 Service Pattern
```java
@Service
@RequiredArgsConstructor
@Transactional
@Slf4j
public class AuthServiceImpl implements AuthService {
    
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final TokenService tokenService;
    private final AuthEventProducer eventProducer;
    
    @Override
    public TokenResponse register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new UserAlreadyExistsException(request.getEmail());
        }
        
        User user = User.builder()
            .email(request.getEmail())
            .passwordHash(passwordEncoder.encode(request.getPassword()))
            .emailVerified(false)
            .isActive(true)
            .build();
        
        user = userRepository.save(user);
        
        eventProducer.publishUserRegistered(user.getId(), user.getEmail());
        
        return tokenService.generateTokens(user);
    }
}
```

### 4.3 Repository Pattern
```java
@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    
    Optional<User> findByEmail(String email);
    
    boolean existsByEmail(String email);
    
    @Query("SELECT u FROM User u WHERE u.isActive = true AND u.email = :email")
    Optional<User> findActiveByEmail(@Param("email") String email);
}
```

---

## 5. Testing Strategy

### 5.1 Unit Tests
```java
@SpringBootTest
@ExtendWith(MockitoExtension.class)
class AuthServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @InjectMocks
    private AuthServiceImpl authService;
    
    @Test
    void register_Success() {
        // Given
        RegisterRequest request = new RegisterRequest("test@example.com", "password");
        when(userRepository.existsByEmail(anyString())).thenReturn(false);
        when(passwordEncoder.encode(anyString())).thenReturn("encoded");
        when(userRepository.save(any())).thenReturn(User.builder().id(UUID.randomUUID()).build());
        
        // When
        TokenResponse response = authService.register(request);
        
        // Then
        assertNotNull(response);
        verify(userRepository).save(any());
    }
}
```

### 5.2 Integration Tests
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class AuthIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void register_Success() throws Exception {
        RegisterRequest request = new RegisterRequest("test@example.com", "password");
        
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").value(true));
    }
}
```

---

## 6. Database Migrations

### 6.1 Initial Schema (V1)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    role VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, role)
);

CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    revoked BOOLEAN DEFAULT FALSE
);
```

---

## 7. Configuration

### 7.1 application.yml
```yaml
spring:
  application:
    name: auth-service
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/auth_db}
    username: ${DATABASE_USERNAME:postgres}
    password: ${DATABASE_PASSWORD:postgres}
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
  redis:
    host: ${REDIS_HOST:localhost}
    port: ${REDIS_PORT:6379}

server:
  port: 8081

jwt:
  secret: ${JWT_SECRET:your-secret-key}
  expiration: ${JWT_EXPIRATION:3600}
  refresh-expiration: ${REFRESH_EXPIRATION:604800}

keycloak:
  url: ${KEYCLOAK_URL:http://localhost:8080}
  realm: ${KEYCLOAK_REALM:notepay}
  client-id: ${KEYCLOAK_CLIENT_ID:notepay-auth}
  client-secret: ${KEYCLOAK_CLIENT_SECRET:}
```

---

## 8. Debugging

### 8.1 Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Database connection failed | PostgreSQL not running | Start PostgreSQL with docker-compose |
| Redis connection failed | Redis not running | Start Redis with docker-compose |
| JWT validation failed | Secret key mismatch | Check JWT_SECRET environment variable |
| Keycloak connection failed | Keycloak not running | Start Keycloak with docker-compose |

### 8.2 Logging
```yaml
logging:
  level:
    com.notepay.auth: DEBUG
    org.springframework.security: DEBUG
```

### 8.3 Health Check
```bash
curl http://localhost:8081/actuator/health
curl http://localhost:8081/actuator/info
curl http://localhost:8081/actuator/metrics
```
