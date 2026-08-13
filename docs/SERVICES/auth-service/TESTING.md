# Auth Service - Testing Guide

## 1. Testing Strategy

### 1.1 Test Types
| Type | Purpose | Coverage Target |
|------|---------|-----------------|
| Unit Tests | Test business logic in isolation | > 80% |
| Integration Tests | Test API endpoints with database | > 70% |
| Contract Tests | Validate API contracts | 100% endpoints |
| E2E Tests | Test complete workflows | Critical paths |

### 1.2 Test Environment
- **Database**: PostgreSQL (test container)
- **Cache**: Redis (test container)
- **Mocking**: Mockito for external dependencies

---

## 2. Unit Tests

### 2.1 Service Tests

#### AuthServiceTest.java
```java
@ExtendWith(MockitoExtension.class)
class AuthServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @Mock
    private TokenService tokenService;
    
    @Mock
    private AuthEventProducer eventProducer;
    
    @InjectMocks
    private AuthServiceImpl authService;
    
    @Test
    @DisplayName("Register - Success")
    void register_Success() {
        // Given
        RegisterRequest request = new RegisterRequest("test@example.com", "password123");
        when(userRepository.existsByEmail(anyString())).thenReturn(false);
        when(passwordEncoder.encode(anyString())).thenReturn("encoded_password");
        when(userRepository.save(any())).thenReturn(createTestUser());
        when(tokenService.generateTokens(any())).thenReturn(createTokenResponse());
        
        // When
        TokenResponse response = authService.register(request);
        
        // Then
        assertNotNull(response);
        verify(userRepository).save(any());
        verify(eventProducer).publishUserRegistered(any(), anyString());
    }
    
    @Test
    @DisplayName("Register - User Already Exists")
    void register_UserAlreadyExists() {
        // Given
        RegisterRequest request = new RegisterRequest("existing@example.com", "password123");
        when(userRepository.existsByEmail(anyString())).thenReturn(true);
        
        // When & Then
        assertThrows(UserAlreadyExistsException.class, () -> {
            authService.register(request);
        });
    }
    
    @Test
    @DisplayName("Login - Success")
    void login_Success() {
        // Given
        LoginRequest request = new LoginRequest("test@example.com", "password123");
        when(userRepository.findByEmail(anyString())).thenReturn(Optional.of(createTestUser()));
        when(passwordEncoder.matches(anyString(), anyString())).thenReturn(true);
        when(tokenService.generateTokens(any())).thenReturn(createTokenResponse());
        
        // When
        TokenResponse response = authService.login(request);
        
        // Then
        assertNotNull(response);
        verify(tokenService).generateTokens(any());
    }
    
    @Test
    @DisplayName("Login - Invalid Credentials")
    void login_InvalidCredentials() {
        // Given
        LoginRequest request = new LoginRequest("test@example.com", "wrong_password");
        when(userRepository.findByEmail(anyString())).thenReturn(Optional.of(createTestUser()));
        when(passwordEncoder.matches(anyString(), anyString())).thenReturn(false);
        
        // When & Then
        assertThrows(InvalidCredentialsException.class, () -> {
            authService.login(request);
        });
    }
}
```

### 2.2 Token Tests

#### TokenServiceTest.java
```java
@ExtendWith(MockitoExtension.class)
class TokenServiceTest {
    
    @Mock
    private RefreshTokenRepository refreshTokenRepository;
    
    @InjectMocks
    private TokenServiceImpl tokenService;
    
    @Test
    @DisplayName("Generate Tokens - Success")
    void generateTokens_Success() {
        // Given
        User user = createTestUser();
        
        // When
        TokenResponse response = tokenService.generateTokens(user);
        
        // Then
        assertNotNull(response.getAccessToken());
        assertNotNull(response.getRefreshToken());
        assertEquals(3600, response.getExpiresIn());
    }
    
    @Test
    @DisplayName("Validate Token - Valid")
    void validateToken_Valid() {
        // Given
        String token = generateTestToken();
        
        // When
        boolean valid = tokenService.validateToken(token);
        
        // Then
        assertTrue(valid);
    }
    
    @Test
    @DisplayName("Validate Token - Invalid")
    void validateToken_Invalid() {
        // Given
        String token = "invalid_token";
        
        // When
        boolean valid = tokenService.validateToken(token);
        
        // Then
        assertFalse(valid);
    }
}
```

---

## 3. Integration Tests

### 3.1 Controller Tests

#### AuthControllerTest.java
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
class AuthControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private ObjectMapper objectMapper;
    
    @Test
    @DisplayName("POST /api/v1/auth/register - Success")
    void register_Success() throws Exception {
        // Given
        RegisterRequest request = new RegisterRequest("new@example.com", "password123");
        
        // When & Then
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.accessToken").isNotEmpty())
            .andExpect(jsonPath("$.data.refreshToken").isNotEmpty());
    }
    
    @Test
    @DisplayName("POST /api/v1/auth/register - Duplicate Email")
    void register_DuplicateEmail() throws Exception {
        // Given
        RegisterRequest request = new RegisterRequest("existing@example.com", "password123");
        
        // When & Then
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().Conflict())
            .andExpect(jsonPath("$.success").value(false))
            .andExpect(jsonPath("$.error.code").value("USER_ALREADY_EXISTS"));
    }
    
    @Test
    @DisplayName("POST /api/v1/auth/login - Success")
    void login_Success() throws Exception {
        // Given
        LoginRequest request = new LoginRequest("test@example.com", "password123");
        
        // When & Then
        mockMvc.perform(post("/api/v1/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.accessToken").isNotEmpty());
    }
    
    @Test
    @DisplayName("POST /api/v1/auth/login - Invalid Credentials")
    void login_InvalidCredentials() throws Exception {
        // Given
        LoginRequest request = new LoginRequest("test@example.com", "wrong_password");
        
        // When & Then
        mockMvc.perform(post("/api/v1/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().Unauthorized())
            .andExpect(jsonPath("$.success").value(false))
            .andExpect(jsonPath("$.error.code").value("INVALID_CREDENTIALS"));
    }
}
```

### 3.2 Repository Tests

#### UserRepositoryTest.java
```java
@DataJpaTest
@ActiveProfiles("test")
class UserRepositoryTest {
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    @DisplayName("Find by email - Exists")
    void findByEmail_Exists() {
        // Given
        User user = User.builder()
            .email("test@example.com")
            .passwordHash("hashed_password")
            .build();
        userRepository.save(user);
        
        // When
        Optional<User> found = userRepository.findByEmail("test@example.com");
        
        // Then
        assertTrue(found.isPresent());
        assertEquals("test@example.com", found.get().getEmail());
    }
    
    @Test
    @DisplayName("Find by email - Not Exists")
    void findByEmail_NotExists() {
        // When
        Optional<User> found = userRepository.findByEmail("nonexistent@example.com");
        
        // Then
        assertFalse(found.isPresent());
    }
    
    @Test
    @DisplayName("Exists by email - Exists")
    void existsByEmail_Exists() {
        // Given
        User user = User.builder()
            .email("test@example.com")
            .passwordHash("hashed_password")
            .build();
        userRepository.save(user);
        
        // When
        boolean exists = userRepository.existsByEmail("test@example.com");
        
        // Then
        assertTrue(exists);
    }
}
```

---

## 4. Contract Tests

### 4.1 API Contract Validation

#### AuthContractTest.java
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class AuthContractTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    @DisplayName("Register - Request Contract")
    void register_RequestContract() throws Exception {
        // Valid request should succeed
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"email\":\"test@example.com\",\"password\":\"password123\"}"))
            .andExpect(status().isCreated());
        
        // Missing email should fail
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"password\":\"password123\"}"))
            .andExpect(status().isBadRequest());
        
        // Invalid email format should fail
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"email\":\"invalid-email\",\"password\":\"password123\"}"))
            .andExpect(status().isBadRequest());
    }
    
    @Test
    @DisplayName("Register - Response Contract")
    void register_ResponseContract() throws Exception {
        // Given
        RegisterRequest request = new RegisterRequest("test@example.com", "password123");
        
        // When & Then
        mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").isBoolean())
            .andExpect(jsonPath("$.data").isObject())
            .andExpect(jsonPath("$.data.accessToken").isString())
            .andExpect(jsonPath("$.data.refreshToken").isString())
            .andExpect(jsonPath("$.data.expiresIn").isNumber())
            .andExpect(jsonPath("$.data.tokenType").value("Bearer"));
    }
}
```

---

## 5. E2E Tests

### 5.1 Registration Flow

#### RegistrationE2ETest.java
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
class RegistrationE2ETest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    @DisplayName("Complete Registration Flow")
    void completeRegistrationFlow() throws Exception {
        // 1. Register new user
        RegisterRequest registerRequest = new RegisterRequest("e2e@example.com", "password123");
        String registerResponse = mockMvc.perform(post("/api/v1/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(registerRequest)))
            .andExpect(status().isCreated())
            .andReturn().getResponse().getContentAsString();
        
        TokenResponse tokenResponse = objectMapper.readValue(registerResponse, TokenResponse.class);
        
        // 2. Use access token to access protected endpoint
        mockMvc.perform(get("/api/v1/auth/validate")
                .header("Authorization", "Bearer " + tokenResponse.getAccessToken()))
            .andExpect(status().isOk());
        
        // 3. Refresh token
        RefreshTokenRequest refreshRequest = new RefreshTokenRequest(tokenResponse.getRefreshToken());
        mockMvc.perform(post("/api/v1/auth/refresh")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(refreshRequest)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.accessToken").isNotEmpty());
        
        // 4. Logout
        mockMvc.perform(post("/api/v1/auth/logout")
                .header("Authorization", "Bearer " + tokenResponse.getAccessToken()))
            .andExpect(status().isOk());
    }
}
```

---

## 6. Test Data

### 6.1 Test Users
```sql
-- test-data.sql
INSERT INTO users (id, email, password_hash, email_verified, is_active)
VALUES 
    ('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'test@example.com', '$2a$12$LJ3m4ys3Lhdo5OJmR7OzOOHhFvBhDhYFqGZ5X5X5X5X5X5X5X5X', true, true),
    ('b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a22', 'admin@example.com', '$2a$12$LJ3m4ys3Lhdo5OJmR7OzOOHhFvBhDhYFqGZ5X5X5X5X5X5X5X5X', true, true);

INSERT INTO user_roles (user_id, role)
VALUES 
    ('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'USER'),
    ('b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a22', 'ADMIN');
```

### 6.2 Test Fixtures
```java
public class TestFixtures {
    
    public static User createTestUser() {
        return User.builder()
            .id(UUID.randomUUID())
            .email("test@example.com")
            .passwordHash("$2a$12$encoded_password")
            .emailVerified(true)
            .isActive(true)
            .build();
    }
    
    public static RegisterRequest createRegisterRequest() {
        return new RegisterRequest("test@example.com", "password123");
    }
    
    public static LoginRequest createLoginRequest() {
        return new LoginRequest("test@example.com", "password123");
    }
}
```

---

## 7. Running Tests

### 7.1 Run All Tests
```bash
mvn test
```

### 7.2 Run Specific Test Class
```bash
mvn test -Dtest=AuthServiceTest
```

### 7.3 Run Integration Tests
```bash
mvn verify -P integration-test
```

### 7.4 Run with Coverage
```bash
mvn test jacoco:report
```

### 7.5 View Coverage Report
```bash
open target/site/jacoco/index.html
```

---

## 8. Test Configuration

### 8.1 application-test.yml
```yaml
spring:
  datasource:
    url: jdbc:tc:postgresql:15:///test_db
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
  redis:
    host: localhost
    port: 6379

logging:
  level:
    com.notepay.auth: DEBUG
    org.springframework.security: DEBUG
```

### 8.2 Testcontainers
```java
@TestConfiguration
public class TestContainersConfig {
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgresql::getJdbcUrl);
        registry.add("spring.datasource.username", postgresql::getUsername);
        registry.add("spring.datasource.password", postgresql::getPassword);
    }
    
    @Container
    static PostgreSQLContainer<?> postgresql = new PostgreSQLContainer<>("postgres:15");
    
    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7")
        .withExposedPorts(6379);
}
```

---

## 9. Test Checklist

### 9.1 Before Submitting PR
- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Code coverage > 80%
- [ ] No code smells (SonarQube)
- [ ] API contracts validated
- [ ] Error handling tested
- [ ] Edge cases covered
- [ ] Documentation updated
