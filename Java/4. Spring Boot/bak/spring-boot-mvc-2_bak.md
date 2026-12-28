# Spring MVC Internals — DispatcherServlet, HandlerMapping, and Building from Scratch

> This guide explains how Spring MVC works internally, then builds a complete MVC app from scratch using raw dependencies (no Spring Boot starters) — so you understand what Boot auto-configures for you.

---

## Table of Contents

1. [What is Spring MVC?](#1-what-is-spring-mvc)
2. [DispatcherServlet — The Front Controller](#2-dispatcherservlet--the-front-controller)
3. [HandlerMapping — Finding the Right Controller Method](#3-handlermapping--finding-the-right-controller-method)
4. [HandlerAdapter — Executing the Controller Method](#4-handleradapter--executing-the-controller-method)
5. [Argument Resolution — How Parameters Are Resolved](#5-argument-resolution--how-parameters-are-resolved)
6. [Message Converters — How JSON Becomes Java and Vice Versa](#6-message-converters--how-json-becomes-java-and-vice-versa)
7. [Complete Request-Response Flow](#7-complete-request-response-flow)
8. [Building a Spring MVC App from Scratch (No Starters)](#8-building-a-spring-mvc-app-from-scratch-no-starters)
9. [ViewResolver and JSP Flow](#9-viewresolver-and-jsp-flow)
10. [Simple JSP Example with Spring MVC](#10-simple-jsp-example-with-spring-mvc)

---

## 1. What is Spring MVC?

Spring MVC is a web framework built on top of Servlets that implements the **Model-View-Controller** pattern:

```
MVC Pattern:
─────────────
Model      = data (Java objects — Employee, Order)
View       = presentation (JSON, HTML/JSP, XML)
Controller = handles request, coordinates model + view
```

Spring MVC replaces the "one servlet per resource" approach with a single **DispatcherServlet** (front controller) that delegates to many **@Controller** methods.

```
Raw Servlets:    OrderServlet + UserServlet + PaymentServlet (each does everything)
Spring MVC:      DispatcherServlet → [OrderController, UserController, PaymentController]
                 (one servlet handles plumbing, controllers handle business logic)
```

---

## 2. DispatcherServlet — The Front Controller

### Why "Front Controller"?

ALL HTTP requests hit ONE servlet first — `DispatcherServlet`. It's the single entry point (the "front door") that decides what happens next.

```
                    ALL requests
                         │
                         ▼
┌────────────────────────────────────────────────────────────┐
│              DispatcherServlet                               │
│              (Front Controller)                              │
│                                                              │
│  "I receive EVERY request and orchestrate the response"      │
│                                                              │
│  1. Which controller handles this URL? → HandlerMapping      │
│  2. How do I call that method? → HandlerAdapter              │
│  3. What args does it need? → ArgumentResolvers              │
│  4. Execute the controller method                            │
│  5. How to write the response? → MessageConverters/ViewResolver │
│  6. Handle exceptions? → ExceptionHandlerResolver            │
└────────────────────────────────────────────────────────────┘
         │                │                │
         ▼                ▼                ▼
  OrderController   UserController   PaymentController
```

### DispatcherServlet IS a Servlet

```java
// Class hierarchy:
DispatcherServlet
    extends FrameworkServlet
        extends HttpServletBean
            extends HttpServlet         ← standard Servlet!
                extends GenericServlet
                    implements Servlet   ← the Servlet interface
```

Tomcat sees DispatcherServlet as just another servlet. It calls `service(request, response)` on it. DispatcherServlet then does all the Spring MVC orchestration internally.

### How Tomcat Uses DispatcherServlet

```java
// What Tomcat does (internally):
// 1. On startup → creates DispatcherServlet, calls init()
// 2. On every request → calls dispatcherServlet.service(req, resp)

// What DispatcherServlet.init() does:
// - Creates Spring ApplicationContext (IoC container)
// - Scans for @Controller classes
// - Builds HandlerMapping (URL → method table)
// - Registers MessageConverters (Jackson for JSON)
// - Registers ArgumentResolvers (@PathVariable, @RequestBody)

// What DispatcherServlet.service() does on each request:
// - Receives HttpServletRequest from Tomcat
// - Looks up handler (controller method) via HandlerMapping
// - Calls handler via HandlerAdapter
// - Converts return value via MessageConverter or ViewResolver
// - Writes to HttpServletResponse → Tomcat sends to client
```

---

## 3. HandlerMapping — Finding the Right Controller Method

### What It Does

`HandlerMapping` answers: **"Given this URL and HTTP method, which controller method should handle it?"**

```java
// You write:
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping("/{id}")          // GET /api/orders/5
    public Order getById() { }

    @PostMapping                   // POST /api/orders
    public Order create() { }

    @GetMapping                    // GET /api/orders
    public List<Order> getAll() { }
}

// Spring builds this mapping table at startup:
// ┌──────────────────────────────────────────────────────────────┐
// │ HandlerMapping (built during init)                            │
// │                                                                │
// │  GET  /api/orders      → OrderController.getAll()             │
// │  GET  /api/orders/{id} → OrderController.getById()            │
// │  POST /api/orders      → OrderController.create()             │
// │  GET  /api/users       → UserController.getAll()              │
// │  ...                                                           │
// └──────────────────────────────────────────────────────────────┘
```

### How Controller Methods Are Selected

When a request comes in, HandlerMapping matches by:
1. **URL pattern** — `/api/orders/5` matches `/api/orders/{id}`
2. **HTTP method** — GET vs POST vs PUT
3. **Headers/params** (if specified in `@RequestMapping`)
4. **Content-Type / Accept** (produces/consumes)

```
Request: GET /api/orders/5

HandlerMapping checks:
  GET  /api/orders      → no (path doesn't match — no {id} part)
  GET  /api/orders/{id} → YES! (pattern matches, method matches)
  POST /api/orders      → no (method doesn't match — it's GET not POST)

Result: OrderController.getById() with {id}=5
```

### Types of HandlerMapping

| Implementation | How It Finds Handlers |
|---------------|----------------------|
| `RequestMappingHandlerMapping` | Scans `@RequestMapping` / `@GetMapping` annotations (99% of cases) |
| `SimpleUrlHandlerMapping` | Explicit URL → bean mapping (legacy) |
| `BeanNameUrlHandlerMapping` | Bean name IS the URL (very legacy) |

---

## 4. HandlerAdapter — Executing the Controller Method

### What It Does

`HandlerAdapter` knows **how to call** the controller method. It handles:
- Resolving method parameters (`@PathVariable`, `@RequestBody`, etc.)
- Calling the method via reflection
- Processing the return value

```
HandlerMapping: "Use OrderController.getById(Long id)"
HandlerAdapter: "OK, I need to:
  1. Extract {id} from URL → 5
  2. Convert to Long → 5L
  3. Call method: controller.getById(5L)
  4. Get return value: Order object
  5. Convert to JSON via MessageConverter
  6. Write to response"
```

### Internal Flow of HandlerAdapter

```java
// Simplified — what RequestMappingHandlerAdapter does:
public Object handle(HttpServletRequest request, HttpServletResponse response,
                     HandlerMethod handlerMethod) {

    // 1. Resolve each parameter of the controller method
    Object[] args = new Object[handlerMethod.getParameterCount()];
    for (int i = 0; i < args.length; i++) {
        MethodParameter param = handlerMethod.getMethodParameters()[i];

        if (param.hasAnnotation(PathVariable.class)) {
            args[i] = extractPathVariable(request, param);    // "/5" → 5L
        } else if (param.hasAnnotation(RequestBody.class)) {
            args[i] = readRequestBody(request, param);        // JSON → Object
        } else if (param.hasAnnotation(RequestParam.class)) {
            args[i] = request.getParameter(param.getName());  // ?status=active
        }
    }

    // 2. Invoke the controller method
    Object returnValue = handlerMethod.invoke(args);  // calls your code

    // 3. Handle the return value
    if (handlerMethod.hasAnnotation(ResponseBody.class)) {
        writeJson(response, returnValue);   // Object → JSON
    } else {
        resolveView(returnValue);           // String → JSP/Thymeleaf
    }

    return returnValue;
}
```

---

## 5. Argument Resolution — How Parameters Are Resolved

### @PathVariable — Extracted from URL Pattern

```java
// URL: GET /api/orders/42
// Mapping: @GetMapping("/api/orders/{id}")
public Order getById(@PathVariable Long id) { }
// HandlerMapping matched "{id}" → "42"
// ArgumentResolver converts String "42" → Long 42
```

**How it works internally:**
```
URL pattern: /api/orders/{id}
Actual URL:  /api/orders/42

1. Pattern matcher extracts: {id} = "42"
2. Stored in request attributes as Map: {"id" → "42"}
3. @PathVariable resolver reads from this map
4. Converts "42" to the parameter type (Long) using ConversionService
5. Passes 42L to your method
```

### @RequestParam — From Query String

```java
// URL: GET /api/orders?status=active&page=2
public List<Order> search(@RequestParam String status,
                          @RequestParam(defaultValue = "1") int page) { }
// resolver calls: request.getParameter("status") → "active"
// resolver calls: request.getParameter("page") → "2" → converts to int 2
```

### @RequestBody — JSON Body → Java Object

```java
// POST /api/orders
// Body: {"customer":"Alice","total":99.99}
public Order create(@RequestBody Order order) { }
// 1. Read request body stream (raw JSON string)
// 2. Check Content-Type header → "application/json"
// 3. Find matching MessageConverter → Jackson's MappingJackson2HttpMessageConverter
// 4. Jackson deserializes JSON → new Order(customer="Alice", total=99.99)
// 5. Pass Order object to your method
```

### How the Resolver Knows Which Strategy to Use

```
For each method parameter:
  Has @PathVariable? → PathVariableMethodArgumentResolver
  Has @RequestParam? → RequestParamMethodArgumentResolver
  Has @RequestBody?  → RequestResponseBodyMethodProcessor (uses Jackson)
  Has @RequestHeader? → RequestHeaderMethodArgumentResolver
  Has @CookieValue?  → ServletCookieValueMethodArgumentResolver
  Is HttpServletRequest? → pass the raw request object directly
  Is Pageable?        → PageableHandlerMethodArgumentResolver
  None of the above?  → try ModelAttributeMethodProcessor (form data)
```

---

## 6. Message Converters — How JSON Becomes Java and Vice Versa

### Request: JSON → Java (Deserialization)

```
Client sends:
POST /api/orders
Content-Type: application/json
Body: {"customer":"Alice","total":99.99}

DispatcherServlet:
1. Sees @RequestBody annotation on parameter
2. Reads Content-Type header → "application/json"
3. Finds converter that supports application/json → MappingJackson2HttpMessageConverter
4. Jackson reads InputStream → creates Order object
5. Passes object to controller method
```

### Response: Java → JSON (Serialization)

```
Controller returns: new Order(1, "Alice", 99.99)

DispatcherServlet:
1. Sees @ResponseBody (or @RestController)
2. Reads Accept header from client → "application/json"
3. Finds converter → MappingJackson2HttpMessageConverter
4. Jackson converts Order → {"id":1,"customer":"Alice","total":99.99}
5. Sets Content-Type: application/json
6. Writes JSON to HttpServletResponse OutputStream
```

### Registered Converters (Priority Order)

| Converter | Handles | Reads | Writes |
|-----------|---------|:-----:|:------:|
| `MappingJackson2HttpMessageConverter` | `application/json` | JSON → Object | Object → JSON |
| `MappingJackson2XmlHttpMessageConverter` | `application/xml` | XML → Object | Object → XML |
| `StringHttpMessageConverter` | `text/plain` | Body → String | String → body |
| `ByteArrayHttpMessageConverter` | `application/octet-stream` | Bytes | Bytes |
| `FormHttpMessageConverter` | `application/x-www-form-urlencoded` | Form data | Form data |

---

## 7. Complete Request-Response Flow

```
Client: POST /api/orders  Content-Type: application/json  Body: {"customer":"Alice","total":99.99}
    │
    ▼
┌─── TOMCAT ──────────────────────────────────────────────────────────────────┐
│ 1. Accept TCP connection                                                     │
│ 2. Parse HTTP → HttpServletRequest                                           │
│ 3. Find servlet for "/*" → DispatcherServlet                                │
│ 4. Call: dispatcherServlet.service(request, response)                        │
└──────┬──────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─── DISPATCHER SERVLET ──────────────────────────────────────────────────────┐
│                                                                               │
│ 5. Run Filters (security, CORS, logging)                                      │
│       │                                                                       │
│       ▼                                                                       │
│ 6. HandlerMapping.getHandler(request)                                         │
│    → matches: POST /api/orders → OrderController.create(Order)                │
│       │                                                                       │
│       ▼                                                                       │
│ 7. Run Interceptors: preHandle()                                              │
│       │                                                                       │
│       ▼                                                                       │
│ 8. HandlerAdapter resolves arguments:                                         │
│    → sees @RequestBody Order → reads body → Jackson deserializes              │
│    → Order{customer="Alice", total=99.99}                                     │
│       │                                                                       │
│       ▼                                                                       │
│ 9. Invoke: orderController.create(order)                                      │
│    → YOUR CODE RUNS HERE                                                      │
│    → returns: Order{id=1, customer="Alice", total=99.99, status="PENDING"}    │
│       │                                                                       │
│       ▼                                                                       │
│ 10. Return value handling:                                                    │
│     → @RestController = @ResponseBody → use MessageConverter                  │
│     → Jackson serializes: {"id":1,"customer":"Alice","total":99.99,...}       │
│     → Sets: Content-Type: application/json, Status: 201                       │
│       │                                                                       │
│       ▼                                                                       │
│ 11. Run Interceptors: postHandle()                                            │
│       │                                                                       │
│       ▼                                                                       │
│ 12. Write response to HttpServletResponse                                     │
└──────┬──────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─── TOMCAT ──────────────────────────────────────────────────────────────────┐
│ 13. Flush response bytes → TCP → client                                      │
└─────────────────────────────────────────────────────────────────────────────┘
       │
       ▼
Client receives: HTTP/1.1 201 Created  {"id":1,"customer":"Alice","total":99.99}
```

---

## 8. Building a Spring MVC App from Scratch (No Starters)

This builds what Spring Boot auto-configures — manually. You'll see exactly what Boot does for you.

### Project Structure

```
spring-mvc-from-scratch/
├── pom.xml
└── src/main/java/com/example/
    ├── Main.java                  ← starts embedded Tomcat + Spring
    ├── config/
    │   └── WebConfig.java         ← Spring MVC configuration
    ├── controller/
    │   └── EmployeeController.java
    ├── model/
    │   └── Employee.java
    └── service/
        └── EmployeeService.java
```

### `pom.xml` — Raw Dependencies (No Starters)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>spring-mvc-from-scratch</artifactId>
    <version>1.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <spring.version>6.1.2</spring.version>
    </properties>

    <dependencies>
        <!-- Spring MVC (includes spring-core, spring-context, spring-web) -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- Embedded Tomcat (we start it programmatically — no external install) -->
        <dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-core</artifactId>
            <version>10.1.18</version>
        </dependency>

        <!-- Jackson — JSON serialization/deserialization -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.16.1</version>
        </dependency>

        <!-- Jackson Java 8 date/time support (LocalDate, LocalDateTime) -->
        <dependency>
            <groupId>com.fasterxml.jackson.datatype</groupId>
            <artifactId>jackson-datatype-jsr310</artifactId>
            <version>2.16.1</version>
        </dependency>
    </dependencies>

    <build>
        <finalName>spring-mvc-app</finalName>
    </build>

</project>
```

**What Spring Boot starter-web gives you (that we're doing manually):**
- `spring-webmvc` ← we add manually
- `tomcat-embed-core` ← we add manually
- `jackson-databind` ← we add manually
- Auto-configuration of DispatcherServlet ← we do manually in Main.java
- Auto-configuration of Jackson ← we do manually in WebConfig.java

### `Main.java` — Start Embedded Tomcat + Wire Spring Context

```java
package com.example;

import org.apache.catalina.Context;
import org.apache.catalina.LifecycleException;
import org.apache.catalina.startup.Tomcat;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.servlet.DispatcherServlet;
import com.example.config.WebConfig;

import java.io.File;

public class Main {
    public static void main(String[] args) throws LifecycleException {

        // ═══ STEP 1: Create embedded Tomcat server ═══
        Tomcat tomcat = new Tomcat();
        tomcat.setPort(8080);                    // listen on port 8080
        tomcat.getConnector();                   // initialize the HTTP connector

        // Base directory for Tomcat (temp files, JSP compilation, etc.)
        String baseDoc = new File("src/main/webapp").getAbsolutePath();
        String contextPath = "";                 // deploy at root "/" (no /my-app prefix)

        // Create a Tomcat web application context
        Context context = tomcat.addContext(contextPath, baseDoc);

        // ═══ STEP 2: Create Spring IoC Container (ApplicationContext) ═══
        // This is what Spring Boot's @SpringBootApplication does automatically
        AnnotationConfigWebApplicationContext springContext =
                new AnnotationConfigWebApplicationContext();
        springContext.register(WebConfig.class);  // register our @Configuration class
        // Spring will scan for @Controller, @Service, etc. from WebConfig's @ComponentScan

        // ═══ STEP 3: Create DispatcherServlet and connect it to Spring Context ═══
        // This is what Spring Boot auto-configures with DispatcherServletAutoConfiguration
        DispatcherServlet dispatcherServlet = new DispatcherServlet(springContext);
        // DispatcherServlet receives the Spring context → knows about all controllers

        // ═══ STEP 4: Register DispatcherServlet with Tomcat ═══
        // Map it to "/*" — ALL requests go through DispatcherServlet (front controller)
        Tomcat.addServlet(context, "dispatcher", dispatcherServlet);
        context.addServletMappingDecoded("/", "dispatcher");
        // Now: Tomcat receives request → passes to DispatcherServlet → routes to controller

        // ═══ STEP 5: Start Tomcat ═══
        tomcat.start();
        System.out.println("═══════════════════════════════════════════════");
        System.out.println("  Server started: http://localhost:8080");
        System.out.println("  Try: GET http://localhost:8080/api/employees");
        System.out.println("═══════════════════════════════════════════════");

        // Keep the main thread alive (Tomcat runs on daemon threads)
        tomcat.getServer().await();
    }
}
```

### `WebConfig.java` — Spring MVC Configuration

```java
package com.example.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.converter.HttpMessageConverter;
import org.springframework.http.converter.json.MappingJackson2HttpMessageConverter;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import java.util.List;

@Configuration          // this is a Spring configuration class (source of beans)
@EnableWebMvc           // enables Spring MVC: HandlerMapping, HandlerAdapter, etc.
@ComponentScan("com.example")  // scan for @Controller, @Service, @Component
public class WebConfig implements WebMvcConfigurer {

    // ═══ Configure Jackson as the JSON MessageConverter ═══
    // Without this, Spring MVC can't convert objects to/from JSON
    // Spring Boot auto-configures this — we do it manually
    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());                    // support LocalDate etc.
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS); // "2024-01-15" not [2024,1,15]

        MappingJackson2HttpMessageConverter jsonConverter =
                new MappingJackson2HttpMessageConverter(mapper);

        converters.add(jsonConverter);  // register Jackson converter
        // Now: @RequestBody reads JSON → Object, @ResponseBody writes Object → JSON
    }
}
```

### `Employee.java` — Model

```java
package com.example.model;

import java.time.LocalDate;

public class Employee {
    private Long id;
    private String name;
    private String department;
    private double salary;
    private LocalDate hireDate;

    public Employee() {}   // Jackson needs no-arg constructor

    public Employee(Long id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.hireDate = LocalDate.now();
    }

    // getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }
    public double getSalary() { return salary; }
    public void setSalary(double salary) { this.salary = salary; }
    public LocalDate getHireDate() { return hireDate; }
    public void setHireDate(LocalDate hireDate) { this.hireDate = hireDate; }
}
```

### `EmployeeService.java` — Service (HashMap as DB)

```java
package com.example.service;

import com.example.model.Employee;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@Service   // Spring creates and manages this bean (DI works!)
public class EmployeeService {

    private final Map<Long, Employee> database = new ConcurrentHashMap<>();
    private final AtomicLong idGen = new AtomicLong(1);

    public EmployeeService() {
        // Seed data
        save(new Employee(null, "Alice", "Engineering", 85000));
        save(new Employee(null, "Bob", "Marketing", 65000));
        save(new Employee(null, "Charlie", "Engineering", 92000));
    }

    public List<Employee> findAll() {
        return new ArrayList<>(database.values());
    }

    public Optional<Employee> findById(Long id) {
        return Optional.ofNullable(database.get(id));
    }

    public Employee save(Employee emp) {
        if (emp.getId() == null) {
            emp.setId(idGen.getAndIncrement());
        }
        database.put(emp.getId(), emp);
        return emp;
    }

    public boolean delete(Long id) {
        return database.remove(id) != null;
    }
}
```

### `EmployeeController.java` — REST Controller

```java
package com.example.controller;

import com.example.model.Employee;
import com.example.service.EmployeeService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;

@RestController                    // @Controller + @ResponseBody (returns JSON, not views)
@RequestMapping("/api/employees")  // base path for all methods
public class EmployeeController {

    private final EmployeeService service;

    // Constructor injection — Spring injects EmployeeService automatically (DI!)
    // Compare to raw Servlet where we did: this.service = new EmployeeService() in init()
    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    // GET /api/employees → list all
    @GetMapping
    public List<Employee> getAll() {
        return service.findAll();
        // Spring auto-converts List<Employee> → JSON array via Jackson
    }

    // GET /api/employees/5 → get by ID
    @GetMapping("/{id}")
    public ResponseEntity<Employee> getById(@PathVariable Long id) {
        // @PathVariable: DispatcherServlet extracts "5" from URL, converts to Long
        return service.findById(id)
                .map(emp -> ResponseEntity.ok(emp))                    // 200 + body
                .orElse(ResponseEntity.notFound().build());            // 404
    }

    // POST /api/employees → create
    @PostMapping
    public ResponseEntity<Employee> create(@RequestBody Employee employee) {
        // @RequestBody: Jackson reads JSON from request body → Employee object
        Employee saved = service.save(employee);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved); // 201
    }

    // PUT /api/employees/5 → update
    @PutMapping("/{id}")
    public ResponseEntity<Employee> update(@PathVariable Long id,
                                           @RequestBody Employee employee) {
        if (service.findById(id).isEmpty()) {
            return ResponseEntity.notFound().build();
        }
        employee.setId(id);
        Employee updated = service.save(employee);
        return ResponseEntity.ok(updated);
    }

    // DELETE /api/employees/5 → delete
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (service.delete(id)) {
            return ResponseEntity.noContent().build();                 // 204
        }
        return ResponseEntity.notFound().build();                     // 404
    }
}
```

### Run It

```bash
mvn clean compile exec:java -Dexec.mainClass="com.example.Main"
# Or package and run:
mvn clean package
java -cp "target/classes:target/dependency/*" com.example.Main
```

### Test It

```bash
curl http://localhost:8080/api/employees
curl http://localhost:8080/api/employees/1
curl -X POST http://localhost:8080/api/employees -H "Content-Type: application/json" \
     -d '{"name":"Diana","department":"HR","salary":72000}'
curl -X DELETE http://localhost:8080/api/employees/2
```

### What Spring Boot Does That We Did Manually

| We did manually | Spring Boot does automatically |
|----------------|-------------------------------|
| Create `Tomcat` instance, set port | `spring-boot-starter-web` auto-configures embedded Tomcat |
| Create `AnnotationConfigWebApplicationContext` | `SpringApplication.run()` creates it |
| Register `WebConfig.class` | `@SpringBootApplication` = `@ComponentScan` + `@Configuration` |
| Create `DispatcherServlet` | `DispatcherServletAutoConfiguration` |
| Register servlet with Tomcat | Auto-registered at "/" |
| Configure Jackson `MessageConverter` | `JacksonAutoConfiguration` + `HttpMessageConvertersAutoConfiguration` |
| `@EnableWebMvc` | `WebMvcAutoConfiguration` (with more sensible defaults) |
| `tomcat.start()` + `await()` | `SpringApplication.run()` handles lifecycle |

---

## 9. ViewResolver and JSP Flow

When a controller returns a **view name** (String) instead of data, Spring uses a `ViewResolver` to find the actual template (JSP, Thymeleaf, etc.):

```
@Controller (NOT @RestController)
Return "hello"
    │
    ▼
ViewResolver: prefix + "hello" + suffix → /WEB-INF/views/hello.jsp
    │
    ▼
JSP renders HTML → response sent to client
```

```java
// Configuration
@Bean
public InternalResourceViewResolver viewResolver() {
    InternalResourceViewResolver resolver = new InternalResourceViewResolver();
    resolver.setPrefix("/WEB-INF/views/");   // look in this folder
    resolver.setSuffix(".jsp");               // files end with .jsp
    return resolver;
}

// Controller returns view name (not JSON)
@Controller   // NOT @RestController
public class PageController {

    @GetMapping("/hello")
    public String hello(Model model) {
        model.addAttribute("name", "Alice");  // pass data to the view
        return "hello";                        // → resolved to /WEB-INF/views/hello.jsp
    }
}
```

### REST Controller vs View Controller

```java
@RestController     // @ResponseBody on all methods → returns DATA (JSON/XML)
@Controller         // returns VIEW NAMES → ViewResolver finds the template

// @RestController
@GetMapping("/api/users")
public List<User> getUsers() {
    return userService.findAll();   // → Jackson converts to JSON
}

// @Controller
@GetMapping("/users")
public String usersPage(Model model) {
    model.addAttribute("users", userService.findAll());
    return "users";   // → /WEB-INF/views/users.jsp renders HTML
}
```

---

## 10. Simple JSP Example with Spring MVC

### `hello.jsp` (at `src/main/webapp/WEB-INF/views/hello.jsp`)

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Hello</title></head>
<body>
    <h1>Hello, ${name}!</h1>
    <p>Welcome to Spring MVC with JSP.</p>
</body>
</html>
```

### Controller

```java
@Controller
public class PageController {

    @GetMapping("/hello")
    public String hello(@RequestParam(defaultValue = "World") String name, Model model) {
        model.addAttribute("name", name);     // available as ${name} in JSP
        model.addAttribute("time", LocalDateTime.now());
        return "hello";                        // → /WEB-INF/views/hello.jsp
    }

    @GetMapping("/employees")
    public String employeesPage(Model model) {
        model.addAttribute("employees", employeeService.findAll());
        return "employees";                    // → /WEB-INF/views/employees.jsp
    }
}
```

### Flow Diagram (View Resolution)

```
GET /hello?name=Alice
    │
    ▼
DispatcherServlet
    │
    ├─► HandlerMapping: GET /hello → PageController.hello()
    │
    ├─► HandlerAdapter: resolve @RequestParam name="Alice"
    │                    inject Model object
    │
    ├─► Execute: controller.hello("Alice", model)
    │            model.addAttribute("name", "Alice")
    │            return "hello"
    │
    ├─► ViewResolver: "hello" → /WEB-INF/views/hello.jsp
    │
    ├─► JSP Engine: renders hello.jsp with model data
    │               ${name} → "Alice"
    │
    └─► Response: HTML page sent to browser
```

### When to Use JSP vs REST API

| | `@Controller` + JSP/Thymeleaf | `@RestController` + JSON |
|--|:---:|:---:|
| Returns | HTML pages (server-rendered) | Data (JSON/XML) |
| Client | Browser (renders HTML) | JavaScript app, mobile app, other services |
| Model | Data passed via `Model` object | Data returned directly |
| View | JSP, Thymeleaf, Freemarker | No view — Jackson converts to JSON |
| Modern? | Legacy (SSR) — Thymeleaf still used | Standard for APIs (React/Angular frontend) |

**In 2024+:** Most new apps use `@RestController` (REST API) + separate frontend (React, Angular, Vue). JSP is legacy but important to understand for existing codebases.
