# Spring Boot MVC — DTOs, Mapping, and Validation

> Complete guide to Data Transfer Objects, entity-DTO mapping strategies, and the full set of validation annotations with examples.

---

## Table of Contents

1. [What Are DTOs and Why Use Them?](#1-what-are-dtos-and-why-use-them)
2. [Entity vs DTO — The Separation](#2-entity-vs-dto--the-separation)
3. [Creating DTOs (Request and Response)](#3-creating-dtos-request-and-response)
4. [Mapping DTO ↔ Entity — Four Approaches](#4-mapping-dto--entity--four-approaches)
5. [Validation — Setup and Basics](#5-validation--setup-and-basics)
6. [All Validation Annotations — Full Reference](#6-all-validation-annotations--full-reference)
7. [Custom Validation Annotations](#7-custom-validation-annotations)
8. [Validation Groups (Different Rules for Create vs Update)](#8-validation-groups)
9. [Handling Validation Errors](#9-handling-validation-errors)
10. [Complete Working Example](#10-complete-working-example)

---

## 1. What Are DTOs and Why Use Them?

A **DTO (Data Transfer Object)** is a simple object that carries data between the client and your API. It's separate from your entity (database model).

### Why Not Just Use the Entity Directly?

```java
// ❌ Exposing entity directly — problems:
@Entity
public class User {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private String email;
    private String passwordHash;     // ⚠️ EXPOSED to client!
    private String internalRole;     // ⚠️ client shouldn't see this
    private LocalDateTime createdAt;
    private int failedLoginAttempts; // ⚠️ security info leaked

    @OneToMany(mappedBy = "user")
    private List<Order> orders;      // ⚠️ loading 10,000 orders for a simple GET /users/1
}

@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
    return userRepository.findById(id).get();
    // Client receives: passwordHash, internalRole, failedLoginAttempts, ALL orders
}
```

**Problems:**
| Problem | Example |
|---------|---------|
| Security leak | `passwordHash`, `internalRole` sent to client |
| Over-fetching | Lazy collections trigger N+1 or load massive data |
| Tight coupling | Frontend depends on your DB schema — change a column, break the API |
| No input control | Client can set `id`, `createdAt`, `role` during POST (mass assignment) |
| Validation on entity | Mixes DB constraints with input validation rules |

### With DTOs — Clean Separation

```java
// Response DTO — only what the client SHOULD see
public record UserResponse(Long id, String name, String email, LocalDateTime createdAt) {}

// Request DTO — only what the client SHOULD send
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email,
    @Size(min = 8) String password
) {}

@GetMapping("/users/{id}")
public UserResponse getUser(@PathVariable Long id) {
    User user = userRepository.findById(id).orElseThrow();
    return new UserResponse(user.getId(), user.getName(), user.getEmail(), user.getCreatedAt());
    // No passwordHash, no internalRole, no orders — clean
}
```

---

## 2. Entity vs DTO — The Separation

```
Client ←──── Response DTO ────── Controller ──── Service ──── Repository ──── Database
Client ────► Request DTO ──────► Controller ──► Service ──► Repository ──► Database
                                       ↕
                                  Mapping Layer
                                  (DTO ↔ Entity)
```

| | Entity | Request DTO | Response DTO |
|--|--------|-------------|--------------|
| Purpose | Maps to DB table | What client sends | What client receives |
| Annotations | `@Entity`, `@Column`, `@Id` | `@NotBlank`, `@Size`, `@Email` | None (just data) |
| Contains | All fields (including internal) | Only fields client should set | Only fields client should see |
| Used in | Repository/Service layer | Controller input | Controller output |
| Example | `User` (with passwordHash) | `CreateUserRequest` (with password) | `UserResponse` (without password) |

### Naming Conventions

```java
// Entity (DB model)
User.java

// Request DTOs (input — one per action)
CreateUserRequest.java       // POST /users
UpdateUserRequest.java       // PUT /users/{id}
ChangePasswordRequest.java   // PATCH /users/{id}/password

// Response DTOs (output)
UserResponse.java            // single user
UserSummaryResponse.java     // list (fewer fields)
```

---

## 3. Creating DTOs (Request and Response)

### Using Records (Java 16+ — Recommended)

Records are immutable, concise, and perfect for DTOs:

```java
// Request DTO — with validation annotations
public record CreateEmployeeRequest(
    @NotBlank(message = "Name is required")
    String name,

    @NotBlank(message = "Department is required")
    String department,

    @Positive(message = "Salary must be positive")
    double salary,

    @Email(message = "Invalid email")
    String email
) {}

// Response DTO — only what you expose
public record EmployeeResponse(
    Long id,
    String name,
    String department,
    double salary,
    LocalDate hireDate
) {}

// Summary DTO — for list endpoints (fewer fields, lighter)
public record EmployeeSummary(
    Long id,
    String name,
    String department
) {}
```

### Using Classes (Pre-Java 16 or When Mutability Needed)

```java
public class CreateEmployeeRequest {
    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Department is required")
    private String department;

    @Positive(message = "Salary must be positive")
    private double salary;

    // getters, setters (Jackson needs them for deserialization)
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    // ...
}
```

---

## 4. Mapping DTO ↔ Entity — Four Approaches

### Approach 1: Manual Mapping (Simple — No Dependencies)

```java
// Entity → Response DTO
public class EmployeeMapper {

    public static EmployeeResponse toResponse(Employee entity) {
        return new EmployeeResponse(
            entity.getId(),
            entity.getName(),
            entity.getDepartment(),
            entity.getSalary(),
            entity.getHireDate()
        );
    }

    public static List<EmployeeResponse> toResponseList(List<Employee> entities) {
        return entities.stream()
            .map(e -> toResponse(e))
            .toList();
    }

    // Request DTO → Entity
    public static Employee toEntity(CreateEmployeeRequest request) {
        Employee emp = new Employee();
        emp.setName(request.name());
        emp.setDepartment(request.department());
        emp.setSalary(request.salary());
        emp.setHireDate(LocalDate.now());
        return emp;
    }

    // Update: apply DTO fields to existing entity
    public static void updateEntity(Employee entity, UpdateEmployeeRequest request) {
        entity.setName(request.name());
        entity.setDepartment(request.department());
        entity.setSalary(request.salary());
    }
}
```

**Usage in service:**
```java
@Service
public class EmployeeService {
    private final EmployeeRepository repo;

    public EmployeeResponse create(CreateEmployeeRequest request) {
        Employee entity = EmployeeMapper.toEntity(request);
        Employee saved = repo.save(entity);
        return EmployeeMapper.toResponse(saved);
    }

    public EmployeeResponse getById(Long id) {
        Employee entity = repo.findById(id).orElseThrow();
        return EmployeeMapper.toResponse(entity);
    }

    public List<EmployeeResponse> getAll() {
        return EmployeeMapper.toResponseList(repo.findAll());
    }
}
```

### Approach 2: MapStruct (Compile-Time Code Generation — Best for Large Projects)

MapStruct generates mapping code at compile time — zero runtime overhead:

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.5.5.Final</version>
    <scope>provided</scope>
</dependency>
```

```java
@Mapper(componentModel = "spring")   // makes it a Spring bean (injectable)
public interface EmployeeMapper {

    EmployeeResponse toResponse(Employee entity);
    // MapStruct auto-generates: new EmployeeResponse(entity.getId(), entity.getName(), ...)

    List<EmployeeResponse> toResponseList(List<Employee> entities);

    Employee toEntity(CreateEmployeeRequest request);

    @Mapping(target = "id", ignore = true)         // don't overwrite ID
    @Mapping(target = "hireDate", ignore = true)   // don't overwrite hire date
    void updateEntity(@MappingTarget Employee entity, UpdateEmployeeRequest request);
}
```

**Usage:**
```java
@Service
public class EmployeeService {
    private final EmployeeRepository repo;
    private final EmployeeMapper mapper;   // injected — Spring bean

    public EmployeeResponse create(CreateEmployeeRequest request) {
        Employee entity = mapper.toEntity(request);
        return mapper.toResponse(repo.save(entity));
    }
}
```

### Approach 3: ModelMapper (Runtime Reflection — Easy but Slower)

```xml
<dependency>
    <groupId>org.modelmapper</groupId>
    <artifactId>modelmapper</artifactId>
    <version>3.2.0</version>
</dependency>
```

```java
@Configuration
public class MapperConfig {
    @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
}

@Service
public class EmployeeService {
    private final ModelMapper mapper;

    public EmployeeResponse create(CreateEmployeeRequest request) {
        Employee entity = mapper.map(request, Employee.class);     // auto-maps matching fields
        Employee saved = repo.save(entity);
        return mapper.map(saved, EmployeeResponse.class);          // auto-maps back
    }
}
```

### Approach 4: Factory Method on DTO (Simple — No Extra Class)

```java
public record EmployeeResponse(Long id, String name, String department, double salary, LocalDate hireDate) {

    // Factory method: Entity → DTO
    public static EmployeeResponse from(Employee entity) {
        return new EmployeeResponse(
            entity.getId(),
            entity.getName(),
            entity.getDepartment(),
            entity.getSalary(),
            entity.getHireDate()
        );
    }
}

// Usage
EmployeeResponse response = EmployeeResponse.from(savedEntity);
List<EmployeeResponse> list = entities.stream().map(e -> EmployeeResponse.from(e)).toList();
```

### Which Approach to Use?

| Approach | Pros | Cons | Best For |
|----------|------|------|----------|
| Manual mapping | No dependencies, clear, debuggable | Repetitive for many DTOs | Small projects, interviews |
| MapStruct | Zero runtime cost, compile-time safety | Build plugin, learning curve | Large production projects |
| ModelMapper | Zero config, works on field names | Slow (reflection), hard to debug | Prototyping |
| Factory method on DTO | Simple, no extra class | Mixes concerns (mapping in DTO) | Quick and clean for small apps |

**Interview answer:** "I use manual mapping for small projects and MapStruct for large ones. ModelMapper is convenient but slow."

---

## 5. Validation — Setup and Basics

### Add Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### How It Works

```java
// 1. Add annotations to DTO fields
public record CreateEmployeeRequest(
    @NotBlank String name,
    @Positive double salary
) {}

// 2. Add @Valid to the controller parameter
@PostMapping
public EmployeeResponse create(@Valid @RequestBody CreateEmployeeRequest request) {
    // If validation fails → Spring auto-returns 400 (method never executes)
    // If validation passes → this code runs
    return service.create(request);
}
```

**Flow:**
```
Request arrives → Jackson deserializes JSON → @Valid triggers validation
  → All constraints checked → ANY failure? → 400 Bad Request (auto)
  → All pass? → controller method executes
```

---

## 6. All Validation Annotations — Full Reference

### Null/Empty Checks

```java
@NotNull                    // not null (but can be empty string "")
private String name;

@NotEmpty                   // not null AND not empty ("" fails, " " passes)
private String name;

@NotBlank                   // not null AND not empty AND not whitespace (" " fails)
private String name;        // USE THIS for strings (most strict)

@Null                       // must BE null (rare — used in update DTOs for read-only fields)
private Long id;
```

| Annotation | `null` | `""` | `" "` | `"abc"` |
|-----------|:------:|:----:|:-----:|:-------:|
| `@NotNull` | ❌ | ✓ | ✓ | ✓ |
| `@NotEmpty` | ❌ | ❌ | ✓ | ✓ |
| `@NotBlank` | ❌ | ❌ | ❌ | ✓ |

### String Constraints

```java
@Size(min = 2, max = 50, message = "Name must be 2-50 characters")
private String name;

@Email(message = "Invalid email format")
private String email;

@Pattern(regexp = "^\\+?[0-9]{10,15}$", message = "Invalid phone number")
private String phone;

@Pattern(regexp = "^[A-Z]{2}-\\d{4}$", message = "Code must be like AB-1234")
private String productCode;
```

### Number Constraints

```java
@Min(value = 0, message = "Age can't be negative")
private int age;

@Max(value = 150, message = "Age can't exceed 150")
private int age;

@Positive(message = "Salary must be positive")           // > 0
private double salary;

@PositiveOrZero(message = "Quantity can't be negative")  // >= 0
private int quantity;

@Negative                                                 // < 0
private double debit;

@NegativeOrZero                                           // <= 0
private double discount;

@DecimalMin(value = "0.01", message = "Price must be at least 0.01")
private BigDecimal price;

@DecimalMax(value = "999999.99", message = "Price too high")
private BigDecimal price;

@Digits(integer = 6, fraction = 2, message = "Max 6 digits, 2 decimal places")
private BigDecimal amount;   // valid: 123456.78, invalid: 1234567.891
```

### Date/Time Constraints

```java
@Past(message = "Birth date must be in the past")
private LocalDate birthDate;

@PastOrPresent(message = "Date can't be in the future")
private LocalDate registrationDate;

@Future(message = "Expiry must be in the future")
private LocalDate expiryDate;

@FutureOrPresent(message = "Start date can't be in the past")
private LocalDateTime startDate;
```

### Collection/Array Constraints

```java
@NotEmpty(message = "Must have at least one item")       // collection not empty
private List<String> items;

@Size(min = 1, max = 10, message = "1-10 items allowed")
private List<String> tags;
```

### Boolean

```java
@AssertTrue(message = "Must accept terms and conditions")
private boolean termsAccepted;

@AssertFalse(message = "Account must not be locked")
private boolean locked;
```

### Nested Object Validation

```java
public record CreateOrderRequest(
    @NotBlank String customer,

    @Valid                                // ← triggers validation on nested object
    @NotNull(message = "Address required")
    AddressDTO address,

    @Valid
    @Size(min = 1, message = "At least one item required")
    List<OrderItemDTO> items             // validates EACH item in the list
) {}

public record AddressDTO(
    @NotBlank String street,
    @NotBlank String city,
    @Pattern(regexp = "^\\d{5}$") String zipCode
) {}

public record OrderItemDTO(
    @NotBlank String productId,
    @Positive int quantity
) {}
```

### Quick Reference Table

| Annotation | Applies To | Valid Example | Invalid Example |
|-----------|-----------|---------------|-----------------|
| `@NotNull` | Any | `""`, `0` | `null` |
| `@NotEmpty` | String, Collection | `" "`, `[1]` | `null`, `""`, `[]` |
| `@NotBlank` | String | `"abc"` | `null`, `""`, `" "` |
| `@Size(min,max)` | String, Collection | `"ab"` (min=2) | `"a"` (min=2) |
| `@Email` | String | `"a@b.com"` | `"abc"` |
| `@Pattern(regexp)` | String | matches regex | doesn't match |
| `@Min(n)` | Number | `n` or above | below `n` |
| `@Max(n)` | Number | `n` or below | above `n` |
| `@Positive` | Number | `1`, `0.01` | `0`, `-1` |
| `@PositiveOrZero` | Number | `0`, `1` | `-1` |
| `@Past` | Date/Time | yesterday | tomorrow |
| `@Future` | Date/Time | tomorrow | yesterday |
| `@Digits(int,frac)` | Number | `123.45` (3,2) | `1234.567` (3,2) |
| `@AssertTrue` | boolean | `true` | `false` |
| `@Valid` | Object/Collection | triggers nested validation | — |

---

## 7. Custom Validation Annotations

When built-in annotations aren't enough:

### Example: `@ValidPhoneNumber`

```java
// Step 1: Define the annotation
@Documented
@Constraint(validatedBy = PhoneNumberValidator.class)   // link to validator class
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidPhoneNumber {
    String message() default "Invalid phone number";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Step 2: Implement the validator
public class PhoneNumberValidator implements ConstraintValidator<ValidPhoneNumber, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true;   // let @NotNull handle null
        // Remove spaces and dashes, check pattern
        String cleaned = value.replaceAll("[\\s-]", "");
        return cleaned.matches("^\\+?[0-9]{10,15}$");
    }
}

// Step 3: Use it
public record CreateUserRequest(
    @NotBlank String name,
    @ValidPhoneNumber String phone    // your custom annotation
) {}
```

### Example: `@PasswordsMatch` (Class-Level)

```java
// Validates that password == confirmPassword
@Documented
@Constraint(validatedBy = PasswordsMatchValidator.class)
@Target(ElementType.TYPE)        // ← applies to the WHOLE class, not one field
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordsMatch {
    String message() default "Passwords don't match";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PasswordsMatchValidator implements ConstraintValidator<PasswordsMatch, RegisterRequest> {
    @Override
    public boolean isValid(RegisterRequest req, ConstraintValidatorContext ctx) {
        if (req.password() == null) return true;
        return req.password().equals(req.confirmPassword());
    }
}

@PasswordsMatch   // ← class-level annotation
public record RegisterRequest(
    @NotBlank String name,
    @Email String email,
    @Size(min = 8) String password,
    @NotBlank String confirmPassword
) {}
```

---

## 8. Validation Groups

Different validation rules for create vs update:

```java
// Define marker interfaces
public interface OnCreate {}
public interface OnUpdate {}

public class EmployeeDTO {
    @Null(groups = OnCreate.class, message = "ID must not be set for creation")
    @NotNull(groups = OnUpdate.class, message = "ID is required for update")
    private Long id;

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String name;

    @NotBlank(groups = OnCreate.class, message = "Email required on creation")
    private String email;   // required on create, optional on update
}

// Controller — specify which group to validate
@PostMapping
public EmployeeResponse create(@Validated(OnCreate.class) @RequestBody EmployeeDTO dto) { ... }

@PutMapping("/{id}")
public EmployeeResponse update(@Validated(OnUpdate.class) @RequestBody EmployeeDTO dto) { ... }
```

**Note:** Use `@Validated` (Spring) instead of `@Valid` (Jakarta) when using groups.

---

## 9. Handling Validation Errors

### Default Error Response (Ugly)

By default, Spring returns a verbose error. Override it:

### Custom Error Response with `@ControllerAdvice`

```java
@RestControllerAdvice
public class ValidationExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, Object> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> fieldErrors = new LinkedHashMap<>();

        ex.getBindingResult().getFieldErrors().forEach(error ->
            fieldErrors.put(error.getField(), error.getDefaultMessage())
        );

        return Map.of(
            "status", 400,
            "message", "Validation failed",
            "errors", fieldErrors
        );
    }
}
```

**Response for invalid POST:**
```json
{
    "status": 400,
    "message": "Validation failed",
    "errors": {
        "name": "Name is required",
        "salary": "Salary must be positive",
        "email": "Invalid email format"
    }
}
```

---

## 10. Complete Working Example

### Entity

```java
@Entity
@Table(name = "employees")
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
    private String department;
    private double salary;
    private LocalDate hireDate;
    private boolean active = true;
    // getters, setters, no-arg constructor
}
```

### DTOs

```java
public record CreateEmployeeRequest(
    @NotBlank(message = "Name is required") String name,
    @Email(message = "Invalid email") @NotBlank String email,
    @NotBlank(message = "Department is required") String department,
    @Positive(message = "Salary must be positive") double salary
) {}

public record UpdateEmployeeRequest(
    @NotBlank(message = "Name is required") String name,
    @NotBlank(message = "Department is required") String department,
    @Positive(message = "Salary must be positive") double salary
) {}

public record EmployeeResponse(
    Long id, String name, String email, String department,
    double salary, LocalDate hireDate, boolean active
) {
    public static EmployeeResponse from(Employee e) {
        return new EmployeeResponse(e.getId(), e.getName(), e.getEmail(),
            e.getDepartment(), e.getSalary(), e.getHireDate(), e.isActive());
    }
}
```

### Controller

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {
    private final EmployeeService service;

    public EmployeeController(EmployeeService service) { this.service = service; }

    @GetMapping
    public List<EmployeeResponse> getAll() { return service.getAll(); }

    @GetMapping("/{id}")
    public EmployeeResponse getById(@PathVariable Long id) { return service.getById(id); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public EmployeeResponse create(@Valid @RequestBody CreateEmployeeRequest request) {
        return service.create(request);
    }

    @PutMapping("/{id}")
    public EmployeeResponse update(@PathVariable Long id,
                                   @Valid @RequestBody UpdateEmployeeRequest request) {
        return service.update(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { service.delete(id); }
}
```

### Service (with Mapping)

```java
@Service
public class EmployeeService {
    private final EmployeeRepository repo;

    public EmployeeService(EmployeeRepository repo) { this.repo = repo; }

    public List<EmployeeResponse> getAll() {
        return repo.findAll().stream().map(e -> EmployeeResponse.from(e)).toList();
    }

    public EmployeeResponse getById(Long id) {
        Employee emp = repo.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Employee not found: " + id));
        return EmployeeResponse.from(emp);
    }

    public EmployeeResponse create(CreateEmployeeRequest request) {
        Employee emp = new Employee();
        emp.setName(request.name());
        emp.setEmail(request.email());
        emp.setDepartment(request.department());
        emp.setSalary(request.salary());
        emp.setHireDate(LocalDate.now());
        return EmployeeResponse.from(repo.save(emp));
    }

    public EmployeeResponse update(Long id, UpdateEmployeeRequest request) {
        Employee emp = repo.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Employee not found: " + id));
        emp.setName(request.name());
        emp.setDepartment(request.department());
        emp.setSalary(request.salary());
        return EmployeeResponse.from(repo.save(emp));
    }

    public void delete(Long id) {
        if (!repo.existsById(id))
            throw new ResourceNotFoundException("Employee not found: " + id);
        repo.deleteById(id);
    }
}
```

### Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Map<String, Object> handleNotFound(ResourceNotFoundException ex) {
        return Map.of("status", 404, "message", ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, Object> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors()
            .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return Map.of("status", 400, "message", "Validation failed", "errors", errors);
    }
}
```

### C# Equivalents

| Java | C# |
|------|-----|
| `@NotBlank` | `[Required]` |
| `@Size(min, max)` | `[StringLength(max, MinimumLength=min)]` |
| `@Email` | `[EmailAddress]` |
| `@Min` / `@Max` | `[Range(min, max)]` |
| `@Pattern(regexp)` | `[RegularExpression(pattern)]` |
| `@Valid` (nested) | Automatic (nested validation by default) |
| `@Positive` | `[Range(1, int.MaxValue)]` |
| `@Past` / `@Future` | Custom `IValidatableObject` |
| `@ControllerAdvice` | Exception handling middleware |
| Record DTOs | Record DTOs (C# 9+) |
| MapStruct | AutoMapper |
| `@Validated(Group)` | No direct equivalent |
