# Spring Boot MVC and REST API — Complete Guide

> A step-by-step guide to building web applications and REST APIs with Spring Boot MVC. Starts from basic concepts and gradually covers everything you need for production APIs.

---

## Table of Contents

1. [How Web Requests Work in Spring Boot](#1-how-web-requests-work-in-spring-boot)
2. [Your First REST Controller](#2-your-first-rest-controller)
3. [Request Mapping — Routes and HTTP Methods](#3-request-mapping--routes-and-http-methods)
4. [Reading Request Data](#4-reading-request-data)
5. [Response — Status Codes and ResponseEntity](#5-response--status-codes-and-responseentity)
6. [Request and Response Body — JSON Serialization](#6-request-and-response-body--json-serialization)
7. [Validation](#7-validation)
8. [Exception Handling](#8-exception-handling)
9. [Service Layer Pattern](#9-service-layer-pattern)
10. [Spring Data JPA — Repository Layer](#10-spring-data-jpa--repository-layer)
11. [Full CRUD API — Putting It All Together](#11-full-crud-api--putting-it-all-together)
12. [DTOs (Data Transfer Objects)](#12-dtos-data-transfer-objects)
13. [Pagination and Sorting](#13-pagination-and-sorting)
14. [Filters and Interceptors](#14-filters-and-interceptors)
15. [CORS (Cross-Origin Resource Sharing)](#15-cors-cross-origin-resource-sharing)
16. [File Upload and Download](#16-file-upload-and-download)
17. [API Versioning](#17-api-versioning)
18. [Testing REST APIs](#18-testing-rest-apis)

---

## 1. How Web Requests Work in Spring Boot

When an HTTP request hits your Spring Boot app, here's the flow:

```
Client (Browser/Postman)
    │
    │  HTTP Request: GET /api/orders/5
    ▼
┌──────────────────────────────────────────────┐
│ Embedded Tomcat (port 8080)                   │
│    │                                          │
│    ▼                                          │
│ DispatcherServlet (front controller)          │
│    │  "Which controller handles /api/orders?" │
│    ▼                                          │
│ Handler Mapping (finds the right method)      │
│    │                                          │
│    ▼                                          │
│ OrderController.getById(5)                    │
│    │                                          │
│    ▼                                          │
│ Return Order object                           │
│    │                                          │
│    ▼                                          │
│ Jackson (converts Order → JSON)               │
│    │                                          │
│    ▼                                          │
│ HTTP Response: 200 OK + JSON body             │
└──────────────────────────────────────────────┘
    │
    ▼
Client receives JSON
```

**Key components:**
- **DispatcherServlet** — receives ALL requests, routes them to the correct controller (like ASP.NET's routing middleware)
- **Controller** — your code that handles the request
- **Jackson** — auto-converts Java objects to/from JSON (like `System.Text.Json` in .NET)

**C# equivalent:** DispatcherServlet = ASP.NET routing pipeline. Controller = `[ApiController]` class.

### The HTTP Pipeline (Request Processing Order)

Like .NET's middleware pipeline, Spring Boot processes requests through layers:

```
HTTP Request arrives
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ 1. SERVLET FILTERS (javax.servlet.Filter)                        │
│    Lowest level — runs before Spring sees the request            │
│                                                                   │
│    • CharacterEncodingFilter (UTF-8)          ← auto-added      │
│    • CorsFilter                               ← if CORS enabled │
│    • Spring Security FilterChain              ← auth/authz      │
│    • Your custom filters (@Component Filter)                     │
│                                                                   │
│    .NET equivalent: Middleware pipeline                           │
├─────────────────────────────────────────────────────────────────┤
│ 2. DISPATCHER SERVLET (front controller)                         │
│    Routes request to the correct controller method               │
│                                                                   │
│    .NET equivalent: Routing middleware                            │
├─────────────────────────────────────────────────────────────────┤
│ 3. HANDLER INTERCEPTORS (HandlerInterceptor)                     │
│    Spring-level — has access to which controller will handle it   │
│                                                                   │
│    • preHandle()       → before controller                       │
│    • postHandle()      → after controller, before response       │
│    • afterCompletion() → after response sent                     │
│                                                                   │
│    .NET equivalent: Action Filters / Result Filters              │
├─────────────────────────────────────────────────────────────────┤
│ 4. ARGUMENT RESOLUTION                                           │
│    Resolves @PathVariable, @RequestParam, @RequestBody           │
│                                                                   │
│    .NET equivalent: Model binding                                │
├─────────────────────────────────────────────────────────────────┤
│ 5. CONTROLLER METHOD                                             │
│    Your @RestController method runs                               │
├─────────────────────────────────────────────────────────────────┤
│ 6. RETURN VALUE HANDLING                                         │
│    Object → JSON/XML via Jackson (HttpMessageConverter)          │
│                                                                   │
│    .NET equivalent: Output formatters                            │
├─────────────────────────────────────────────────────────────────┤
│ 7. EXCEPTION HANDLING (@ControllerAdvice)                        │
│    If exception at any point → caught here → error response      │
│                                                                   │
│    .NET equivalent: Exception handling middleware                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
HTTP Response sent
```

### .NET Pipeline vs Spring Boot Pipeline

| .NET | Spring Boot | Scope |
|------|-------------|-------|
| `app.UseMiddleware<T>()` | `Filter` (`javax.servlet.Filter`) | All requests |
| `app.UseAuthentication()` | Spring Security `FilterChain` | All requests |
| `app.UseRouting()` + `app.MapControllers()` | `DispatcherServlet` (auto-configured) | All requests |
| `IActionFilter.OnActionExecuting` | `HandlerInterceptor.preHandle()` | Before controller |
| `IActionFilter.OnActionExecuted` | `HandlerInterceptor.postHandle()` | After controller |
| `IExceptionFilter` | `@ControllerAdvice` + `@ExceptionHandler` | Exception handling |
| Model binding | `HandlerMethodArgumentResolver` | Parameter resolution |
| Output formatters | `HttpMessageConverter` (Jackson) | Response serialization |

**Key difference:** In .NET, you build the pipeline explicitly in `Program.cs`. In Spring Boot, the pipeline is **auto-configured** — you register filters/interceptors and Spring assembles the order for you.

---

## 2. Your First REST Controller

```java
@RestController   // = @Controller + @ResponseBody (returns data, not views)
public class HelloController {

    @GetMapping("/hello")   // handles GET /hello
    public String hello() {
        return "Hello, World!";
    }

    @GetMapping("/hello-json")
    public Map<String, String> helloJson() {
        return Map.of("message", "Hello, World!", "status", "ok");
        // Jackson auto-converts to: {"message":"Hello, World!","status":"ok"}
    }
}
```

Run the app → open `http://localhost:8080/hello` → see the response.

### `@Controller` vs `@RestController`

```java
@Controller          // returns VIEW names (HTML templates — Thymeleaf, JSP)
@RestController      // returns DATA directly (JSON/XML — for APIs)

// @RestController = @Controller + @ResponseBody on every method
```

For REST APIs, always use `@RestController`.

---

## 3. Request Mapping — Routes and HTTP Methods

### Basic Annotations

```java
@RestController
@RequestMapping("/api/orders")   // base path for all methods in this controller
public class OrderController {

    @GetMapping              // GET /api/orders
    public List<Order> getAll() { ... }

    @GetMapping("/{id}")     // GET /api/orders/5
    public Order getById(@PathVariable Long id) { ... }

    @PostMapping             // POST /api/orders
    public Order create(@RequestBody Order order) { ... }

    @PutMapping("/{id}")     // PUT /api/orders/5
    public Order update(@PathVariable Long id, @RequestBody Order order) { ... }

    @PatchMapping("/{id}")   // PATCH /api/orders/5 (partial update)
    public Order patch(@PathVariable Long id, @RequestBody Map<String, Object> updates) { ... }

    @DeleteMapping("/{id}")  // DELETE /api/orders/5
    public void delete(@PathVariable Long id) { ... }
}
```

### HTTP Methods and REST Conventions

| HTTP Method | Purpose | Example | Body? |
|------------|---------|---------|:-----:|
| GET | Read/fetch data | `GET /api/orders` | No |
| POST | Create new resource | `POST /api/orders` | Yes |
| PUT | Replace entire resource | `PUT /api/orders/5` | Yes |
| PATCH | Partial update | `PATCH /api/orders/5` | Yes |
| DELETE | Remove resource | `DELETE /api/orders/5` | No |

### Multiple Paths, Produces/Consumes

```java
@GetMapping(value = {"/orders", "/orders/list"},   // multiple paths
            produces = "application/json")           // response content type
public List<Order> getAll() { ... }

@PostMapping(value = "/orders",
             consumes = "application/json",          // expects JSON body
             produces = "application/json")
public Order create(@RequestBody Order order) { ... }
```

---

## 4. Reading Request Data

### `@PathVariable` — From URL Path

```java
// GET /api/orders/42
@GetMapping("/orders/{id}")
public Order getById(@PathVariable Long id) {   // id = 42
    return orderService.findById(id);
}

// GET /api/users/alice/orders/5
@GetMapping("/users/{username}/orders/{orderId}")
public Order getUserOrder(
    @PathVariable String username,      // "alice"
    @PathVariable Long orderId          // 5
) { ... }

// Different variable name
@GetMapping("/orders/{order_id}")
public Order get(@PathVariable("order_id") Long id) { ... }
```

### `@RequestParam` — From Query String

```java
// GET /api/orders?status=pending&page=2&size=10
@GetMapping("/orders")
public List<Order> search(
    @RequestParam String status,                         // required — 400 if missing
    @RequestParam(defaultValue = "1") int page,          // optional with default
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(required = false) String customer      // optional — null if missing
) { ... }

// GET /api/orders?ids=1,2,3 or ?ids=1&ids=2&ids=3
@GetMapping("/orders")
public List<Order> getMultiple(@RequestParam List<Long> ids) { ... }
```

### `@RequestBody` — From Request Body (JSON)

```java
// POST /api/orders
// Body: {"customer": "Alice", "total": 99.99, "items": ["laptop"]}
@PostMapping("/orders")
public Order create(@RequestBody Order order) {
    // Jackson auto-deserializes JSON → Order object
    return orderService.save(order);
}
```

### `@RequestHeader` — From HTTP Headers

```java
@GetMapping("/orders")
public List<Order> getAll(
    @RequestHeader("Authorization") String token,
    @RequestHeader(value = "X-Request-Id", required = false) String requestId
) { ... }
```

### `@CookieValue` — From Cookies

```java
@GetMapping("/profile")
public String profile(@CookieValue("session_id") String sessionId) { ... }
```

### Summary Table

| Annotation | Source | Example URL/Header |
|-----------|--------|-------------------|
| `@PathVariable` | URL path segment | `/orders/{id}` → `id=5` |
| `@RequestParam` | Query string | `/orders?status=pending` |
| `@RequestBody` | Request body (JSON) | `{"name":"Alice"}` |
| `@RequestHeader` | HTTP header | `Authorization: Bearer xyz` |
| `@CookieValue` | Cookie | `Cookie: session_id=abc` |

**C# equivalent:** `@PathVariable` = `[FromRoute]`, `@RequestParam` = `[FromQuery]`, `@RequestBody` = `[FromBody]`, `@RequestHeader` = `[FromHeader]`.

---

## 5. Response — Status Codes and ResponseEntity

### Simple Return (200 OK by Default)

```java
@GetMapping("/orders/{id}")
public Order getById(@PathVariable Long id) {
    return orderService.findById(id);   // 200 OK + JSON body
}
```

### `ResponseEntity` — Full Control Over Response

```java
@GetMapping("/orders/{id}")
public ResponseEntity<Order> getById(@PathVariable Long id) {
    Order order = orderService.findById(id);
    if (order == null) {
        return ResponseEntity.notFound().build();           // 404 No body
    }
    return ResponseEntity.ok(order);                        // 200 + JSON body
}

@PostMapping("/orders")
public ResponseEntity<Order> create(@RequestBody Order order) {
    Order saved = orderService.save(order);
    URI location = URI.create("/api/orders/" + saved.getId());
    return ResponseEntity.created(location).body(saved);    // 201 + Location header + body
}

@DeleteMapping("/orders/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    orderService.delete(id);
    return ResponseEntity.noContent().build();              // 204 No Content
}
```

### Generic `ResponseEntity.status().body()` Pattern

For any status code, use the generic `.status()` builder:

```java
@PostMapping("/students")
public ResponseEntity<Student> create(@RequestBody Student student) {
    Student created = studentService.save(student);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);   // 201 + body
}

@PutMapping("/students/{id}")
public ResponseEntity<Student> update(@PathVariable Long id, @RequestBody Student student) {
    Student updated = studentService.update(id, student);
    return ResponseEntity.status(HttpStatus.OK).body(updated);        // 200 + body
}

@DeleteMapping("/students/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    studentService.delete(id);
    return ResponseEntity.status(HttpStatus.NO_CONTENT).build();      // 204 no body
}

// With custom headers
@PostMapping("/students")
public ResponseEntity<Student> create(@RequestBody Student student) {
    Student created = studentService.save(student);
    return ResponseEntity
        .status(HttpStatus.CREATED)
        .header("X-Custom-Header", "some-value")
        .header("Location", "/api/students/" + created.getId())
        .body(created);
}
```

**Three equivalent ways to return 201 Created:**

```java
// Style 1: Shortcut method
return ResponseEntity.created(URI.create("/api/students/" + id)).body(student);

// Style 2: Generic .status()
return ResponseEntity.status(HttpStatus.CREATED).body(student);

// Style 3: HTTP status code number
return ResponseEntity.status(201).body(student);
```

### Common Status Codes

| Code | Meaning | ResponseEntity Method | Generic Form |
|:----:|---------|----------------------|--------------|
| 200 | OK | `ResponseEntity.ok(body)` | `.status(HttpStatus.OK).body(obj)` |
| 201 | Created | `ResponseEntity.created(uri).body(obj)` | `.status(HttpStatus.CREATED).body(obj)` |
| 204 | No Content | `ResponseEntity.noContent().build()` | `.status(HttpStatus.NO_CONTENT).build()` |
| 400 | Bad Request | `ResponseEntity.badRequest().body(error)` | `.status(HttpStatus.BAD_REQUEST).body(err)` |
| 404 | Not Found | `ResponseEntity.notFound().build()` | `.status(HttpStatus.NOT_FOUND).build()` |
| 409 | Conflict | — | `.status(HttpStatus.CONFLICT).body(err)` |
| 500 | Internal Error | — | (use @ControllerAdvice instead) |

### `@ResponseStatus` — On Method or Exception

```java
@PostMapping("/orders")
@ResponseStatus(HttpStatus.CREATED)   // always returns 201 (no ResponseEntity needed)
public Order create(@RequestBody Order order) {
    return orderService.save(order);
}
```

---

## 6. Request and Response Body — JSON Serialization

Spring Boot uses **Jackson** to auto-convert between Java objects and JSON.

### How It Works

```java
// Java object:
public class Order {
    private Long id;
    private String customer;
    private double total;
    private LocalDateTime createdAt;
    // getters + setters (Jackson uses these)
}

// Automatically becomes JSON:
{
    "id": 1,
    "customer": "Alice",
    "total": 99.99,
    "createdAt": "2024-01-15T10:30:00"
}
```

### Controlling JSON Output

```java
public class Order {
    private Long id;

    @JsonProperty("customer_name")   // rename in JSON
    private String customer;

    @JsonIgnore                       // exclude from JSON entirely
    private String internalNote;

    @JsonFormat(pattern = "yyyy-MM-dd HH:mm")   // custom date format
    private LocalDateTime createdAt;

    @JsonInclude(JsonInclude.Include.NON_NULL)   // omit if null
    private String couponCode;
}
```

### Common Jackson Annotations

| Annotation | Purpose |
|-----------|---------|
| `@JsonProperty("name")` | Rename field in JSON |
| `@JsonIgnore` | Exclude field from JSON |
| `@JsonFormat(pattern="...")` | Date/time format |
| `@JsonInclude(NON_NULL)` | Skip null fields |
| `@JsonCreator` | Custom deserialization constructor |
| `@JsonIgnoreProperties(ignoreUnknown=true)` | Ignore extra JSON fields (on class) |

### Content Negotiation — Returning JSON or XML

Content negotiation lets the client choose the response format. The client sends an `Accept` header, and Spring responds accordingly.

**Setup — add XML support (JSON works by default):**

```xml
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
</dependency>
```

That's it — Spring Boot auto-configures XML serialization. The same endpoint now returns JSON or XML based on the `Accept` header:

```java
@GetMapping("/{id}")
public Order getById(@PathVariable Long id) {
    return orderService.findById(id);
    // Returns JSON or XML depending on Accept header — same code, no changes
}
```

```bash
# Client requests JSON
curl -H "Accept: application/json" http://localhost:8080/api/orders/1
# → {"id":1,"customer":"Alice","total":99.99}

# Client requests XML
curl -H "Accept: application/xml" http://localhost:8080/api/orders/1
# → <Order><id>1</id><customer>Alice</customer><total>99.99</total></Order>

# No Accept header → default (JSON)
curl http://localhost:8080/api/orders/1
# → {"id":1,"customer":"Alice","total":99.99}
```

**Restricting formats with `produces`:**

```java
// ONLY returns JSON — rejects XML requests with 406 Not Acceptable
@GetMapping(value = "/{id}", produces = "application/json")
public Order getById(@PathVariable Long id) { ... }

// Supports both
@GetMapping(value = "/{id}", produces = {"application/json", "application/xml"})
public Order getByIdMultiFormat(@PathVariable Long id) { ... }
```

**Global configuration — enable query parameter (`?format=xml`):**

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(true)                              // enable ?format=json
            .parameterName("format")                           // query param name
            .defaultContentType(MediaType.APPLICATION_JSON)    // default if no Accept header
            .mediaType("json", MediaType.APPLICATION_JSON)
            .mediaType("xml", MediaType.APPLICATION_XML);
    }
}
```

```bash
# Now clients can also use query param:
curl http://localhost:8080/api/orders/1?format=xml
```

**If client asks for unsupported format → 406 Not Acceptable:**

```bash
curl -H "Accept: application/pdf" http://localhost:8080/api/orders/1
# → 406 Not Acceptable
```

**C# equivalent:** Same concept. Add `builder.Services.AddControllers().AddXmlSerializerFormatters()` for XML support. ASP.NET uses `Accept` header + output formatters.

---

## 7. Validation

### Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### Adding Validation Rules

```java
public class CreateOrderRequest {

    @NotBlank(message = "Customer name is required")
    private String customer;

    @NotNull(message = "Total is required")
    @Min(value = 0, message = "Total must be positive")
    private Double total;

    @Size(min = 1, message = "At least one item required")
    private List<String> items;

    @Email(message = "Invalid email format")
    private String email;

    @Pattern(regexp = "^\\+?[0-9]{10,15}$", message = "Invalid phone number")
    private String phone;

    // getters + setters
}
```

### Triggering Validation with `@Valid`

```java
@PostMapping("/orders")
public ResponseEntity<Order> create(@Valid @RequestBody CreateOrderRequest request) {
    // If validation fails → Spring auto-returns 400 with error details
    // If validation passes → this code runs
    Order order = orderService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(order);
}
```

### Common Validation Annotations

| Annotation | Valid When |
|-----------|-----------|
| `@NotNull` | Not null |
| `@NotBlank` | Not null, not empty, not whitespace (Strings) |
| `@NotEmpty` | Not null, not empty (Strings, Collections) |
| `@Size(min, max)` | Length/size within range |
| `@Min(value)` / `@Max(value)` | Number within range |
| `@Email` | Valid email format |
| `@Pattern(regexp)` | Matches regex |
| `@Positive` / `@Negative` | Number is positive/negative |
| `@Past` / `@Future` | Date is in past/future |

### Custom Error Response (Override Default)

See Section 8 (Exception Handling) for customizing validation error responses.

---

## 8. Exception Handling

### The Problem

```java
@GetMapping("/orders/{id}")
public Order getById(@PathVariable Long id) {
    Order order = orderService.findById(id);
    if (order == null) {
        throw new RuntimeException("Order not found");   // ugly 500 error with stack trace
    }
    return order;
}
```

### Solution: `@ControllerAdvice` — Global Exception Handler

```java
// Custom exception
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}

// Error response DTO
public record ErrorResponse(
    int status,
    String message,
    LocalDateTime timestamp
) {}

// Global handler — catches exceptions from ALL controllers
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException ex) {
        return new ErrorResponse(404, ex.getMessage(), LocalDateTime.now());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)   // validation errors
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, Object> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return Map.of(
            "status", 400,
            "message", "Validation failed",
            "errors", errors
        );
    }

    @ExceptionHandler(Exception.class)   // catch-all fallback
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception ex) {
        return new ErrorResponse(500, "Internal server error", LocalDateTime.now());
    }
}
```

**Usage in controller — now clean:**

```java
@GetMapping("/orders/{id}")
public Order getById(@PathVariable Long id) {
    return orderService.findById(id);   // throws ResourceNotFoundException if not found
}
```

**Response for 404:**
```json
{
    "status": 404,
    "message": "Order not found with id: 5",
    "timestamp": "2024-01-15T10:30:00"
}
```

**C# equivalent:** `@RestControllerAdvice` = Exception handling middleware + `IExceptionHandler` / `UseExceptionHandler()`.

---

## 9. Service Layer Pattern

```
Controller → Service → Repository → Database
(HTTP)       (Logic)   (Data access)
```

```java
// Controller — handles HTTP, delegates to service
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Order create(@Valid @RequestBody CreateOrderRequest request) {
        return orderService.create(request);
    }
}

// Service — business logic, validation, orchestration
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public Order findById(Long id) {
        return orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found: " + id));
    }

    public Order create(CreateOrderRequest request) {
        Order order = new Order();
        order.setCustomer(request.getCustomer());
        order.setTotal(request.getTotal());
        order.setStatus("PENDING");
        order.setCreatedAt(LocalDateTime.now());
        return orderRepository.save(order);
    }
}
```

---

## 10. Spring Data JPA — Repository Layer

Spring Data JPA generates the implementation from just an interface:

```java
// That's it — Spring generates: findAll(), findById(), save(), delete(), count(), etc.
public interface OrderRepository extends JpaRepository<Order, Long> {

    // Custom queries — Spring generates SQL from method names!
    List<Order> findByStatus(String status);
    List<Order> findByCustomerAndStatus(String customer, String status);
    List<Order> findByTotalGreaterThan(double amount);
    List<Order> findByCreatedAtBetween(LocalDateTime start, LocalDateTime end);
    Optional<Order> findByIdAndCustomer(Long id, String customer);
    long countByStatus(String status);
    void deleteByStatus(String status);

    // Custom JPQL query
    @Query("SELECT o FROM Order o WHERE o.total > :amount ORDER BY o.total DESC")
    List<Order> findExpensiveOrders(@Param("amount") double amount);

    // Native SQL
    @Query(value = "SELECT * FROM orders WHERE status = ?1 LIMIT 10", nativeQuery = true)
    List<Order> findRecentByStatus(String status);
}
```

**No implementation class needed.** Spring Data creates a proxy at runtime that generates the SQL.

### Method Name → Query Generation Rules

| Method Name | Generated SQL |
|-------------|--------------|
| `findByStatus(s)` | `WHERE status = ?` |
| `findByCustomerAndStatus(c, s)` | `WHERE customer = ? AND status = ?` |
| `findByTotalGreaterThan(n)` | `WHERE total > ?` |
| `findByNameContaining(s)` | `WHERE name LIKE %?%` |
| `findByStatusOrderByCreatedAtDesc(s)` | `WHERE status = ? ORDER BY created_at DESC` |
| `countByStatus(s)` | `SELECT COUNT(*) WHERE status = ?` |
| `existsByEmail(e)` | `SELECT EXISTS(... WHERE email = ?)` |

---

## 11. Full CRUD API — Putting It All Together

### Entity

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String customer;

    @Column(nullable = false)
    private String status;

    private double total;

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    // constructors, getters, setters
}
```

### Controller

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping
    public List<Order> getAll() {
        return orderService.findAll();
    }

    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Order create(@Valid @RequestBody CreateOrderRequest request) {
        return orderService.create(request);
    }

    @PutMapping("/{id}")
    public Order update(@PathVariable Long id, @Valid @RequestBody UpdateOrderRequest request) {
        return orderService.update(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        orderService.delete(id);
    }
}
```

### Service

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }

    public Order findById(Long id) {
        return orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found: " + id));
    }

    public Order create(CreateOrderRequest request) {
        Order order = new Order();
        order.setCustomer(request.getCustomer());
        order.setTotal(request.getTotal());
        order.setStatus("PENDING");
        order.setCreatedAt(LocalDateTime.now());
        return orderRepository.save(order);
    }

    public Order update(Long id, UpdateOrderRequest request) {
        Order order = findById(id);
        order.setCustomer(request.getCustomer());
        order.setTotal(request.getTotal());
        order.setStatus(request.getStatus());
        return orderRepository.save(order);
    }

    public void delete(Long id) {
        if (!orderRepository.existsById(id)) {
            throw new ResourceNotFoundException("Order not found: " + id);
        }
        orderRepository.deleteById(id);
    }
}
```

---

## 12. DTOs (Data Transfer Objects)

Don't expose your entity directly — use DTOs to control what goes in/out:

```java
// Request DTOs (what the client sends)
public record CreateOrderRequest(
    @NotBlank String customer,
    @Positive double total,
    @NotEmpty List<String> items
) {}

public record UpdateOrderRequest(
    @NotBlank String customer,
    @Positive double total,
    @NotBlank String status
) {}

// Response DTO (what you send back — hides internal fields)
public record OrderResponse(
    Long id,
    String customer,
    double total,
    String status,
    LocalDateTime createdAt
) {
    // Factory method to convert Entity → DTO
    public static OrderResponse from(Order order) {
        return new OrderResponse(
            order.getId(),
            order.getCustomer(),
            order.getTotal(),
            order.getStatus(),
            order.getCreatedAt()
        );
    }
}
```

```java
// Controller returns DTOs, not entities
@GetMapping("/{id}")
public OrderResponse getById(@PathVariable Long id) {
    Order order = orderService.findById(id);
    return OrderResponse.from(order);
}

@GetMapping
public List<OrderResponse> getAll() {
    return orderService.findAll().stream()
        .map(order -> OrderResponse.from(order))
        .toList();
}
```

**Why DTOs?**
- Don't expose internal fields (password hash, internal IDs)
- Request and response can have different shapes
- Entity changes don't break your API contract
- Validation annotations on request DTOs, not entities

---

## 13. Pagination and Sorting

### Spring Data Pageable

```java
// Repository — already supports pagination (JpaRepository includes it)
public interface OrderRepository extends JpaRepository<Order, Long> {
    Page<Order> findByStatus(String status, Pageable pageable);
}

// Controller
@GetMapping
public Page<Order> getAll(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(defaultValue = "createdAt") String sortBy,
    @RequestParam(defaultValue = "desc") String direction
) {
    Sort sort = direction.equalsIgnoreCase("asc")
        ? Sort.by(sortBy).ascending()
        : Sort.by(sortBy).descending();

    Pageable pageable = PageRequest.of(page, size, sort);
    return orderService.findAll(pageable);
}
```

**Request:** `GET /api/orders?page=0&size=5&sortBy=total&direction=desc`

**Response:**
```json
{
    "content": [ ... ],        // the actual data (5 items)
    "totalElements": 42,       // total orders in DB
    "totalPages": 9,           // 42 / 5 = 9 pages
    "number": 0,               // current page (0-indexed)
    "size": 5,                 // page size
    "first": true,             // is this the first page?
    "last": false              // is this the last page?
}
```

---

## 14. Filters and Interceptors

### Filters (Servlet Level — Runs Before Spring)

```java
@Component
public class RequestLoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest req = (HttpServletRequest) request;
        long start = System.currentTimeMillis();

        System.out.println("→ " + req.getMethod() + " " + req.getRequestURI());

        chain.doFilter(request, response);   // pass to next filter / controller

        long elapsed = System.currentTimeMillis() - start;
        System.out.println("← " + req.getRequestURI() + " (" + elapsed + "ms)");
    }
}
```

### Interceptors (Spring Level — Runs After Filters, Before Controllers)

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token == null || !token.startsWith("Bearer ")) {
            response.setStatus(401);
            return false;   // stop — don't reach the controller
        }
        return true;   // continue to controller
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response,
                           Object handler, ModelAndView modelAndView) {
        // runs after controller, before response is sent
    }
}

// Register it
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new AuthInterceptor())
                .addPathPatterns("/api/**")          // apply to these paths
                .excludePathPatterns("/api/auth/**"); // except these
    }
}
```

### Filter vs Interceptor

| | Filter | Interceptor |
|--|--------|-------------|
| Level | Servlet (before Spring) | Spring MVC |
| Access to Spring beans | No (unless registered as `@Component`) | Yes |
| Access to handler info | No | Yes (knows which controller method) |
| Use for | Logging, CORS, compression, encoding | Auth, rate limiting, auditing |

**C# equivalent:** Filter = Middleware. Interceptor = Action Filter.

---

## 15. CORS (Cross-Origin Resource Sharing)

When your frontend (localhost:3000) calls your API (localhost:8080), browsers block it by default. Enable CORS:

### Per-Controller

```java
@RestController
@CrossOrigin(origins = "http://localhost:3000")   // allow this frontend origin
@RequestMapping("/api/orders")
public class OrderController { ... }
```

### Global Configuration

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:3000", "https://myapp.com")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);   // cache preflight for 1 hour
    }
}
```

---

## 16. File Upload and Download

### Upload

```java
@PostMapping("/upload")
public ResponseEntity<String> upload(@RequestParam("file") MultipartFile file) {
    if (file.isEmpty()) {
        return ResponseEntity.badRequest().body("File is empty");
    }

    String filename = file.getOriginalFilename();
    Path path = Path.of("uploads/" + filename);
    Files.copy(file.getInputStream(), path, StandardCopyOption.REPLACE_EXISTING);

    return ResponseEntity.ok("Uploaded: " + filename + " (" + file.getSize() + " bytes)");
}
```

```properties
# application.properties
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
```

### Download

```java
@GetMapping("/download/{filename}")
public ResponseEntity<Resource> download(@PathVariable String filename) {
    Path path = Path.of("uploads/" + filename);
    Resource resource = new UrlResource(path.toUri());

    return ResponseEntity.ok()
        .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + filename + "\"")
        .body(resource);
}
```

---

## 17. API Versioning

### URL Path Versioning (Most Common)

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 { ... }

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 { ... }
```

### Header Versioning

```java
@GetMapping(value = "/orders", headers = "X-API-Version=1")
public List<OrderV1> getOrdersV1() { ... }

@GetMapping(value = "/orders", headers = "X-API-Version=2")
public List<OrderV2> getOrdersV2() { ... }
```

---

## 18. Testing REST APIs

### Unit Testing Controllers (MockMvc)

```java
@WebMvcTest(OrderController.class)   // only loads the web layer (no DB, no service)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean   // mock the service dependency
    private OrderService orderService;

    @Test
    void getById_returnsOrder() throws Exception {
        Order order = new Order(1L, "Alice", 99.99, "PENDING");
        when(orderService.findById(1L)).thenReturn(order);

        mockMvc.perform(get("/api/orders/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.customer").value("Alice"))
            .andExpect(jsonPath("$.total").value(99.99));
    }

    @Test
    void getById_notFound() throws Exception {
        when(orderService.findById(99L))
            .thenThrow(new ResourceNotFoundException("Not found"));

        mockMvc.perform(get("/api/orders/99"))
            .andExpect(status().isNotFound());
    }

    @Test
    void create_returnsCreated() throws Exception {
        Order saved = new Order(1L, "Bob", 50.0, "PENDING");
        when(orderService.create(any())).thenReturn(saved);

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"customer\":\"Bob\",\"total\":50.0,\"items\":[\"book\"]}"))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").value(1));
    }
}
```

### Integration Testing (Full Stack)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OrderIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void createAndGetOrder() {
        // Create
        Map<String, Object> request = Map.of("customer", "Alice", "total", 99.99, "items", List.of("x"));
        ResponseEntity<Order> createResp = restTemplate.postForEntity("/api/orders", request, Order.class);
        assertEquals(HttpStatus.CREATED, createResp.getStatusCode());

        Long id = createResp.getBody().getId();

        // Get
        ResponseEntity<Order> getResp = restTemplate.getForEntity("/api/orders/" + id, Order.class);
        assertEquals("Alice", getResp.getBody().getCustomer());
    }
}
```

**C# equivalent:** `MockMvc` = `WebApplicationFactory<T>` + `HttpClient` in .NET integration tests.
