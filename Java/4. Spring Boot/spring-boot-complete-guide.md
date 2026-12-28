# Spring and Spring Boot — Complete Master Guide

> **A comprehensive guide from Servlets to Spring Boot internals.**
> Combines all Spring/Boot notes into a single learning path.
>
> **Reading Order:** Part 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10
> Parts 1-8 are beginner-friendly. Part 9 is intermediate. Part 10 is advanced (staff-level).
>
> **Sources combined:** spring-mvc-prereqs.md, spring-basics.md, spring-boot-mvc.md, spring-boot-mvc-2.md, spring-boot-mvc-3.md, java-jdbc.md, spring-data-jpa.md, spring-boot-internals.md
>
> **Numbering note:** this single-file guide keeps its original 10-Part numbering. The separate Part files in this folder are numbered 1 to 13 because Maven (Part 1), Hibernate (Part 9) and Multi-Threading in Spring Boot (Part 12) were added, and a companion note 10.1 sits next to Spring Data JPA.

---

## Master Table of Contents

### [Part 1: Foundations — Servlets, Tomcat, and the Web](#part-1-foundations--servlets-tomcat-and-the-web)
- [1. Why java.net Is Not Enough for Web Apps](#1-why-javanet-is-not-enough-for-web-apps)
- [2. What Are Servlets?](#2-what-are-servlets)
- [3. What Is a Servlet Container (Tomcat)?](#3-what-is-a-servlet-container-tomcat)
- [4. How Tomcat Receives HTTP Requests](#4-how-tomcat-receives-http-requests)
- [5. HttpServletRequest and HttpServletResponse](#5-httpservletrequest-and-httpservletresponse)
- [6. Servlet Lifecycle](#6-servlet-lifecycle)
- [7. Writing a Servlet — Step by Step](#7-writing-a-servlet--step-by-step)
- [8. WAR Files — Packaging for Deployment](#8-war-files--packaging-for-deployment)
- [9. External Tomcat Deployment](#9-external-tomcat-deployment)
- [9.5. Servlet Lifecycle — Deep Dive (How Tomcat Manages Your Servlet)](#95-servlet-lifecycle--deep-dive-how-tomcat-manages-your-servlet)
- [10. Problems with Raw Servlets](#10-problems-with-raw-servlets)
- [11. Why Spring Boot Uses Embedded Tomcat](#11-why-spring-boot-uses-embedded-tomcat)
  - [WAR vs JAR](#war-vs-jar)
- [12. How Servlets Become Spring MVC (DispatcherServlet)](#12-how-servlets-become-spring-mvc-dispatcherservlet)
- [13. Full CRUD API with Servlets + Tomcat (Step-by-Step)](#13-full-crud-api-with-servlets--tomcat-step-by-step)
- [14. Why We Need Spring Framework](#14-why-we-need-spring-framework)

### [Part 2: Spring Core — IoC, Dependency Injection, and Beans](#part-2-spring-core--ioc-dependency-injection-and-beans)
- [1. The Problem — Tightly Coupled Code](#1-the-problem--tightly-coupled-code)
- [2. Dependency Injection Without Any Framework](#2-dependency-injection-without-any-framework)
- [3. What is Spring?](#3-what-is-spring)
- [4. Spring IoC Container and ApplicationContext](#4-spring-ioc-container-and-applicationcontext)
  - [Transitioning from Manual DI to Spring — Step by Step](#transitioning-from-manual-di-to-spring--step-by-step)
  - [ApplicationContext Implementations](#applicationcontext-implementations)
- [5. Beans — What Are They?](#5-beans--what-are-they)
- [6. Defining Beans — Three Ways](#6-defining-beans--three-ways)
- [6.5. Bean Definitions — How Spring Knows What to Create](#65-bean-definitions--how-spring-knows-what-to-create)
- [7. Component Scanning and Stereotype Annotations](#7-component-scanning-and-stereotype-annotations)
- [8. Dependency Injection in Spring](#8-dependency-injection-in-spring)
- [9. Bean Scopes](#9-bean-scopes)
- [10. Bean Lifecycle](#10-bean-lifecycle)

### [Part 3: Spring Core — Advanced Features (AOP, Events, Profiles)](#part-3-spring-core--advanced-features-aop-events-profiles)
- [11. Profiles and Conditional Beans](#11-profiles-and-conditional-beans)
- [12. Properties and Configuration](#12-properties-and-configuration)
- [13. AOP (Aspect-Oriented Programming)](#13-aop-aspect-oriented-programming)
- [14. Events — Decoupled Communication](#14-events--decoupled-communication)
- [15. Advanced Bean Concepts](#15-advanced-bean-concepts)

### [Part 4: Spring Boot — From Spring's Pain Points to Auto-Configuration](#part-4-spring-boot--from-springs-pain-points-to-auto-configuration)
- [16. Problems with Spring (Without Boot)](#16-problems-with-spring-without-boot)
- [17. Enter Spring Boot — Solving Spring's Pain Points](#17-enter-spring-boot--solving-springs-pain-points)
- [18. Spring Boot Auto-Configuration](#18-spring-boot-auto-configuration)
- [19. Spring Boot Starters](#19-spring-boot-starters)
- [20. Creating a Spring Boot App — Step by Step](#20-creating-a-spring-boot-app--step-by-step)
- [21. What Does `@SpringBootApplication` Do?](#21-what-does-springbootapplication-do)
- [22. ApplicationRunner and CommandLineRunner](#22-applicationrunner-and-commandlinerunner)
- [23. Environment-Specific Configuration (Multiple Databases)](#23-environment-specific-configuration-multiple-databases)
- [24. Spring Boot vs Spring — Summary](#24-spring-boot-vs-spring--summary)

### [Part 5: Spring MVC — REST API Development](#part-5-spring-mvc--rest-api-development)
- [1. How Web Requests Work in Spring Boot](#1-how-web-requests-work-in-spring-boot)
- [2. Your First REST Controller](#2-your-first-rest-controller)
- [3. Request Mapping — Routes and HTTP Methods](#3-request-mapping--routes-and-http-methods)
- [4. Reading Request Data](#4-reading-request-data)
- [5. Response — Status Codes and ResponseEntity](#5-response--status-codes-and-responseentity)
- [6. Request and Response Body — JSON Serialization](#6-request-and-response-body--json-serialization)
- [7. Spring MVC Internals — DispatcherServlet, HandlerMapping, and Building from Scratch](#7-spring-mvc-internals--dispatcherservlet-handlermapping-and-building-from-scratch)
  - [7.1. What is Spring MVC?](#71-what-is-spring-mvc)
  - [7.2. DispatcherServlet — The Front Controller](#72-dispatcherservlet--the-front-controller)
  - [7.3. HandlerMapping — Finding the Right Controller Method](#73-handlermapping--finding-the-right-controller-method)
  - [7.4. HandlerAdapter — Executing the Controller Method](#74-handleradapter--executing-the-controller-method)
  - [7.5. Argument Resolution — How Parameters Are Resolved](#75-argument-resolution--how-parameters-are-resolved)
  - [7.6. Message Converters — How JSON Becomes Java and Vice Versa](#76-message-converters--how-json-becomes-java-and-vice-versa)
  - [7.7. Complete Request-Response Flow](#77-complete-request-response-flow)
  - [7.8. Building a Spring MVC App from Scratch (No Starters)](#78-building-a-spring-mvc-app-from-scratch-no-starters)
  - [7.9. ViewResolver and JSP Flow](#79-viewresolver-and-jsp-flow)
  - [7.10. Simple JSP Example with Spring MVC](#710-simple-jsp-example-with-spring-mvc)

### [Part 6: DTOs, Validation, and Exception Handling](#part-6-dtos-validation-and-exception-handling)
- [1. What Are DTOs and Why Use Them?](#1-what-are-dtos-and-why-use-them)
- [2. Entity vs DTO — The Separation](#2-entity-vs-dto--the-separation)
- [3. Creating DTOs (Request and Response)](#3-creating-dtos-request-and-response)
- [4. Mapping DTO ↔ Entity — Four Approaches](#4-mapping-dto--entity--four-approaches)
- [5. Validation — Setup and Basics](#5-validation--setup-and-basics)
- [6. All Validation Annotations — Full Reference](#6-all-validation-annotations--full-reference)
- [7. Custom Validation Annotations](#7-custom-validation-annotations)
- [8. Validation Groups](#8-validation-groups)
- [9. Handling Validation Errors](#9-handling-validation-errors)
- [10. Complete Working Example](#10-complete-working-example)
- [11. Global Exception Handling — @ControllerAdvice](#11-global-exception-handling--controlleradvice)

### [Part 7: Java JDBC — Plain Database Access](#part-7-java-jdbc--plain-database-access)
- [What is JDBC?](#1-what-is-jdbc)
- [Architecture and Components](#2-architecture-and-components)
- [Setting Up — Driver and Database](#3-setting-up--driver-and-database)
- [Connecting to a Database](#4-connecting-to-a-database)
- [Statement — Executing Queries](#5-statement--executing-queries)
- [PreparedStatement — Parameterized Queries](#6-preparedstatement--parameterized-queries)
- [ResultSet — Reading Results](#7-resultset--reading-results)
- [CRUD Operations — Full Example](#8-crud-operations--full-example)
- [Transactions](#9-transactions)
- [Batch Processing](#10-batch-processing)
- [CallableStatement — Stored Procedures](#11-callablestatement--stored-procedures)
- [Connection Pooling](#12-connection-pooling)
- [DAO Pattern — Organizing JDBC Code](#13-dao-pattern--organizing-jdbc-code)
- [Common Errors and Troubleshooting](#14-common-errors-and-troubleshooting)
- [Best Practices](#15-best-practices)

### [Part 8: Spring Data JPA — Complete Database Integration](#part-8-spring-data-jpa--complete-database-integration)
- [1. Why JPA? — The Problem with JDBC](#1-why-jpa--the-problem-with-jdbc)
- [2. What is JPA and How It Relates to Hibernate](#2-what-is-jpa-and-how-it-relates-to-hibernate)
- [3. Setup — Dependencies and Configuration](#3-setup--dependencies-and-configuration)
- [4. Entities — Mapping Java Classes to Tables](#4-entities--mapping-java-classes-to-tables)
- [5. ID Generation Strategies](#5-id-generation-strategies)
- [6. Column Mapping and Constraints](#6-column-mapping-and-constraints)
- [7. Repositories — The Magic of Spring Data](#7-repositories--the-magic-of-spring-data)
- [8. CRUD Operations](#8-crud-operations)
- [9. Query Methods — Derive SQL from Method Names](#9-query-methods--derive-sql-from-method-names)
- [10. Custom Queries with @Query](#10-custom-queries-with-query)
- [11. Relationships](#11-relationships)
- [12. Fetch Strategies — Lazy vs Eager Loading](#12-fetch-strategies--lazy-vs-eager-loading)
- [13. The N+1 Problem and How to Fix It](#13-the-n1-problem-and-how-to-fix-it)
- [14. Transactions (@Transactional)](#14-transactions-transactional)
- [15. Pagination and Sorting](#15-pagination-and-sorting)
- [16. Auditing — Created/Updated Timestamps](#16-auditing--createdupdated-timestamps)
- [17. DTOs and Projections](#17-dtos-and-projections)
- [18. Entity Lifecycle and Persistence Context](#18-entity-lifecycle-and-persistence-context)
- [19. Cascade and Orphan Removal](#19-cascade-and-orphan-removal)
- [20. Enums, Embedded Objects, and Custom Types](#20-enums-embedded-objects-and-custom-types)
- [21. Common Errors and Troubleshooting](#21-common-errors-and-troubleshooting)
- [22. Best Practices](#22-best-practices)
- [23. JPA Specifications — Composable Dynamic Queries](#23-jpa-specifications--composable-dynamic-queries)
- [24. Criteria API — Programmatic Query Building](#24-criteria-api--programmatic-query-building)
- [25. QueryDSL — Type-Safe Fluent Queries](#25-querydsl--type-safe-fluent-queries)
- [26. Comparing All Three — When to Use What](#26-comparing-all-three--when-to-use-what)

### [Part 9: Building Production REST APIs](#part-9-building-production-rest-apis)
- [1. Service Layer Pattern](#1-service-layer-pattern)
- [2. Full CRUD API — Putting It All Together](#2-full-crud-api--putting-it-all-together)
- [3. Pagination and Sorting](#3-pagination-and-sorting)
- [4. Filters and Interceptors](#4-filters-and-interceptors)
- [5. CORS (Cross-Origin Resource Sharing)](#5-cors-cross-origin-resource-sharing)
- [6. File Upload and Download](#6-file-upload-and-download)
- [7. API Versioning](#7-api-versioning)
- [8. Testing REST APIs](#8-testing-rest-apis)

### [Part 10: Spring Boot Internals — Staff-Level Deep Dive](#part-10-spring-boot-internals--staff-level-deep-dive)
- [1. The Spring Foundation — IoC and DI](#1-the-spring-foundation--ioc-and-di)
- [2. The ApplicationContext — Spring's Service Provider](#2-the-applicationcontext--springs-service-provider)
- [3. Bean Lifecycle — From Definition to Destruction](#3-bean-lifecycle--from-definition-to-destruction)
- [4. Spring Boot Auto-Configuration — The Magic Demystified](#4-spring-boot-auto-configuration--the-magic-demystified)
- [5. The SpringApplication Boot Sequence](#5-the-springapplication-boot-sequence)
- [6. Condition Evaluation — @Conditional Internals](#6-condition-evaluation--conditional-internals)
- [7. Embedded Server Architecture](#7-embedded-server-architecture)
- [8. Spring Boot Starters — Dependency Aggregation](#8-spring-boot-starters--dependency-aggregation)
- [9. Externalized Configuration & Property Resolution](#9-externalized-configuration--property-resolution)
- [10. AOP and Proxying — How Cross-Cutting Concerns Work](#10-aop-and-proxying--how-cross-cutting-concerns-work)
- [11. Spring MVC Request Lifecycle](#11-spring-mvc-request-lifecycle)
- [12. Actuator & Observability Internals](#12-actuator--observability-internals)
- [13. Testing Internals](#13-testing-internals)
- [14. GraalVM Native Image Support](#14-graalvm-native-image-support)
- [15. .NET Core ↔ Spring Boot Concept Map](#15-net-core--spring-boot-concept-map)
- [Appendix A: Key Packages & Their Roles](#appendix-a-key-packages--their-roles)
- [Appendix B: Essential Debugging Techniques](#appendix-b-essential-debugging-techniques)
- [Appendix C: Recommended Learning Path](#appendix-c-recommended-learning-path)



---
# Part 1: Foundations — Servlets, Tomcat, and the Web
*Source: spring-mvc-prereqs.md*

---

> Before Spring Boot magically starts a web server, you need to understand what's underneath. This guide explains the journey from raw sockets to Servlets to Spring MVC.

---

## Table of Contents

1. [Why java.net Is Not Enough for Web Apps](#1-why-javanet-is-not-enough-for-web-apps)
2. [What Are Servlets?](#2-what-are-servlets)
3. [What Is a Servlet Container (Tomcat)?](#3-what-is-a-servlet-container-tomcat)
4. [How Tomcat Receives HTTP Requests](#4-how-tomcat-receives-http-requests)
5. [HttpServletRequest and HttpServletResponse](#5-httpservletrequest-and-httpservletresponse)
6. [Servlet Lifecycle](#6-servlet-lifecycle)
7. [Writing a Servlet — Step by Step](#7-writing-a-servlet--step-by-step)
8. [WAR Files — Packaging for Deployment](#8-war-files--packaging-for-deployment)
9. [External Tomcat Deployment](#9-external-tomcat-deployment)
    - [How Tomcat Handles Multiple Apps (Context Paths)](#how-tomcat-handles-multiple-apps-context-paths)
    - [Why `<scope>provided</scope>` for Servlet API](#why-scopeprovidedscope-for-servlet-api)
    - [Servlet Lifecycle Deep Dive (How Tomcat Manages Your Servlet)](#95-servlet-lifecycle--deep-dive-how-tomcat-manages-your-servlet)
10. [Problems with Raw Servlets](#10-problems-with-raw-servlets)
11. [Why Spring Boot Uses Embedded Tomcat](#11-why-spring-boot-uses-embedded-tomcat)
    - [WAR vs JAR](#war-vs-jar)
12. [How Servlets Become Spring MVC (DispatcherServlet)](#12-how-servlets-become-spring-mvc-dispatcherservlet)
13. [Full CRUD API with Servlets + Tomcat (Step-by-Step)](#13-full-crud-api-with-servlets--tomcat-step-by-step)
14. [Why We Need Spring Framework](#14-why-we-need-spring-framework)

---

## 1. Why java.net Is Not Enough for Web Apps

Java has `java.net.ServerSocket` for raw TCP connections. You could build a web server with it:

```java
// "Web server" with raw java.net — technically works
public class RawHttpServer {
    public static void main(String[] args) throws Exception {
        ServerSocket server = new ServerSocket(8080);
        System.out.println("Listening on port 8080...");

        while (true) {
            Socket client = server.accept();   // wait for connection
            BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream()));
            PrintWriter out = new PrintWriter(client.getOutputStream());

            // Read HTTP request (raw text)
            String requestLine = in.readLine();   // "GET /hello HTTP/1.1"
            System.out.println("Request: " + requestLine);

            // Parse it yourself
            String method = requestLine.split(" ")[0];   // "GET"
            String path = requestLine.split(" ")[1];      // "/hello"

            // Build HTTP response (raw text)
            String body = "<h1>Hello World</h1>";
            out.println("HTTP/1.1 200 OK");
            out.println("Content-Type: text/html");
            out.println("Content-Length: " + body.length());
            out.println();   // empty line separates headers from body
            out.println(body);
            out.flush();
            client.close();
        }
    }
}
```

### Why This Doesn't Scale for Real Apps

| What You'd Have to Build Yourself | Complexity |
|-----------------------------------|:----------:|
| Parse HTTP headers, query strings, cookies | High |
| Parse multipart file uploads | Very High |
| Handle keep-alive connections, chunked transfer | High |
| Thread pool (handle 1000 concurrent users) | High |
| Route `/orders` to one handler, `/users` to another | Medium |
| Session management (track logged-in users) | High |
| URL decoding, character encoding | Medium |
| HTTPS/TLS termination | Very High |
| Static file serving with caching | Medium |
| Error pages (404, 500) | Low |

You'd be building an entire HTTP server framework from scratch. This is what Tomcat + Servlets give you for free.

**C# equivalent:** It's like building a web app with `TcpListener` instead of using Kestrel + ASP.NET. Technically possible, practically insane.

---

## 2. What Are Servlets?

A **Servlet** is a Java class that handles HTTP requests. It's the standard Java API for web applications — defined in the `jakarta.servlet` package (previously `javax.servlet`).

```java
// A Servlet = a class that handles HTTP requests
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws IOException {
        response.setContentType("text/html");
        response.getWriter().println("<h1>Hello, World!</h1>");
    }
}
```

**What Servlets provide:**
- Pre-parsed HTTP request (headers, params, body, cookies) → `HttpServletRequest`
- Easy response building (status, headers, body) → `HttpServletResponse`
- A standard lifecycle (`init` → handle requests → `destroy`)
- A standard way to map URLs to handlers

**What Servlets DON'T provide:**
- A server to run on (you need a Servlet Container)
- Routing framework (you map URLs manually)
- JSON serialization, dependency injection, etc.

**C# equivalent:** A Servlet is like a raw `IHttpHandler` — handles one request at a time. The Servlet spec is like the `Microsoft.AspNetCore.Http` interfaces.

---

## 3. What Is a Servlet Container (Tomcat)?

A **Servlet Container** (also called a "web container") is a server that:
1. Listens for HTTP connections (port 8080)
2. Parses raw HTTP into `HttpServletRequest` objects
3. Routes requests to the correct Servlet (based on URL mapping)
4. Calls your Servlet's `doGet()`/`doPost()` method
5. Sends the `HttpServletResponse` back as raw HTTP

```
HTTP Request (raw TCP bytes)
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│              SERVLET CONTAINER (Tomcat)                       │
│                                                               │
│  1. Accept TCP connection (port 8080)                         │
│  2. Parse HTTP → HttpServletRequest object                    │
│     • Method: GET                                             │
│     • Path: /orders/5                                         │
│     • Headers: Accept: application/json                       │
│     • Query params: ?status=active                            │
│                                                               │
│  3. Look up URL mapping: /orders/* → OrderServlet             │
│                                                               │
│  4. Call: orderServlet.doGet(request, response)               │
│                                                               │
│  5. Your servlet writes to HttpServletResponse                │
│                                                               │
│  6. Convert response → raw HTTP bytes → send to client        │
└─────────────────────────────────────────────────────────────┘
```

### Popular Servlet Containers

| Container | Description |
|-----------|-------------|
| **Apache Tomcat** | Most popular, lightweight, open source |
| **Jetty** | Lightweight, good for embedded use |
| **Undertow** | High-performance, non-blocking (used by WildFly) |
| **GlassFish** | Full Java EE server (heavy) |
| **WildFly** | Full Jakarta EE server |

**Tomcat is the default in Spring Boot.**

---

## 4. How Tomcat Receives HTTP Requests

```
Client (Browser)                          Tomcat
─────────────────                        ───────
                     TCP Connection
    ──────────────────────────────────────►
                     
    GET /orders?status=active HTTP/1.1
    Host: localhost:8080
    Accept: application/json
    Cookie: session=abc123
    ──────────────────────────────────────►

                                          1. Acceptor thread: accept connection
                                          2. NIO thread pool: read raw bytes
                                          3. HTTP parser: bytes → request object
                                          4. Find servlet mapping: /orders → OrderServlet
                                          5. Thread pool thread: call servlet.service()
                                          6. Servlet writes response
                                          7. Send response bytes back

    HTTP/1.1 200 OK
    Content-Type: application/json
    Content-Length: 42
    
    {"id": 1, "status": "active"}
    ◄──────────────────────────────────────
```

### Tomcat Architecture (Simplified)

```
┌───────────────────────────────────────────────────────────────┐
│ Tomcat Server                                                  │
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Connector (port 8080)                                   │    │
│  │   • Accepts TCP connections                             │    │
│  │   • Parses HTTP protocol                                │    │
│  │   • Thread pool (200 threads by default)                │    │
│  └────────────────────────────┬───────────────────────────┘    │
│                                   │                             │
│                                   ▼                             │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Engine → Host → Context (your web app)                  │    │
│  │                                                          │    │
│  │   URL Mappings:                                          │    │
│  │     /orders/*  → OrderServlet                            │    │
│  │     /users/*   → UserServlet                             │    │
│  │     /          → DefaultServlet (static files)           │    │
│  │                                                          │    │
│  │   Filters:                                               │    │
│  │     AuthFilter → LogFilter → [Servlet]                   │    │
│  └────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```


#### Servlet concepts in 60 seconds
- A servlet is a Java class that handles HTTP requests. It extends HttpServlet and overrides `doGet`, `doPost`, `doPut` and `doDelete`.
- You never create the servlet object or call its methods yourself. The container (Tomcat) creates one instance, calls `init()` once, calls `service()` for every request (which dispatches to doGet, doPost, and so on), and calls `destroy()` when the app stops.
- Because one instance serves many requests at the same time, servlets must be thread-safe. Do not keep per-request data in instance fields.
- A filter wraps requests before they reach the servlet. It is useful for logging, authentication, and character encoding.
- A WAR (Web Application Archive) is the deployable package. Tomcat unpacks it and serves it under a context path, which by default is the WAR file name.

---

## 5. HttpServletRequest and HttpServletResponse

### HttpServletRequest — Everything About the Incoming Request

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response) {

    // HTTP method
    String method = request.getMethod();          // "GET", "POST", "PUT", etc.

    // URL parts
    String uri = request.getRequestURI();         // "/api/orders/5"
    String url = request.getRequestURL().toString(); // "http://localhost:8080/api/orders/5"
    String path = request.getPathInfo();          // "/5" (part after servlet mapping)
    String queryString = request.getQueryString(); // "status=active&page=1"
    String contextPath = request.getContextPath(); // "/myapp" (if deployed under a path)

    // Query parameters (?key=value)
    String status = request.getParameter("status");        // "active"
    String[] ids = request.getParameterValues("id");       // for ?id=1&id=2&id=3

    // Headers
    String accept = request.getHeader("Accept");            // "application/json"
    String auth = request.getHeader("Authorization");       // "Bearer xyz..."
    String userAgent = request.getHeader("User-Agent");

    // Cookies
    Cookie[] cookies = request.getCookies();
    for (Cookie c : cookies) {
        if (c.getName().equals("session")) {
            String sessionId = c.getValue();
        }
    }

    // Request body (for POST/PUT)
    BufferedReader reader = request.getReader();
    String body = reader.lines().collect(Collectors.joining());

    // Session
    HttpSession session = request.getSession();              // get or create session
    session.setAttribute("user", "Alice");
    String user = (String) session.getAttribute("user");

    // Client info
    String clientIp = request.getRemoteAddr();              // "192.168.1.100"
}
```

### HttpServletResponse — Building the Response

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws IOException {

    // Status code
    response.setStatus(HttpServletResponse.SC_OK);           // 200
    // response.setStatus(HttpServletResponse.SC_NOT_FOUND); // 404
    // response.sendError(404, "Order not found");           // 404 with message

    // Headers
    response.setContentType("application/json");
    response.setCharacterEncoding("UTF-8");
    response.setHeader("X-Custom-Header", "my-value");
    response.addCookie(new Cookie("session", "abc123"));

    // Body
    PrintWriter writer = response.getWriter();
    writer.println("{\"message\": \"Hello, World!\"}");
    writer.flush();

    // Or binary (for files):
    // OutputStream os = response.getOutputStream();
    // os.write(fileBytes);

    // Redirect
    // response.sendRedirect("/login");
}
```

**C# equivalent:** `HttpServletRequest` = `HttpContext.Request`, `HttpServletResponse` = `HttpContext.Response`.

---

## 6. Servlet Lifecycle

```
┌────────────────────────────────────────────────────────────────────┐
│                        SERVLET LIFECYCLE                             │
│                                                                      │
│  1. Container loads the class (first request or startup)             │
│     │                                                                │
│     ▼                                                                │
│  2. init(ServletConfig config)                                       │
│     • Called ONCE — initialize resources (DB connections, configs)    │
│     • Equivalent to a constructor                                    │
│     │                                                                │
│     ▼                                                                │
│  3. service(request, response)  ← called for EVERY request          │
│     │                                                                │
│     ├── if GET  → doGet(request, response)                           │
│     ├── if POST → doPost(request, response)                          │
│     ├── if PUT  → doPut(request, response)                           │
│     └── if DELETE → doDelete(request, response)                      │
│     │                                                                │
│     │  ... handles thousands of requests ...                         │
│     │                                                                │
│     ▼                                                                │
│  4. destroy()                                                        │
│     • Called ONCE — on shutdown (cleanup resources)                   │
│     • Close DB connections, flush caches, etc.                        │
└────────────────────────────────────────────────────────────────────┘
```

```java
public class OrderServlet extends HttpServlet {

    private DataSource dataSource;

    @Override
    public void init(ServletConfig config) throws ServletException {
        super.init(config);
        // Called ONCE at startup — set up resources
        System.out.println("OrderServlet initialized");
        this.dataSource = createDataSource();
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        // Called for every GET request
        String id = req.getParameter("id");
        resp.setContentType("application/json");
        resp.getWriter().println("{\"orderId\": " + id + "}");
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        // Called for every POST request
        String body = req.getReader().lines().collect(Collectors.joining());
        // process order...
        resp.setStatus(201);
        resp.getWriter().println("{\"status\": \"created\"}");
    }

    @Override
    public void destroy() {
        // Called ONCE on shutdown — clean up
        System.out.println("OrderServlet shutting down");
        closeDataSource(dataSource);
    }
}
```

**Key points:**
- `init()` → called once → expensive setup here
- `service()` / `doGet()` / `doPost()` → called per request → must be thread-safe (multiple threads call simultaneously!)
- `destroy()` → called once on shutdown → cleanup here
- Servlets are **singletons** — one instance handles all requests (via thread pool)

---

## 7. Writing a Servlet — Step by Step

### The Servlet Class

```java
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/hello")   // maps this servlet to URL "/hello"
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws IOException {
        String name = request.getParameter("name");   // ?name=Alice
        if (name == null) name = "World";

        response.setContentType("text/html");
        response.getWriter().println("<h1>Hello, " + name + "!</h1>");
    }
}
```

### URL Mapping (Two Ways)

```java
// Way 1: Annotation (modern)
@WebServlet("/orders/*")
public class OrderServlet extends HttpServlet { ... }

// Way 2: web.xml (legacy)
// See section 9
```

### Filters (Middleware Equivalent)

```java
@WebFilter("/*")   // applies to all URLs
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain)
            throws IOException, ServletException {
        long start = System.currentTimeMillis();

        chain.doFilter(req, resp);   // pass to next filter or servlet

        long elapsed = System.currentTimeMillis() - start;
        HttpServletRequest httpReq = (HttpServletRequest) req;
        System.out.println(httpReq.getMethod() + " " + httpReq.getRequestURI() + " → " + elapsed + "ms");
    }
}
```

---

## 8. WAR Files — Packaging for Deployment

A **WAR (Web Application Archive)** is a ZIP file containing your web application:

```
my-app.war (ZIP format):
├── WEB-INF/
│   ├── web.xml                    ← deployment descriptor (servlet mappings, filters)
│   ├── classes/                   ← your compiled .class files
│   │   └── com/example/
│   │       ├── OrderServlet.class
│   │       └── HelloServlet.class
│   └── lib/                       ← dependency JARs (MySQL driver, Gson, etc.)
│       ├── mysql-connector-j-8.2.0.jar
│       └── gson-2.10.1.jar
├── index.html                     ← static files (served directly)
├── css/style.css
└── js/app.js
```

### web.xml (Deployment Descriptor)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee" version="6.0">

    <!-- Servlet declaration -->
    <servlet>
        <servlet-name>orderServlet</servlet-name>
        <servlet-class>com.example.OrderServlet</servlet-class>
        <load-on-startup>1</load-on-startup>   <!-- create at startup, not first request -->
    </servlet>

    <!-- URL mapping -->
    <servlet-mapping>
        <servlet-name>orderServlet</servlet-name>
        <url-pattern>/orders/*</url-pattern>
    </servlet-mapping>

    <!-- Filter -->
    <filter>
        <filter-name>loggingFilter</filter-name>
        <filter-class>com.example.LoggingFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>loggingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

</web-app>
```

### Building a WAR with Maven

```xml
<packaging>war</packaging>   <!-- instead of 'jar' -->
```

```bash
mvn clean package
# Creates: target/my-app.war
```

---

## 9. External Tomcat Deployment

### Install and Run Tomcat

```bash
# Download Apache Tomcat 10 from https://tomcat.apache.org/
# Extract to /opt/tomcat (Linux) or C:\tomcat (Windows)

# Start Tomcat
/opt/tomcat/bin/startup.sh       # Linux
C:\tomcat\bin\startup.bat        # Windows

# Tomcat starts on port 8080
# Management console: http://localhost:8080
```

### Deploy a WAR

```bash
# Copy your WAR to Tomcat's webapps directory
cp target/my-app.war /opt/tomcat/webapps/

# Tomcat auto-detects and deploys it:
# - Extracts WAR → /opt/tomcat/webapps/my-app/
# - App available at: http://localhost:8080/my-app/orders

# To undeploy — just delete the WAR:
rm /opt/tomcat/webapps/my-app.war
```

### The Pain of External Tomcat

| Problem | Description |
|---------|-------------|
| Separate installation | Install Tomcat on every server |
| Version management | Tomcat version must be compatible with your servlet version |
| Context path | App lives at `/my-app/` not `/` (unless you rename WAR to ROOT.war) |
| Configuration scattered | `server.xml`, `context.xml`, `web.xml` in different places |
| Hot deploy issues | Sometimes requires restart after deploy |
| Multiple apps share one server | One app's crash can affect others |
| Logging | Tomcat logs + app logs in different places |

### How Tomcat Handles Multiple Apps (Context Paths)

Each WAR deployed gets its own context path based on the WAR filename:

```
webapps/
├── ROOT.war           → deployed at /          (no prefix)
├── crud-app.war       → deployed at /crud-app
├── user-service.war   → deployed at /user-service
└── admin-panel.war    → deployed at /admin-panel
```

**How the URL is structured:**

```
http://localhost:8080  /crud-app  /api/employees/5
└── Tomcat host ────┘  └─ context ─┘ └── servlet path ──┘
                        (WAR name)    (your @WebServlet mapping)
```

| URL Part | Determined By | `request.get...()` Method |
|----------|--------------|---------------------------|
| Host + Port | Tomcat's `server.xml` | `request.getServerName()` + `getServerPort()` |
| Context Path | WAR filename | `request.getContextPath()` → `/crud-app` |
| Servlet Path | `@WebServlet` mapping | `request.getServletPath()` → `/api/employees` |
| Path Info | After servlet mapping | `request.getPathInfo()` → `/5` |
| Full URI | Everything combined | `request.getRequestURI()` → `/crud-app/api/employees/5` |

**Each app is completely isolated** — separate classloaders, separate sessions, separate filters:

```
┌─────────────────────────────────────────────────────────┐
│ Tomcat Server (port 8080)                                │
│                                                           │
│  ┌──────────────────────┐  GET /orders/api/list          │
│  │ Context: /orders      │  → OrderServlet.doGet()       │
│  │ Classloader: isolated │                               │
│  │ Sessions: separate    │                               │
│  └──────────────────────┘                                │
│                                                           │
│  ┌──────────────────────┐  POST /payments/api/charge     │
│  │ Context: /payments    │  → PaymentServlet.doPost()    │
│  │ Classloader: isolated │                               │
│  │ Sessions: separate    │                               │
│  └──────────────────────┘                                │
└─────────────────────────────────────────────────────────┘
```

**Deploying at root (no context path)** — rename WAR to `ROOT.war`:

```bash
cp target/crud-app.war /opt/tomcat/webapps/ROOT.war
# Now: http://localhost:8080/api/employees/5 (no /crud-app prefix)
```

**Spring Boot doesn't have this problem** — embedded Tomcat always runs ONE app at `/`. If you want a context path: `server.servlet.context-path=/crud-app` in `application.properties`.

### Why `<scope>provided</scope>` for Servlet API

```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>   <!-- DON'T bundle in WAR — Tomcat already has it -->
</dependency>
```

`provided` means: **"I need this to compile, but don't put it in my WAR — the server already has it."**

Tomcat ships with the Servlet API classes in its own `lib/` folder. If you also bundled them inside your WAR's `WEB-INF/lib/`, there'd be two copies → classloading conflicts:

```
Without "provided" → TWO copies → 💥 ClassCastException
┌── crud-app.war ─────────────────────────────────────────┐
│  WEB-INF/lib/jakarta.servlet-api-6.0.0.jar  ← DUPLICATE │
└─────────────────────────────────────────────────────────┘
┌── Tomcat/lib/ ──────────────────────────────────────────┐
│  jakarta.servlet-api-6.0.0.jar              ← original  │
└─────────────────────────────────────────────────────────┘

With "provided" → ONE copy → ✓ works correctly
┌── crud-app.war ─────────────────────────────────────────┐
│  WEB-INF/lib/jackson-databind.jar  ← only YOUR deps    │
│  (no servlet API — Tomcat provides it)                   │
└─────────────────────────────────────────────────────────┘
┌── Tomcat/lib/ ──────────────────────────────────────────┐
│  jakarta.servlet-api-6.0.0.jar              ← used by all apps │
└─────────────────────────────────────────────────────────┘
```

| Maven Scope | Available at Compile? | Bundled in WAR? | Use For |
|-------------|:-----:|:-----:|---------|
| `compile` (default) | ✓ | ✓ | Your libraries (Jackson, Gson) |
| `provided` | ✓ | ✗ | Server already has it (Servlet API, JSP) |
| `runtime` | ✗ | ✓ | Not needed to compile but needed at runtime (JDBC drivers) |
| `test` | ✓ (tests) | ✗ | JUnit, Mockito |

---

## 9.5. Servlet Lifecycle — Deep Dive (How Tomcat Manages Your Servlet)

### What Tomcat Does Behind the Scenes

```java
// THIS IS WHAT TOMCAT DOES INTERNALLY (simplified pseudocode)
// You never write this — Tomcat does it for you

public class TomcatContainer {

    private Map<String, HttpServlet> servlets = new HashMap<>();

    // ═══ ON STARTUP (or first request if load-on-startup not set) ═══
    public void deployApp(WarFile war) {
        // 1. Read web.xml or scan for @WebServlet annotations
        // 2. For each servlet found:

        // Tomcat creates ONE instance (singleton)
        HelloServlet hs = new HelloServlet();   // Tomcat calls new, not you

        // Tomcat calls init() — your setup code runs
        hs.init(servletConfig);                  // called ONCE

        // Tomcat stores it in its routing table
        servlets.put("/hello", hs);              // URL → servlet mapping
    }

    // ═══ ON EVERY REQUEST ═══
    public void handleRequest(Socket connection) {
        // 1. Parse raw HTTP bytes into objects
        HttpServletRequest request = parseHttp(connection);
        HttpServletResponse response = new ResponseImpl(connection);

        // 2. Find servlet by URL
        HttpServlet servlet = servlets.get(request.getServletPath());

        // 3. Call service() — NOT doGet/doPost directly!
        servlet.service(request, response);

        // 4. Flush response back to client
        response.flushBuffer();
    }

    // ═══ ON SHUTDOWN ═══
    public void shutdown() {
        for (HttpServlet servlet : servlets.values()) {
            servlet.destroy();   // called ONCE — cleanup
        }
    }
}
```

### How `service()` Dispatches to `doGet()`/`doPost()`

Tomcat calls `service()` — **never** `doGet()` directly. The `service()` method (inherited from `HttpServlet`) reads the HTTP method and dispatches:

```java
// FROM JAVA SOURCE: HttpServlet.service() — actual code (simplified)
public abstract class HttpServlet extends GenericServlet {

    @Override
    protected void service(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {

        String method = req.getMethod();   // "GET", "POST", "PUT", "DELETE"

        if (method.equals("GET")) {
            doGet(req, resp);              // → YOUR doGet() runs
        } else if (method.equals("POST")) {
            doPost(req, resp);             // → YOUR doPost() runs
        } else if (method.equals("PUT")) {
            doPut(req, resp);
        } else if (method.equals("DELETE")) {
            doDelete(req, resp);
        } else if (method.equals("HEAD")) {
            doHead(req, resp);
        } else if (method.equals("OPTIONS")) {
            doOptions(req, resp);
        } else {
            resp.sendError(HttpServletResponse.SC_METHOD_NOT_ALLOWED);  // 405
        }
    }
}
```

### The Full Call Chain (One Request)

```
Client sends: GET /hello HTTP/1.1
    │
    ▼
Tomcat receives TCP bytes
    │
    ▼
Tomcat parses → HttpServletRequest (method="GET", uri="/hello")
    │
    ▼
Tomcat finds: "/hello" → HelloServlet instance (created once at startup)
    │
    ▼
Tomcat calls: helloServlet.service(request, response)
    │
    ▼
HttpServlet.service() reads method → "GET"
    │
    ▼
HttpServlet.service() calls: this.doGet(request, response)
    │
    ▼
YOUR HelloServlet.doGet() runs — you write the response
    │
    ▼
Tomcat sends response bytes back to client
```

### Timeline: One Instance, Many Threads

```
Tomcat starts
    │
    ├─► new HelloServlet()              ← constructor (ONCE)
    ├─► hs.init(config)                 ← initialization (ONCE)
    │
    │   ... server is running ...
    │
    ├─► Request 1: hs.service(req, resp) → hs.doGet()    ← Thread-1
    ├─► Request 2: hs.service(req, resp) → hs.doPost()   ← Thread-2 (same time!)
    ├─► Request 3: hs.service(req, resp) → hs.doGet()    ← Thread-3 (same time!)
    │   ... SAME instance handles ALL requests concurrently ...
    ├─► Request 9999: hs.service(req, resp) → hs.doGet() ← Thread-187
    │
    │   ... Tomcat shutting down ...
    │
    └─► hs.destroy()                    ← cleanup (ONCE)
```

**Critical:** Tomcat does NOT create a new servlet per request. ONE instance, called from MANY threads simultaneously. This means:

```java
@WebServlet("/counter")
public class CounterServlet extends HttpServlet {
    private int count = 0;   // ⚠️ SHARED by all threads — race condition!

    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        count++;   // Thread A and Thread B both read 5, both write 6 → lost update!
        resp.getWriter().println("Count: " + count);
    }
}

// FIX: use AtomicInteger or synchronization
private final AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();   // thread-safe
```

**Rule:** Never use mutable instance variables in a servlet unless they're thread-safe (`AtomicInteger`, `ConcurrentHashMap`, etc.). Keep request-specific data in local variables (stack = thread-safe).

---

## 10. Problems with Raw Servlets

```java
// A "real" servlet for an orders API — look at the boilerplate:
@WebServlet("/orders/*")
public class OrderServlet extends HttpServlet {
    private ObjectMapper json = new ObjectMapper();   // you manage JSON yourself
    private OrderService orderService;                // you manage DI yourself

    @Override
    public void init() {
        // Manual DI — no framework help
        DataSource ds = createDataSource();
        OrderRepository repo = new JdbcOrderRepo(ds);
        this.orderService = new OrderService(repo);
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String pathInfo = req.getPathInfo();   // "/5" or null

        if (pathInfo == null || pathInfo.equals("/")) {
            // GET /orders — list all
            List<Order> orders = orderService.findAll();
            resp.setContentType("application/json");
            resp.getWriter().write(json.writeValueAsString(orders));  // manual JSON
        } else {
            // GET /orders/5 — by ID
            long id = Long.parseLong(pathInfo.substring(1));  // manual path parsing!
            Order order = orderService.findById(id);
            if (order == null) {
                resp.sendError(404, "Not found");             // manual error handling
                return;
            }
            resp.setContentType("application/json");
            resp.getWriter().write(json.writeValueAsString(order));
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        // Manual body parsing
        Order order = json.readValue(req.getReader(), Order.class);
        // Manual validation
        if (order.getCustomer() == null) {
            resp.sendError(400, "Customer required");
            return;
        }
        Order saved = orderService.create(order);
        resp.setStatus(201);
        resp.setContentType("application/json");
        resp.getWriter().write(json.writeValueAsString(saved));
    }
}
```

**Problems:**
| What You Do Manually | What Spring MVC Does For You |
|---------------------|------------------------------|
| Parse path (`/orders/5` → id=5) | `@PathVariable Long id` |
| Parse query params | `@RequestParam String status` |
| Parse JSON body | `@RequestBody Order order` |
| Serialize to JSON | Return object → Jackson auto-converts |
| Error responses | `@ControllerAdvice` + `@ExceptionHandler` |
| Dependency injection | `@Autowired` / constructor injection |
| Routing (GET vs POST vs /orders vs /users) | `@GetMapping`, `@PostMapping` |
| Validation | `@Valid` + annotations |
| One servlet per resource | One controller with many methods |

---

## 11. Why Spring Boot Uses Embedded Tomcat

Instead of deploying your WAR to an external Tomcat, Spring Boot **includes Tomcat inside your JAR**:

```
External Tomcat (old way):                    Embedded Tomcat (Spring Boot):
─────────────────────────                     ──────────────────────────────
1. Install Tomcat separately                  1. Tomcat is inside your JAR
2. Build WAR file                             2. Build executable JAR
3. Copy WAR to Tomcat's webapps/              3. Just run: java -jar app.jar
4. Start Tomcat                               4. App starts its own Tomcat
5. App available at /my-app/                  5. App available at /

Two things to manage (server + app)           One thing (self-contained JAR)
```

```java
// What Spring Boot does internally (simplified):
public class SpringApplication {
    public static void run(Class<?> mainClass, String[] args) {
        // ...create ApplicationContext, scan beans...

        // Create an embedded Tomcat server (programmatically — no external install)
        Tomcat tomcat = new Tomcat();
        tomcat.setPort(8080);
        tomcat.addServlet("", "dispatcher", new DispatcherServlet(context));
        tomcat.start();     // Tomcat is now running INSIDE your app
    }
}
```

### Benefits of Embedded Tomcat

| Benefit | Why It Matters |
|---------|---------------|
| Self-contained | Just `java -jar app.jar` — nothing else to install |
| Same version everywhere | Tomcat version is a Maven dependency — pinned and tested |
| No context path issues | App runs at `/` by default |
| Easy testing | Start/stop server programmatically in tests |
| Docker-friendly | One `Dockerfile`: `FROM openjdk` + `COPY app.jar` + `CMD java -jar app.jar` |
| Cloud-native | Works perfectly with K8s, Heroku, AWS ECS |
| Configuration in one place | `application.properties` controls everything |

### You Can Still Use External Tomcat (If Required)

```xml
<!-- pom.xml — exclude embedded Tomcat, produce WAR -->
<packaging>war</packaging>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>   <!-- Tomcat provided by external server -->
</dependency>
```

### WAR vs JAR

Both are ZIP files with a different extension. The difference is what they are meant for and what is needed to run them.

#### JAR Packaging

A **JAR (Java Archive)** is a package file format. It has the `.jar` extension and may contain libraries, resources, and metadata files. In essence, it is a zipped file holding the compiled `.class` files and resources of a Java library or application.

A simple JAR:

```
META-INF/
    MANIFEST.MF
com/
    baeldung/
        MyApplication.class
```

- `META-INF/MANIFEST.MF` holds metadata about the archive (for an executable JAR, this includes the `Main-Class` entry).
- A JAR can have any structure you like.
- Create one with the `jar` command or a build tool such as Maven or Gradle.

```bash
jar cf my-app.jar com/          # create
jar tf my-app.jar               # list contents
mvn clean package               # Maven builds it from <packaging>jar</packaging> (the default)
```

A JAR can be used as:

| Use | Example |
|-----|---------|
| Library | `jackson-databind.jar` added as a dependency |
| Plugin | A Maven or IDE plugin |
| Executable application | `java -jar app.jar` (needs `Main-Class` in the manifest) |

#### WAR Packaging

A **WAR (Web Application Archive)** has the `.war` extension. It packages a web application that you can deploy on any Servlet/JSP container (Tomcat, Jetty, WildFly, and others).

A typical WAR:

```
META-INF/
    MANIFEST.MF
WEB-INF/
    web.xml
    jsp/
        helloWorld.jsp
    classes/
        static/
        templates/
        application.properties
    lib/
        // *.jar files as libs
```

- `META-INF/MANIFEST.MF` holds metadata about the web archive. The container does not serve this directory to clients.
- `WEB-INF/web.xml` is the deployment descriptor. It is optional with Servlet 3.0+ (annotations or `SpringBootServletInitializer` replace it).
- `WEB-INF/classes/` holds your compiled classes and config files such as `application.properties`.
- `WEB-INF/lib/` holds the dependency JARs.
- Static resources (HTML, images, JS, CSS) sit at the root of the WAR, outside `WEB-INF`, and the container serves them directly.

> **Correction on `WEB-INF`:** `WEB-INF` is **private**. The container never serves anything inside it to clients. This is why JSPs and templates are often put under `WEB-INF/`, so they can only be reached through a servlet or controller.

You build a WAR with the same tools as a JAR, by changing the packaging:

```xml
<packaging>war</packaging>
```

#### Key Differences

| Aspect | JAR | WAR |
|--------|-----|-----|
| Extension | `.jar` | `.war` |
| Purpose | Library, plugin, or any kind of application | Web applications only |
| Structure | Any structure you want | Predefined: `WEB-INF/`, `META-INF/`, static files at the root |
| Deployment descriptor | None (`MANIFEST.MF` only) | Optional `WEB-INF/web.xml` |
| How to run | `java -jar` if executable, or use it as a library | Needs a Servlet container (Tomcat, Jetty, and so on) |
| Dependencies | Libraries are on the classpath (a Spring Boot fat JAR nests them in `BOOT-INF/lib/`) | Libraries are in `WEB-INF/lib/` |
| Server | Can embed one (Spring Boot) | Provided by the container |
| Context path | Usually `/` | Defaults to the WAR file name (`ROOT.war` gives `/`) |
| Multiple apps per server | One process per app | Many WARs on one Tomcat |
| Maven packaging | `jar` (default) | `war` |

In short, there are four main differences:

1. **Extension.** `.jar` versus `.war`.
2. **Purpose and function.** A JAR packages files to use as a library, plugin, or application. A WAR is only for web applications.
3. **Structure.** A JAR can have any layout. A WAR has a predefined layout.
4. **Execution.** An executable JAR runs from the command line with no extra software. A WAR needs a server.

#### Spring Boot Executable JAR vs Spring Boot WAR

```
Spring Boot executable JAR            Spring Boot WAR
──────────────────────────            ───────────────
META-INF/MANIFEST.MF                  META-INF/MANIFEST.MF
  Main-Class: JarLauncher               
BOOT-INF/                             WEB-INF/
  classes/  (your code)                   classes/      (your code)
  lib/      (all dependencies,            lib/          (dependencies)
             incl. embedded Tomcat)       lib-provided/ (Tomcat etc., used only
org/springframework/boot/loader/                         when run with java -jar)
  (launcher classes)
```

- A Spring Boot WAR can also run with `java -jar` (the embedded Tomcat sits in `lib-provided/`). The same file can also be deployed to an external Tomcat, which uses its own Tomcat instead.
- To deploy to an external container, the main class must extend `SpringBootServletInitializer`. It replaces `web.xml` as the entry point.

```java
@SpringBootApplication
public class MyApplication extends SpringBootServletInitializer {

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return builder.sources(MyApplication.class);   // external Tomcat calls this
    }

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);   // used by java -jar
    }
}
```

#### When to Use Which

| Choose JAR when | Choose WAR when |
|-----------------|-----------------|
| Building microservices or cloud-native apps | Your company runs a shared, managed Tomcat or application server |
| Deploying with Docker, Kubernetes, or a PaaS | Ops policy requires deploying into an existing container |
| You want `java -jar` with nothing else to install | Several apps must share one server and its resources |
| You want the server version pinned in `pom.xml` | You rely on container-provided features (JNDI data sources, container security) |
| Building a library or shared module | You use JSPs (JSP support in an executable JAR is limited, so a WAR is the usual choice) |

**Rule of thumb:** use an executable JAR for new Spring Boot apps unless something forces you to use an external server.

---

## 12. How Servlets Become Spring MVC (DispatcherServlet)

### The Problem: Cross-Cutting Concerns in Every Servlet

In raw Servlets, every servlet handles its own cross-cutting concerns — logging, validation, request parsing, response writing, error handling — all duplicated:

```
┌──────────────────────────────────────────────────────────────────────┐
│ RAW SERVLETS — each servlet handles EVERYTHING itself                 │
│                                                                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐      │
│  │ OrderServlet     │  │ UserServlet      │  │ PaymentServlet   │      │
│  │                  │  │                  │  │                  │      │
│  │ • log request    │  │ • log request    │  │ • log request    │      │
│  │ • parse JSON     │  │ • parse JSON     │  │ • parse JSON     │      │
│  │ • validate       │  │ • validate       │  │ • validate       │      │
│  │ • BUSINESS LOGIC │  │ • BUSINESS LOGIC │  │ • BUSINESS LOGIC │      │
│  │ • write JSON     │  │ • write JSON     │  │ • write JSON     │      │
│  │ • handle errors  │  │ • handle errors  │  │ • handle errors  │      │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘      │
│                                                                        │
│  Every servlet repeats: logging, JSON parsing, validation,             │
│  error handling, response writing — copy-paste everywhere              │
└──────────────────────────────────────────────────────────────────────┘
```

### The Solution: One Central Servlet (DispatcherServlet)

Spring MVC introduces **DispatcherServlet** — a single servlet that handles ALL cross-cutting concerns in ONE place, then delegates to your controllers for business logic only:

```
┌──────────────────────────────────────────────────────────────────────┐
│ SPRING MVC — DispatcherServlet handles cross-cutting concerns ONCE    │
│                                                                        │
│              ┌──────────────────────────┐                              │
│              │   DispatcherServlet       │                              │
│              │   (central servlet)       │                              │
│              │                           │                              │
│              │   • log request           │     ┌──────────────────┐    │
│  Tomcat ───► │   • parse JSON body       │ ──► │ OrderController  │    │
│              │   • validate @Valid        │     │ (business logic  │    │
│              │   • resolve @PathVariable  │     │  ONLY)           │    │
│              │   • handle exceptions      │     └──────────────────┘    │
│              │   • write JSON response    │                              │
│              │                           │     ┌──────────────────┐    │
│              │   Done ONCE — not in       │ ──► │ UserController   │    │
│              │   every controller         │     │ (business logic  │    │
│              │                           │     │  ONLY)           │    │
│              └──────────────────────────┘     └──────────────────┘    │
│                                                                        │
│  Controllers contain ZERO plumbing — just business logic               │
└──────────────────────────────────────────────────────────────────────┘
```

### Before vs After — Same Endpoint

```java
// ═══ RAW SERVLET — cross-cutting concerns IN the handler ═══
@WebServlet("/orders/*")
public class OrderServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        // Logging (cross-cutting)
        System.out.println("GET " + req.getRequestURI());

        // Path parsing (cross-cutting)
        String pathInfo = req.getPathInfo();
        Long id = Long.parseLong(pathInfo.substring(1));

        // Business logic (the ONLY part that matters)
        Order order = orderService.findById(id);

        // Error handling (cross-cutting)
        if (order == null) {
            resp.setStatus(404);
            resp.setContentType("application/json");
            resp.getWriter().write("{\"error\":\"Not found\"}");
            return;
        }

        // JSON writing (cross-cutting)
        resp.setContentType("application/json");
        objectMapper.writeValue(resp.getWriter(), order);
    }
}


// ═══ SPRING MVC — cross-cutting concerns handled by DispatcherServlet ═══
@RestController
@RequestMapping("/orders")
public class OrderController {

    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id);   // ONLY business logic!
        // Path parsing → DispatcherServlet does it (@PathVariable)
        // JSON writing → DispatcherServlet does it (Jackson MessageConverter)
        // Error handling → DispatcherServlet does it (@ControllerAdvice)
        // Logging → DispatcherServlet does it (interceptors/filters)
    }
}
```

### What DispatcherServlet Centralizes

| Cross-Cutting Concern | Raw Servlet (each servlet) | DispatcherServlet (once) |
|-----------------------|:---:|:---:|
| Logging | Manual in every `doGet()`/`doPost()` | Interceptors / Filters |
| Request body → Object | `objectMapper.readValue(req.getReader(), ...)` | `@RequestBody` (automatic) |
| Path parameters | `req.getPathInfo().substring(1)` | `@PathVariable` (automatic) |
| Query parameters | `req.getParameter("status")` | `@RequestParam` (automatic) |
| Validation | `if (name == null) sendError(400)` | `@Valid` (automatic) |
| Object → JSON response | `objectMapper.writeValue(resp.getWriter(), obj)` | Return object (automatic) |
| Error → JSON error response | `resp.sendError(404, "msg")` | `@ControllerAdvice` (global) |
| Content negotiation | Manual `Accept` header check | Automatic (Jackson + config) |
| CORS headers | Manual `resp.setHeader(...)` | `@CrossOrigin` or global config |

### The Key Insight

Spring MVC is built ON TOP of Servlets. It doesn't replace them — it provides one special Servlet called **DispatcherServlet** that handles ALL requests and routes them to your `@Controller` methods.

```
Raw Servlets:                              Spring MVC:
─────────────                              ──────────
/orders → OrderServlet                     /orders → DispatcherServlet → OrderController.getAll()
/users  → UserServlet                      /users  → DispatcherServlet → UserController.getAll()
/login  → LoginServlet                     /login  → DispatcherServlet → AuthController.login()
                                           
Multiple servlets (one per resource)       ONE servlet (DispatcherServlet) routes to many controllers
```

### DispatcherServlet IS a Servlet

```java
// Spring's DispatcherServlet — literally extends HttpServlet
public class DispatcherServlet extends FrameworkServlet {
    // FrameworkServlet extends HttpServletBean
    //   which extends HttpServlet
    //     which extends GenericServlet
    //       which implements Servlet interface

    @Override
    protected void doService(HttpServletRequest request, HttpServletResponse response) {
        // 1. Find which @Controller method matches this URL
        HandlerMethod handler = handlerMapping.getHandler(request);

        // 2. Resolve parameters (@PathVariable, @RequestBody, etc.)
        Object[] args = argumentResolvers.resolveArguments(handler, request);

        // 3. Call your controller method
        Object result = handler.invoke(args);

        // 4. Convert return value to response (JSON via Jackson)
        messageConverters.write(result, response);
    }
}
```

### The Full Picture

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Tomcat (Servlet Container)                                               │
│                                                                           │
│  Receives HTTP → parses into HttpServletRequest                           │
│  Routes ALL requests to DispatcherServlet (because it's mapped to "/*")   │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ DispatcherServlet (Spring MVC's Front Controller)                    │ │
│  │                                                                       │ │
│  │  1. Filters run (security, CORS, logging)                             │ │
│  │  2. HandlerMapping: URL → which @Controller method?                   │ │
│  │  3. HandlerInterceptor.preHandle()                                    │ │
│  │  4. Argument resolution (@PathVariable, @RequestBody → objects)       │ │
│  │  5. YOUR @Controller method executes                                  │ │
│  │  6. Return value → JSON (Jackson HttpMessageConverter)                │ │
│  │  7. HandlerInterceptor.postHandle()                                   │ │
│  │  8. Response sent                                                     │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  Writes HttpServletResponse → sends raw HTTP back to client               │
└─────────────────────────────────────────────────────────────────────────┘
```

### From Servlet to Spring MVC — The Evolution

```java
// ═══ RAW SERVLET (what you'd write without Spring) ═══
@WebServlet("/orders/*")
public class OrderServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String id = req.getPathInfo().substring(1);               // manual path parsing
        Order order = orderService.findById(Long.parseLong(id));  // manual conversion
        if (order == null) { resp.sendError(404); return; }       // manual error handling
        resp.setContentType("application/json");
        resp.getWriter().write(objectMapper.writeValueAsString(order));  // manual JSON
    }
}


// ═══ SPRING MVC (what you write WITH Spring) ═══
@RestController
@RequestMapping("/orders")
public class OrderController {
    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {   // path parsing: automatic
        return orderService.findById(id);            // JSON conversion: automatic
        // 404 handling: @ControllerAdvice            // error handling: automatic
    }
}
// DispatcherServlet does ALL the plumbing — you just write business logic
```

### Summary: The Layer Cake

```
Your code:          @RestController + @GetMapping + @RequestBody + return object
                         │
                         ▼
Spring MVC:         DispatcherServlet (routes, resolves params, converts JSON)
                         │
                         ▼
Servlet API:        HttpServlet (doGet, doPost, request, response)
                         │
                         ▼
Tomcat:             TCP listener, HTTP parser, thread pool, connection management
                         │
                         ▼
OS:                 TCP/IP sockets, port binding
```

Each layer solves the layer below's complexity. You write at the top layer — clean business logic. Everything below is handled for you.

**C# equivalent path:**
- Raw sockets = `TcpListener`
- Servlets = `IHttpHandler` / Kestrel's pipeline
- DispatcherServlet = ASP.NET's routing + model binding
- @RestController = `[ApiController]` + `[HttpGet]`


---

## 13. Full CRUD API with Servlets + Tomcat (Step-by-Step)

A complete REST API using raw Servlets — no Spring, no DI framework. Uses a `HashMap` as the data store and returns JSON responses.

> **Does Servlet API support DI?** No. There's no built-in dependency injection. You must create instances manually in `init()` or use a static factory. This is exactly why Spring was invented.

---

### Step 1: Project Structure

```
servlet-crud-app/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── example/
        │           ├── model/
        │           │   └── Employee.java
        │           ├── service/
        │           │   └── EmployeeService.java
        │           └── servlet/
        │               └── EmployeeServlet.java
        └── webapp/
            └── WEB-INF/
                └── web.xml
```

---

### Step 2: `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>servlet-crud-app</artifactId>
    <version>1.0</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- Servlet API (Tomcat provides it at runtime — "provided" scope) -->
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>

        <!-- Jackson for JSON serialization/deserialization -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.16.1</version>
        </dependency>
    </dependencies>

    <build>
        <finalName>crud-app</finalName>
    </build>

</project>
```

**Key points:**
- `<packaging>war</packaging>` — produces a WAR file (not JAR)
- `<finalName>crud-app</finalName>` — output: `target/crud-app.war`
- Servlet API is `provided` — Tomcat already has it, don't bundle it
- Jackson is bundled (goes inside WAR's `WEB-INF/lib/`)

---

### Step 3: Model — `Employee.java`

```java
package com.example.model;

public class Employee {
    private Long id;
    private String name;
    private String department;
    private double salary;

    public Employee() {}   // Jackson needs no-arg constructor for deserialization

    public Employee(Long id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    // Getters and setters (Jackson uses these for JSON)
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }
    public double getSalary() { return salary; }
    public void setSalary(double salary) { this.salary = salary; }

    @Override
    public String toString() {
        return "Employee{id=" + id + ", name=" + name + ", dept=" + department + ", salary=" + salary + "}";
    }
}
```

---

### Step 4: Service — `EmployeeService.java` (HashMap as "Database")

```java
package com.example.service;

import com.example.model.Employee;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

public class EmployeeService {

    // In-memory "database" — ConcurrentHashMap for thread safety (Tomcat is multi-threaded!)
    private final Map<Long, Employee> database = new ConcurrentHashMap<>();
    private final AtomicLong idGenerator = new AtomicLong(1);

    public EmployeeService() {
        // Seed some initial data
        create(new Employee(null, "Alice", "Engineering", 85000));
        create(new Employee(null, "Bob", "Marketing", 65000));
        create(new Employee(null, "Charlie", "Engineering", 92000));
    }

    // CREATE
    public Employee create(Employee employee) {
        Long id = idGenerator.getAndIncrement();
        employee.setId(id);
        database.put(id, employee);
        return employee;
    }

    // READ all
    public List<Employee> findAll() {
        return new ArrayList<>(database.values());
    }

    // READ by ID
    public Optional<Employee> findById(Long id) {
        return Optional.ofNullable(database.get(id));
    }

    // UPDATE
    public Optional<Employee> update(Long id, Employee updated) {
        if (!database.containsKey(id)) {
            return Optional.empty();
        }
        updated.setId(id);
        database.put(id, updated);
        return Optional.of(updated);
    }

    // DELETE
    public boolean delete(Long id) {
        return database.remove(id) != null;
    }
}
```

**Why `ConcurrentHashMap` + `AtomicLong`?** Tomcat handles multiple requests concurrently (thread pool). A regular `HashMap` would corrupt under concurrent access. This is the thread-safety you'd normally get from a database.

---

### Step 5: Servlet — `EmployeeServlet.java` (The REST Controller)

```java
package com.example.servlet;

import com.example.model.Employee;
import com.example.service.EmployeeService;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;
import java.util.List;
import java.util.Optional;

@WebServlet("/api/employees/*")   // handles all requests under /api/employees
public class EmployeeServlet extends HttpServlet {

    // No DI — we create instances MANUALLY
    private EmployeeService employeeService;
    private ObjectMapper objectMapper;

    @Override
    public void init() {
        // Manual instantiation (no Spring, no @Autowired)
        this.employeeService = new EmployeeService();
        this.objectMapper = new ObjectMapper();
        System.out.println("EmployeeServlet initialized — service created manually (no DI)");
    }

    // ═══════════════════════════════════════════════════════════════
    // GET /api/employees       → list all
    // GET /api/employees/5     → get by ID
    // ═══════════════════════════════════════════════════════════════
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String pathInfo = req.getPathInfo();   // null for "/api/employees", "/5" for "/api/employees/5"

        if (pathInfo == null || pathInfo.equals("/")) {
            // GET /api/employees — list all
            List<Employee> employees = employeeService.findAll();
            sendJson(resp, 200, employees);
        } else {
            // GET /api/employees/{id}
            Long id = extractId(pathInfo);
            if (id == null) {
                sendError(resp, 400, "Invalid ID format");
                return;
            }
            Optional<Employee> employee = employeeService.findById(id);
            if (employee.isPresent()) {
                sendJson(resp, 200, employee.get());
            } else {
                sendError(resp, 404, "Employee not found with id: " + id);
            }
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // POST /api/employees      → create new employee
    // Body: {"name": "Alice", "department": "IT", "salary": 80000}
    // ═══════════════════════════════════════════════════════════════
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        // Parse JSON body → Employee object
        Employee employee = objectMapper.readValue(req.getReader(), Employee.class);

        // Validate
        if (employee.getName() == null || employee.getName().isBlank()) {
            sendError(resp, 400, "Name is required");
            return;
        }
        if (employee.getDepartment() == null || employee.getDepartment().isBlank()) {
            sendError(resp, 400, "Department is required");
            return;
        }

        // Create
        Employee created = employeeService.create(employee);
        sendJson(resp, 201, created);
    }

    // ═══════════════════════════════════════════════════════════════
    // PUT /api/employees/5     → update employee
    // Body: {"name": "Alice Updated", "department": "Senior IT", "salary": 95000}
    // ═══════════════════════════════════════════════════════════════
    @Override
    protected void doPut(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        Long id = extractId(req.getPathInfo());
        if (id == null) {
            sendError(resp, 400, "ID required in path: PUT /api/employees/{id}");
            return;
        }

        Employee updated = objectMapper.readValue(req.getReader(), Employee.class);

        // Validate
        if (updated.getName() == null || updated.getName().isBlank()) {
            sendError(resp, 400, "Name is required");
            return;
        }

        Optional<Employee> result = employeeService.update(id, updated);
        if (result.isPresent()) {
            sendJson(resp, 200, result.get());
        } else {
            sendError(resp, 404, "Employee not found with id: " + id);
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // DELETE /api/employees/5   → delete employee
    // ═══════════════════════════════════════════════════════════════
    @Override
    protected void doDelete(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        Long id = extractId(req.getPathInfo());
        if (id == null) {
            sendError(resp, 400, "ID required in path: DELETE /api/employees/{id}");
            return;
        }

        boolean deleted = employeeService.delete(id);
        if (deleted) {
            sendJson(resp, 204, null);   // 204 No Content
        } else {
            sendError(resp, 404, "Employee not found with id: " + id);
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // Helper methods
    // ═══════════════════════════════════════════════════════════════

    private Long extractId(String pathInfo) {
        if (pathInfo == null || pathInfo.equals("/")) return null;
        try {
            return Long.parseLong(pathInfo.substring(1));   // "/5" → 5
        } catch (NumberFormatException e) {
            return null;
        }
    }

    private void sendJson(HttpServletResponse resp, int status, Object body) throws IOException {
        resp.setStatus(status);
        resp.setContentType("application/json");
        resp.setCharacterEncoding("UTF-8");
        if (body != null) {
            objectMapper.writeValue(resp.getWriter(), body);
        }
    }

    private void sendError(HttpServletResponse resp, int status, String message) throws IOException {
        resp.setStatus(status);
        resp.setContentType("application/json");
        resp.setCharacterEncoding("UTF-8");
        String json = objectMapper.writeValueAsString(
            java.util.Map.of("status", status, "error", message)
        );
        resp.getWriter().write(json);
    }
}
```

---

### Step 6: `web.xml` (Optional — since we use `@WebServlet`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
         https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

    <!-- web.xml is optional with @WebServlet annotation -->
    <!-- But needed if you want to configure without annotations -->

    <display-name>Employee CRUD API</display-name>

</web-app>
```

---

### Step 7: Build the WAR

```bash
mvn clean package
# Output: target/crud-app.war
```

**Contents of `crud-app.war`:**
```
crud-app.war
├── WEB-INF/
│   ├── web.xml
│   ├── classes/
│   │   └── com/example/
│   │       ├── model/Employee.class
│   │       ├── service/EmployeeService.class
│   │       └── servlet/EmployeeServlet.class
│   └── lib/
│       ├── jackson-core-2.16.1.jar
│       ├── jackson-databind-2.16.1.jar
│       └── jackson-annotations-2.16.1.jar
└── (no static files in this API-only app)
```

---

### Step 8: Deploy to Tomcat 10

```bash
# Option A: Copy WAR to Tomcat's webapps directory
cp target/crud-app.war /opt/tomcat/webapps/

# Start Tomcat (if not running)
/opt/tomcat/bin/startup.sh

# App is now available at: http://localhost:8080/crud-app/api/employees
#                          └── context path ──┘└── servlet mapping ──┘
```

```bash
# Option B: Using Tomcat Maven plugin (no external Tomcat needed)
# Add to pom.xml plugins section, then run:
mvn tomcat7:run
# App at: http://localhost:8080/crud-app/api/employees
```

---

### Step 9: Test the API

```bash
# GET all employees (3 seeded on startup)
curl http://localhost:8080/crud-app/api/employees
# [{"id":1,"name":"Alice","department":"Engineering","salary":85000.0},
#  {"id":2,"name":"Bob","department":"Marketing","salary":65000.0},
#  {"id":3,"name":"Charlie","department":"Engineering","salary":92000.0}]

# GET one employee
curl http://localhost:8080/crud-app/api/employees/1
# {"id":1,"name":"Alice","department":"Engineering","salary":85000.0}

# GET not found
curl http://localhost:8080/crud-app/api/employees/99
# {"status":404,"error":"Employee not found with id: 99"}

# POST create new employee
curl -X POST http://localhost:8080/crud-app/api/employees \
     -H "Content-Type: application/json" \
     -d '{"name":"Diana","department":"HR","salary":72000}'
# {"id":4,"name":"Diana","department":"HR","salary":72000.0}

# PUT update employee
curl -X PUT http://localhost:8080/crud-app/api/employees/1 \
     -H "Content-Type: application/json" \
     -d '{"name":"Alice Updated","department":"Senior Engineering","salary":110000}'
# {"id":1,"name":"Alice Updated","department":"Senior Engineering","salary":110000.0}

# DELETE employee
curl -X DELETE http://localhost:8080/crud-app/api/employees/2
# (204 No Content — empty response)

# Verify deletion
curl http://localhost:8080/crud-app/api/employees/2
# {"status":404,"error":"Employee not found with id: 2"}
```

---

### Step 10: Notice the Pain (Why Spring Exists)

Look at what we had to do manually:

```java
// 1. NO DI — created service instance manually in init()
this.employeeService = new EmployeeService();

// 2. Manual JSON parsing — read body, convert to object
Employee employee = objectMapper.readValue(req.getReader(), Employee.class);

// 3. Manual path parsing — extract ID from "/5"
Long id = Long.parseLong(pathInfo.substring(1));

// 4. Manual routing — if/else on pathInfo inside doGet()
if (pathInfo == null) { listAll(); } else { getById(); }

// 5. Manual validation — check each field
if (employee.getName() == null) { sendError(400, "..."); return; }

// 6. Manual response building — set status, content-type, write JSON
resp.setStatus(201);
resp.setContentType("application/json");
objectMapper.writeValue(resp.getWriter(), created);

// 7. One servlet for the entire resource — all HTTP methods in one class
//    (doGet, doPost, doPut, doDelete all mixed together)
```

**The same thing in Spring Boot:**

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    private final EmployeeService service;   // injected automatically

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @GetMapping
    public List<Employee> getAll() { return service.findAll(); }

    @GetMapping("/{id}")
    public Employee getById(@PathVariable Long id) { return service.findById(id); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Employee create(@Valid @RequestBody Employee emp) { return service.create(emp); }

    @PutMapping("/{id}")
    public Employee update(@PathVariable Long id, @Valid @RequestBody Employee emp) {
        return service.update(id, emp);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { service.delete(id); }
}
// DI: automatic. JSON: automatic. Routing: automatic. Validation: automatic.
// Runs at "/" not "/crud-app/". Embedded Tomcat — just java -jar.
```

**This is exactly why Spring MVC and Spring Boot exist** — to eliminate all the manual plumbing while keeping Servlets as the underlying engine.


---

## 14. Why We Need Spring Framework

### The Problems Raw Servlets Leave You With

After building the CRUD API, you experienced these pain points:

| Problem | In Our Servlet App | What We Need |
|---------|-------------------|--------------|
| No DI | `this.employeeService = new EmployeeService()` in `init()` | Something to create and inject dependencies |
| No Routing | Manual `if/else` on `pathInfo` inside `doGet()` | Declarative URL → method mapping |
| No JSON auto-conversion | `objectMapper.readValue(...)` / `objectMapper.writeValue(...)` everywhere | Automatic request/response body conversion |
| No Validation framework | Manual `if (name == null) { sendError(...) }` | Declarative `@NotNull`, `@Size` |
| No Exception handling | Manual `try/catch` + `sendError()` in every method | Global exception → response mapping |
| No Middleware pattern | Manual filter chains in `web.xml` | Interceptors, AOP |
| Tight coupling | Service creates its own dependencies (or you wire in `init()`) | Constructor injection, interfaces |
| No Testing support | Can't test servlet without deploying to Tomcat | Mockable dependencies, `MockMvc` |
| Configuration scattered | `web.xml` + hardcoded in `init()` | Externalized properties |

### What Spring Framework Solves (Without Boot)

```
Raw Servlets                     + Spring Framework
────────────                     ──────────────────
Manual object creation     →     IoC Container (ApplicationContext creates and wires beans)
No DI                      →     @Autowired / constructor injection
web.xml servlet mapping    →     @RequestMapping, @GetMapping, @PostMapping
Manual JSON parsing        →     @RequestBody / @ResponseBody (Jackson auto-configured)
Manual path parsing        →     @PathVariable, @RequestParam
No validation              →     @Valid + Bean Validation annotations
Manual error handling      →     @ControllerAdvice + @ExceptionHandler
One servlet per resource   →     One DispatcherServlet routes to many @Controller methods
No AOP                     →     @Transactional, @Aspect (cross-cutting concerns)
No testing support         →     MockMvc, @WebMvcTest, dependency mocking
```

### The Transition

```
Level 1: Raw java.net (ServerSocket)
  "I parse HTTP myself" — insane for production
      ↓
Level 2: Servlets + Tomcat
  "Tomcat parses HTTP, I handle requests" — works but lots of plumbing
      ↓
Level 3: Spring Framework (Spring MVC)
  "DispatcherServlet routes, Spring injects dependencies, Jackson handles JSON"
  BUT: still manual config (XML, external Tomcat, version management)
      ↓
Level 4: Spring Boot
  "Auto-configuration, embedded Tomcat, starters, zero XML"
  Just write business logic.
```

### Continue Learning

The full explanation of Spring's DI, beans, component scanning, and how it eliminates these problems is in **[Part 2: Spring Core — IoC, Dependency Injection, and Beans](3.%20Spring%20Core%20-%20IoC%2C%20Dependency%20Injection%2C%20and%20Beans.md)** — which picks up exactly where this doc leaves off.

Reading order:
1. `spring-mvc-prereqs.md` (this doc) — understand Servlets and Tomcat ✓
2. `spring-basics.md` — Spring DI, beans, AOP, and Spring Boot
3. `spring-boot-mvc.md` — building REST APIs with Spring Boot
4. `spring-data-jpa.md` — database access with JPA

---



---
# Part 2: Spring Core — IoC, Dependency Injection, and Beans
*Source: spring-basics.md*

---
## 1. The Problem — Tightly Coupled Code

```java
public class OrderService {
    // OrderService CREATES its own dependencies — tightly coupled
    private EmailService emailService = new EmailService();       // hardcoded
    private OrderRepository repository = new MySqlOrderRepo();   // hardcoded

    public void placeOrder(Order order) {
        repository.save(order);
        emailService.send("Order placed: " + order.getId());
    }
}
```

**Problems:**
- Can't swap `MySqlOrderRepo` for `PostgresOrderRepo` without changing `OrderService`
- Can't test with a mock — `EmailService` is always real (sends actual emails in tests!)
- Every class creates its own dependencies — if 10 classes use `EmailService`, that's 10 instances
- Changing a dependency requires modifying every class that uses it

---

## 2. Dependency Injection Without Any Framework

DI means: **don't create your dependencies — receive them from outside.**

### Step 1: Define Interfaces (Contracts)

```java
public interface OrderRepository {
    void save(Order order);
    Order findById(long id);
}

public interface NotificationService {
    void send(String message);
}
```

### Step 2: Create Implementations

```java
public class MySqlOrderRepo implements OrderRepository {
    @Override
    public void save(Order order) {
        System.out.println("Saving to MySQL: " + order);
    }

    @Override
    public Order findById(long id) {
        return new Order(id, "from MySQL");
    }
}

public class EmailNotification implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Email sent: " + message);
    }
}

public class SmsNotification implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("SMS sent: " + message);
    }
}
```

### Step 3: Inject Dependencies via Constructor

```java
public class OrderService {
    // Dependencies are INJECTED (not created internally)
    private final OrderRepository repository;
    private final NotificationService notificationService;

    // Constructor injection — caller provides the dependencies
    public OrderService(OrderRepository repository, NotificationService notificationService) {
        this.repository = repository;
        this.notificationService = notificationService;
    }

    public void placeOrder(Order order) {
        repository.save(order);
        notificationService.send("Order placed: " + order.getId());
    }
}
```

### Step 4: Wire Everything Together Manually

```java
public class Main {
    public static void main(String[] args) {
        // YOU create and wire all dependencies manually
        OrderRepository repo = new MySqlOrderRepo();
        NotificationService notifier = new EmailNotification();

        // Inject into OrderService
        OrderService orderService = new OrderService(repo, notifier);

        // Use it
        orderService.placeOrder(new Order(1, "Laptop"));
    }
}
```

### Step 5: Easy to Test (Mock Dependencies)

```java
// In tests — inject fakes/mocks instead of real implementations
OrderRepository fakeRepo = new OrderRepository() {
    @Override public void save(Order o) { /* do nothing */ }
    @Override public Order findById(long id) { return new Order(id, "test"); }
};
NotificationService fakeNotifier = msg -> System.out.println("TEST: " + msg);

OrderService testService = new OrderService(fakeRepo, fakeNotifier);
testService.placeOrder(new Order(99, "Test Order"));
// No real DB, no real email — fully isolated test
```

### The Problem with Manual DI

This works perfectly for small apps. But in a real project with 100+ classes:

```java
// main() becomes a wiring nightmare:
DataSource ds = new HikariDataSource(config);
Connection conn = ds.getConnection();
UserRepository userRepo = new JdbcUserRepo(conn);
OrderRepository orderRepo = new JdbcOrderRepo(conn);
EmailService email = new SmtpEmailService(smtpConfig);
NotificationService notifier = new EmailNotification(email);
PaymentService payment = new StripePayment(stripeConfig);
OrderService orderService = new OrderService(orderRepo, notifier, payment);
UserService userService = new UserService(userRepo, notifier);
OrderController controller = new OrderController(orderService, userService);
// ... 50 more lines of wiring
```

**You need someone to automate this wiring.** That's what Spring does.

---

## 3. What is Spring?

Spring is a **framework that automates dependency injection**. It:
1. Creates objects (called "beans") for you
2. Wires them together (injects dependencies)
3. Manages their lifecycle (create, configure, destroy)

You tell Spring WHAT classes exist and WHAT they need — Spring figures out the wiring.

```
Manual DI:                              Spring:
─────────                               ───────
You create objects                      Spring creates objects (beans)
You wire dependencies                   Spring injects dependencies
You manage lifecycle                    Spring manages lifecycle
```

**C# equivalent:** Spring = .NET's built-in DI container (`IServiceCollection` / `IServiceProvider`). The `Program.cs` where you register services = Spring configuration.

---

## 4. Spring IoC Container and ApplicationContext

### IoC (Inversion of Control)

"Inversion" means: you don't control object creation anymore — the framework does.

```
Without IoC: Your code creates dependencies → you're in control
With IoC:    Framework creates and injects dependencies → framework is in control
```

### ApplicationContext — The Container

`ApplicationContext` is Spring's IoC container — the thing that replaces your manual wiring. But before we explain it abstractly, let's **convert the manual DI code from Section 2 to Spring**, step by step.

### Transitioning from Manual DI to Spring — Step by Step

We had this working manual DI code in Section 2:

```java
public class Main {
    public static void main(String[] args) {
        OrderRepository repo = new MySqlOrderRepo();
        NotificationService notifier = new EmailNotification();
        OrderService orderService = new OrderService(repo, notifier);
        orderService.placeOrder(new Order(1, "Laptop"));
    }
}
```

Let's hand this wiring job to Spring.

#### Step 1: Add the `spring-context` Dependency

Spring's IoC container lives in `spring-context`. Add it to your `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.1.4</version>
</dependency>
```

This gives you `ApplicationContext`, `@Component`, `@Configuration`, `@Autowired`, and all core Spring annotations.

#### Step 2: Annotate Your Classes with `@Component`

Tell Spring: "these are beans — please create and manage them."

```java
import org.springframework.stereotype.Component;

@Component  // ← Spring will create an instance of this
public class MySqlOrderRepo implements OrderRepository {
    @Override
    public void save(Order order) {
        System.out.println("Saving to MySQL: " + order);
    }

    @Override
    public Order findById(long id) {
        return new Order(id, "from MySQL");
    }
}
```

```java
@Component  // ← Spring will create an instance of this
public class EmailNotification implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Email sent: " + message);
    }
}
```

```java
@Component  // ← Spring will create an instance of this too
public class OrderService {
    private final OrderRepository repository;
    private final NotificationService notificationService;

    @Autowired  // ← Spring: "inject the matching beans here"
    public OrderService(OrderRepository repository, NotificationService notificationService) {
        this.repository = repository;
        this.notificationService = notificationService;
    }

    public void placeOrder(Order order) {
        repository.save(order);
        notificationService.send("Order placed: " + order.getId());
    }
}
```

`@Autowired` on the constructor tells Spring: "when you create `OrderService`, look in the container for a bean that matches `OrderRepository` and one that matches `NotificationService`, then pass them in."

> **Note:** If a class has only one constructor, `@Autowired` is optional (Spring infers it). We include it here for clarity.

#### Step 3: Create a Configuration Class

Spring needs to know **where to scan** for `@Component` classes. Create an `AppConfig` class:

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ComponentScan;

@Configuration          // ← "This class provides Spring configuration"
@ComponentScan("com.example")  // ← "Scan this package (and subpackages) for @Component classes"
public class AppConfig {
    // No code needed — the annotations do the work
}
```

This is the equivalent of your old `main()` wiring, but declarative. Spring reads this and knows:
- Scan `com.example` package
- Find `MySqlOrderRepo`, `EmailNotification`, `OrderService` (all marked `@Component`)
- Create instances and wire them together

#### Step 4: Clean Up `main()` — Let Spring Do the Work

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        // Create the Spring container, give it the config class
        ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

        // Ask the container for an OrderService — it's already wired!
        OrderService orderService = context.getBean(OrderService.class);

        // Use it — same as before
        orderService.placeOrder(new Order(1, "Laptop"));
    }
}
```

**Output:**
```
Saving to MySQL: Order{id=1, description='Laptop'}
Email sent: Order placed: 1
```

#### What Just Happened?

Compare the before and after:

```java
// BEFORE — Manual wiring (Section 2)
OrderRepository repo = new MySqlOrderRepo();           // you create
NotificationService notifier = new EmailNotification(); // you create
OrderService orderService = new OrderService(repo, notifier); // you wire

// AFTER — Spring wiring (this section)
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
OrderService orderService = context.getBean(OrderService.class); // Spring created & wired everything
```

Spring did exactly what you did manually:
1. Scanned `com.example` and found three `@Component` classes
2. Created a `MySqlOrderRepo` instance (it matches `OrderRepository`)
3. Created an `EmailNotification` instance (it matches `NotificationService`)
4. Saw that `OrderService` needs both → injected them via the constructor
5. Handed you a fully wired `OrderService` when you called `getBean()`

**That's IoC in action** — you didn't create or wire anything. The framework (the "container") took control.

#### Why This Scales

With 3 classes, manual DI is fine. With 100+ classes, Spring's auto-wiring saves you from that `main()` wiring nightmare we saw in Section 2. Add a new dependency to any class → just add a constructor parameter with `@Autowired` → Spring figures it out.

### ApplicationContext — Summary

`ApplicationContext` is Spring's IoC container. It:
- Reads your configuration (`@Configuration` + `@ComponentScan`, or XML)
- Scans for `@Component` classes
- Creates all beans (objects)
- Resolves and injects dependencies
- Manages bean lifecycle (create → configure → use → destroy)

### ApplicationContext Implementations

| Implementation | Config Source | Use Case |
|---------------|--------------|----------|
| `AnnotationConfigApplicationContext` | Java classes with `@Configuration` | Modern Spring (most common) |
| `ClassPathXmlApplicationContext` | XML files | Legacy Spring apps |
| `GenericWebApplicationContext` | Web apps | Spring MVC |
| `SpringApplication.run()` | Auto-config | Spring Boot (preferred) |

```java
// Java config (modern)
ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);

// XML config (legacy — you'll see in old projects)
ApplicationContext ctx = new ClassPathXmlApplicationContext("applicationContext.xml");

// Spring Boot (auto — you rarely touch ApplicationContext directly)
SpringApplication.run(MyApp.class, args);
```

---

## 5. Beans — What Are They?

A **bean** is simply an object that Spring creates and manages. Any regular Java object can be a bean — Spring just takes over its creation and lifecycle.

```java
// Without Spring — you create the object
OrderService service = new OrderService(repo, notifier);

// With Spring — Spring creates it (it's now a "bean")
// You just declare it, Spring instantiates and wires it
```

### Bean Properties

| Property | Meaning | Default |
|----------|---------|---------|
| Name/ID | Identifier to look up the bean | Class name (lowercase first letter) |
| Type | The class/interface | The declared class |
| Scope | How many instances | Singleton (one per container) |
| Dependencies | What it needs injected | Auto-detected from constructor |

---

## 6. Defining Beans — Three Ways

### Way 1: `@Configuration` + `@Bean` Methods (Explicit — Like Factory)

You write a factory method that creates and returns the bean:

```java
@Configuration   // marks this class as a source of bean definitions
public class AppConfig {

    @Bean   // this method's return value becomes a bean in the container
    public OrderRepository orderRepository() {
        return new MySqlOrderRepo();   // you decide which implementation
    }

    @Bean
    public NotificationService notificationService() {
        return new EmailNotification();
    }

    @Bean
    public OrderService orderService() {
        // Spring calls orderRepository() and notificationService() for you
        // (actually returns the SAME singleton bean, not a new instance)
        return new OrderService(orderRepository(), notificationService());
    }
}
```

```java
// Bootstrap
ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
OrderService service = ctx.getBean(OrderService.class);
service.placeOrder(new Order(1, "Phone"));
```

**C# equivalent:** This is like `builder.Services.AddSingleton<IOrderRepository, MySqlOrderRepo>()` in `Program.cs`.

### Way 2: `@Component` + Component Scanning (Automatic)

Annotate the class directly — Spring discovers and registers it automatically:

```java
@Component   // "Hey Spring, I'm a bean — create and manage me"
public class MySqlOrderRepo implements OrderRepository {
    @Override
    public void save(Order order) { ... }
}

@Component
public class EmailNotification implements NotificationService {
    @Override
    public void send(String message) { ... }
}

@Component
public class OrderService {
    private final OrderRepository repository;
    private final NotificationService notificationService;

    // Spring sees the constructor, finds beans matching the parameter types, injects them
    public OrderService(OrderRepository repository, NotificationService notificationService) {
        this.repository = repository;
        this.notificationService = notificationService;
    }
}
```

```java
@Configuration
@ComponentScan("com.example")   // "Scan this package for @Component classes"
public class AppConfig { }
```

### Way 3: XML (Legacy — Don't Use for New Projects)

The XML file is placed in `src/main/resources/` and is typically named `applicationContext.xml` (convention, not required):

```
src/
└── main/
    ├── java/
    │   └── com/example/
    │       ├── OrderService.java
    │       └── MySqlOrderRepo.java
    └── resources/
        └── applicationContext.xml   ← Spring XML config goes here
```

```xml
<!-- src/main/resources/applicationContext.xml -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="orderRepository" class="com.example.MySqlOrderRepo"/>
    <bean id="notificationService" class="com.example.EmailNotification"/>
    <bean id="orderService" class="com.example.OrderService">
        <constructor-arg ref="orderRepository"/>
        <constructor-arg ref="notificationService"/>
    </bean>
</beans>
```

Then load it in your `main()`:

```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
OrderService orderService = context.getBean(OrderService.class);
```

`ClassPathXmlApplicationContext` looks for the file on the classpath — anything in `src/main/resources/` ends up on the classpath after Maven builds.

### Which Way to Use?

| Way | When |
|-----|------|
| `@Component` + scan | Your own classes (services, repos, controllers) — 90% of cases |
| `@Bean` methods | Third-party classes (you can't annotate their source), complex creation logic |
| XML | Legacy projects only |

---

## 6.5. Bean Definitions — How Spring Knows What to Create

When you annotate classes with `@Component` or define `@Bean` methods, Spring doesn't create objects immediately. It first builds an internal **registry of Bean Definitions** — metadata describing each bean. Only then does it start creating actual objects.

Understanding this two-phase process (define → create) is key to understanding Spring's internals.

### How ApplicationContext Starts Up — Step by Step

Here's what happens when you run:

```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
```

```
Step 1: Spring starts the container
         │
Step 2: Spring reads AppConfig.java
         │
Step 3: Spring processes @ComponentScan("com.example")
         │
Step 4: Spring finds @Component classes
         │  Found: PaymentService, OrderService
         │
Step 5: Spring creates Bean Definitions (metadata only — no objects yet!)
         │
         │  ┌─────────────────────────────┐    ┌─────────────────────────────┐
         │  │      Bean Definition         │    │      Bean Definition         │
         │  │                              │    │                              │
         │  │  Bean name : paymentService  │    │  Bean name : orderService    │
         │  │  Bean class: PaymentService  │    │  Bean class: OrderService    │
         │  │  Scope     : singleton       │    │  Scope     : singleton       │
         │  │  Dependency: none            │    │  Dependency: PaymentService  │
         │  └─────────────────────────────┘    └─────────────────────────────┘
         │
Step 6: Spring starts creating objects (using the Bean Definitions)
         │
         │  PaymentService payment = new PaymentService();
         │  OrderService order = new OrderService(payment);  ← dependency injected
         │
         │      ┌──────────┐       ┌──────────┐
         │      │ Payment  │◄──────│  Order   │
         │      │ Service  │       │ Service  │
         │      └──────────┘       └──────────┘
         │
Step 7: Our application uses these beans
         │
         OrderService svc = context.getBean(OrderService.class);
```

### What IS a Bean Definition?

A Bean Definition is Spring's internal metadata for each bean. Think of it as a **blueprint** — it describes the bean but isn't the bean itself.

| Property | Description | Example |
|----------|-------------|---------|
| Bean name | Unique identifier (default: class name in camelCase) | `paymentService` |
| Bean class | The fully qualified class name | `com.example.PaymentService` |
| Scope | How many instances (singleton, prototype, etc.) | `singleton` |
| Dependencies | What other beans it needs (constructor params) | `[PaymentService]` |
| Init method | Method to call after creation | `@PostConstruct init()` |
| Destroy method | Method to call on shutdown | `@PreDestroy cleanup()` |
| Lazy | Create on first use instead of at startup? | `false` (default) |

The actual Java class behind this is `BeanDefinition` (an interface in `org.springframework.beans.factory.config`).

### Two Phases: Define, Then Create

This separation matters because Spring needs to know ALL beans before creating ANY of them:

```
Phase 1 — DEFINE (collect metadata)          Phase 2 — CREATE (instantiate objects)
─────────────────────────────────             ────────────────────────────────────
Scan packages for @Component                  Look at bean definitions
Read @Bean methods in @Configuration          Determine creation order from dependencies
Build BeanDefinition for each                 Create beans with no dependencies first
Register in BeanDefinition registry           Then create beans that depend on those
                                              Inject dependencies via constructor/setter
No objects created yet!                       All beans are now live in the container
```

**Why can't Spring create objects as it finds them?**

Consider: Spring finds `OrderService` first (alphabetically). It needs `PaymentService` in its constructor — but `PaymentService` hasn't been scanned yet. If Spring tried to create objects immediately, it would fail.

By collecting all Bean Definitions first, Spring can:
1. See the full picture of all beans
2. Resolve the dependency graph
3. Determine the correct creation order
4. Detect circular dependencies early

### Seeing Bean Definitions in Action

You can inspect what Spring registered:

```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// List all bean definition names
String[] beanNames = context.getBeanDefinitionNames();
for (String name : beanNames) {
    System.out.println("Bean: " + name);
}
```

**Output:**
```
Bean: appConfig
Bean: paymentService
Bean: orderService
```

Notice `appConfig` is also a bean — `@Configuration` classes are themselves beans.

### How Bean Names Are Assigned

| Source | Default Name | Example |
|--------|-------------|---------|
| `@Component` class | Class name in camelCase | `PaymentService` → `paymentService` |
| `@Component("customName")` | The specified name | `customName` |
| `@Bean` method | Method name | `@Bean public DataSource dataSource()` → `dataSource` |
| `@Bean("customName")` | The specified name | `customName` |

```java
@Component  // bean name = "mySqlOrderRepo"
public class MySqlOrderRepo implements OrderRepository { }

@Component("emailSender")  // bean name = "emailSender" (overridden)
public class EmailNotification implements NotificationService { }
```

### BeanDefinition Can Be Modified (Advanced)

Spring allows `BeanFactoryPostProcessor` to modify Bean Definitions after they're registered but before objects are created. This is how Spring Boot's auto-configuration works — it reads your bean definitions and decides what to auto-configure.

```
Scan → Bean Definitions created → BeanFactoryPostProcessors modify them → Objects created
```

You'll rarely need this directly, but it explains how frameworks like Spring Boot can customize bean behavior without touching your code.

---

## 7. Component Scanning and Stereotype Annotations

### `@ComponentScan`

Tells Spring which packages to scan for annotated classes:

```java
@Configuration
@ComponentScan(basePackages = "com.example")   // scans com.example and all sub-packages
public class AppConfig { }

// In Spring Boot — @SpringBootApplication includes @ComponentScan automatically
// It scans the package of the main class and everything below it
```

### Stereotype Annotations (Specialized @Component)

All of these are just `@Component` with a semantic name — Spring treats them identically, but they communicate intent:

```java
@Component          // generic — any Spring-managed class
@Service            // business logic layer
@Repository         // data access layer (+ automatic exception translation)
@Controller         // Spring MVC web controller (returns views)
@RestController     // REST API controller (returns JSON)
```

```
┌─────────────────────────────────────────────┐
│               @Component                     │
│  ┌──────────┬──────────┬───────────────┐    │
│  │ @Service │ @Repo    │ @Controller   │    │
│  │          │          │ @RestController│    │
│  └──────────┴──────────┴───────────────┘    │
└─────────────────────────────────────────────┘
All are detected by @ComponentScan — just different labels
```

```java
@Service
public class OrderService { ... }

@Repository
public class JdbcOrderRepo implements OrderRepository { ... }

@RestController
public class OrderController { ... }
```

---

## 8. Dependency Injection in Spring

### Constructor Injection (Recommended)

```java
@Service
public class OrderService {
    private final OrderRepository repository;        // final = immutable
    private final NotificationService notifier;

    // If only ONE constructor, @Autowired is optional (Spring auto-detects)
    public OrderService(OrderRepository repository, NotificationService notifier) {
        this.repository = repository;
        this.notifier = notifier;
    }
}
```

### Setter Injection

```java
@Service
public class OrderService {
    private OrderRepository repository;

    @Autowired
    public void setRepository(OrderRepository repository) {
        this.repository = repository;
    }
}
```

### Field Injection (Avoid — Untestable)

```java
@Service
public class OrderService {
    @Autowired   // Spring injects directly into the field (via reflection)
    private OrderRepository repository;
    // No constructor, no setter — works but can't test without Spring
}
```

### Which to Use?

| Type | Pros | Cons | Verdict |
|------|------|------|---------|
| Constructor | Immutable, testable, fails fast | More code | ✓ Preferred |
| Setter | Optional deps, can reconfigure | Mutable, can forget to set | Rare cases |
| Field | Least code | Untestable, hides dependencies | ✗ Avoid |

### `@Autowired` — When Do You Need It?

If your class has **only one constructor**, `@Autowired` is optional (since Spring 4.3). Spring automatically uses it for injection:

```java
@Service
public class OrderService {
    private final OrderRepository repository;

    // No @Autowired — Spring sees one constructor and uses it automatically
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

You need `@Autowired` explicitly when:

```java
// 1. Multiple constructors — Spring doesn't know which one to use
@Service
public class OrderService {
    private final OrderRepository repository;
    private NotificationService notifier;

    @Autowired   // "Spring, use THIS constructor"
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    // Spring ignores this — available for manual use (tests, factories)
    public OrderService(OrderRepository repository, NotificationService notifier) {
        this.repository = repository;
        this.notifier = notifier;
    }
}

// 2. Setter injection — Spring won't call setters unless annotated
@Autowired
public void setNotifier(NotificationService notifier) {
    this.notifier = notifier;
}

// 3. Field injection (avoid — but requires @Autowired)
@Autowired
private OrderRepository repository;
```

#### Rules for `@Autowired` with Multiple Constructors

| Situation | What Happens |
|-----------|-------------|
| 1 constructor (no `@Autowired`) | Spring auto-uses it |
| Multiple constructors, 1 with `@Autowired` | Spring uses the annotated one |
| Multiple constructors, 0 with `@Autowired` | Error: Spring doesn't know which to pick |
| Multiple constructors, 2+ with `@Autowired` | Error: only one allowed |

**Best practice:** Just have one constructor with all dependencies. No `@Autowired` needed. If a dependency is optional, use `@Nullable` or `Optional<T>` as the parameter type rather than a second constructor.

### Handling Multiple Implementations

```java
public interface NotificationService { void send(String msg); }

@Component
public class EmailNotification implements NotificationService { ... }

@Component
public class SmsNotification implements NotificationService { ... }

// Problem: Spring finds TWO beans of type NotificationService — which one to inject?
// Error: "No qualifying bean: expected single matching bean but found 2"
```

**Fix 1: `@Primary`** — mark one as the default:
```java
@Component
@Primary   // this one wins when multiple candidates exist
public class EmailNotification implements NotificationService { ... }
```

**Fix 2: `@Qualifier`** — specify by name:
```java
@Service
public class OrderService {
    public OrderService(@Qualifier("smsNotification") NotificationService notifier) {
        this.notifier = notifier;
    }
}
```

**C# equivalent:** `@Primary` = registering one as the default. `@Qualifier` = resolving by name with `IServiceProvider.GetKeyedService<T>(key)`.

### When Does DI Fail?

Spring's DI resolves dependencies **by type** — it looks for a bean matching the parameter type. It fails when it can't find (or has too many of) a matching bean.

#### Failure 1: Constructor Has Primitive/String Parameters

```java
@Component
public class User {
    private final String userName;
    private final int age;

    // Spring tries to inject by type:
    //   Looks for a String bean → doesn't exist → ERROR
    //   Looks for an int bean → doesn't exist → ERROR
    public User(String userName, int age) {
        this.userName = userName;
        this.age = age;
    }
}
```

**Error at startup:**
```
No qualifying bean of type 'java.lang.String' available
```

**Fixes:**

```java
// Fix 1: Use @Value — inject from properties
@Component
public class User {
    public User(@Value("${app.default-user}") String userName,
                @Value("${app.default-age}") int age) {
        this.userName = userName;
        this.age = age;
    }
}

// Fix 2: Don't make it a @Component — use @Bean with explicit values
@Configuration
public class AppConfig {
    @Bean
    public User adminUser() {
        return new User("Admin", 25);   // YOU provide the values
    }
}

// Fix 3: Don't make it a bean at all (most common for data objects)
// User is just a POJO — created with 'new' where needed
public class User {
    public User(String userName, int age) { ... }
}

@Service
public class UserService {
    public User createUser(String name, int age) {
        return new User(name, age);   // normal instantiation, not DI
    }
}
```

#### Failure 2: No Bean of the Required Type

```java
@Service
public class OrderService {
    public OrderService(PaymentGateway gateway) { ... }
    // If no class implements PaymentGateway with @Component → ERROR
}
```

**Error:** `No qualifying bean of type 'PaymentGateway' available`

**Fix:** Create an implementation and annotate it:
```java
@Component
public class StripePaymentGateway implements PaymentGateway { ... }
```

#### Failure 3: Multiple Beans of the Same Type

(Covered above — use `@Primary` or `@Qualifier`)

#### Failure 4: Circular Dependency

```java
@Service
public class A {
    public A(B b) { ... }   // A needs B
}

@Service
public class B {
    public B(A a) { ... }   // B needs A → deadlock!
}
```

**Error:** `BeanCurrentlyInCreationException: Error creating bean 'a': Requested bean is currently in creation`

**Fixes:**
- Redesign to remove the cycle (best — extract shared logic into a third class)
- Use `@Lazy` on one constructor parameter: `public A(@Lazy B b) { ... }`
- Use setter injection on one side (delays injection)

#### Summary: DI Failure Causes

| Situation | Error | Fix |
|-----------|-------|-----|
| Primitive/String in constructor | `No qualifying bean of type 'String'` | `@Value`, `@Bean`, or don't make it a bean |
| Two beans of same type | `expected single but found 2` | `@Primary` or `@Qualifier` |
| No implementation registered | `No qualifying bean of type 'X'` | Add `@Component` or define `@Bean` |
| Circular dependency | `BeanCurrentlyInCreationException` | Redesign, `@Lazy`, or setter injection |
| Interface with no implementation | `No qualifying bean of type 'X'` | Create impl + `@Component` |

#### What Should Be a Bean vs What Shouldn't?

| Make It a Bean (Spring manages it) | Don't Make It a Bean (you create it) |
|:-:|:-:|
| Services (`OrderService`) | Data objects (`User`, `Order`) |
| Repositories (`OrderRepository`) | DTOs (`CreateOrderRequest`) |
| Controllers (`OrderController`) | Value objects (`Money`, `Address`) |
| Config holders (`MailProperties`) | Entities (JPA manages lifecycle) |
| Clients (`RestTemplate`, `WebClient`) | Objects created per-request |

**Rule:** If it has business logic or dependencies → bean. If it's just data → not a bean.

---

## 9. Bean Scopes

| Scope | Instances | Lifetime | Use Case |
|-------|:---------:|----------|----------|
| `singleton` (default) | 1 per container | App lifetime | Services, repos, configs |
| `prototype` | New every time | Until GC | Stateful objects, builders |
| `request` | 1 per HTTP request | Request lifetime | Request-scoped data |
| `session` | 1 per HTTP session | Session lifetime | User session data |
| `application` | 1 per `ServletContext` | Web app lifetime | Shared web-app-wide data (like a singleton, but tied to the servlet context) |
| `websocket` | 1 per WebSocket session | WebSocket session lifetime | Per-connection state |

`request`, `session`, `application`, and `websocket` work only in a web-aware `ApplicationContext`. In a plain (non-web) context, they throw an error.

**Prototype and destroy callbacks:** Spring creates a prototype bean, hands it over, and forgets it. It does **not** call `@PreDestroy` on prototype beans. The caller must clean them up.

```java
@Component
@Scope("singleton")    // default — one instance shared everywhere
public class OrderService { ... }

@Component
@Scope("prototype")    // new instance every time you ask for it
public class ShoppingCart { ... }
```

```java
// Singleton behavior:
OrderService a = context.getBean(OrderService.class);
OrderService b = context.getBean(OrderService.class);
System.out.println(a == b);   // true — same object

// Prototype behavior:
ShoppingCart x = context.getBean(ShoppingCart.class);
ShoppingCart y = context.getBean(ShoppingCart.class);
System.out.println(x == y);   // false — different objects
```

### Shortcut Annotations for Web Scopes

```java
@Component
@RequestScope          // = @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { ... }

@Component
@SessionScope          // = @Scope(value = "session", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class UserPreferences { ... }

@Component
@ApplicationScope      // = @Scope(value = "application", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class AppCounters { ... }
```

### Gotcha: Injecting a Shorter-Lived Bean into a Singleton

A singleton is created **once**, so its dependencies are injected **once**. If you inject a `prototype` or `request` bean into a singleton, the singleton keeps that one instance forever.

```java
@Component
@Scope("prototype")
public class ReportBuilder { ... }

@Service   // singleton
public class ReportService {
    private final ReportBuilder builder;   // injected ONCE at startup

    public ReportService(ReportBuilder builder) {
        this.builder = builder;            // same builder on every call — prototype is defeated
    }
}
```

For a `request`-scoped bean the problem is worse. No request is active when the singleton is created at startup, so Spring fails with `IllegalStateException: No thread-bound request found` (or a scope-not-active error).

This is the same problem as the **captive dependency** in .NET (a Singleton holding a Scoped or Transient service). .NET throws when scope validation is on, which is the default in the Development environment. Spring does not detect the `prototype` case. It just silently reuses the one instance.

**Fixes:**

| Fix | How it works | Use for |
|-----|--------------|---------|
| Scoped proxy | Inject a proxy. On each method call, the proxy looks up the real bean for the current request or session. | `request`, `session`, `application` (`@RequestScope` and friends already do this) |
| `ObjectProvider<T>` | Inject the provider and call `getObject()` each time you need a fresh instance. | `prototype` |
| `Provider<T>` (`jakarta.inject`) | The same idea, using the standard API. | `prototype` |
| `@Lookup` method | Spring overrides the method to return a fresh bean on each call. | `prototype` |

```java
@Service
public class ReportService {
    private final ObjectProvider<ReportBuilder> builderProvider;

    public ReportService(ObjectProvider<ReportBuilder> builderProvider) {
        this.builderProvider = builderProvider;
    }

    public Report generate() {
        ReportBuilder builder = builderProvider.getObject();   // new instance each call
        return builder.build();
    }
}
```

```java
// Scoped proxy with @Scope directly
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { ... }

@Service   // singleton — safe to inject the request-scoped proxy
public class AuditService {
    public AuditService(RequestContext ctx) { ... }   // ctx is a proxy, resolves per request
}
```

### `@Lazy` — Defer Bean Creation

By default, singleton beans are created eagerly (at startup). `@Lazy` delays creation until the bean is first used:

```java
@Component
@Lazy   // NOT created at startup — created only when first injected or accessed
public class HeavyReportGenerator {
    public HeavyReportGenerator() {
        System.out.println("Loading 500MB of data...");  // expensive!
        // This won't run at startup — only when someone first uses this bean
    }
}
```

```java
@Service
public class ReportService {
    private final HeavyReportGenerator generator;

    // Bean created HERE (first time ReportService is used) — not at app startup
    public ReportService(@Lazy HeavyReportGenerator generator) {
        this.generator = generator;  // actually a proxy — real object created on first method call
    }
}
```

**When to use:**
- Expensive beans that might not be needed on every request
- Breaking circular dependencies (temporary fix — refactor the design instead)
- Reducing startup time in large applications

**Spring Boot:** Most beans are still eager by default. Boot adds `spring.main.lazy-initialization=true` to make ALL beans lazy (useful for faster dev restarts, not for production).

---

## 10. Bean Lifecycle

```
1. Instantiate       → new MyBean()
2. Populate deps     → inject dependencies (constructor/setter/field)
3. @PostConstruct    → initialization callback
4. Bean is READY     → used by application
5. @PreDestroy       → cleanup callback (on shutdown)
6. Destroy           → bean is garbage collected
```

```java
@Component
public class DatabaseConnection {
    private Connection conn;

    @PostConstruct   // called after dependencies are injected
    public void init() {
        System.out.println("Opening database connection...");
        this.conn = DriverManager.getConnection(url, user, pass);
    }

    @PreDestroy   // called before container shuts down
    public void cleanup() {
        System.out.println("Closing database connection...");
        conn.close();
    }
}
```

---

---
# Part 3: Spring Core — Advanced Features (AOP, Events, Profiles)
*Source: spring-basics.md (continued)*

---
## 11. Profiles and Conditional Beans

Activate different beans for different environments:

```java
@Component
@Profile("dev")   // only created when "dev" profile is active
public class InMemoryOrderRepo implements OrderRepository { ... }

@Component
@Profile("prod")  // only created when "prod" profile is active
public class MySqlOrderRepo implements OrderRepository { ... }
```

```bash
# Activate profile
java -jar app.jar --spring.profiles.active=prod
# or: export SPRING_PROFILES_ACTIVE=prod
```

**C# equivalent:** `appsettings.Development.json` / `appsettings.Production.json` + environment-based registration.

---

## 12. Properties and Configuration

### `@Value` — Inject Values from Properties

`@Value` injects values from `application.properties` (or environment variables) into fields:

```properties
# application.properties
app.name=MyOrderSystem
app.max-retries=3
app.admin-email=admin@example.com
server.port=8080
```

```java
@Component
public class AppConfig {

    @Value("${app.name}")               // injects "MyOrderSystem"
    private String appName;

    @Value("${app.max-retries}")        // injects 3 (auto-converts String → int)
    private int maxRetries;

    @Value("${app.admin-email}")        // injects "admin@example.com"
    private String adminEmail;

    @Value("${app.timeout:5000}")       // default value if property not found = 5000
    private int timeout;

    @Value("${JAVA_HOME}")             // reads from environment variable
    private String javaHome;
}
```

**How it works:**
1. Spring reads `application.properties` at startup
2. For each `@Value("${key}")`, it looks up the key
3. Converts the string value to the field type (int, boolean, String, etc.)
4. Injects it into the field

### `@ConfigurationProperties` (Spring Boot — Better for Groups)

For multiple related properties, `@ConfigurationProperties` is cleaner than many `@Value`:

```properties
# application.properties
mail.host=smtp.gmail.com
mail.port=587
mail.username=myapp@gmail.com
mail.password=secret
mail.from=noreply@myapp.com
```

```java
@Component
@ConfigurationProperties(prefix = "mail")   // binds all "mail.*" properties
public class MailProperties {
    private String host;          // mail.host → "smtp.gmail.com"
    private int port;             // mail.port → 587
    private String username;      // mail.username → "myapp@gmail.com"
    private String password;      // mail.password → "secret"
    private String from;          // mail.from → "noreply@myapp.com"

    // getters and setters required
}
```

```java
@Service
public class EmailService {
    private final MailProperties mailProps;

    public EmailService(MailProperties mailProps) {
        this.mailProps = mailProps;   // all mail.* properties available as a typed object
    }

    public void send(String to, String body) {
        System.out.println("Sending via " + mailProps.getHost() + ":" + mailProps.getPort());
    }
}
```

**C# equivalent:** `@Value` = `IConfiguration["key"]`. `@ConfigurationProperties` = `IOptions<T>` pattern with `builder.Services.Configure<MailSettings>(config.GetSection("Mail"))`.

### `@PropertySource` — Load Custom Property Files

```java
@Configuration
@PropertySource("classpath:database.properties")     // load extra property file
@PropertySource("classpath:email.properties")
public class AppConfig { }
```

**Spring Boot simplifies this:** Just put everything in `application.properties` or `application.yml` — Boot loads them automatically. No `@PropertySource` needed.

### Environment Abstraction

Programmatic access to all properties:

```java
@Component
public class MyComponent {
    private final Environment env;

    public MyComponent(Environment env) {
        this.env = env;
    }

    public void doSomething() {
        String dbUrl = env.getProperty("spring.datasource.url");
        int port = env.getProperty("server.port", Integer.class, 8080);  // with type + default
        boolean isProd = env.acceptsProfiles(Profiles.of("prod"));
    }
}
```

---

## 13. AOP (Aspect-Oriented Programming)

### The Problem AOP Solves

Imagine you need logging in every service method:

```java
@Service
public class OrderService {
    public Order placeOrder(Order order) {
        long start = System.currentTimeMillis();                    // ← logging
        System.out.println("Entering placeOrder");                  // ← logging
        try {
            Order result = processOrder(order);
            System.out.println("Exiting placeOrder: " + (System.currentTimeMillis() - start) + "ms");
            return result;
        } catch (Exception e) {
            System.out.println("Error in placeOrder: " + e.getMessage());  // ← logging
            throw e;
        }
    }
}

@Service
public class PaymentService {
    public void processPayment(Payment payment) {
        long start = System.currentTimeMillis();                    // ← same logging!
        System.out.println("Entering processPayment");              // ← copy-paste!
        // ...same pattern in 50 more methods
    }
}
```

**The problem:** Logging/timing/security code is copy-pasted into every method. It's a **cross-cutting concern** — it cuts across multiple classes. Changing the logging format means editing 50 methods.

### AOP Solution — Write It Once, Apply Everywhere

```java
@Aspect          // marks this class as an aspect (cross-cutting logic)
@Component       // also a Spring bean
public class LoggingAspect {

    // "Run this BEFORE any method in any class in com.example.service package"
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        System.out.println("Entering: " + joinPoint.getSignature().getName());
    }

    // "Run this AFTER any method returns successfully"
    @AfterReturning(pointcut = "execution(* com.example.service.*.*(..))", returning = "result")
    public void logAfter(JoinPoint joinPoint, Object result) {
        System.out.println("Exiting: " + joinPoint.getSignature().getName() + " → " + result);
    }

    // "Run this if any method throws an exception"
    @AfterThrowing(pointcut = "execution(* com.example.service.*.*(..))", throwing = "ex")
    public void logError(JoinPoint joinPoint, Exception ex) {
        System.out.println("Error in " + joinPoint.getSignature().getName() + ": " + ex.getMessage());
    }
}
```

Now `OrderService` and `PaymentService` have ZERO logging code — the aspect handles it automatically:

```java
@Service
public class OrderService {
    public Order placeOrder(Order order) {
        return processOrder(order);   // clean business logic — no logging clutter
    }
}
// Logging happens automatically via the aspect!
```

### AOP Terminology

```
┌─────────────────────────────────────────────────────────────────┐
│ @Aspect class (LoggingAspect)                                    │
│                                                                   │
│ Advice = WHAT to do (the logging code)                           │
│   • @Before    — run before the method                           │
│   • @After     — run after (always, success or failure)          │
│   • @AfterReturning — run after successful return                │
│   • @AfterThrowing  — run after exception                        │
│   • @Around    — wraps the method (before + after + control)     │
│                                                                   │
│ Pointcut = WHERE to apply it (which methods)                     │
│   • execution(* com.example.service.*.*(..))                     │
│     ↑return  ↑package          ↑class ↑method ↑any args         │
│                                                                   │
│ JoinPoint = the actual method being executed (runtime info)      │
│   • joinPoint.getSignature() — method name                       │
│   • joinPoint.getArgs() — method arguments                       │
└─────────────────────────────────────────────────────────────────┘
```

### `@Around` — The Most Powerful Advice

Wraps the method completely — you control if/when the actual method runs:

```java
@Aspect
@Component
public class TimingAspect {

    @Around("execution(* com.example.service.*.*(..))")
    public Object timeMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();

        Object result = joinPoint.proceed();   // ← actually call the real method

        long elapsed = System.currentTimeMillis() - start;
        System.out.println(joinPoint.getSignature().getName() + " took " + elapsed + "ms");

        return result;   // return the real method's result to the caller
    }
}
```

### How `@Transactional` Uses AOP (Real Example)

When you write `@Transactional`, Spring creates an AOP proxy that does this:

```java
// What you write:
@Service
public class OrderService {
    @Transactional
    public void placeOrder(Order order) {
        orderRepo.save(order);
        paymentService.charge(order);   // if this fails, order.save() is rolled back
    }
}

// What Spring's AOP proxy actually does (generated at runtime):
public void placeOrder(Order order) {
    Transaction tx = transactionManager.begin();   // @Before: start transaction
    try {
        actualOrderService.placeOrder(order);       // call real method
        tx.commit();                                // @AfterReturning: commit
    } catch (Exception e) {
        tx.rollback();                              // @AfterThrowing: rollback
        throw e;
    }
}
```

You never see this code — AOP generates it. That's why `@Transactional` works without you writing transaction management code.

### Pointcut Expressions (Which Methods to Target)

```java
// All methods in service package
@Before("execution(* com.example.service.*.*(..))")

// Specific method
@Before("execution(* com.example.service.OrderService.placeOrder(..))")

// All methods with @Transactional annotation
@Before("@annotation(org.springframework.transaction.annotation.Transactional)")

// All public methods
@Before("execution(public * *(..))")

// Methods in classes annotated with @Service
@Before("@within(org.springframework.stereotype.Service)")

// Custom annotation
@Before("@annotation(com.example.Loggable)")   // any method with @Loggable
```

### Custom Annotation + AOP (Clean Pattern)

```java
// Define your own annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Timed { }

// Aspect that handles it
@Aspect
@Component
public class TimedAspect {
    @Around("@annotation(com.example.Timed)")
    public Object time(ProceedingJoinPoint jp) throws Throwable {
        long start = System.nanoTime();
        Object result = jp.proceed();
        System.out.println(jp.getSignature().getName() + ": " + (System.nanoTime() - start) / 1_000_000 + "ms");
        return result;
    }
}

// Usage — just annotate any method
@Service
public class OrderService {
    @Timed   // timing happens automatically
    public Order placeOrder(Order order) { ... }
}
```

### Enabling AOP

```java
// Plain Spring — add manually
@Configuration
@EnableAspectJAutoProxy
public class AppConfig { }

// Spring Boot — auto-enabled when spring-boot-starter-aop is on classpath
// Just add the dependency — no @Enable annotation needed
```

```xml
<!-- Maven: Spring Boot auto-enables AOP with this -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

**C# equivalent:** AOP is less common in .NET. Closest: middleware pipeline, action filters in ASP.NET, or libraries like Castle DynamicProxy / Autofac interceptors.

---

## 14. Events — Decoupled Communication

### The Problem

Tight coupling between services:

```java
@Service
public class OrderService {
    private final EmailService emailService;
    private final InventoryService inventoryService;
    private final AnalyticsService analyticsService;

    public void placeOrder(Order order) {
        // Business logic
        orderRepo.save(order);

        // Side effects — OrderService knows about ALL of these
        emailService.sendConfirmation(order);
        inventoryService.decreaseStock(order);
        analyticsService.trackOrder(order);
        // Adding a new side effect = modify OrderService (violates Open/Closed principle)
    }
}
```

### Solution: Publish an Event — Listeners React

```java
// 1. Define an event (just a POJO)
public class OrderPlacedEvent {
    private final Order order;
    private final LocalDateTime timestamp;

    public OrderPlacedEvent(Order order) {
        this.order = order;
        this.timestamp = LocalDateTime.now();
    }

    public Order getOrder() { return order; }
    public LocalDateTime getTimestamp() { return timestamp; }
}

// 2. Publisher — fires the event and doesn't know who listens
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    public OrderService(ApplicationEventPublisher eventPublisher) {
        this.eventPublisher = eventPublisher;
    }

    public void placeOrder(Order order) {
        orderRepo.save(order);
        eventPublisher.publishEvent(new OrderPlacedEvent(order));  // publish — done!
        // Doesn't know or care who handles it
    }
}

// 3. Listeners — react to the event independently
@Component
public class EmailListener {
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("Sending email for order: " + event.getOrder().getId());
    }
}

@Component
public class InventoryListener {
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("Decreasing stock for order: " + event.getOrder().getId());
    }
}

@Component
public class AnalyticsListener {
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("Tracking order: " + event.getOrder().getId());
    }
}
```

**Adding a new side effect?** Just create a new listener class. `OrderService` is never modified.

### Async Events

By default, events are synchronous (listener runs on the same thread). Make them async:

```java
@Component
public class EmailListener {
    @Async                    // runs on a separate thread
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) {
        // slow email sending doesn't block the order flow
        emailService.sendConfirmation(event.getOrder());
    }
}
```

Requires `@EnableAsync` on a config class (Spring Boot auto-configures this with a thread pool).

### Conditional Listeners

```java
@EventListener(condition = "#event.order.total > 1000")
public void onLargeOrder(OrderPlacedEvent event) {
    System.out.println("VIP order! Assigning priority support.");
}
```

**C# equivalent:** `MediatR` library (INotification + INotificationHandler), or .NET's built-in `IHostedService` + channels for async events.

---

## 15. Advanced Bean Concepts

### `@Conditional` — Register Beans Based on Conditions

```java
// Only create this bean if a specific property is set
@Bean
@ConditionalOnProperty(name = "feature.email.enabled", havingValue = "true")
public NotificationService emailService() {
    return new EmailNotification();
}

// Only create if a class is on the classpath
@Bean
@ConditionalOnClass(name = "com.amazonaws.services.s3.AmazonS3")
public FileStorage s3Storage() {
    return new S3FileStorage();
}

// Only create if no other bean of this type exists
@Bean
@ConditionalOnMissingBean(NotificationService.class)
public NotificationService fallbackNotifier() {
    return new LoggingNotification();   // fallback — used if nothing else is registered
}
```

**This is how Spring Boot auto-configuration works!** Hundreds of `@Conditional*` beans that only activate if the right dependencies/properties are present.

### `@Import` — Import Additional Configuration

```java
@Configuration
@Import({DatabaseConfig.class, SecurityConfig.class, CacheConfig.class})
public class AppConfig { }
// Loads beans from all imported config classes
```

### `BeanPostProcessor` — Hook Into Bean Creation

Runs custom logic for EVERY bean after it's created (used by Spring internally for `@Autowired`, AOP proxies, etc.):

```java
@Component
public class LoggingBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (bean instanceof OrderService) {
            System.out.println("OrderService bean created and initialized!");
        }
        return bean;   // can return a proxy/wrapper instead of the original
    }
}
```

**This is how `@Transactional` works:** A `BeanPostProcessor` detects beans with `@Transactional` methods and wraps them in an AOP proxy.

### `FactoryBean` — Custom Complex Bean Creation

When creating a bean requires complex logic (connecting to external systems, reading configs, etc.):

```java
public class HttpClientFactoryBean implements FactoryBean<HttpClient> {

    @Override
    public HttpClient getObject() {
        // complex creation logic
        return HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(10))
            .followRedirects(HttpClient.Redirect.NORMAL)
            .build();
    }

    @Override
    public Class<?> getObjectType() { return HttpClient.class; }

    @Override
    public boolean isSingleton() { return true; }
}
```

**Modern alternative:** Just use `@Bean` with a method — simpler and more common:

```java
@Bean
public HttpClient httpClient() {
    return HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(10))
        .build();
}
```

### Aware Interfaces — Get Container Info

```java
@Component
public class MyBean implements ApplicationContextAware, BeanNameAware {

    private ApplicationContext ctx;
    private String beanName;

    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        this.ctx = ctx;   // now you have direct access to the container
    }

    @Override
    public void setBeanName(String name) {
        this.beanName = name;   // "myBean" — the bean's registered name
    }
}
```

**Rarely needed** — constructor injection covers 99% of cases. Used in framework code, not application code.

### `@DependsOn` — Control Initialization Order

```java
@Component
@DependsOn("databaseMigrator")   // ensure databaseMigrator is created BEFORE this bean
public class UserRepository { ... }

@Component("databaseMigrator")
public class FlywayMigrator {
    @PostConstruct
    public void migrate() {
        // runs DB migrations before any repo is ready
    }
}
```

---

---
# Part 4: Spring Boot — From Spring's Pain Points to Auto-Configuration
*Source: spring-basics.md (continued)*

---
## 16. Problems with Spring (Without Boot)

If you use Spring Framework alone (no Boot), you face these pain points:

### Problem 1: Massive XML/Config Boilerplate

```xml
<!-- web.xml (required for web apps) -->
<web-app>
    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>/WEB-INF/spring-config.xml</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>

<!-- spring-config.xml -->
<beans>
    <context:component-scan base-package="com.example"/>
    <mvc:annotation-driven/>
    <bean id="viewResolver" class="...InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/"/>
        <property name="suffix" value=".jsp"/>
    </bean>
    <bean id="dataSource" class="org.apache.commons.dbcp2.BasicDataSource">
        <property name="driverClassName" value="com.mysql.cj.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/mydb"/>
        <property name="username" value="root"/>
        <property name="password" value="secret"/>
    </bean>
    <!-- ... 50 more bean definitions ... -->
</beans>
```

### Problem 2: Dependency Version Hell

```xml
<!-- Which versions of Spring MVC, Jackson, Hibernate, Tomcat are compatible? -->
<dependency><groupId>org.springframework</groupId><artifactId>spring-webmvc</artifactId><version>6.1.2</version></dependency>
<dependency><groupId>org.springframework</groupId><artifactId>spring-orm</artifactId><version>6.1.2</version></dependency>
<dependency><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId><version>???</version></dependency>
<dependency><groupId>org.hibernate.orm</groupId><artifactId>hibernate-core</artifactId><version>???</version></dependency>
<!-- Incompatible versions → ClassNotFoundException at runtime -->
```

### Problem 3: Manual Server Setup

You must package as a WAR, configure an external Tomcat/Jetty, deploy manually.

### Problem 4: Repetitive Boilerplate for Every Project

Every new project requires the same 200 lines of configuration before you write a single line of business logic.

---

## 17. Enter Spring Boot — Solving Spring's Pain Points

Spring Boot is **Spring with smart defaults**. It's not a different framework — it's Spring with:
- Auto-configuration (no XML/boilerplate)
- Starter dependencies (pre-tested compatible versions)
- Embedded server (no external Tomcat)
- Opinionated defaults (convention over configuration)

| Spring Problem | Spring Boot Solution |
|---------------|---------------------|
| Massive XML config | Auto-configuration (zero XML) |
| Dependency version hell | Starter POMs (pre-tested versions) |
| External server setup | Embedded Tomcat/Jetty (just run `java -jar`) |
| Repetitive boilerplate | Convention over configuration |
| Slow project setup | Spring Initializr (generate project in seconds) |

---

## 18. Spring Boot Auto-Configuration

Spring Boot looks at your classpath and automatically configures beans:

```
You add: mysql-connector-j to pom.xml
Spring Boot: "I see a MySQL driver → I'll auto-configure a DataSource bean"

You add: spring-boot-starter-web to pom.xml
Spring Boot: "I see web starter → I'll configure DispatcherServlet, Jackson, embedded Tomcat"

You add: spring-boot-starter-data-jpa to pom.xml
Spring Boot: "I see JPA → I'll configure EntityManagerFactory, TransactionManager, HikariCP pool"
```

**You write zero configuration.** Just add the dependency, provide `application.properties`, and it works.

```properties
# application.properties — that's ALL the config you need
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
```

### How Auto-Configuration Works (Under the Hood)

```java
// Spring Boot has hundreds of @Configuration classes like this:
@Configuration
@ConditionalOnClass(DataSource.class)           // only if DataSource is on classpath
@ConditionalOnProperty(name = "spring.datasource.url")  // only if URL is configured
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean   // only if YOU haven't defined your own DataSource bean
    public DataSource dataSource() {
        return new HikariDataSource(hikariConfig());
    }
}
```

**Key principle:** Auto-config backs off if you define your own bean. You're always in control.

---

## 19. Spring Boot Starters

Starters are pre-packaged dependency bundles — one dependency gives you everything needed for a feature:

| Starter | Includes | What It Configures |
|---------|----------|-------------------|
| `spring-boot-starter-web` | Tomcat, Spring MVC, Jackson | Web server, REST, JSON |
| `spring-boot-starter-data-jpa` | Hibernate, HikariCP, Spring Data | ORM, connection pool, repositories |
| `spring-boot-starter-security` | Spring Security, filters | Authentication, authorization |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ | Testing framework |
| `spring-boot-starter-validation` | Hibernate Validator | Bean validation (`@NotNull`, `@Size`) |
| `spring-boot-starter-actuator` | Health checks, metrics | Production monitoring |

```xml
<!-- One line gives you: Tomcat + Spring MVC + Jackson + error handling -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<!-- No version needed — managed by spring-boot-starter-parent -->
```

---

## 20. Creating a Spring Boot App — Step by Step

### Step 1: Generate Project

Go to [start.spring.io](https://start.spring.io) or use:

```bash
# With Spring CLI
spring init --dependencies=web,data-jpa,mysql --build=maven my-app
```

### Step 2: The Main Class

```java
@SpringBootApplication   // = @Configuration + @ComponentScan + @EnableAutoConfiguration
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
        // That's it — embedded Tomcat starts, beans created, DI wired, server ready
    }
}
```

### Step 3: Write a REST Controller

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    // Constructor injection — Spring auto-wires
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
    public Order create(@RequestBody Order order) {
        return orderService.save(order);
    }
}
```

### Step 4: Service Layer

```java
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public List<Order> findAll() { return repository.findAll(); }
    public Order findById(Long id) { return repository.findById(id).orElseThrow(); }
    public Order save(Order order) { return repository.save(order); }
}
```

### Step 5: Repository (Spring Data JPA — Zero Implementation!)

```java
// Spring Data generates the implementation automatically — no JDBC, no SQL
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByStatus(String status);           // Spring generates SQL from method name
    List<Order> findByCustomerAndStatus(String customer, String status);
}
```

### Step 6: Entity

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String customer;
    private String status;
    private double total;

    // constructors, getters, setters
}
```

### Step 7: Configuration

```properties
# src/main/resources/application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Step 8: Run the Application

#### Three Ways to Start

```bash
# ═══ Method 1: Maven plugin (development — compiles and runs in one step) ═══
mvn spring-boot:run
# Compiles source → starts embedded Tomcat → app available at http://localhost:8080

# ═══ Method 2: Build JAR then run (production / deployment) ═══
mvn clean package                              # compile + test + package → target/my-app-1.0.jar
java -jar target/my-app-1.0.jar               # run the fat JAR (includes embedded Tomcat)

# ═══ Method 3: Gradle equivalent ═══
./gradlew bootRun                              # development
./gradlew bootJar                              # build
java -jar build/libs/my-app-1.0.jar            # run
```

#### With Profiles and Custom Options

```bash
# Activate a profile
java -jar target/my-app-1.0.jar --spring.profiles.active=prod

# Change port
java -jar target/my-app-1.0.jar --server.port=9090

# Multiple options
java -jar target/my-app-1.0.jar --spring.profiles.active=prod --server.port=9090 --logging.level.root=WARN

# Pass JVM options (memory, GC)
java -Xmx512m -Xms256m -jar target/my-app-1.0.jar

# Environment variable (alternative to CLI args)
export SPRING_PROFILES_ACTIVE=prod
export SERVER_PORT=9090
java -jar target/my-app-1.0.jar
```

#### What Happens Behind the Scenes When You Run

```
java -jar my-app-1.0.jar
         │
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. JVM starts → finds main() in MANIFEST.MF (Main-Class: com.example.MyApp)
│                                                                          │
│ 2. main() calls SpringApplication.run(MyApplication.class, args)         │
│         │                                                                │
│         ▼                                                                │
│ 3. Creates SpringApplication instance                                    │
│    • Detects web application type (SERVLET, REACTIVE, or NONE)           │
│    • Loads ApplicationContextInitializers                                 │
│    • Loads ApplicationListeners                                          │
│         │                                                                │
│         ▼                                                                │
│ 4. Creates ApplicationContext (the IoC container)                        │
│    • For web apps: AnnotationConfigServletWebServerApplicationContext     │
│         │                                                                │
│         ▼                                                                │
│ 5. Loads application.properties / application-{profile}.properties       │
│    • Resolves ${...} placeholders                                        │
│    • Binds properties to @ConfigurationProperties beans                  │
│         │                                                                │
│         ▼                                                                │
│ 6. @ComponentScan — discovers all @Component, @Service, @Repository...   │
│    • Scans from the main class package downward                          │
│         │                                                                │
│         ▼                                                                │
│ 7. @EnableAutoConfiguration — evaluates auto-config classes              │
│    • Loads META-INF/spring/...AutoConfiguration.imports                   │
│    • Checks @ConditionalOnClass, @ConditionalOnProperty, etc.            │
│    • Creates auto-configured beans (DataSource, JdbcTemplate, etc.)      │
│         │                                                                │
│         ▼                                                                │
│ 8. Creates ALL singleton beans (dependency injection happens here)       │
│    • Resolves constructor dependencies                                   │
│    • Calls @PostConstruct methods                                        │
│         │                                                                │
│         ▼                                                                │
│ 9. Starts embedded web server (Tomcat by default)                        │
│    • Binds to port (default 8080)                                        │
│    • Registers DispatcherServlet                                         │
│    • Registers Filters                                                   │
│         │                                                                │
│         ▼                                                                │
│ 10. Runs ApplicationRunner / CommandLineRunner beans (in @Order)          │
│         │                                                                │
│         ▼                                                                │
│ 11. Publishes ApplicationReadyEvent                                      │
│     App is READY — accepting HTTP requests                               │
└─────────────────────────────────────────────────────────────────────────┘

Console output:
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.2.1)

2024-01-15 10:30:00 - Starting MyApplication
2024-01-15 10:30:01 - Tomcat initialized with port 8080
2024-01-15 10:30:02 - Started MyApplication in 2.3 seconds
```

#### What's Inside the Fat JAR?

When you run `mvn package`, Spring Boot creates an **executable fat JAR** containing everything:

```
my-app-1.0.jar (50-100MB typically):
├── META-INF/
│   └── MANIFEST.MF                  ← Main-Class + Start-Class
├── BOOT-INF/
│   ├── classes/                     ← YOUR compiled code
│   │   ├── com/example/MyApp.class
│   │   ├── com/example/controller/...
│   │   └── application.properties
│   └── lib/                         ← ALL dependencies (Tomcat, Spring, Jackson, MySQL driver...)
│       ├── spring-boot-3.2.1.jar
│       ├── spring-web-6.1.2.jar
│       ├── tomcat-embed-core-10.1.jar
│       ├── jackson-databind-2.16.jar
│       ├── mysql-connector-j-8.2.0.jar
│       └── ... (100+ JARs)
└── org/springframework/boot/loader/ ← Spring Boot's custom classloader
```

**Key point:** The JAR includes an embedded Tomcat (or Jetty/Undertow). No external server installation needed — just `java -jar` and it runs. This is why Spring Boot apps deploy like standalone executables.

#### Stopping the Application

```bash
# Graceful shutdown (Ctrl+C sends SIGTERM)
# Spring calls @PreDestroy, closes connections, finishes in-flight requests
Ctrl+C

# Or programmatically
SpringApplication.exit(applicationContext, () -> 0);

# Actuator shutdown endpoint (if enabled)
curl -X POST http://localhost:8080/actuator/shutdown
```

```properties
# application.properties — enable graceful shutdown
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

**C# equivalent:**
- `mvn spring-boot:run` = `dotnet run`
- `java -jar app.jar` = `dotnet MyApp.dll` or `./MyApp.exe` (self-contained)
- Fat JAR with embedded Tomcat = .NET self-contained publish with Kestrel

**That's a complete REST API with database — in ~50 lines of code.** No XML, no external Tomcat, no manual wiring.

---

---

## 21. What Does `@SpringBootApplication` Do?

### The Annotation Source Code

```java
// Simplified from Spring Boot source:
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootConfiguration       // ← wraps @Configuration
@EnableAutoConfiguration       // ← auto-configure from classpath
@ComponentScan                 // ← scan for @Component classes
public @interface SpringBootApplication {
}

// And @SpringBootConfiguration is just:
@Configuration
public @interface SpringBootConfiguration { }
```

So `@SpringBootApplication` = `@Configuration` + `@ComponentScan` + `@EnableAutoConfiguration`.

```java
// These two are IDENTICAL:
@SpringBootApplication
public class MyApplication { ... }

// Same as writing:
@Configuration
@ComponentScan
@EnableAutoConfiguration
public class MyApplication { ... }
```

---

### 1. `@Configuration` — "This Class Defines Beans"

Marks the class as a source of bean definitions (a factory for the container).

**In plain Spring (manual):**
```java
@Configuration   // you created these config classes yourself
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource(config);
    }

    @Bean
    public OrderService orderService() {
        return new OrderService(orderRepository());
    }

    @Bean
    public OrderRepository orderRepository() {
        return new JdbcOrderRepo(dataSource());
    }
}
```

**In Spring Boot:** Your main class IS a `@Configuration` class. You can define `@Bean` methods right in it:

```java
@SpringBootApplication   // already includes @Configuration
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }

    @Bean   // works because this class is @Configuration
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

---

### 2. `@ComponentScan` — "Find @Component Classes Automatically"

Tells Spring to scan packages for `@Component`, `@Service`, `@Repository`, `@Controller` and register them.

**In plain Spring (manual):**
```java
@Configuration
@ComponentScan(basePackages = "com.example")   // specify packages manually
public class AppConfig { }

// Forgot @ComponentScan or wrong package? → your @Service classes are invisible
```

**In Spring Boot:** `@SpringBootApplication` includes `@ComponentScan` with NO explicit package — defaults to **the main class's package + all sub-packages**:

```
com.example/
├── MyApplication.java        ← @SpringBootApplication here
├── controller/
│   └── OrderController.java  ← ✓ found (sub-package)
├── service/
│   └── OrderService.java     ← ✓ found (sub-package)
└── repository/
    └── OrderRepo.java         ← ✓ found (sub-package)

com.other/
└── SomeClass.java             ← ✗ NOT found (different root package)
```

**Rule:** Put your main class in the root package. Everything below it is auto-scanned.

---

### 3. `@EnableAutoConfiguration` — Understanding It Step by Step

Let's build up to this gradually. We'll start with a barebones Spring project, hit the pain, and see how auto-configuration solves it.

#### Step 1: Barebones Spring — Just DI (No Database)

You start with just `spring-context` for dependency injection:

```xml
<!-- pom.xml — only Spring Core for DI -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.1.2</version>
</dependency>
```

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig { }

@Service
public class OrderService {
    public void placeOrder() {
        System.out.println("Order placed!");
    }
}

// Works fine — Spring creates OrderService, injects dependencies. Simple.
public class Main {
    public static void main(String[] args) {
        var ctx = new AnnotationConfigApplicationContext(AppConfig.class);
        ctx.getBean(OrderService.class).placeOrder();
    }
}
```

This is clean. No problems yet.

#### Step 2: Add JDBC — Now You Need a DataSource

You want to save orders to a database. You add JDBC:

```xml
<!-- pom.xml — add JDBC + MySQL driver + connection pool -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-jdbc</artifactId>
    <version>6.1.2</version>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.2.0</version>
</dependency>
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>5.1.0</version>
</dependency>
```

Now your `OrderRepository` needs a `DataSource`:

```java
@Repository
public class OrderRepository {
    private final JdbcTemplate jdbcTemplate;

    public OrderRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void save(Order order) {
        jdbcTemplate.update("INSERT INTO orders (customer, total) VALUES (?, ?)",
            order.getCustomer(), order.getTotal());
    }
}
```

**Problem:** Spring doesn't know how to create a `DataSource` or `JdbcTemplate`. You have to configure them manually.

#### Step 3: Manual Configuration — The Boilerplate Pain

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {

    // You MUST create the DataSource bean yourself
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        ds.setUsername("root");
        ds.setPassword("secret");
        ds.setMaximumPoolSize(10);
        ds.setMinimumIdle(2);
        ds.setConnectionTimeout(30000);
        return ds;
    }

    // You MUST create JdbcTemplate and wire it to the DataSource
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }

    // If you want transactions, you MUST configure a TransactionManager too
    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

**It works!** But here are the problems:

#### Step 4: The Problems with Manual Configuration

1. **Every project repeats this.** Every app that uses a database writes the same 20 lines of DataSource + JdbcTemplate + TransactionManager config.

2. **You must know what beans are needed.** Spring-JDBC requires `DataSource`, `JdbcTemplate`, and `TransactionManager` — you have to know this and wire them correctly.

3. **Add JPA? Even more boilerplate:**
```java
@Bean public LocalContainerEntityManagerFactoryBean entityManagerFactory() { /* 20 lines */ }
@Bean public JpaTransactionManager transactionManager() { /* 5 lines */ }
@Bean public JpaVendorAdapter vendorAdapter() { /* 5 lines */ }
```

4. **Add Spring MVC? More boilerplate:**
```java
@Bean public DispatcherServlet dispatcherServlet() { ... }
@Bean public ObjectMapper objectMapper() { ... }
@Bean public HttpMessageConverter jsonConverter() { ... }
```

5. **Every feature you add = more manual config.** The configuration grows faster than your business logic.

#### Step 5: The Insight — This Config Is Always the Same

Look at the DataSource config again:

```java
@Bean
public DataSource dataSource() {
    HikariDataSource ds = new HikariDataSource();
    ds.setJdbcUrl("...");        // only this changes per project
    ds.setUsername("...");       // only this changes
    ds.setPassword("...");      // only this changes
    ds.setMaximumPoolSize(10);  // usually the same default
    return ds;
}
```

**99% of this is identical across all projects.** Only the URL, username, and password change. Everything else is the same boilerplate.

*What if someone pre-wrote this configuration and it activated automatically when you add the MySQL driver to your classpath?*

#### Step 6: `@AutoConfiguration` — A Pre-Written Config That Activates Conditionally

This is what Spring Boot's auto-configuration classes are — pre-written `@Configuration` classes that only activate when conditions are met:

```java
// This class is SHIPPED INSIDE spring-boot-autoconfigure.jar
// You don't write it — Spring Boot provides it

@AutoConfiguration                                     // marks it as an auto-configuration class
@ConditionalOnClass(DataSource.class)                  // ONLY activates if DataSource is on classpath
@ConditionalOnProperty(prefix = "spring.datasource",   // ONLY if you've set spring.datasource.url
                       name = "url")
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean   // ONLY creates this if YOU haven't defined your own DataSource
    public DataSource dataSource(
        @Value("${spring.datasource.url}") String url,
        @Value("${spring.datasource.username}") String user,
        @Value("${spring.datasource.password}") String pass
    ) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(url);
        ds.setUsername(user);
        ds.setPassword(pass);
        ds.setMaximumPoolSize(10);   // sensible default
        return ds;
    }
}

@AutoConfiguration
@ConditionalOnClass(JdbcTemplate.class)
@ConditionalOnBean(DataSource.class)   // only if a DataSource bean exists
public class JdbcTemplateAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

**The key `@Conditional*` annotations:**

| Annotation | Meaning |
|-----------|---------|
| `@ConditionalOnClass(X.class)` | Only if class X is on the classpath (you added the JAR) |
| `@ConditionalOnMissingBean` | Only if you haven't defined this bean yourself |
| `@ConditionalOnProperty(name)` | Only if a specific property is configured |
| `@ConditionalOnBean(X.class)` | Only if another bean of type X exists |

**So auto-configuration = pre-written factory code that activates when conditions are right, and disappears when you take control.**

#### Step 7: `@EnableAutoConfiguration` — "Activate All Those Pre-Written Configs"

`@EnableAutoConfiguration` tells Spring: **"Load and evaluate ALL `@AutoConfiguration` classes from the classpath."**

Spring Boot ships with ~150 auto-configuration classes (in `spring-boot-autoconfigure.jar`). When your app starts:

```
┌────────────────────────────────────────────────────────────────────────┐
│ @EnableAutoConfiguration triggers:                                      │
│                                                                         │
│ 1. Load META-INF/spring/...AutoConfiguration.imports file              │
│    (lists all auto-config classes)                                      │
│                                                                         │
│ 2. For each auto-config class, evaluate @Conditional annotations:      │
│                                                                         │
│    DataSourceAutoConfiguration                                          │
│      @ConditionalOnClass(DataSource.class) → ✓ (mysql driver on cp)    │
│      @ConditionalOnProperty(spring.datasource.url) → ✓ (you set it)   │
│      → ACTIVATE: create DataSource bean                                 │
│                                                                         │
│    JdbcTemplateAutoConfiguration                                        │
│      @ConditionalOnClass(JdbcTemplate.class) → ✓ (spring-jdbc on cp)  │
│      @ConditionalOnBean(DataSource.class) → ✓ (just created above)    │
│      → ACTIVATE: create JdbcTemplate bean                               │
│                                                                         │
│    MongoAutoConfiguration                                               │
│      @ConditionalOnClass(MongoClient.class) → ✗ (no MongoDB driver)   │
│      → SKIP (not activated)                                             │
│                                                                         │
│    RabbitAutoConfiguration                                              │
│      @ConditionalOnClass(RabbitTemplate.class) → ✗ (no RabbitMQ jar)  │
│      → SKIP                                                             │
└────────────────────────────────────────────────────────────────────────┘
```

#### Step 8: The End Result — Your Code Is Minimal

```java
// application.properties (just the stuff that's unique to YOUR project)
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
```

```java
@SpringBootApplication   // includes @EnableAutoConfiguration
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

@Repository
public class OrderRepository {
    private final JdbcTemplate jdbcTemplate;   // auto-configured and injected!

    public OrderRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void save(Order order) {
        jdbcTemplate.update("INSERT INTO orders ...", order.getCustomer());
    }
}
```

No `DataSource` bean, no `JdbcTemplate` bean, no `TransactionManager` bean — all auto-configured because:
1. `mysql-connector-j` is on classpath → `@ConditionalOnClass(DataSource.class)` passes
2. `spring.datasource.url` is set → `@ConditionalOnProperty` passes
3. You didn't define your own `DataSource` → `@ConditionalOnMissingBean` passes

#### Taking Back Control (Override Auto-Config)

If you need custom config, just define your own bean — auto-config backs off:

```java
@Configuration
public class MyDataSourceConfig {
    @Bean   // YOUR bean — auto-configured DataSource disappears
    public DataSource dataSource() {
        // custom connection pool settings, multiple datasources, etc.
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://custom-host:3306/mydb");
        ds.setMaximumPoolSize(50);   // higher than default
        return ds;
    }
}
// DataSourceAutoConfiguration sees @ConditionalOnMissingBean → YOUR DataSource exists → it backs off
```

#### Summary: The Progression

```
Manual Spring:
  You write @Bean DataSource, @Bean JdbcTemplate, @Bean TransactionManager...
  Copy-paste across every project. Pain.
      ↓
@AutoConfiguration classes (shipped in spring-boot-autoconfigure.jar):
  Pre-written @Configuration classes with @Conditional guards.
  They create common beans IF conditions are met.
      ↓
@EnableAutoConfiguration (in @SpringBootApplication):
  "Load and evaluate all those @AutoConfiguration classes."
  Activates what's relevant, skips what's not.
      ↓
Your code:
  Just add the dependency + set properties.
  Spring Boot does the wiring.
```

---

### Before and After — The Full Picture

```java
// ═══════════ PLAIN SPRING (manual everything) ═══════════

@Configuration
@ComponentScan("com.example")
@EnableTransactionManagement
@EnableWebMvc
public class AppConfig {
    @Bean public DataSource dataSource() { /* 10 lines */ }
    @Bean public EntityManagerFactory emf() { /* 15 lines */ }
    @Bean public TransactionManager txManager() { /* 5 lines */ }
    @Bean public ObjectMapper objectMapper() { /* 5 lines */ }
}
// Plus web.xml for servlet mapping
// Plus external Tomcat deployment
// Plus version-matching 20 dependencies
// = 200+ lines before you write business logic


// ═══════════ SPRING BOOT (one annotation) ═══════════

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

// application.properties (3 lines):
// spring.datasource.url=jdbc:mysql://localhost:3306/mydb
// spring.datasource.username=root
// spring.datasource.password=secret
// Done — DataSource, JPA, transactions, Jackson, Tomcat all auto-configured
```

---

### Summary Table

| Annotation | Purpose | Plain Spring | Spring Boot |
|-----------|---------|:------------:|:-----------:|
| `@Configuration` | "I define beans" | Create manually | Included in `@SpringBootApplication` |
| `@ComponentScan` | "Scan for @Component classes" | Specify packages manually | Auto-scans from main class package down |
| `@EnableAutoConfiguration` | "Configure from classpath" | Doesn't exist — all manual | Auto-configures everything |
| `@SpringBootApplication` | All three combined | — | One annotation to rule them all |

**C# comparison:**
- `@Configuration` = `Program.cs` where you call `builder.Services.Add...()`
- `@ComponentScan` = assembly scanning (done automatically by .NET DI)
- `@EnableAutoConfiguration` = `WebApplication.CreateBuilder()` auto-configuring Kestrel, routing, JSON
- `@SpringBootApplication` = what you get from the .NET minimal API template out of the box

---

## 22. ApplicationRunner and CommandLineRunner

### What Are They?

Both let you run code **immediately after the app starts up** — when all beans are ready and injected. Think of them as "post-startup hooks."

```java
// ApplicationRunner — receives parsed arguments
@Component
public class AppStartup implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) throws Exception {
        // App is fully started — all beans available
    }
}

// CommandLineRunner — receives raw String[] args (simpler)
@Component
public class AppStartup implements CommandLineRunner {
    @Override
    public void run(String... args) throws Exception {
        // App is fully started — all beans available
    }
}
```

### Difference Between Them

| | `CommandLineRunner` | `ApplicationRunner` |
|--|--------------------:|:-------------------:|
| Parameter | `String... args` (raw) | `ApplicationArguments` (parsed) |
| Access to flags | Manual parsing | `args.getOptionValues("name")` |
| Simplicity | Simpler | Richer API |

```java
// java -jar app.jar --env=prod --verbose file1.txt file2.txt

// CommandLineRunner sees:
// args = ["--env=prod", "--verbose", "file1.txt", "file2.txt"]

// ApplicationRunner sees:
// args.getOptionValues("env")  → ["prod"]
// args.containsOption("verbose") → true
// args.getNonOptionArgs() → ["file1.txt", "file2.txt"]
```

### Real Production Use Cases

#### 1. Verify Database Connection on Startup (Fail Fast)

```java
@Component
@Order(1)   // run first
public class DatabaseHealthCheck implements CommandLineRunner {

    private final DataSource dataSource;

    public DatabaseHealthCheck(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public void run(String... args) throws Exception {
        try (Connection conn = dataSource.getConnection()) {
            System.out.println("✓ Database connected: " + conn.getCatalog());
        } catch (SQLException e) {
            System.err.println("✗ DATABASE CONNECTION FAILED: " + e.getMessage());
            System.exit(1);   // kill the app immediately — don't serve traffic with no DB
        }
    }
}
```

**Why:** In production, you want to know immediately if the DB is unreachable — not when the first request hits.

#### 2. Run Database Migrations / Seed Data

```java
@Component
@Order(2)   // run after health check
@Profile("dev")   // only in dev — prod uses Flyway/Liquibase
public class DataSeeder implements CommandLineRunner {

    private final JdbcTemplate jdbcTemplate;

    public DataSeeder(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    @Override
    public void run(String... args) throws Exception {
        long count = jdbcTemplate.queryForObject("SELECT COUNT(*) FROM users", Long.class);
        if (count == 0) {
            jdbcTemplate.update("INSERT INTO users (name, email) VALUES (?, ?)", "Admin", "admin@app.com");
            jdbcTemplate.update("INSERT INTO users (name, email) VALUES (?, ?)", "Test User", "test@app.com");
            System.out.println("✓ Seeded 2 default users");
        }
    }
}
```

#### 3. Warm Up Caches

```java
@Component
@Order(3)
public class CacheWarmer implements CommandLineRunner {

    private final ProductService productService;

    public CacheWarmer(ProductService productService) {
        this.productService = productService;
    }

    @Override
    public void run(String... args) throws Exception {
        System.out.println("Warming product cache...");
        productService.loadTopProducts();    // pre-loads frequently accessed data
        productService.loadCategories();
        System.out.println("✓ Cache warmed: " + productService.getCacheSize() + " entries");
    }
}
```

#### 4. Register Service with Service Discovery (Consul/Eureka)

```java
@Component
public class ServiceRegistration implements ApplicationRunner {

    private final DiscoveryClient discoveryClient;
    private final Environment env;

    public ServiceRegistration(DiscoveryClient discoveryClient, Environment env) {
        this.discoveryClient = discoveryClient;
        this.env = env;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        String port = env.getProperty("server.port", "8080");
        discoveryClient.register("order-service", "localhost:" + port);
        System.out.println("✓ Registered with service discovery on port " + port);
    }
}
```

#### 5. Process Command-Line Arguments (CLI App / Batch Job)

```java
@Component
public class BatchProcessor implements ApplicationRunner {

    private final ReportService reportService;

    public BatchProcessor(ReportService reportService) {
        this.reportService = reportService;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        if (args.containsOption("generate-report")) {
            String type = args.getOptionValues("type").get(0);   // --type=monthly
            String output = args.getOptionValues("output").get(0); // --output=/reports/jan.pdf
            reportService.generate(type, output);
            System.out.println("✓ Report generated: " + output);
        }
    }
}
```

```bash
java -jar app.jar --generate-report --type=monthly --output=/reports/jan.pdf
```

### Multiple Runners with `@Order`

```java
@Component @Order(1) public class DatabaseCheck implements CommandLineRunner { ... }
@Component @Order(2) public class MigrationRunner implements CommandLineRunner { ... }
@Component @Order(3) public class CacheWarmer implements CommandLineRunner { ... }
@Component @Order(4) public class StartupLogger implements CommandLineRunner { ... }
// Executes in order: 1 → 2 → 3 → 4
```

### CommandLineRunner vs @PostConstruct

| | `@PostConstruct` | `CommandLineRunner` / `ApplicationRunner` |
|--|----------------:|:-----------------------------------------:|
| When | After THIS bean is created | After ALL beans are created + app is fully ready |
| Access to other beans | Only if already created | All beans guaranteed ready |
| Access to CLI args | No | Yes |
| Use for | Single-bean initialization | App-level startup tasks |

```java
@Component
public class MyService {
    @PostConstruct
    void init() {
        // this bean's own initialization — other beans might not be ready yet
    }
}

@Component
public class AppStartup implements CommandLineRunner {
    void run(String... args) {
        // entire app is ready — all beans injected, all @PostConstruct done
    }
}
```

**C# equivalent:** `IHostedService.StartAsync()` or `app.Lifetime.ApplicationStarted.Register(() => ...)`.

---

## 23. Environment-Specific Configuration (Multiple Databases)

### Profile-Specific Property Files

Spring Boot supports separate properties files per environment:

```
src/main/resources/
├── application.properties              ← shared (all environments)
├── application-dev.properties          ← dev overrides
├── application-staging.properties      ← staging overrides
└── application-prod.properties         ← prod overrides
```

```properties
# application.properties (shared defaults)
spring.jpa.show-sql=false
server.port=8080
app.name=OrderService

# application-dev.properties (H2 in-memory — no real DB needed for dev)
spring.datasource.url=jdbc:h2:mem:devdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true

# application-staging.properties (MySQL staging server)
spring.datasource.url=jdbc:mysql://staging-db.internal:3306/orders
spring.datasource.username=staging_user
spring.datasource.password=${STAGING_DB_PASS}
spring.jpa.hibernate.ddl-auto=validate

# application-prod.properties (MySQL prod cluster)
spring.datasource.url=jdbc:mysql://prod-db-primary.internal:3306/orders
spring.datasource.username=prod_user
spring.datasource.password=${PROD_DB_PASS}
spring.jpa.hibernate.ddl-auto=validate
spring.datasource.hikari.maximum-pool-size=50
```

### How to Activate a Profile

```bash
# Option 1: Command-line argument
java -jar myapp.jar --spring.profiles.active=prod

# Option 2: Environment variable (common in Docker/Kubernetes)
export SPRING_PROFILES_ACTIVE=prod
java -jar myapp.jar

# Option 3: In application.properties (default for local dev)
spring.profiles.active=dev

# Option 4: In IntelliJ / IDE run config
# VM Options: -Dspring.profiles.active=dev
```

### How It Works — No Code Changes Needed

```
Activate "prod" profile:
  1. Loads application.properties (shared defaults)
  2. Loads application-prod.properties (overrides matching keys)
  3. DataSourceAutoConfiguration reads spring.datasource.url
     → "jdbc:mysql://prod-db-primary.internal:3306/orders"
  4. Creates HikariDataSource pointing to prod DB
  5. JdbcTemplate, EntityManager auto-wired to this DataSource
  6. Your code uses prod database — zero code changes between envs
```

**Your code never changes between environments:**
```java
@Repository
public class OrderRepository {
    private final JdbcTemplate jdbcTemplate;   // same code in dev, staging, prod

    public OrderRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;      // DataSource changes, your code doesn't
    }

    public List<Order> findAll() {
        return jdbcTemplate.query("SELECT * FROM orders", rowMapper);
        // dev: queries H2 in-memory
        // staging: queries MySQL staging
        // prod: queries MySQL prod cluster
    }
}
```

### Sensitive Values — Don't Hardcode Passwords

Use environment variables or secrets managers in staging/prod:

```properties
# application-prod.properties
spring.datasource.password=${PROD_DB_PASS}   # reads from env variable PROD_DB_PASS
```

```bash
# In production (Docker, K8s, AWS)
export PROD_DB_PASS=super_secret_password
java -jar myapp.jar --spring.profiles.active=prod
```

### YAML Alternative (`application.yml`)

Some teams prefer YAML — all environments in one file:

```yaml
# application.yml
spring:
  jpa:
    show-sql: false

---
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:h2:mem:devdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true

---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://prod-db.internal:3306/orders
    username: prod_user
    password: ${PROD_DB_PASS}
  jpa:
    hibernate:
      ddl-auto: validate
```

### Using @Profile to Swap Bean Implementations

Sometimes you need completely different bean implementations per environment (not just properties):

```java
// Dev: use a fake email service (don't send real emails)
@Component
@Profile("dev")
public class FakeEmailService implements EmailService {
    @Override
    public void send(String to, String body) {
        System.out.println("[DEV] Would send email to " + to + ": " + body);
    }
}

// Prod: use real SMTP
@Component
@Profile("prod")
public class SmtpEmailService implements EmailService {
    @Override
    public void send(String to, String body) {
        // actually sends via SMTP
    }
}

// Service layer doesn't know or care which implementation is active
@Service
public class OrderService {
    private final EmailService emailService;   // dev=Fake, prod=Smtp — injected based on profile

    public OrderService(EmailService emailService) {
        this.emailService = emailService;
    }
}
```

### Summary

| Question | Answer |
|----------|--------|
| Different DB per env? | Different `application-{profile}.properties` files |
| How to switch? | `--spring.profiles.active=prod` or `SPRING_PROFILES_ACTIVE=prod` |
| Does code change? | No — same code, different properties loaded at runtime |
| Passwords? | Use `${ENV_VAR}` — never hardcode in properties files |
| Different bean per env? | Use `@Profile("dev")` / `@Profile("prod")` on the class |
| Auto-config knows which DB? | Reads `spring.datasource.url` → creates matching DataSource |

**C# equivalent:** Profile-specific files = `appsettings.Development.json` / `appsettings.Production.json`. `ASPNETCORE_ENVIRONMENT` variable = `SPRING_PROFILES_ACTIVE`.

---

## 24. Spring Boot vs Spring — Summary

| Aspect | Spring Framework (Plain) | Spring Boot |
|--------|-------------------------|-------------|
| Configuration | Manual (XML or Java config) | Auto-configuration |
| Dependencies | You pick and version-match | Starters (pre-tested bundles) |
| Server | External (Tomcat WAR deploy) | Embedded (just `java -jar`) |
| Startup code | 100+ lines of boilerplate | `SpringApplication.run()` |
| Build artifact | WAR file | Executable JAR |
| Properties | Scattered configs | `application.properties` (one file) |
| Production-ready | You build health checks, metrics | Actuator (built-in) |
| New project setup | Hours | Minutes (Spring Initializr) |
| Learning curve | Steeper | Easier (conventions) |

### The Relationship

```
Spring Boot IS Spring.
It doesn't replace Spring — it configures it for you.
All Spring concepts (DI, beans, AOP, MVC) still apply.
Boot just removes the boilerplate.
```

### C# Comparison

| Spring Boot | .NET |
|-------------|------|
| `@SpringBootApplication` | `WebApplication.CreateBuilder(args)` |
| `@RestController` | `[ApiController]` |
| `@Autowired` (constructor) | Constructor injection (built-in DI) |
| `application.properties` | `appsettings.json` |
| Spring Data JPA | Entity Framework Core |
| `@Service`, `@Repository` | `builder.Services.AddScoped<T>()` |
| Embedded Tomcat | Built-in Kestrel |
| Starters | NuGet metapackages |
| Auto-configuration | `WebApplication.CreateBuilder()` defaults |
| Actuator | Health checks middleware |
| Profiles (`@Profile("dev")`) | `appsettings.Development.json` |

---


---
# Part 5: Spring MVC — REST API Development
*Sources: spring-boot-mvc.md, spring-boot-mvc-2.md*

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
│    • postHandle()      → after the handler, before view          │
│                          rendering (for @ResponseBody the body   │
│                          is already written, so it can't change  │
│                          it)                                     │
│    • afterCompletion() → after the request is complete; runs     │
│                          even if an exception was thrown         │
│                                                                   │
│    Interceptors are the Spring-level equivalent of Servlet       │
│    Filters, but they run inside DispatcherServlet.               │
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

#### `@Controller`

Returns views (HTML pages). Used with template engines like Thymeleaf or JSP.

```java
@Controller
public class StudentController {

    @GetMapping("/students")
    public String getStudents(Model model) {
        model.addAttribute("students", studentService.findAll());
        return "students"; // looks for students.html template
    }
}
```

If you want to return JSON from a `@Controller`, you need `@ResponseBody` on each method:

```java
@Controller
public class StudentController {

    @GetMapping("/api/students")
    @ResponseBody
    public List<Student> getStudents() {
        return studentService.findAll(); // returns JSON
    }
}
```

#### `@RestController`

`@RestController` = `@Controller` + `@ResponseBody` on every method. Returns data (JSON/XML) directly. Built for REST APIs.

```java
@RestController
public class StudentController {

    @GetMapping("/api/students")
    public List<Student> getStudents() {
        return studentService.findAll(); // returns JSON automatically
    }
}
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

## 7. Spring MVC Internals — DispatcherServlet, HandlerMapping, and Building from Scratch

> This guide explains how Spring MVC works internally, then builds a complete MVC app from scratch using raw dependencies (no Spring Boot starters) — so you understand what Boot auto-configures for you.

### 7.1. What is Spring MVC?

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

### 7.2. DispatcherServlet — The Front Controller

#### Why "Front Controller"?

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

#### DispatcherServlet IS a Servlet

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

#### How Tomcat Uses DispatcherServlet

```java
// What Tomcat does (internally):
// 1. On startup → creates DispatcherServlet, calls init()
// 2. On every request → calls dispatcherServlet.service(req, resp)

// What DispatcherServlet.init() does:
// - Creates the Spring ApplicationContext (IoC container) and refreshes it
//   (in Spring Boot, SpringApplication.run() has already created it)
// - Then initStrategies() looks up the HandlerMapping, HandlerAdapter,
//   ViewResolver, and similar beans from that context

// What happens when the context refreshes (not in init() itself):
// - Component scan finds the @Controller classes
// - RequestMappingHandlerMapping builds the URL → method table
// - RequestMappingHandlerAdapter sets up its ArgumentResolvers
//   (@PathVariable, @RequestBody), ReturnValueHandlers and MessageConverters

// What DispatcherServlet.service() does on each request:
// - Receives HttpServletRequest from Tomcat
// - Looks up the handler (controller method) via HandlerMapping
// - Runs interceptors' preHandle()
// - Calls the handler via HandlerAdapter. For @ResponseBody / @RestController,
//   the HandlerAdapter also writes the body to HttpServletResponse
//   (through a MessageConverter)
// - For view names, DispatcherServlet renders the view via a ViewResolver
// - Runs interceptors' postHandle() / afterCompletion()
```

> **Filters are not part of DispatcherServlet.** Servlet Filters run in Tomcat's filter chain **before** the request reaches `DispatcherServlet`. Interceptors (`HandlerInterceptor`) are the Spring-level equivalent and run inside it.

---

### 7.3. HandlerMapping — Finding the Right Controller Method

#### What It Does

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

#### How Controller Methods Are Selected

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

#### Types of HandlerMapping

| Implementation | How It Finds Handlers |
|---------------|----------------------|
| `RequestMappingHandlerMapping` | Scans `@RequestMapping` / `@GetMapping` annotations (99% of cases) |
| `SimpleUrlHandlerMapping` | Explicit URL → bean mapping (legacy) |
| `BeanNameUrlHandlerMapping` | Bean name IS the URL (very legacy) |

---

### 7.4. HandlerAdapter — Executing the Controller Method

#### What It Does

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

#### Internal Flow of HandlerAdapter

```java
// Simplified — the idea behind RequestMappingHandlerAdapter.
// The real code has NO if/else chain. It holds two lists of strategy objects:
//   - HandlerMethodArgumentResolver    (one per kind of parameter)
//   - HandlerMethodReturnValueHandler  (one per kind of return value)
// and asks each one "do you support this?" until one says yes.
public ModelAndView handle(HttpServletRequest request, HttpServletResponse response,
                           HandlerMethod handlerMethod) throws Exception {

    // 1. Resolve each parameter: the first resolver that supports it wins
    Object[] args = new Object[handlerMethod.getParameterCount()];
    for (int i = 0; i < args.length; i++) {
        MethodParameter param = handlerMethod.getMethodParameters()[i];
        HandlerMethodArgumentResolver resolver = findResolver(argumentResolvers, param); // supportsParameter()
        args[i] = resolver.resolveArgument(param, request);
    }

    // 2. Invoke the controller method (via reflection)
    Object returnValue = handlerMethod.invoke(args);   // calls your code

    // 3. Handle the return value: the first handler that supports it wins
    //    @ResponseBody / @RestController → RequestResponseBodyMethodProcessor
    //                                       (picks an HttpMessageConverter, writes the body)
    //    ResponseEntity<T>               → HttpEntityMethodProcessor
    //    String / ModelAndView           → view-name / ModelAndView handlers
    HandlerMethodReturnValueHandler handler = findHandler(returnValueHandlers, returnValue); // supportsReturnType()
    handler.handleReturnValue(returnValue, response);   // the body is written here

    return null;   // null ModelAndView = response already handled
}
```

> This is a simplification. The pattern to remember is "ask a list of strategies until one supports it", not an `if/else` chain. That is why you can add your own resolver or handler (for example `@CurrentUser`) without touching Spring's code.

---

### 7.5. Argument Resolution — How Parameters Are Resolved

#### @PathVariable — Extracted from URL Pattern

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

#### @RequestParam — From Query String

```java
// URL: GET /api/orders?status=active&page=2
public List<Order> search(@RequestParam String status,
                          @RequestParam(defaultValue = "1") int page) { }
// resolver calls: request.getParameter("status") → "active"
// resolver calls: request.getParameter("page") → "2" → converts to int 2
```

#### @RequestBody — JSON Body → Java Object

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

#### How the Resolver Knows Which Strategy to Use

```
For each method parameter:
  Has @PathVariable? → PathVariableMethodArgumentResolver
  Has @RequestParam? → RequestParamMethodArgumentResolver
  Has @RequestBody?  → RequestResponseBodyMethodProcessor (uses Jackson)
  Has @RequestHeader? → RequestHeaderMethodArgumentResolver
  Has @CookieValue?  → ServletCookieValueMethodArgumentResolver
  Is HttpServletRequest? → pass the raw request object directly
  Is Pageable?        → PageableHandlerMethodArgumentResolver (from Spring Data, not core MVC;
                         registered when spring-data-commons is on the classpath —
                         Spring Boot does this via SpringDataWebAutoConfiguration)
  None of the above?  → try ModelAttributeMethodProcessor (form data)
```

---

### 7.6. Message Converters — How JSON Becomes Java and Vice Versa

#### Request: JSON → Java (Deserialization)

```
Client sends:
POST /api/orders
Content-Type: application/json
Body: {"customer":"Alice","total":99.99}

HandlerAdapter (RequestMappingHandlerAdapter):
1. The RequestResponseBodyMethodProcessor handles the @RequestBody parameter
2. Reads Content-Type header → "application/json"
3. Finds converter that supports application/json → MappingJackson2HttpMessageConverter
4. Jackson reads InputStream → creates Order object
5. Passes object to controller method
```

#### Response: Java → JSON (Serialization)

```
Controller returns: new Order(1, "Alice", 99.99)

HandlerAdapter (RequestMappingHandlerAdapter), not DispatcherServlet:
1. The return-value handler for @ResponseBody / @RestController
   (RequestResponseBodyMethodProcessor) takes over. For ResponseEntity, it is HttpEntityMethodProcessor.
2. Reads Accept header from client → "application/json"
3. Finds converter → MappingJackson2HttpMessageConverter
4. Jackson converts Order → {"id":1,"customer":"Alice","total":99.99}
5. Sets Content-Type: application/json
6. Writes JSON to HttpServletResponse OutputStream
```

DispatcherServlet itself only coordinates. It does not write the JSON.

#### Registered Converters (Priority Order)

Spring tries the converters **in list order** and uses the first one that supports the type and media type. The default order is below. JSON is not first.

| Order | Converter | Handles | Registered when |
|:-----:|-----------|---------|-----------------|
| 1 | `ByteArrayHttpMessageConverter` | `byte[]`, `application/octet-stream` and `*/*` | Always |
| 2 | `StringHttpMessageConverter` | `String`, `text/plain` and `*/*` | Always |
| 3 | `ResourceHttpMessageConverter` / `ResourceRegionHttpMessageConverter` | `Resource` (file downloads) | Always |
| 4 | `AllEncompassingFormHttpMessageConverter` (extends `FormHttpMessageConverter`) | `application/x-www-form-urlencoded`, `multipart/form-data` | Always |
| 5+ | `MappingJackson2XmlHttpMessageConverter` | `application/xml` | Only if `jackson-dataformat-xml` is on the classpath |
| 5+ | `MappingJackson2HttpMessageConverter` | `application/json` | Only if `jackson-databind` is on the classpath (`spring-boot-starter-web` brings it) |

- In plain Spring MVC, the XML converter is registered before the JSON converter, if both are present. Spring Boot's `HttpMessageConverters` moves the XML converters to the end, so JSON wins when the client sends `Accept: */*`.
- `ByteArray` and `String` come first, but they only match their own Java types (`byte[]` and `String`). An `Order` object skips both, so Jackson ends up handling it.
- XML support needs `jackson-dataformat-xml`. Without that jar, there is no XML converter, so `Accept: application/xml` gets a 406 or falls back to JSON.

---

### 7.7. Complete Request-Response Flow

```
Client: POST /api/orders  Content-Type: application/json  Body: {"customer":"Alice","total":99.99}
    │
    ▼
┌─── TOMCAT ──────────────────────────────────────────────────────────────────┐
│ 1. Accept TCP connection                                                     │
│ 2. Parse HTTP → HttpServletRequest                                           │
│ 3. Run Servlet Filters (security, CORS, logging) — BEFORE the servlet        │
│ 4. Find servlet mapped to "/" → DispatcherServlet                            │
│    Call: dispatcherServlet.service(request, response)                        │
└──────┬──────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─── DISPATCHER SERVLET ──────────────────────────────────────────────────────┐
│                                                                               │
│ 5. HandlerMapping.getHandler(request)                                         │
│    → matches: POST /api/orders → OrderController.create(Order)                │
│       │                                                                       │
│       ▼                                                                       │
│ 6. Run Interceptors: preHandle()                                              │
│       │                                                                       │
│       ▼                                                                       │
│ 7. HandlerAdapter.handle(...)                                                 │
│    a. Argument resolvers: @RequestBody Order → read body → Jackson            │
│       deserializes → Order{customer="Alice", total=99.99}                     │
│    b. Invoke: orderController.create(order)  → YOUR CODE RUNS HERE            │
│       → returns: Order{id=1, customer="Alice", total=99.99, status="PENDING"} │
│    c. Return-value handler (RequestResponseBodyMethodProcessor):              │
│       → Jackson serializes the Order to JSON                                  │
│       → Sets Content-Type: application/json                                   │
│       → Status is 200 by default. It is 201 only if create() has              │
│         @ResponseStatus(CREATED) or returns ResponseEntity with CREATED.      │
│       → WRITES the body to HttpServletResponse (the HandlerAdapter does this) │
│       │                                                                       │
│       ▼                                                                       │
│ 8. Run Interceptors: postHandle()                                             │
│    (after the handler, before view rendering. For @ResponseBody the body is   │
│     already written, so postHandle cannot change it)                          │
│       │                                                                       │
│       ▼                                                                       │
│ 9. View rendering (skipped for @ResponseBody — no view)                       │
│       │                                                                       │
│       ▼                                                                       │
│ 10. Run Interceptors: afterCompletion()                                       │
│     (always runs for interceptors whose preHandle returned true,              │
│      even if an exception was thrown)                                         │
└──────┬──────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─── TOMCAT ──────────────────────────────────────────────────────────────────┐
│ 11. Filters see the response on the way out                                  │
│ 12. Flush response bytes → TCP → client                                      │
└─────────────────────────────────────────────────────────────────────────────┘
       │
       ▼
Client receives: HTTP/1.1 201 Created  {"id":1,"customer":"Alice","total":99.99}
                 (only because create() is annotated @ResponseStatus(CREATED) or
                  returns ResponseEntity. A plain `return order;` gives 200 OK.)
```

---
### 7.8. Building a Spring MVC App from Scratch (No Starters)

This builds what Spring Boot auto-configures — manually. You'll see exactly what Boot does for you.

#### Project Structure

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

#### `pom.xml` — Raw Dependencies (No Starters)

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

#### `Main.java` — Start Embedded Tomcat + Wire Spring Context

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
        // Map it to "/" (the default servlet mapping) — all requests go through DispatcherServlet.
        // Do NOT use "/*": it also captures JSP forwards, so views cannot be rendered.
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

#### `WebConfig.java` — Spring MVC Configuration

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

#### `Employee.java` — Model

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

#### `EmployeeService.java` — Service (HashMap as DB)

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

#### `EmployeeController.java` — REST Controller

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

#### Run It

```bash
mvn clean compile exec:java -Dexec.mainClass="com.example.Main"
# Or package and run:
mvn clean package
java -cp "target/classes:target/dependency/*" com.example.Main
```

#### Test It

```bash
curl http://localhost:8080/api/employees
curl http://localhost:8080/api/employees/1
curl -X POST http://localhost:8080/api/employees -H "Content-Type: application/json" \
     -d '{"name":"Diana","department":"HR","salary":72000}'
curl -X DELETE http://localhost:8080/api/employees/2
```

#### What Spring Boot Does That We Did Manually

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

### 7.9. ViewResolver and JSP Flow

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

#### REST Controller vs View Controller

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

### 7.10. Simple JSP Example with Spring MVC

#### `hello.jsp` (at `src/main/webapp/WEB-INF/views/hello.jsp`)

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

#### Controller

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

#### Flow Diagram (View Resolution)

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

#### When to Use JSP vs REST API

| | `@Controller` + JSP/Thymeleaf | `@RestController` + JSON |
|--|:---:|:---:|
| Returns | HTML pages (server-rendered) | Data (JSON/XML) |
| Client | Browser (renders HTML) | JavaScript app, mobile app, other services |
| Model | Data passed via `Model` object | Data returned directly |
| View | JSP, Thymeleaf, Freemarker | No view — Jackson converts to JSON |
| Modern? | Legacy (SSR) — Thymeleaf still used | Standard for APIs (React/Angular frontend) |

**In 2024+:** Most new apps use `@RestController` (REST API) + separate frontend (React, Angular, Vue). JSP is legacy but important to understand for existing codebases.

---
# Part 6: DTOs, Validation, and Exception Handling
*Sources: spring-boot-mvc-3.md, spring-boot-mvc.md*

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

---

## 11. Global Exception Handling — @ControllerAdvice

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
# Part 7: Java JDBC — Plain Database Access
*Source: java-jdbc.md*

> A hands-on guide to Java Database Connectivity (JDBC) — connecting to databases, executing queries, and handling results using plain Java (no Spring, no Hibernate).

---

## 1. What is JDBC?

JDBC (Java Database Connectivity) is Java's standard API for talking to relational databases. It provides a uniform interface — the same Java code works with MySQL, PostgreSQL, Oracle, SQLite, etc. You just swap the driver.

```
Your Java Code
      │
      ▼
┌─────────────────┐
│   JDBC API      │   (java.sql.* — interfaces)
│   (standard)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   JDBC Driver   │   (vendor-specific implementation)
│   (e.g., MySQL) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Database      │   (MySQL, PostgreSQL, Oracle, etc.)
└─────────────────┘
```

**C# equivalent:** `ADO.NET` (`System.Data`) — same concept. JDBC = ADO.NET, JDBC Driver = Data Provider (SqlClient, Npgsql).

---

## 2. Architecture and Components

### Core Interfaces (in `java.sql`)

| Interface | Purpose | C# Equivalent |
|-----------|---------|---------------|
| `DriverManager` | Manages drivers, creates connections | `DbProviderFactory` |
| `Connection` | A session with the database | `SqlConnection` |
| `Statement` | Executes a static SQL query | `SqlCommand` |
| `PreparedStatement` | Executes parameterized SQL (precompiled) | `SqlCommand` with parameters |
| `CallableStatement` | Calls stored procedures | `SqlCommand` (CommandType.StoredProcedure) |
| `ResultSet` | Iterates over query results (rows) | `SqlDataReader` |

### How They Connect

```
DriverManager.getConnection(url, user, pass)
         │
         ▼
    Connection conn
         │
         ├── conn.createStatement()        → Statement
         ├── conn.prepareStatement(sql)    → PreparedStatement
         └── conn.prepareCall(sql)         → CallableStatement
                    │
                    ▼
              ResultSet rs (for SELECT queries)
```

---

## 3. Setting Up — Driver and Database

### Adding the JDBC Driver

The driver is a JAR file you add to your classpath (or Maven dependency).

**Maven (pom.xml):**
```xml
<!-- MySQL -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.2.0</version>
</dependency>

<!-- PostgreSQL -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.1</version>
</dependency>

<!-- SQLite (good for learning — no server needed) -->
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.44.1.0</version>
</dependency>

<!-- H2 (in-memory database — great for testing) -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.2.224</version>
</dependency>
```

**Without Maven — manual classpath:**
```bash
# Download the JAR and add to classpath
javac -cp mysql-connector-j-8.2.0.jar MyApp.java
java -cp "mysql-connector-j-8.2.0.jar;." MyApp
```

### Connection URL Format

```
jdbc:<subprotocol>://<host>:<port>/<database>?<params>
```

| Database | URL Example |
|----------|------------|
| MySQL | `jdbc:mysql://localhost:3306/mydb` |
| PostgreSQL | `jdbc:postgresql://localhost:5432/mydb` |
| SQLite | `jdbc:sqlite:mydb.sqlite` (file) or `jdbc:sqlite::memory:` |
| H2 (in-memory) | `jdbc:h2:mem:testdb` |
| Oracle | `jdbc:oracle:thin:@localhost:1521:orcl` |
| SQL Server | `jdbc:sqlserver://localhost:1433;databaseName=mydb` |

---

## 4. Connecting to a Database

### Basic Connection

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseDemo {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/mydb";
        String user = "root";
        String password = "secret";

        // try-with-resources — auto-closes the connection
        try (Connection conn = DriverManager.getConnection(url, user, password)) {
            System.out.println("Connected!");
            System.out.println("Database: " + conn.getCatalog());
            System.out.println("Auto-commit: " + conn.getAutoCommit());
        } catch (SQLException e) {
            System.err.println("Connection failed: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

### Connection Lifecycle

```
1. DriverManager.getConnection()  → opens TCP connection to DB
2. Use the connection (execute queries)
3. connection.close()             → releases the TCP connection

⚠️ ALWAYS close connections — leaked connections exhaust the DB connection pool
```

### Using Properties

```java
Properties props = new Properties();
props.setProperty("user", "root");
props.setProperty("password", "secret");
props.setProperty("useSSL", "true");
props.setProperty("serverTimezone", "UTC");

Connection conn = DriverManager.getConnection(url, props);
```

---

## 5. Statement — Executing Queries

`Statement` executes static SQL — the SQL string is sent directly to the database.

```java
try (Connection conn = DriverManager.getConnection(url, user, password);
     Statement stmt = conn.createStatement()) {

    // SELECT — returns a ResultSet
    ResultSet rs = stmt.executeQuery("SELECT id, name, salary FROM employees");
    while (rs.next()) {
        int id = rs.getInt("id");
        String name = rs.getString("name");
        double salary = rs.getDouble("salary");
        System.out.println(id + " | " + name + " | " + salary);
    }

    // INSERT/UPDATE/DELETE — returns affected row count
    int rowsAffected = stmt.executeUpdate(
        "INSERT INTO employees (name, salary) VALUES ('Alice', 75000)"
    );
    System.out.println(rowsAffected + " row(s) inserted");

    // DDL (CREATE TABLE, ALTER, DROP)
    stmt.execute("CREATE TABLE IF NOT EXISTS logs (id INT AUTO_INCREMENT PRIMARY KEY, msg TEXT)");

} catch (SQLException e) {
    e.printStackTrace();
}
```

### Three Execute Methods

| Method | Use For | Returns |
|--------|---------|---------|
| `executeQuery(sql)` | SELECT | `ResultSet` |
| `executeUpdate(sql)` | INSERT, UPDATE, DELETE, DDL | `int` (row count) |
| `execute(sql)` | Any SQL (when you don't know the type) | `boolean` (true if ResultSet) |

**⚠️ NEVER use `Statement` with user input — vulnerable to SQL injection!**

```java
// ❌ SQL INJECTION — attacker sends: name = "'; DROP TABLE employees; --"
String name = userInput;
stmt.executeQuery("SELECT * FROM employees WHERE name = '" + name + "'");
// Becomes: SELECT * FROM employees WHERE name = ''; DROP TABLE employees; --'

// ✓ Use PreparedStatement instead (next section)
```

---

## 6. PreparedStatement — Parameterized Queries

`PreparedStatement` is precompiled and uses `?` placeholders for parameters — **prevents SQL injection** and is faster for repeated queries.

```java
String sql = "SELECT * FROM employees WHERE department = ? AND salary > ?";

try (Connection conn = DriverManager.getConnection(url, user, password);
     PreparedStatement pstmt = conn.prepareStatement(sql)) {

    // Set parameters (1-indexed, not 0-indexed!)
    pstmt.setString(1, "Engineering");   // first ? = "Engineering"
    pstmt.setDouble(2, 50000.0);         // second ? = 50000.0

    ResultSet rs = pstmt.executeQuery();
    while (rs.next()) {
        System.out.println(rs.getString("name") + " - " + rs.getDouble("salary"));
    }

} catch (SQLException e) {
    e.printStackTrace();
}
```

### Setting Parameters by Type

```java
pstmt.setInt(1, 42);                          // int
pstmt.setLong(1, 123456789L);                 // long
pstmt.setDouble(1, 3.14);                     // double
pstmt.setString(1, "Alice");                  // String
pstmt.setBoolean(1, true);                    // boolean
pstmt.setNull(1, Types.VARCHAR);              // NULL
pstmt.setDate(1, java.sql.Date.valueOf("2024-01-15"));        // date
pstmt.setTimestamp(1, Timestamp.valueOf("2024-01-15 10:30:00")); // timestamp
pstmt.setObject(1, value);                    // generic (JDBC figures out type)
```

### INSERT with PreparedStatement

```java
String sql = "INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)";

try (PreparedStatement pstmt = conn.prepareStatement(sql)) {
    pstmt.setString(1, "Bob");
    pstmt.setString(2, "Marketing");
    pstmt.setDouble(3, 65000.0);

    int rows = pstmt.executeUpdate();
    System.out.println(rows + " row(s) inserted");
}
```

### Get Auto-Generated Keys (ID)

```java
String sql = "INSERT INTO employees (name, salary) VALUES (?, ?)";

try (PreparedStatement pstmt = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
    pstmt.setString(1, "Charlie");
    pstmt.setDouble(2, 80000.0);
    pstmt.executeUpdate();

    // Retrieve the generated ID
    ResultSet keys = pstmt.getGeneratedKeys();
    if (keys.next()) {
        long newId = keys.getLong(1);
        System.out.println("New employee ID: " + newId);
    }
}
```

### Statement vs PreparedStatement

| | `Statement` | `PreparedStatement` |
|--|-------------|---------------------|
| SQL injection | Vulnerable | Safe (parameters are escaped) |
| Performance | Compiled every time | Compiled once, reused |
| Readability | String concatenation mess | Clean `?` placeholders |
| Use case | DDL, one-off admin queries | Everything else (all CRUD) |

**Rule: Always use PreparedStatement for any query that includes variables.**

---

## 7. ResultSet — Reading Results

`ResultSet` is a cursor that iterates over rows returned by a SELECT query:

```java
ResultSet rs = pstmt.executeQuery();

// Iterate rows
while (rs.next()) {   // moves cursor to next row, returns false at end
    // Read by column name (preferred — readable)
    int id = rs.getInt("id");
    String name = rs.getString("name");
    double salary = rs.getDouble("salary");
    boolean active = rs.getBoolean("active");
    Date hireDate = rs.getDate("hire_date");

    // Read by column index (1-based — faster but fragile)
    int id2 = rs.getInt(1);
    String name2 = rs.getString(2);
}
```

### Handling NULLs

```java
double salary = rs.getDouble("salary");
if (rs.wasNull()) {
    // The last value read was SQL NULL
    System.out.println("Salary is null");
}

// Or use getObject() which returns null for SQL NULL
Integer age = (Integer) rs.getObject("age");   // null if SQL NULL
```

### ResultSet Getter Methods

| SQL Type | Java Method | Java Type |
|----------|-------------|-----------|
| INT | `getInt()` | `int` |
| BIGINT | `getLong()` | `long` |
| FLOAT/DOUBLE | `getDouble()` | `double` |
| DECIMAL | `getBigDecimal()` | `BigDecimal` |
| VARCHAR/TEXT | `getString()` | `String` |
| BOOLEAN | `getBoolean()` | `boolean` |
| DATE | `getDate()` | `java.sql.Date` |
| TIMESTAMP | `getTimestamp()` | `java.sql.Timestamp` |
| BLOB | `getBytes()` / `getBlob()` | `byte[]` / `Blob` |

---

## 8. CRUD Operations — Full Example

```java
public class EmployeeDAO {
    private static final String URL = "jdbc:mysql://localhost:3306/company";
    private static final String USER = "root";
    private static final String PASS = "secret";

    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }

    // CREATE
    public long create(String name, String dept, double salary) throws SQLException {
        String sql = "INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, name);
            ps.setString(2, dept);
            ps.setDouble(3, salary);
            ps.executeUpdate();

            ResultSet keys = ps.getGeneratedKeys();
            return keys.next() ? keys.getLong(1) : -1;
        }
    }

    // READ (single)
    public void findById(long id) throws SQLException {
        String sql = "SELECT * FROM employees WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setLong(1, id);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                System.out.println(rs.getString("name") + " | " +
                                   rs.getString("department") + " | " +
                                   rs.getDouble("salary"));
            } else {
                System.out.println("Not found");
            }
        }
    }

    // READ (all)
    public void findAll() throws SQLException {
        String sql = "SELECT * FROM employees ORDER BY name";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                System.out.printf("%d | %s | %s | %.2f%n",
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getString("department"),
                    rs.getDouble("salary"));
            }
        }
    }

    // UPDATE
    public int updateSalary(long id, double newSalary) throws SQLException {
        String sql = "UPDATE employees SET salary = ? WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, newSalary);
            ps.setLong(2, id);
            return ps.executeUpdate();   // returns rows affected
        }
    }

    // DELETE
    public int delete(long id) throws SQLException {
        String sql = "DELETE FROM employees WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setLong(1, id);
            return ps.executeUpdate();
        }
    }
}
```

---

## 9. Transactions

By default, JDBC auto-commits every statement. For multi-statement operations that must succeed or fail together, use transactions:

```java
Connection conn = null;
try {
    conn = DriverManager.getConnection(url, user, password);
    conn.setAutoCommit(false);   // ← START TRANSACTION

    // Transfer $500 from account 1 to account 2
    PreparedStatement debit = conn.prepareStatement(
        "UPDATE accounts SET balance = balance - ? WHERE id = ?");
    debit.setDouble(1, 500.0);
    debit.setLong(2, 1);
    debit.executeUpdate();

    PreparedStatement credit = conn.prepareStatement(
        "UPDATE accounts SET balance = balance + ? WHERE id = ?");
    credit.setDouble(1, 500.0);
    credit.setLong(2, 2);
    credit.executeUpdate();

    conn.commit();   // ← COMMIT — both succeed
    System.out.println("Transfer successful");

} catch (SQLException e) {
    if (conn != null) {
        try { conn.rollback(); } catch (SQLException ex) { ex.printStackTrace(); }
        // ← ROLLBACK — neither happens
    }
    System.err.println("Transfer failed: " + e.getMessage());
} finally {
    if (conn != null) {
        try { conn.setAutoCommit(true); conn.close(); } catch (SQLException e) {}
    }
}
```

### Savepoints (Partial Rollback)

```java
conn.setAutoCommit(false);

Savepoint sp = conn.setSavepoint("before_risky_operation");

try {
    // risky operation
    stmt.executeUpdate("DELETE FROM logs WHERE age > 365");
    conn.commit();
} catch (SQLException e) {
    conn.rollback(sp);   // roll back to savepoint, keep earlier work
    conn.commit();       // commit everything before the savepoint
}
```

### Transaction Isolation Levels

```java
conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
```

| Level | Constant | Dirty Reads | Non-Repeatable Reads | Phantom Reads |
|-------|----------|:-:|:-:|:-:|
| Read Uncommitted | `TRANSACTION_READ_UNCOMMITTED` | Yes | Yes | Yes |
| Read Committed | `TRANSACTION_READ_COMMITTED` | No | Yes | Yes |
| Repeatable Read | `TRANSACTION_REPEATABLE_READ` | No | No | Yes |
| Serializable | `TRANSACTION_SERIALIZABLE` | No | No | No |

---

## 10. Batch Processing

Execute many similar statements efficiently — send them all at once instead of one-by-one:

```java
String sql = "INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)";

try (Connection conn = getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {

    conn.setAutoCommit(false);   // batch in a single transaction

    String[][] data = {
        {"Alice", "IT", "75000"},
        {"Bob", "HR", "65000"},
        {"Charlie", "IT", "80000"},
        {"Diana", "Finance", "70000"}
    };

    for (String[] row : data) {
        ps.setString(1, row[0]);
        ps.setString(2, row[1]);
        ps.setDouble(3, Double.parseDouble(row[2]));
        ps.addBatch();   // add to batch (doesn't execute yet)
    }

    int[] results = ps.executeBatch();   // execute all at once
    conn.commit();

    System.out.println("Inserted " + results.length + " rows");
}
```

**Performance tip:** For large inserts (thousands of rows), batch in chunks of 500–1000:

```java
int batchSize = 500;
int count = 0;
for (String[] row : largeDataset) {
    ps.setString(1, row[0]);
    ps.addBatch();
    if (++count % batchSize == 0) {
        ps.executeBatch();   // flush every 500
    }
}
ps.executeBatch();   // flush remaining
conn.commit();
```

---

## 11. CallableStatement — Stored Procedures

Call database stored procedures and functions:

```sql
-- MySQL stored procedure
DELIMITER //
CREATE PROCEDURE get_employees_by_dept(IN dept_name VARCHAR(50))
BEGIN
    SELECT * FROM employees WHERE department = dept_name;
END //
DELIMITER ;
```

```java
String sql = "{CALL get_employees_by_dept(?)}";

try (Connection conn = getConnection();
     CallableStatement cs = conn.prepareCall(sql)) {

    cs.setString(1, "Engineering");
    ResultSet rs = cs.executeQuery();

    while (rs.next()) {
        System.out.println(rs.getString("name"));
    }
}
```

### With OUT Parameters

```sql
CREATE PROCEDURE count_employees(IN dept VARCHAR(50), OUT total INT)
BEGIN
    SELECT COUNT(*) INTO total FROM employees WHERE department = dept;
END;
```

```java
String sql = "{CALL count_employees(?, ?)}";
try (CallableStatement cs = conn.prepareCall(sql)) {
    cs.setString(1, "Engineering");           // IN parameter
    cs.registerOutParameter(2, Types.INTEGER); // OUT parameter
    cs.execute();

    int count = cs.getInt(2);   // read OUT parameter
    System.out.println("Count: " + count);
}
```

---

## 12. Connection Pooling

Opening a new database connection is expensive (~100-500ms). A connection pool maintains reusable connections.

### HikariCP (Fastest Pool — Industry Standard)

**Maven:**
```xml
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>5.1.0</version>
</dependency>
```

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

public class DatabasePool {
    private static final HikariDataSource dataSource;

    static {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        config.setUsername("root");
        config.setPassword("secret");
        config.setMaximumPoolSize(10);           // max 10 connections
        config.setMinimumIdle(2);                // keep 2 idle connections ready
        config.setConnectionTimeout(30000);      // 30s timeout to get a connection
        config.setIdleTimeout(600000);           // 10 min idle before closing
        config.setMaxLifetime(1800000);          // 30 min max connection life

        dataSource = new HikariDataSource(config);
    }

    public static Connection getConnection() throws SQLException {
        return dataSource.getConnection();   // borrows from pool (fast — no TCP handshake)
    }

    public static void close() {
        dataSource.close();   // shutdown pool (call on app exit)
    }
}
```

**Usage:**
```java
// Borrow connection from pool → use → return to pool (via close)
try (Connection conn = DatabasePool.getConnection();
     PreparedStatement ps = conn.prepareStatement("SELECT * FROM employees")) {
    ResultSet rs = ps.executeQuery();
    // ...
}
// conn.close() here returns it to the pool (doesn't actually close TCP)
```

### Without Pool vs With Pool

```
Without pool:
  getConnection() → TCP handshake → SSL negotiate → authenticate → ready (~200ms)
  close()         → TCP close

With pool:
  getConnection() → borrow idle connection from pool (~0.1ms)
  close()         → return connection to pool (stays open)
```

---

## 13. DAO Pattern — Organizing JDBC Code

The **Data Access Object (DAO)** pattern separates database logic from business logic:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Service     │ ──► │    DAO      │ ──► │  Database   │
│  (business)  │     │  (JDBC)     │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Employee Model

```java
public class Employee {
    private long id;
    private String name;
    private String department;
    private double salary;

    // constructors, getters, setters, toString
    public Employee(long id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    // getters...
    public long getId() { return id; }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public double getSalary() { return salary; }
}
```

### DAO Interface

```java
public interface EmployeeDao {
    Employee findById(long id);
    List<Employee> findAll();
    List<Employee> findByDepartment(String dept);
    long save(Employee emp);
    boolean update(Employee emp);
    boolean delete(long id);
}
```

### DAO Implementation

```java
public class EmployeeDaoJdbc implements EmployeeDao {

    @Override
    public Employee findById(long id) {
        String sql = "SELECT * FROM employees WHERE id = ?";
        try (Connection conn = DatabasePool.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setLong(1, id);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                return mapRow(rs);
            }
        } catch (SQLException e) {
            throw new RuntimeException("Failed to find employee: " + id, e);
        }
        return null;
    }

    @Override
    public List<Employee> findAll() {
        String sql = "SELECT * FROM employees ORDER BY name";
        List<Employee> employees = new ArrayList<>();
        try (Connection conn = DatabasePool.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                employees.add(mapRow(rs));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Failed to fetch employees", e);
        }
        return employees;
    }

    @Override
    public long save(Employee emp) {
        String sql = "INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)";
        try (Connection conn = DatabasePool.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, emp.getName());
            ps.setString(2, emp.getDepartment());
            ps.setDouble(3, emp.getSalary());
            ps.executeUpdate();
            ResultSet keys = ps.getGeneratedKeys();
            return keys.next() ? keys.getLong(1) : -1;
        } catch (SQLException e) {
            throw new RuntimeException("Failed to save employee", e);
        }
    }

    // Helper — maps a ResultSet row to an Employee object
    private Employee mapRow(ResultSet rs) throws SQLException {
        return new Employee(
            rs.getLong("id"),
            rs.getString("name"),
            rs.getString("department"),
            rs.getDouble("salary")
        );
    }
}
```

---

## 14. Common Errors and Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | Driver JAR not on classpath | Add MySQL connector JAR to classpath or Maven |
| `No suitable driver found for jdbc:mysql://...` | URL typo or driver not loaded | Check URL format, ensure driver JAR is present |
| `Access denied for user 'root'@'localhost'` | Wrong username/password | Verify credentials, check DB user permissions |
| `Communications link failure` | DB server not running or wrong host/port | Start the DB, check host:port |
| `Connection refused` | Firewall or DB not listening on that port | Check `netstat`, DB config, firewall rules |
| `Too many connections` | Connections not being closed (leaked) | Always use try-with-resources, use connection pool |
| `Column 'X' not found` | Typo in column name in `rs.getString("X")` | Check actual column names in DB schema |
| `Parameter index out of range` | PreparedStatement `?` index wrong (1-based!) | First `?` is `1`, not `0` |
| `ResultSet closed` | Calling `rs.next()` after statement/connection closed | Keep ResultSet inside the try-with-resources scope |

---

## 15. Best Practices

### Resource Management

```java
// ✓ ALWAYS use try-with-resources (auto-closes in reverse order)
try (Connection conn = getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    // use rs
}
// Connection, Statement, ResultSet all closed automatically

// ❌ NEVER do this — resource leak
Connection conn = getConnection();
PreparedStatement ps = conn.prepareStatement(sql);
ResultSet rs = ps.executeQuery();
// if exception happens above, nothing gets closed!
```

### Security

```java
// ✓ PreparedStatement — parameters are escaped, SQL injection impossible
ps.setString(1, userInput);

// ❌ String concatenation — SQL injection vulnerable
stmt.executeQuery("SELECT * FROM users WHERE name = '" + userInput + "'");
```

### Performance

| Tip | Why |
|-----|-----|
| Use connection pooling (HikariCP) | Avoid TCP handshake per query |
| Use PreparedStatement (not Statement) | Compiled once, executed many times |
| Use batch inserts for bulk data | One network round-trip instead of N |
| Fetch only needed columns | `SELECT name, salary` not `SELECT *` |
| Use indexes in WHERE clauses | Database-side optimization |
| Set fetch size for large results | `ps.setFetchSize(100)` — controls memory |
| Close connections in finally/try-with-resources | Prevent connection leaks |

### Mapping Conventions

```java
// ResultSet → Object (row mapper pattern)
private Employee mapRow(ResultSet rs) throws SQLException {
    return new Employee(
        rs.getLong("id"),
        rs.getString("name"),
        rs.getString("department"),
        rs.getDouble("salary")
    );
}

// Reuse across all SELECT methods — DRY
```

### Summary: JDBC Workflow

```
1. Get connection     → DriverManager.getConnection() or pool.getConnection()
2. Create statement   → conn.prepareStatement(sql)
3. Set parameters     → ps.setString(1, value)
4. Execute            → ps.executeQuery() or ps.executeUpdate()
5. Process results    → while (rs.next()) { rs.getString(...) }
6. Close resources    → try-with-resources handles it
```

# Part 8: Spring Data JPA — Complete Database Integration
*Source: spring-data-jpa.md*

---


## 1. Why JPA? — The Problem with JDBC

You already know JDBC. Let's look at what's painful about it:

### JDBC Code for a Simple CRUD

```java
// READ one employee — 15 lines of boilerplate for one query
public Employee findById(long id) throws SQLException {
    String sql = "SELECT id, name, department, salary, hire_date FROM employees WHERE id = ?";
    try (Connection conn = dataSource.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setLong(1, id);
        ResultSet rs = ps.executeQuery();
        if (rs.next()) {
            Employee emp = new Employee();
            emp.setId(rs.getLong("id"));
            emp.setName(rs.getString("name"));
            emp.setDepartment(rs.getString("department"));
            emp.setSalary(rs.getDouble("salary"));
            emp.setHireDate(rs.getDate("hire_date").toLocalDate());
            return emp;
        }
        return null;
    }
}

// SAVE — another 10 lines
public void save(Employee emp) throws SQLException {
    String sql = "INSERT INTO employees (name, department, salary, hire_date) VALUES (?, ?, ?, ?)";
    try (Connection conn = dataSource.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
        ps.setString(1, emp.getName());
        ps.setString(2, emp.getDepartment());
        ps.setDouble(3, emp.getSalary());
        ps.setDate(4, Date.valueOf(emp.getHireDate()));
        ps.executeUpdate();
        ResultSet keys = ps.getGeneratedKeys();
        if (keys.next()) emp.setId(keys.getLong(1));
    }
}
```

### The Same Thing with Spring Data JPA

```java
// Entity (maps to the table)
@Entity
@Table(name = "employees")
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String department;
    private double salary;
    private LocalDate hireDate;
    // getters, setters
}

// Repository — that's IT. No implementation needed.
public interface EmployeeRepository extends JpaRepository<Employee, Long> { }

// Usage
Employee emp = repository.findById(1L).orElseThrow();    // READ
repository.save(new Employee("Alice", "IT", 80000));     // CREATE
emp.setSalary(90000); repository.save(emp);               // UPDATE
repository.deleteById(1L);                                // DELETE
```

### What JDBC Forces You To Do (That JPA Eliminates)

| JDBC Pain | JPA Solution |
|-----------|-------------|
| Write SQL for every operation | Generated from method names or annotations |
| Map ResultSet → Object manually (`rs.getString(...)`) | Automatic — entity fields ↔ columns |
| Manage connections (open/close) | Spring manages them |
| Handle transactions manually (`commit`/`rollback`) | `@Transactional` annotation |
| Write separate SQL for each database (MySQL vs Postgres) | JPA generates correct SQL per dialect |
| Track which fields changed for UPDATE | "Dirty checking" — auto-detects changes |
| Manual JOINs for relationships | `@ManyToOne` / `@OneToMany` — auto-joins |
| Pagination with `LIMIT`/`OFFSET` SQL | `Pageable` parameter — built-in |

---

## 2. What is JPA and How It Relates to Hibernate

```
┌─────────────────────────────────────────────────────────────┐
│ JPA (Jakarta Persistence API)                                │
│ = SPECIFICATION (interfaces + annotations)                   │
│ Defines: @Entity, @Id, @Column, @ManyToOne, JPQL, etc.      │
│ Like: java.sql.Connection (interface — not the implementation)│
└──────────────────────────────┬──────────────────────────────┘
                               │ implements
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ Hibernate (the engine)                                        │
│ = IMPLEMENTATION of JPA                                       │
│ Actually generates SQL, manages sessions, caches, etc.        │
│ Like: MySQL JDBC Driver (implements the interface)            │
└──────────────────────────────┬──────────────────────────────┘
                               │ wrapped by
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ Spring Data JPA (convenience layer)                           │
│ = REMOVES BOILERPLATE on top of JPA/Hibernate                 │
│ Auto-generates repository implementations from interfaces     │
│ Adds: Pageable, query derivation, auditing, etc.              │
└─────────────────────────────────────────────────────────────┘
```

**You write:** JPA annotations + Spring Data interfaces
**Hibernate does:** SQL generation, connection management, caching
**Spring Data does:** Auto-implements your repository interfaces

**C# equivalent:** JPA = EF Core's model/annotations, Hibernate = EF Core's engine, Spring Data JPA = EF Core's DbSet + LINQ.

---

## 3. Setup — Dependencies and Configuration

### Maven Dependencies

```xml
<dependencies>
    <!-- Spring Data JPA (includes Hibernate + JPA) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Database driver — pick one -->
    <!-- MySQL -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Or PostgreSQL -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Or H2 (in-memory — great for learning/testing) -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Configuration (`application.properties`)

```properties
# Database connection
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret

# JPA / Hibernate settings
spring.jpa.hibernate.ddl-auto=update        # auto-create/update tables from entities
spring.jpa.show-sql=true                     # print generated SQL to console
spring.jpa.properties.hibernate.format_sql=true   # pretty-print the SQL

# For H2 (in-memory — good for learning)
# spring.datasource.url=jdbc:h2:mem:testdb
# spring.h2.console.enabled=true            # web console at /h2-console
```

### `ddl-auto` Options

| Value | Behavior | When to Use |
|-------|----------|-------------|
| `create` | Drop all tables, recreate from entities | Tests (data lost!) |
| `create-drop` | Create on start, drop on shutdown | Unit tests |
| `update` | Add new columns/tables (never drops) | Development |
| `validate` | Check schema matches entities, error if not | Production |
| `none` | Do nothing | Production (use Flyway/Liquibase) |

---

## 4. Entities — Mapping Java Classes to Tables

An entity is a Java class that maps to a database table. Each instance = one row.

```java
import jakarta.persistence.*;
import java.time.LocalDate;

@Entity                              // "This class maps to a DB table"
@Table(name = "employees")           // table name (optional if class name matches)
public class Employee {

    @Id                              // primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // auto-increment
    private Long id;

    @Column(name = "full_name", nullable = false, length = 100)
    private String name;

    @Column(nullable = false)
    private String department;

    private double salary;           // @Column is optional — defaults to field name

    @Column(name = "hire_date")
    private LocalDate hireDate;

    private boolean active = true;

    @Transient                       // NOT stored in database — ignored
    private String tempNote;

    // REQUIRED: no-arg constructor (Hibernate creates instances via reflection)
    public Employee() {}

    public Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.hireDate = LocalDate.now();
    }

    // Getters and setters (all fields need them)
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
    public boolean isActive() { return active; }
    public void setActive(boolean active) { this.active = active; }
}
```

**Generated table (with `ddl-auto=update`):**
```sql
CREATE TABLE employees (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    department VARCHAR(255) NOT NULL,
    salary DOUBLE,
    hire_date DATE,
    active BOOLEAN DEFAULT TRUE
);
```

---

## 5. ID Generation Strategies

```java
// Auto-increment (MySQL, PostgreSQL SERIAL)
@Id @GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// Database sequence (PostgreSQL, Oracle — better for batch inserts)
@Id @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "emp_seq")
@SequenceGenerator(name = "emp_seq", sequenceName = "employee_sequence", allocationSize = 1)
private Long id;

// UUID (universally unique — good for distributed systems)
@Id @GeneratedValue(strategy = GenerationType.UUID)
private String id;   // or UUID type

// Manual (you set it yourself)
@Id
private String code;   // no @GeneratedValue — you must set before saving
```

| Strategy | Best For | How It Works |
|----------|----------|-------------|
| `IDENTITY` | MySQL, simple apps | DB auto-increments; JPA reads back the ID after INSERT |
| `SEQUENCE` | PostgreSQL, Oracle, batch inserts | DB sequence; JPA can pre-allocate IDs (faster batches) |
| `UUID` | Distributed systems | Generated in Java — no DB roundtrip |
| None | Natural keys (email, code) | You set it before `save()` |

---

## 6. Column Mapping and Constraints

```java
@Column(
    name = "email_address",     // DB column name (default = field name)
    nullable = false,            // NOT NULL constraint
    unique = true,               // UNIQUE constraint
    length = 255,                // VARCHAR(255)
    columnDefinition = "TEXT"    // raw SQL type override
)
private String email;

@Column(precision = 10, scale = 2)   // DECIMAL(10,2) for money
private BigDecimal price;

@Column(updatable = false)           // can't be changed after creation
private LocalDateTime createdAt;

@Column(insertable = false)          // not set during INSERT (DB default)
private LocalDateTime updatedAt;
```

### Table-Level Constraints

```java
@Entity
@Table(name = "employees",
    uniqueConstraints = @UniqueConstraint(columnNames = {"email", "department"}),
    indexes = @Index(name = "idx_department", columnList = "department")
)
public class Employee { ... }
```

---

## 7. Repositories — The Magic of Spring Data

### The Repository Hierarchy

```
Repository<T, ID>              ← marker interface (empty)
    │
    ▼
CrudRepository<T, ID>         ← basic CRUD: save, findById, findAll, delete, count
    │
    ▼
ListCrudRepository<T, ID>     ← same but returns List instead of Iterable
    │
    ▼
PagingAndSortingRepository<T, ID>  ← adds: findAll(Pageable), findAll(Sort)
    │
    ▼
JpaRepository<T, ID>          ← adds: flush, saveAndFlush, deleteInBatch, getById
```

### Creating a Repository

```java
// That's it — Spring generates the ENTIRE implementation at runtime
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // JpaRepository gives you (for free):
    // save(entity), saveAll(list)
    // findById(id), findAll(), findAll(Pageable), findAll(Sort)
    // count(), existsById(id)
    // deleteById(id), delete(entity), deleteAll()
    // flush(), saveAndFlush(entity)
}
```

**No implementation class needed.** Spring Data creates a proxy at runtime that generates SQL and executes it via Hibernate.

```java
// Usage in a service
@Service
public class EmployeeService {
    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;   // Spring injects the auto-generated implementation
    }

    public List<Employee> getAll() {
        return repository.findAll();   // SELECT * FROM employees
    }
}
```

---

## 8. CRUD Operations

```java
@Service
public class EmployeeService {
    private final EmployeeRepository repo;

    public EmployeeService(EmployeeRepository repo) {
        this.repo = repo;
    }

    // CREATE
    public Employee create(String name, String dept, double salary) {
        Employee emp = new Employee(name, dept, salary);
        return repo.save(emp);   // INSERT → returns entity with generated ID
    }

    // READ
    public Employee getById(Long id) {
        return repo.findById(id)                              // SELECT WHERE id = ?
            .orElseThrow(() -> new RuntimeException("Not found: " + id));
    }

    public List<Employee> getAll() {
        return repo.findAll();                                // SELECT *
    }

    public boolean exists(Long id) {
        return repo.existsById(id);                           // SELECT COUNT(*) WHERE id = ?
    }

    // UPDATE (load → modify → save)
    public Employee updateSalary(Long id, double newSalary) {
        Employee emp = getById(id);          // load from DB
        emp.setSalary(newSalary);            // modify in memory
        return repo.save(emp);               // UPDATE (Hibernate detects changes)
    }

    // DELETE
    public void delete(Long id) {
        repo.deleteById(id);                 // DELETE WHERE id = ?
    }

    // BULK
    public List<Employee> saveAll(List<Employee> employees) {
        return repo.saveAll(employees);      // batch INSERT/UPDATE
    }

    public long count() {
        return repo.count();                 // SELECT COUNT(*)
    }
}
```

### How `save()` Knows INSERT vs UPDATE

```java
repo.save(emp);
// If emp.getId() == null → INSERT (new entity)
// If emp.getId() != null → UPDATE (existing entity — merge)
```

---

## 9. Query Methods — Derive SQL from Method Names

Spring Data reads your method name and generates SQL automatically:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // Simple field matching
    List<Employee> findByDepartment(String department);
    // → SELECT * FROM employees WHERE department = ?

    List<Employee> findByName(String name);
    // → SELECT * FROM employees WHERE full_name = ?

    // Multiple conditions (AND)
    List<Employee> findByDepartmentAndActive(String dept, boolean active);
    // → WHERE department = ? AND active = ?

    // OR
    List<Employee> findByDepartmentOrSalaryGreaterThan(String dept, double salary);
    // → WHERE department = ? OR salary > ?

    // Comparisons
    List<Employee> findBySalaryGreaterThan(double min);      // salary > ?
    List<Employee> findBySalaryLessThanEqual(double max);    // salary <= ?
    List<Employee> findBySalaryBetween(double min, double max); // salary BETWEEN ? AND ?

    // String matching
    List<Employee> findByNameContaining(String part);         // name LIKE %?%
    List<Employee> findByNameStartingWith(String prefix);     // name LIKE ?%
    List<Employee> findByNameEndingWith(String suffix);       // name LIKE %?
    List<Employee> findByNameIgnoreCase(String name);         // UPPER(name) = UPPER(?)

    // Null checks
    List<Employee> findByHireDateIsNull();                    // hire_date IS NULL
    List<Employee> findByHireDateIsNotNull();                 // hire_date IS NOT NULL

    // IN clause
    List<Employee> findByDepartmentIn(List<String> departments); // department IN (?, ?, ?)

    // Ordering
    List<Employee> findByDepartmentOrderBySalaryDesc(String dept);
    // → WHERE department = ? ORDER BY salary DESC

    // Limiting
    List<Employee> findTop5BySalaryGreaterThan(double min);   // top 5 results
    Employee findFirstByOrderBySalaryDesc();                   // highest paid

    // Count / Exists
    long countByDepartment(String department);                 // SELECT COUNT(*)
    boolean existsByEmail(String email);                       // SELECT EXISTS(...)

    // Delete
    void deleteByDepartment(String department);                // DELETE WHERE department = ?

    // Date queries
    List<Employee> findByHireDateAfter(LocalDate date);       // hire_date > ?
    List<Employee> findByHireDateBetween(LocalDate start, LocalDate end);
}
```

### Method Name Keywords

| Keyword | SQL | Example |
|---------|-----|---------|
| `findBy` | SELECT WHERE | `findByName(n)` |
| `countBy` | SELECT COUNT WHERE | `countByDept(d)` |
| `existsBy` | SELECT EXISTS WHERE | `existsByEmail(e)` |
| `deleteBy` | DELETE WHERE | `deleteByStatus(s)` |
| `And` | AND | `findByNameAndDept(n, d)` |
| `Or` | OR | `findByNameOrDept(n, d)` |
| `GreaterThan` | > | `findBySalaryGreaterThan(x)` |
| `LessThan` | < | `findBySalaryLessThan(x)` |
| `Between` | BETWEEN | `findBySalaryBetween(a, b)` |
| `Containing` | LIKE %x% | `findByNameContaining(s)` |
| `StartingWith` | LIKE x% | `findByNameStartingWith(s)` |
| `In` | IN (...) | `findByDeptIn(list)` |
| `IsNull` | IS NULL | `findByEmailIsNull()` |
| `OrderBy...Desc` | ORDER BY ... DESC | `findByDeptOrderBySalaryDesc(d)` |
| `Top5` / `First` | LIMIT | `findTop5ByDept(d)` |

---

## 10. Custom Queries with @Query

When method names get too long or you need complex queries:

### JPQL (Java Persistence Query Language)

Object-oriented SQL — uses entity/field names, not table/column names:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // Named parameters
    @Query("SELECT e FROM Employee e WHERE e.department = :dept AND e.salary > :min")
    List<Employee> findHighPaidInDepartment(@Param("dept") String department,
                                            @Param("min") double minSalary);

    // Positional parameters
    @Query("SELECT e FROM Employee e WHERE e.salary BETWEEN ?1 AND ?2")
    List<Employee> findBySalaryRange(double min, double max);

    // Aggregation
    @Query("SELECT AVG(e.salary) FROM Employee e WHERE e.department = :dept")
    Double averageSalaryByDepartment(@Param("dept") String department);

    @Query("SELECT e.department, COUNT(e), AVG(e.salary) FROM Employee e GROUP BY e.department")
    List<Object[]> departmentStats();

    // UPDATE (must add @Modifying)
    @Modifying
    @Query("UPDATE Employee e SET e.salary = e.salary * :factor WHERE e.department = :dept")
    int raiseSalaries(@Param("dept") String department, @Param("factor") double factor);

    // DELETE
    @Modifying
    @Query("DELETE FROM Employee e WHERE e.active = false")
    int deleteInactive();
}
```

### Native SQL (Database-Specific)

```java
// When you need raw SQL (database-specific features)
@Query(value = "SELECT * FROM employees WHERE MATCH(name) AGAINST(?1)", nativeQuery = true)
List<Employee> fullTextSearch(String searchTerm);

@Query(value = "SELECT * FROM employees ORDER BY salary DESC LIMIT :n", nativeQuery = true)
List<Employee> findTopN(@Param("n") int n);
```

**JPQL vs Native SQL:**
| | JPQL | Native SQL |
|--|------|-----------|
| Uses | Entity/field names | Table/column names |
| Portable | Yes (works with any DB) | No (DB-specific) |
| When | 90% of cases | Full-text search, DB functions, complex analytics |

---

## 11. Relationships

### @ManyToOne / @OneToMany (Most Common)

**Scenario:** Many employees belong to one department.

```java
@Entity
@Table(name = "departments")
public class Department {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String name;

    // One department has MANY employees
    @OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
    private List<Employee> employees = new ArrayList<>();

    // constructors, getters, setters
}

@Entity
@Table(name = "employees")
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private double salary;

    // Many employees belong to ONE department
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")   // FK column in employees table
    private Department department;

    // constructors, getters, setters
}
```

**Database structure:**
```sql
-- departments table
CREATE TABLE departments (id BIGINT PK, name VARCHAR);

-- employees table has FK to departments
CREATE TABLE employees (id BIGINT PK, name VARCHAR, salary DOUBLE,
                        department_id BIGINT REFERENCES departments(id));
```

**Usage:**
```java
Department engineering = new Department("Engineering");
departmentRepo.save(engineering);

Employee alice = new Employee("Alice", 80000);
alice.setDepartment(engineering);   // set the relationship
employeeRepo.save(alice);

// Load employee with department
Employee loaded = employeeRepo.findById(alice.getId()).get();
loaded.getDepartment().getName();   // "Engineering" — auto-loaded (or lazy-loaded)
```

### @OneToOne

```java
@Entity
public class Employee {
    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "address_id", unique = true)
    private Address address;
}

@Entity
public class Address {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String street;
    private String city;
    private String zipCode;
}
```

### @ManyToMany

```java
@Entity
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToMany
    @JoinTable(
        name = "student_courses",                           // join table
        joinColumns = @JoinColumn(name = "student_id"),     // FK to Student
        inverseJoinColumns = @JoinColumn(name = "course_id") // FK to Course
    )
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToMany(mappedBy = "courses")   // inverse side — read-only mirror
    private Set<Student> students = new HashSet<>();
}
```

**Creates join table:**
```sql
CREATE TABLE student_courses (
    student_id BIGINT REFERENCES students(id),
    course_id BIGINT REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
```

---

## 12. Fetch Strategies — Lazy vs Eager Loading

| Strategy | Behavior | Default For |
|----------|----------|-------------|
| `LAZY` | Load only when accessed (proxy until then) | `@OneToMany`, `@ManyToMany` |
| `EAGER` | Load immediately with the parent entity | `@ManyToOne`, `@OneToOne` |

```java
@ManyToOne(fetch = FetchType.LAZY)      // department NOT loaded until you call getDepartment()
private Department department;

@OneToMany(fetch = FetchType.EAGER)     // employees loaded immediately with department
private List<Employee> employees;
```

**Recommendation:** Use `LAZY` for everything. Load eagerly only when you know you'll always need the data.

```java
// With LAZY:
Employee emp = repo.findById(1L).get();
// SQL: SELECT * FROM employees WHERE id = 1   (department NOT loaded yet)

emp.getDepartment().getName();
// SQL: SELECT * FROM departments WHERE id = ?   (loaded NOW because you accessed it)
```

---

## 13. The N+1 Problem and How to Fix It

### The Problem

```java
List<Employee> employees = repo.findAll();
// SQL: SELECT * FROM employees   (1 query — loads 100 employees)

for (Employee emp : employees) {
    emp.getDepartment().getName();
    // SQL: SELECT * FROM departments WHERE id = ?   (1 query PER employee!)
}
// Total: 1 + 100 = 101 queries!!! (should be 1 or 2)
```

### Fix 1: JOIN FETCH (JPQL)

```java
@Query("SELECT e FROM Employee e JOIN FETCH e.department")
List<Employee> findAllWithDepartment();
// SQL: SELECT e.*, d.* FROM employees e JOIN departments d ON e.department_id = d.id
// ONE query — loads everything
```

### Fix 2: `@EntityGraph`

```java
@EntityGraph(attributePaths = {"department"})
List<Employee> findAll();
// Same effect as JOIN FETCH but on the standard findAll()
```

### Fix 3: `@BatchSize` (Hibernate)

```java
@OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
@BatchSize(size = 20)   // loads departments in batches of 20 instead of one-by-one
private List<Employee> employees;
// Instead of 100 queries → 5 queries (100/20 = 5 batches)
```

---

## 14. Transactions (@Transactional)

### Why Transactions?

```java
// Transfer money: debit + credit must BOTH succeed or BOTH fail
public void transfer(Long fromId, Long toId, double amount) {
    Account from = accountRepo.findById(fromId).get();
    from.setBalance(from.getBalance() - amount);
    accountRepo.save(from);        // ← if app crashes HERE...

    Account to = accountRepo.findById(toId).get();
    to.setBalance(to.getBalance() + amount);
    accountRepo.save(to);          // ← ...money vanishes (debited but not credited)
}
```

### Solution: `@Transactional`

```java
@Transactional   // all-or-nothing: if any exception → rollback EVERYTHING
public void transfer(Long fromId, Long toId, double amount) {
    Account from = accountRepo.findById(fromId).get();
    from.setBalance(from.getBalance() - amount);
    accountRepo.save(from);

    Account to = accountRepo.findById(toId).get();
    to.setBalance(to.getBalance() + amount);
    accountRepo.save(to);
    // If exception anywhere → both saves are rolled back
}
```

### Where to Put `@Transactional`

```java
@Service
@Transactional(readOnly = true)   // default: read-only for all methods (optimization)
public class EmployeeService {

    public List<Employee> getAll() {       // inherits readOnly = true
        return repo.findAll();
    }

    @Transactional                         // override: this method WRITES (not readOnly)
    public Employee create(Employee emp) {
        return repo.save(emp);
    }

    @Transactional
    public void raiseSalaries(String dept, double factor) {
        List<Employee> emps = repo.findByDepartment(dept);
        emps.forEach(e -> e.setSalary(e.getSalary() * factor));
        // No explicit save() needed — dirty checking detects changes within @Transactional
    }
}
```

### Dirty Checking (Automatic Updates)

Inside a `@Transactional` method, Hibernate tracks entity changes:

```java
@Transactional
public void promote(Long id) {
    Employee emp = repo.findById(id).get();   // loaded into persistence context
    emp.setSalary(emp.getSalary() * 1.2);     // modify in memory
    emp.setDepartment("Senior Engineering");
    // NO repo.save() call needed!
    // At transaction commit → Hibernate detects changes → generates UPDATE SQL
}
```

---

## 15. Pagination and Sorting

```java
// Repository — already supports pagination (from JpaRepository)
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    Page<Employee> findByDepartment(String dept, Pageable pageable);
}

// Service
public Page<Employee> getEmployees(int page, int size, String sortBy) {
    Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy).descending());
    return repo.findAll(pageable);
}
```

```java
// Controller
@GetMapping
public Page<Employee> list(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(defaultValue = "id") String sortBy
) {
    return service.getEmployees(page, size, sortBy);
}
```

**Response:**
```json
{
    "content": [...],
    "totalElements": 150,
    "totalPages": 8,
    "number": 0,
    "size": 20,
    "first": true,
    "last": false
}
```

---

## 16. Auditing — Created/Updated Timestamps

Auto-populate `createdAt` and `updatedAt` fields:

```java
@Entity
@EntityListeners(AuditingEntityListener.class)   // enables auditing
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

Enable auditing:
```java
@Configuration
@EnableJpaAuditing
public class JpaConfig { }
```

Now `createdAt` is set on INSERT, `updatedAt` on every UPDATE — automatically.

---

## 17. DTOs and Projections

### Interface-Based Projection (Return Subset of Fields)

```java
// Only fetch name and salary — not the entire entity
public interface EmployeeSummary {
    String getName();
    double getSalary();
}

public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    List<EmployeeSummary> findByDepartment(String department);
    // SQL: SELECT name, salary FROM employees WHERE department = ?
    // (only fetches needed columns — lighter than full entity)
}
```

### Class-Based DTO Projection

```java
public record EmployeeDTO(String name, String department, double salary) {}

@Query("SELECT new com.example.dto.EmployeeDTO(e.name, e.department, e.salary) FROM Employee e WHERE e.salary > :min")
List<EmployeeDTO> findHighPaidDTOs(@Param("min") double min);
```

---

## 18. Entity Lifecycle and Persistence Context

```
                  persist() / save()
  Transient ─────────────────────────► Managed (tracked by session)
  (new, not in DB)                     (changes auto-detected)
                                           │           ▲
                             remove()      │           │ merge() / save()
                                           ▼           │
                                       Removed      Detached
                                                    (session closed — no tracking)
```

| State | Description | `repo.save()` does |
|-------|-------------|-------------------|
| Transient | `new Employee()` — never saved | INSERT |
| Managed | Loaded from DB or just saved — changes tracked | UPDATE (if changed) |
| Detached | Was managed, but session/transaction ended | Merge then UPDATE |
| Removed | Marked for deletion | DELETE on commit |

---

## 19. Cascade and Orphan Removal

```java
@OneToMany(mappedBy = "department",
           cascade = CascadeType.ALL,     // persist/merge/remove propagates to children
           orphanRemoval = true)          // removing from list = DELETE from DB
private List<Employee> employees;
```

| Cascade Type | Effect |
|-------------|--------|
| `PERSIST` | Save parent → saves children too |
| `MERGE` | Update parent → updates children |
| `REMOVE` | Delete parent → deletes children |
| `ALL` | All of the above |

```java
// With cascade=ALL:
Department dept = new Department("IT");
dept.getEmployees().add(new Employee("Alice", 80000));
dept.getEmployees().add(new Employee("Bob", 75000));
departmentRepo.save(dept);   // one call → saves department + 2 employees

// With orphanRemoval=true:
dept.getEmployees().remove(0);   // removing from list → DELETE from DB
departmentRepo.save(dept);
```

---

## 20. Enums, Embedded Objects, and Custom Types

### Enums

```java
public enum Status { ACTIVE, INACTIVE, SUSPENDED }

@Enumerated(EnumType.STRING)     // stores "ACTIVE" in DB (readable, safe)
private Status status;

// @Enumerated(EnumType.ORDINAL) // stores 0, 1, 2 (fragile — DON'T USE)
```

### Embedded Objects (Value Objects)

```java
@Embeddable
public class Address {
    private String street;
    private String city;
    private String zipCode;
}

@Entity
public class Employee {
    @Embedded
    private Address address;   // fields stored in employees table (not a separate table)
}
// Table: employees (id, name, street, city, zip_code) — flattened
```

---

## 21. Common Errors and Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `LazyInitializationException` | Accessing lazy field after transaction ends | Use `JOIN FETCH`, `@EntityGraph`, or `@Transactional` on the calling method |
| `TransientPropertyValueException` | Saving entity with unsaved reference | Save the referenced entity first, or add `cascade = PERSIST` |
| `DataIntegrityViolationException` | Unique constraint or NOT NULL violated | Validate data before saving, handle exception |
| `No default constructor` | Missing no-arg constructor on entity | Add `public Employee() {}` |
| `detached entity passed to persist` | Calling save on detached entity with set ID | Use `merge()` or let Spring Data handle it (just call `save()`) |
| N+1 queries (slow) | Lazy loading in loops | `JOIN FETCH` or `@EntityGraph` |
| `MultipleBagFetchException` | Two `EAGER` `List` fields in one entity | Change one to `Set`, or use `@BatchSize` |

---

## 22. Best Practices

| Practice | Why |
|----------|-----|
| Use `LAZY` fetch for all relationships | Avoid loading entire object graph |
| Use `JOIN FETCH` or `@EntityGraph` when you need related data | Fix N+1 |
| Put `@Transactional` on service layer, not repository | Service orchestrates multiple repo calls |
| Use `readOnly = true` for read methods | Performance optimization (Hibernate skips dirty checking) |
| Return DTOs from APIs, not entities | Don't expose internal DB structure |
| Use `ddl-auto=validate` in production | Manage schema with Flyway/Liquibase |
| Override `equals()`/`hashCode()` using business key (not ID) | Collections work correctly with detached entities |
| Prefer `Set` over `List` for `@ManyToMany` | Avoids Hibernate "bag" issues |
| Use `@Version` for optimistic locking | Prevent lost updates in concurrent access |
| Index frequently queried columns | `@Table(indexes = @Index(...))` |

### When to Use What

| Need | Use |
|------|-----|
| Simple CRUD | `JpaRepository` methods (findById, save, delete) |
| Filter by fields | Derived query methods (findByStatusAndDept) |
| Complex queries | `@Query` with JPQL |
| Database-specific features | `@Query(nativeQuery = true)` |
| Dynamic queries (optional filters) | Criteria API or Specifications |
| Bulk operations (update 10,000 rows) | `@Modifying` + `@Query` (bypasses entity loading) |
| Read-heavy, rarely changing data | Second-level cache |


---

## 23. JPA Specifications — Composable Dynamic Queries

### What Are Specifications?

Specifications are Spring Data's answer to dynamic, composable queries. Each Specification is a single filter condition. You combine them with `.and()` / `.or()` — like building LINQ queries piece by piece.

```java
// A Specification = one filter condition (reusable building block)
Specification<Employee> isActive = (root, query, cb) -> cb.isTrue(root.get("active"));
Specification<Employee> highPaid = (root, query, cb) -> cb.greaterThan(root.get("salary"), 80000);

// Compose: active AND high-paid
Specification<Employee> combined = isActive.and(highPaid);

// Execute
List<Employee> results = repository.findAll(combined);
```

### Setup

Your repository must extend `JpaSpecificationExecutor<T>`:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long>,
                                            JpaSpecificationExecutor<Employee> {
    // Adds:
    // List<T> findAll(Specification<T> spec)
    // Page<T> findAll(Specification<T> spec, Pageable pageable)
    // long count(Specification<T> spec)
    // boolean exists(Specification<T> spec)
    // Optional<T> findOne(Specification<T> spec)
}
```

### Understanding the Specification Interface

```java
// The interface you implement:
@FunctionalInterface
public interface Specification<T> {
    Predicate toPredicate(Root<T> root, CriteriaQuery<?> query, CriteriaBuilder cb);
}

// root   = the entity (like "e" in "SELECT e FROM Employee e") — access fields
// query  = the overall query (for subqueries, distinct, group by)
// cb     = CriteriaBuilder — factory for conditions (equal, like, greaterThan, etc.)
// return = a Predicate (a WHERE condition)
```

### Step 1: Define Individual Specs (Reusable Filters)

```java
public class EmployeeSpecs {

    // Exact match
    public static Specification<Employee> hasDepartment(String department) {
        return (root, query, cb) -> cb.equal(root.get("department"), department);
    }

    // Greater than
    public static Specification<Employee> salaryGreaterThan(double min) {
        return (root, query, cb) -> cb.greaterThan(root.get("salary"), min);
    }

    // Less than
    public static Specification<Employee> salaryLessThan(double max) {
        return (root, query, cb) -> cb.lessThan(root.get("salary"), max);
    }

    // Between
    public static Specification<Employee> salaryBetween(double min, double max) {
        return (root, query, cb) -> cb.between(root.get("salary"), min, max);
    }

    // LIKE (case-insensitive)
    public static Specification<Employee> nameContains(String keyword) {
        return (root, query, cb) ->
            cb.like(cb.lower(root.get("name")), "%" + keyword.toLowerCase() + "%");
    }

    // Boolean check
    public static Specification<Employee> isActive() {
        return (root, query, cb) -> cb.isTrue(root.get("active"));
    }

    // Date comparison
    public static Specification<Employee> hiredAfter(LocalDate date) {
        return (root, query, cb) -> cb.greaterThan(root.get("hireDate"), date);
    }

    // IN clause
    public static Specification<Employee> inDepartments(List<String> departments) {
        return (root, query, cb) -> root.get("department").in(departments);
    }

    // IS NULL
    public static Specification<Employee> hasNoManager() {
        return (root, query, cb) -> cb.isNull(root.get("manager"));
    }

    // Relationship field (JOIN)
    public static Specification<Employee> departmentNameIs(String deptName) {
        return (root, query, cb) -> {
            var join = root.join("department");   // JOIN departments table
            return cb.equal(join.get("name"), deptName);
        };
    }
}
```

### Step 2: Compose Dynamically (The Power)

```java
@Service
public class EmployeeSearchService {
    private final EmployeeRepository repo;

    public Page<Employee> search(EmployeeSearchRequest request, Pageable pageable) {

        Specification<Employee> spec = Specification.where(null);   // start with "match all"

        // Conditionally add filters (only if parameter is provided)
        if (request.getDepartment() != null) {
            spec = spec.and(EmployeeSpecs.hasDepartment(request.getDepartment()));
        }
        if (request.getMinSalary() != null) {
            spec = spec.and(EmployeeSpecs.salaryGreaterThan(request.getMinSalary()));
        }
        if (request.getMaxSalary() != null) {
            spec = spec.and(EmployeeSpecs.salaryLessThan(request.getMaxSalary()));
        }
        if (request.getKeyword() != null) {
            spec = spec.and(EmployeeSpecs.nameContains(request.getKeyword()));
        }
        if (request.getActiveOnly() != null && request.getActiveOnly()) {
            spec = spec.and(EmployeeSpecs.isActive());
        }
        if (request.getHiredAfter() != null) {
            spec = spec.and(EmployeeSpecs.hiredAfter(request.getHiredAfter()));
        }

        return repo.findAll(spec, pageable);
    }
}
```

### Step 3: Complex Compositions (AND + OR)

```java
// (department = 'IT' OR department = 'Engineering') AND salary > 70000 AND active = true
Specification<Employee> spec = Specification
    .where(EmployeeSpecs.hasDepartment("IT").or(EmployeeSpecs.hasDepartment("Engineering")))
    .and(EmployeeSpecs.salaryGreaterThan(70000))
    .and(EmployeeSpecs.isActive());
```

```java
// NOT inactive
Specification<Employee> notInactive = Specification.not(
    (root, query, cb) -> cb.isFalse(root.get("active"))
);

// Combine with negation
spec = spec.and(Specification.not(EmployeeSpecs.hasNoManager()));
```

### Step 4: Specs with JOINs (Relationships)

```java
// Employees in a department whose manager's name is "Alice"
public static Specification<Employee> managerNameIs(String managerName) {
    return (root, query, cb) -> {
        var deptJoin = root.join("department");                    // JOIN department
        var managerJoin = deptJoin.join("manager");                // JOIN manager
        return cb.equal(managerJoin.get("name"), managerName);
    };
}

// Employees who have at least one project with status 'ACTIVE'
public static Specification<Employee> hasActiveProject() {
    return (root, query, cb) -> {
        var projectJoin = root.join("projects");   // JOIN projects
        query.distinct(true);                       // avoid duplicates from JOIN
        return cb.equal(projectJoin.get("status"), "ACTIVE");
    };
}
```

### Step 5: Specs with Subqueries

```java
// Employees whose salary is above the department average
public static Specification<Employee> aboveDepartmentAverage() {
    return (root, query, cb) -> {
        // Subquery: SELECT AVG(e2.salary) FROM Employee e2 WHERE e2.department = e.department
        var subquery = query.subquery(Double.class);
        var subRoot = subquery.from(Employee.class);
        subquery.select(cb.avg(subRoot.get("salary")));
        subquery.where(cb.equal(subRoot.get("department"), root.get("department")));

        return cb.greaterThan(root.get("salary"), subquery);
    };
}
```

### Tradeoffs

| Pros | Cons |
|------|------|
| Composable — build queries from small reusable pieces | Not compile-time type-safe (field names are strings) |
| Perfect for search/filter APIs with optional parameters | Slightly verbose for simple static queries |
| Works with pagination and sorting out of the box | JOINs and subqueries require more knowledge |
| No extra dependencies | IDE can't auto-complete field names |
| Spring Data native — no setup beyond the interface | Can get complex for very advanced queries |

---

## 24. Criteria API — Programmatic Query Building

### What Is It?

The Criteria API is JPA's standard for building queries programmatically in Java code — no query strings. Specifications are actually a thin wrapper around it.

### Core Components

```java
EntityManager em;   // injected — the JPA session

CriteriaBuilder cb = em.getCriteriaBuilder();    // factory for predicates, expressions
CriteriaQuery<T> query = cb.createQuery(T.class); // the query itself
Root<T> root = query.from(T.class);              // the FROM clause (the entity)
```

```
CriteriaBuilder cb    → creates conditions (equal, like, gt, lt, and, or)
CriteriaQuery query   → represents SELECT ... FROM ... WHERE ... ORDER BY
Root<T> root          → the entity ("e" in "FROM Employee e") — access fields
Join<T,R> join        → JOINed entity
Predicate             → a condition (the WHERE clause pieces)
```

### Basic Examples

#### Simple SELECT with WHERE

```java
@Repository
public class EmployeeCustomRepo {

    @PersistenceContext
    private EntityManager em;

    // SELECT * FROM employees WHERE department = 'IT' AND salary > 60000
    public List<Employee> findITHighPaid() {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Employee> cq = cb.createQuery(Employee.class);
        Root<Employee> root = cq.from(Employee.class);

        Predicate deptFilter = cb.equal(root.get("department"), "IT");
        Predicate salaryFilter = cb.greaterThan(root.get("salary"), 60000.0);

        cq.where(cb.and(deptFilter, salaryFilter));
        cq.orderBy(cb.desc(root.get("salary")));

        return em.createQuery(cq).getResultList();
    }
}
```

#### Dynamic Filters (Like Specifications but Manual)

```java
public List<Employee> search(String dept, Double minSalary, Double maxSalary,
                             String name, Boolean active) {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Employee> cq = cb.createQuery(Employee.class);
    Root<Employee> root = cq.from(Employee.class);

    List<Predicate> predicates = new ArrayList<>();

    if (dept != null)
        predicates.add(cb.equal(root.get("department"), dept));
    if (minSalary != null)
        predicates.add(cb.greaterThanOrEqualTo(root.get("salary"), minSalary));
    if (maxSalary != null)
        predicates.add(cb.lessThanOrEqualTo(root.get("salary"), maxSalary));
    if (name != null)
        predicates.add(cb.like(cb.lower(root.get("name")), "%" + name.toLowerCase() + "%"));
    if (active != null)
        predicates.add(cb.equal(root.get("active"), active));

    cq.where(predicates.toArray(new Predicate[0]));
    cq.orderBy(cb.desc(root.get("salary")));

    return em.createQuery(cq)
             .setFirstResult(0)     // offset
             .setMaxResults(20)     // limit
             .getResultList();
}
```

#### Aggregations (GROUP BY, HAVING, COUNT, AVG)

```java
// SELECT department, COUNT(*), AVG(salary) FROM employees
// GROUP BY department HAVING COUNT(*) > 5
public List<Object[]> departmentStats() {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Object[]> cq = cb.createQuery(Object[].class);
    Root<Employee> root = cq.from(Employee.class);

    cq.multiselect(
        root.get("department"),          // GROUP BY column
        cb.count(root),                  // COUNT(*)
        cb.avg(root.get("salary"))       // AVG(salary)
    );
    cq.groupBy(root.get("department"));
    cq.having(cb.gt(cb.count(root), 5L));   // HAVING COUNT(*) > 5
    cq.orderBy(cb.desc(cb.avg(root.get("salary"))));

    return em.createQuery(cq).getResultList();
}
```

#### JOINs

```java
// SELECT e FROM Employee e JOIN e.department d WHERE d.name = 'Engineering'
public List<Employee> findByDepartmentName(String deptName) {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Employee> cq = cb.createQuery(Employee.class);
    Root<Employee> root = cq.from(Employee.class);

    Join<Employee, Department> deptJoin = root.join("department");   // INNER JOIN
    // For LEFT JOIN: root.join("department", JoinType.LEFT)

    cq.where(cb.equal(deptJoin.get("name"), deptName));
    return em.createQuery(cq).getResultList();
}
```

#### Subquery

```java
// Employees earning above average
public List<Employee> aboveAverage() {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Employee> cq = cb.createQuery(Employee.class);
    Root<Employee> root = cq.from(Employee.class);

    // Subquery: SELECT AVG(salary) FROM employees
    Subquery<Double> sub = cq.subquery(Double.class);
    Root<Employee> subRoot = sub.from(Employee.class);
    sub.select(cb.avg(subRoot.get("salary")));

    cq.where(cb.greaterThan(root.get("salary"), sub));
    return em.createQuery(cq).getResultList();
}
```

#### SELECT INTO DTO (Constructor Expression)

```java
// Select specific fields into a DTO (not the full entity)
public List<EmployeeDTO> findDTOs(String dept) {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<EmployeeDTO> cq = cb.createQuery(EmployeeDTO.class);
    Root<Employee> root = cq.from(Employee.class);

    cq.select(cb.construct(EmployeeDTO.class,       // maps to DTO constructor
        root.get("name"),
        root.get("department"),
        root.get("salary")
    ));
    cq.where(cb.equal(root.get("department"), dept));
    return em.createQuery(cq).getResultList();
}
```

#### UPDATE and DELETE (Criteria)

```java
// UPDATE employees SET salary = salary * 1.1 WHERE department = 'IT'
public int raiseSalaries(String dept) {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaUpdate<Employee> update = cb.createCriteriaUpdate(Employee.class);
    Root<Employee> root = update.from(Employee.class);

    update.set("salary", cb.prod(root.get("salary"), 1.1));
    update.where(cb.equal(root.get("department"), dept));

    return em.createQuery(update).executeUpdate();
}

// DELETE FROM employees WHERE active = false
public int deleteInactive() {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaDelete<Employee> delete = cb.createCriteriaDelete(Employee.class);
    Root<Employee> root = delete.from(Employee.class);

    delete.where(cb.isFalse(root.get("active")));
    return em.createQuery(delete).executeUpdate();
}
```

### CriteriaBuilder Methods Reference

| Method | SQL | Example |
|--------|-----|---------|
| `cb.equal(x, val)` | `x = val` | `cb.equal(root.get("dept"), "IT")` |
| `cb.notEqual(x, val)` | `x != val` | |
| `cb.greaterThan(x, val)` | `x > val` | `cb.greaterThan(root.get("salary"), 50000)` |
| `cb.lessThan(x, val)` | `x < val` | |
| `cb.between(x, a, b)` | `x BETWEEN a AND b` | |
| `cb.like(x, pattern)` | `x LIKE pattern` | `cb.like(root.get("name"), "%ali%")` |
| `cb.isNull(x)` | `x IS NULL` | |
| `cb.isNotNull(x)` | `x IS NOT NULL` | |
| `cb.isTrue(x)` / `cb.isFalse(x)` | `x = TRUE` / `x = FALSE` | |
| `cb.in(x)` | `x IN (...)` | `root.get("dept").in(list)` |
| `cb.and(p1, p2)` | `p1 AND p2` | |
| `cb.or(p1, p2)` | `p1 OR p2` | |
| `cb.not(p)` | `NOT p` | |
| `cb.count(x)` | `COUNT(x)` | |
| `cb.avg(x)` | `AVG(x)` | |
| `cb.sum(x)` | `SUM(x)` | |
| `cb.max(x)` / `cb.min(x)` | `MAX(x)` / `MIN(x)` | |
| `cb.lower(x)` / `cb.upper(x)` | `LOWER(x)` / `UPPER(x)` | |
| `cb.concat(x, y)` | `CONCAT(x, y)` | |
| `cb.substring(x, from, len)` | `SUBSTRING(x, from, len)` | |
| `cb.prod(x, val)` | `x * val` | For UPDATE: `cb.prod(root.get("salary"), 1.1)` |

### Tradeoffs

| Pros | Cons |
|------|------|
| JPA standard — works with any JPA provider | Very verbose (5x more code than JPQL) |
| Dynamic queries (conditional WHERE) | Field names are strings (no compile-time safety) |
| No string-based queries (no typo risk in SQL keywords) | Hard to read — "what query is this?" requires careful study |
| Full power: subqueries, aggregations, CTEs | Steep learning curve |
| Supports UPDATE/DELETE (not just SELECT) | IDE support is limited (no auto-complete on field names) |

**When to use:** Only when Specifications don't give you enough control (aggregations, subqueries, multi-select DTOs, updates). For simple dynamic filters, prefer Specifications.

---

## 25. QueryDSL — Type-Safe Fluent Queries

### What Is It?

QueryDSL is a third-party library that generates "Q-classes" from your entities at compile time — giving you fully type-safe, auto-completable, fluent query building. It's the closest Java gets to LINQ.

### Setup

```xml
<!-- pom.xml dependencies -->
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-jpa</artifactId>
    <classifier>jakarta</classifier>
    <version>5.1.0</version>
</dependency>
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-apt</artifactId>
    <classifier>jakarta</classifier>
    <version>5.1.0</version>
    <scope>provided</scope>
</dependency>

<!-- Annotation processor — generates Q-classes during compilation -->
<plugin>
    <groupId>com.mysema.maven</groupId>
    <artifactId>apt-maven-plugin</artifactId>
    <version>1.1.3</version>
    <executions>
        <execution>
            <goals><goal>process</goal></goals>
            <configuration>
                <outputDirectory>target/generated-sources/java</outputDirectory>
                <processor>com.querydsl.apt.jpa.JPAAnnotationProcessor</processor>
            </configuration>
        </execution>
    </executions>
</plugin>
```

After `mvn compile`, QueryDSL generates a `QEmployee` class from your `Employee` entity:

```java
// Generated automatically — DO NOT EDIT
public class QEmployee extends EntityPathBase<Employee> {
    public final NumberPath<Long> id = createNumber("id", Long.class);
    public final StringPath name = createString("name");
    public final StringPath department = createString("department");
    public final NumberPath<Double> salary = createNumber("salary", Double.class);
    public final BooleanPath active = createBoolean("active");
    public final DatePath<LocalDate> hireDate = createDate("hireDate", LocalDate.class);
    // ... all fields become type-safe paths
}
```

### Repository Setup

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long>,
                                            QuerydslPredicateExecutor<Employee> {
    // Adds: findAll(Predicate), findOne(Predicate), count(Predicate), exists(Predicate)
}
```

### Basic Queries (Fluent, Type-Safe)

```java
QEmployee emp = QEmployee.employee;   // the generated Q-class

// Simple filter
List<Employee> itEmployees = repo.findAll(emp.department.eq("IT"));

// Multiple conditions
List<Employee> results = repo.findAll(
    emp.department.eq("IT")
       .and(emp.salary.gt(60000))
       .and(emp.active.isTrue())
);

// String operations
List<Employee> found = repo.findAll(
    emp.name.containsIgnoreCase("ali")
       .or(emp.name.startsWithIgnoreCase("bob"))
);

// IN clause
List<Employee> inDepts = repo.findAll(
    emp.department.in("IT", "Engineering", "Finance")
);

// Between
List<Employee> salaryRange = repo.findAll(
    emp.salary.between(50000, 100000)
);

// Date comparisons
List<Employee> recentHires = repo.findAll(
    emp.hireDate.after(LocalDate.of(2023, 1, 1))
);

// NULL checks
List<Employee> noManager = repo.findAll(emp.manager.isNull());

// Pagination
Page<Employee> page = repo.findAll(
    emp.department.eq("IT").and(emp.active.isTrue()),
    PageRequest.of(0, 20, Sort.by("salary").descending())
);
```

### Advanced: JPAQueryFactory (Full Power)

For JOINs, subqueries, aggregations, and projections — use `JPAQueryFactory`:

```java
@Repository
public class EmployeeQueryRepo {

    private final JPAQueryFactory queryFactory;

    public EmployeeQueryRepo(EntityManager em) {
        this.queryFactory = new JPAQueryFactory(em);
    }

    // SELECT with JOIN
    public List<Employee> findByDepartmentName(String deptName) {
        QEmployee emp = QEmployee.employee;
        QDepartment dept = QDepartment.department;

        return queryFactory
            .selectFrom(emp)
            .join(emp.department, dept)
            .where(dept.name.eq(deptName))
            .orderBy(emp.salary.desc())
            .fetch();
    }

    // Aggregation: department stats
    public List<Tuple> departmentStats() {
        QEmployee emp = QEmployee.employee;

        return queryFactory
            .select(emp.department, emp.count(), emp.salary.avg())
            .from(emp)
            .groupBy(emp.department)
            .having(emp.count().gt(5))
            .orderBy(emp.salary.avg().desc())
            .fetch();
    }

    // Subquery: above average salary
    public List<Employee> aboveAverage() {
        QEmployee emp = QEmployee.employee;
        QEmployee sub = new QEmployee("sub");

        return queryFactory
            .selectFrom(emp)
            .where(emp.salary.gt(
                JPAExpressions
                    .select(sub.salary.avg())
                    .from(sub)
            ))
            .fetch();
    }

    // DTO projection
    public List<EmployeeDTO> findDTOs(String dept) {
        QEmployee emp = QEmployee.employee;

        return queryFactory
            .select(Projections.constructor(EmployeeDTO.class,
                emp.name, emp.department, emp.salary))
            .from(emp)
            .where(emp.department.eq(dept))
            .fetch();
    }

    // Dynamic search (composable — like LINQ)
    public List<Employee> search(String dept, Double minSalary, String keyword, Boolean active) {
        QEmployee emp = QEmployee.employee;

        BooleanBuilder builder = new BooleanBuilder();   // dynamic predicate builder

        if (dept != null)       builder.and(emp.department.eq(dept));
        if (minSalary != null)  builder.and(emp.salary.goe(minSalary));
        if (keyword != null)    builder.and(emp.name.containsIgnoreCase(keyword));
        if (active != null)     builder.and(emp.active.eq(active));

        return queryFactory
            .selectFrom(emp)
            .where(builder)
            .orderBy(emp.salary.desc())
            .limit(20)
            .fetch();
    }

    // UPDATE
    public long raiseSalaries(String dept, double factor) {
        QEmployee emp = QEmployee.employee;

        return queryFactory
            .update(emp)
            .set(emp.salary, emp.salary.multiply(factor))
            .where(emp.department.eq(dept))
            .execute();
    }

    // DELETE
    public long deleteInactive() {
        QEmployee emp = QEmployee.employee;

        return queryFactory
            .delete(emp)
            .where(emp.active.isFalse())
            .execute();
    }

    // Pagination
    public Page<Employee> searchPaged(BooleanBuilder predicate, Pageable pageable) {
        QEmployee emp = QEmployee.employee;

        List<Employee> content = queryFactory
            .selectFrom(emp)
            .where(predicate)
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .orderBy(emp.salary.desc())
            .fetch();

        long total = queryFactory
            .select(emp.count())
            .from(emp)
            .where(predicate)
            .fetchOne();

        return new PageImpl<>(content, pageable, total);
    }
}
```

### BooleanBuilder — Dynamic Queries Made Easy

```java
QEmployee emp = QEmployee.employee;
BooleanBuilder where = new BooleanBuilder();

// Add conditions only if parameters are non-null
if (department != null)  where.and(emp.department.eq(department));
if (minSalary != null)   where.and(emp.salary.goe(minSalary));
if (maxSalary != null)   where.and(emp.salary.loe(maxSalary));
if (name != null)        where.and(emp.name.containsIgnoreCase(name));
if (active != null)      where.and(emp.active.eq(active));
if (depts != null)       where.and(emp.department.in(depts));

List<Employee> results = queryFactory.selectFrom(emp).where(where).fetch();
```

### Tradeoffs

| Pros | Cons |
|------|------|
| Fully type-safe — compile-time errors for typos | Requires build plugin (annotation processor) |
| IDE auto-complete on all fields | Extra dependency (third-party, not JPA standard) |
| Most readable fluent API (closest to LINQ) | Generated Q-classes can confuse beginners |
| Powerful: JOINs, subqueries, projections, aggregations | Build setup complexity (especially with Gradle) |
| `BooleanBuilder` for dynamic queries is clean | Slightly slower compile (generates code) |
| Catches field name changes at compile time | Less community support than Specifications |

---

## 26. Comparing All Three — When to Use What

### Same Query, Three Ways

**Task:** Find active employees in IT department earning above 70k, sorted by salary descending, page 1 of 20.

```java
// ═══ SPECIFICATION ═══
Specification<Employee> spec = EmployeeSpecs.hasDepartment("IT")
    .and(EmployeeSpecs.salaryGreaterThan(70000))
    .and(EmployeeSpecs.isActive());
Page<Employee> results = repo.findAll(spec, PageRequest.of(0, 20, Sort.by("salary").descending()));


// ═══ CRITERIA API ═══
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Employee> cq = cb.createQuery(Employee.class);
Root<Employee> root = cq.from(Employee.class);
cq.where(cb.and(
    cb.equal(root.get("department"), "IT"),
    cb.greaterThan(root.get("salary"), 70000.0),
    cb.isTrue(root.get("active"))
));
cq.orderBy(cb.desc(root.get("salary")));
List<Employee> results = em.createQuery(cq).setFirstResult(0).setMaxResults(20).getResultList();


// ═══ QUERYDSL ═══
QEmployee emp = QEmployee.employee;
Page<Employee> results = repo.findAll(
    emp.department.eq("IT").and(emp.salary.gt(70000)).and(emp.active.isTrue()),
    PageRequest.of(0, 20, Sort.by("salary").descending())
);
```

### Decision Matrix

| Factor | Specification | Criteria API | QueryDSL |
|--------|:---:|:---:|:---:|
| Lines of code | Medium | High (verbose) | Low (fluent) |
| Type safety | ✗ (string field names) | ✗ (string field names) | ✓ (compile-time) |
| IDE auto-complete | ✗ | ✗ | ✓ |
| Extra dependencies | None | None | Yes (querydsl + APT plugin) |
| Learning curve | Low | High | Medium |
| Spring Data integration | Native (built-in) | Manual (EntityManager) | Native (QuerydslPredicateExecutor) |
| Composability | ✓ (and/or/not) | Manual (List\<Predicate\>) | ✓ (BooleanBuilder) |
| Aggregations (GROUP BY) | ✗ (limited) | ✓ | ✓ |
| Subqueries | Basic | ✓ | ✓ |
| DTO projections | ✗ | ✓ | ✓ |
| UPDATE/DELETE | ✗ | ✓ | ✓ |
| Pagination | Built-in (Pageable) | Manual (setFirst/setMax) | Built-in or manual |

### Recommendation

| Use Case | Best Choice |
|----------|-------------|
| Search/filter API with optional params | **Specification** (simplest, native to Spring Data) |
| Simple dynamic queries | **Specification** |
| Complex queries with aggregations/GROUP BY | **Criteria API** or **QueryDSL** |
| Need compile-time type safety | **QueryDSL** |
| Team values readability and IDE support | **QueryDSL** |
| Don't want extra dependencies | **Specification** or **Criteria API** |
| Bulk UPDATE/DELETE | **Criteria API** (or `@Query` with `@Modifying`) |
| Subqueries and CTEs | **Criteria API** or **QueryDSL** |
| Prototyping/small project | **Specification** (zero setup) |
| Large codebase with many query variations | **QueryDSL** (refactoring-safe) |

---


---

---
# Part 9: Building Production REST APIs
*Source: spring-boot-mvc.md (continued)*

---

> **Note:** Validation is covered comprehensively in Part 6, Sections 5-9.

## 1. Service Layer Pattern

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

> **Note:** Spring Data JPA basics are covered in Part 8 (from spring-data-jpa.md).

---

## 2. Full CRUD API — Putting It All Together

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

> **Note:** DTOs (Data Transfer Objects) are covered comprehensively in Part 6, Sections 1-4.

---

## 3. Pagination and Sorting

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

## 4. Filters and Interceptors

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

## 5. CORS (Cross-Origin Resource Sharing)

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

## 6. File Upload and Download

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

## 7. API Versioning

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

## 8. Testing REST APIs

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

---

# Part 10: Spring Boot Internals — Staff-Level Deep Dive
*Source: spring-boot-internals.md*

> **Prerequisites:** Parts 2-4 cover Spring Core and Spring Boot fundamentals at a beginner level. This part provides the internal mechanics and architecture details for experienced developers.

---

## 1. The Spring Foundation — IoC and DI

> **Note:** For beginner-level introduction to this topic, see Part 2. This section covers the internal mechanics.

### What Problem Does Spring Solve?

Spring is fundamentally an **Inversion of Control (IoC) container**. If you know .NET Core's `IServiceCollection` / `IServiceProvider`, you already understand the motivation: decouple object creation from object usage.

| .NET Core | Spring |
|-----------|--------|
| `IServiceCollection` | `BeanDefinitionRegistry` |
| `IServiceProvider` | `ApplicationContext` |
| `services.AddScoped<IFoo, Foo>()` | `@Component` / `@Bean` method |
| Constructor Injection | Constructor Injection (preferred) |
| `IOptions<T>` | `@ConfigurationProperties` |

### How DI Works Internally


Spring's DI is **not** based on a Service Locator. It uses a **BeanFactory** that:

1. **Scans** for bean definitions (via classpath scanning, `@Configuration` classes, or XML)
2. **Resolves** the dependency graph (topological sort)
3. **Instantiates** beans in the correct order
4. **Injects** dependencies via constructor, setter, or field injection
5. **Applies** post-processors (BeanPostProcessors) for cross-cutting behavior

```java
// This is equivalent to .NET's services.AddTransient<IGreeter, Greeter>()
@Component
public class Greeter implements IGreeter {
    private final MessageSource messageSource;

    // Constructor injection — Spring resolves MessageSource automatically
    public Greeter(MessageSource messageSource) {
        this.messageSource = messageSource;
    }
}
```

### Bean Scopes (vs .NET Lifetimes)

| .NET Core | Spring | Behavior |
|-----------|--------|----------|
| `Singleton` | `@Scope("singleton")` (default) | One instance per container |
| `Scoped` | `@Scope("request")` | One per HTTP request |
| `Transient` | `@Scope("prototype")` | New instance every time |
| — | `@Scope("session")` | One per HTTP session |
| — | `@Scope("application")` | One per `ServletContext` |
| — | `@Scope("websocket")` | One per WebSocket session |

Key difference: In .NET, `Scoped` is tied to the DI scope (usually a request, but also any scope you create with `CreateScope()`). Spring's `request` is always an HTTP request. In Spring, the default is **singleton** — one instance for the entire application lifecycle. This catches .NET developers off guard because mutable state in a singleton is shared across all requests.

### The BeanFactory Hierarchy

```
BeanFactory (interface)
  └── ListableBeanFactory
       └── ApplicationContext
            └── WebApplicationContext
                 └── AnnotationConfigServletWebServerApplicationContext
```

`BeanFactory` is the low-level container. `ApplicationContext` adds:
- Event publishing (`ApplicationEvent` — like .NET's `IMediator` pattern)
- Internationalization (`MessageSource`)
- Resource loading
- Environment abstraction (profiles, properties)

---

## 2. The ApplicationContext — Spring's Service Provider

> **Note:** For beginner-level introduction to this topic, see Part 2. This section covers the internal mechanics.

### What It Is

The `ApplicationContext` is the runtime container that holds all your beans. It's analogous to .NET's built `IServiceProvider`, but it does significantly more.


### Context Hierarchy

Spring supports parent-child context hierarchies. A child context can see beans in the parent, but not vice versa. This is used in:
- Spring MVC: Root context (services, repos) → Servlet context (controllers, view resolvers)
- Spring Cloud: Bootstrap context → Application context

```
Bootstrap ApplicationContext (Spring Cloud — config server props)
    └── Root ApplicationContext (your @SpringBootApplication)
         └── Servlet WebApplicationContext (DispatcherServlet beans)
```

### Context Initialization Sequence

1. **Create** the `ApplicationContext` (type depends on whether it's web, reactive, or plain)
2. **Load** `BeanDefinition` objects from:
   - `@ComponentScan` (classpath scanning)
   - `@Import` (explicit imports)
   - `@Bean` methods in `@Configuration` classes
   - `spring.factories` / `AutoConfiguration.imports` (auto-config)
3. **Invoke** `BeanFactoryPostProcessor` instances (modify bean definitions before instantiation)
4. **Instantiate** beans in dependency order
5. **Invoke** `BeanPostProcessor` instances (modify bean instances after creation)
6. **Publish** `ContextRefreshedEvent`

### Important: BeanFactoryPostProcessor vs BeanPostProcessor

| | BeanFactoryPostProcessor | BeanPostProcessor |
|---|---|---|
| When | After bean definitions loaded, before instantiation | After each bean instantiation |
| What it modifies | Bean definitions (metadata) | Bean instances |
| Example | `PropertySourcesPlaceholderConfigurer` resolving `${...}` | `AutowiredAnnotationBeanPostProcessor` performing injection |
| .NET analog | `IPostConfigureOptions<T>` (loosely) | Decorator pattern / middleware |

---

## 3. Bean Lifecycle — From Definition to Destruction

> **Note:** For beginner-level introduction to this topic, see Part 2. This section covers the internal mechanics.

Understanding the full bean lifecycle is critical for debugging startup issues and writing framework-level code.

### Complete Lifecycle (in order)

```
1.  BeanDefinition registered
2.  BeanFactoryPostProcessor.postProcessBeanFactory()     ← modify definitions
3.  Instantiation (constructor called)
4.  BeanPostProcessor.postProcessBeforeInitialization()   ← e.g., @PostConstruct detection
5.  @PostConstruct method
6.  InitializingBean.afterPropertiesSet()
7.  Custom init-method
8.  BeanPostProcessor.postProcessAfterInitialization()    ← e.g., AOP proxy creation
9.  Bean is ready for use
    ...
10. @PreDestroy method
11. DisposableBean.destroy()
12. Custom destroy-method
```

### .NET Equivalent Mapping

| Spring | .NET Core |
|--------|-----------|
| `@PostConstruct` | `IHostedService.StartAsync()` or constructor logic |
| `@PreDestroy` | `IDisposable.Dispose()` / `IAsyncDisposable` |
| `InitializingBean` | No direct equivalent (constructor suffices) |
| `BeanPostProcessor` | No direct equivalent (closest: `IServiceProviderFactory`) |


### Circular Dependencies

Spring can resolve circular dependencies for **setter/field injection** (using early reference exposure via a three-level cache), but NOT for constructor injection. Since Spring Boot 2.6+, circular dependencies are **prohibited by default**.

The three-level cache:
1. `singletonObjects` — fully initialized beans
2. `earlySingletonObjects` — partially initialized (dependencies not yet injected)
3. `singletonFactories` — ObjectFactory lambdas that produce early references

```java
// This will FAIL in Spring Boot 2.6+ (circular constructor dependency)
@Component
class A {
    A(B b) {}
}

@Component
class B {
    B(A a) {}
}
```

---

## 4. Spring Boot Auto-Configuration — The Magic Demystified

This is the most important section for understanding Spring Boot. Auto-configuration is what separates Spring Boot from plain Spring. It's analogous to .NET's `WebApplication.CreateBuilder()` which registers dozens of services for you — except Spring Boot's mechanism is far more extensible and pluggable.

### The Core Mechanism

When you annotate your class with `@SpringBootApplication`, you're combining three annotations:

```java
@SpringBootConfiguration      // This is a @Configuration class
@EnableAutoConfiguration       // ← THIS triggers auto-configuration
@ComponentScan                 // Scan current package + sub-packages
public class MyApplication { }
```

`@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`, which:

1. Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
   (In older versions: `META-INF/spring.factories`)
2. Gets a list of ~150+ auto-configuration class names
3. Filters them through `@Conditional` annotations
4. Only the ones whose conditions pass get loaded as `@Configuration` classes

### How spring.factories / AutoConfiguration.imports Works

Each Spring Boot starter JAR contains a file listing its auto-configuration classes:

```
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
```

This is a **Service Loader pattern** — the framework discovers extensions via classpath resources without compile-time coupling. The .NET equivalent would be if each NuGet package could automatically register its own services into `IServiceCollection` just by being on the classpath.

### Anatomy of an Auto-Configuration Class

```java
@AutoConfiguration(after = DataSourceAutoConfiguration.class)  // ordering
@ConditionalOnClass(DataSource.class)                          // only if JDBC is on classpath
@ConditionalOnProperty(prefix = "spring.datasource", name = "url")  // only if configured
@EnableConfigurationProperties(DataSourceProperties.class)      // bind properties
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean   // ← user can override by defining their own DataSource bean
    public DataSource dataSource(DataSourceProperties properties) {
        return DataSourceBuilder.create()
            .url(properties.getUrl())
            .username(properties.getUsername())
            .password(properties.getPassword())
            .build();
    }
}
```


### The Key Insight: @ConditionalOnMissingBean

This is the "escape hatch" pattern. Auto-configuration provides sensible defaults, but if you define your own bean of the same type, the auto-configured one backs off. This is how Spring Boot achieves "opinionated defaults with easy overrides."

In .NET terms: imagine if `builder.Services.AddDbContext()` checked whether you'd already registered a `DbContext` and skipped itself if you had.

### Auto-Configuration Ordering

Auto-configurations are ordered via:
- `@AutoConfiguration(before = ..., after = ...)` — explicit ordering
- `@AutoConfigureOrder` — numeric priority
- Alphabetical as tiebreaker

This matters because some configurations depend on beans created by others (e.g., JPA needs a DataSource).

---

## 5. The SpringApplication Boot Sequence

When you call `SpringApplication.run(MyApp.class, args)`, here's what happens internally. This is analogous to `WebApplication.CreateBuilder(args).Build().Run()` in .NET but with more extension points.

### Full Startup Sequence

```
1.  SpringApplication instance created
     ├── Detects application type (SERVLET, REACTIVE, or NONE)
     ├── Loads SpringApplicationRunListener instances (from spring.factories)
     └── Loads ApplicationContextInitializer instances

2.  run() called
     ├── Create & start StopWatch (timing)
     ├── Notify listeners: starting()
     ├── Parse command-line args → ApplicationArguments
     ├── Prepare Environment
     │    ├── Create ConfigurableEnvironment (system props, env vars)
     │    ├── Add application.properties / application.yml
     │    ├── Add command-line properties
     │    ├── Activate profiles
     │    └── Notify listeners: environmentPrepared()
     │
     ├── Print Banner (the ASCII art)
     │
     ├── Create ApplicationContext
     │    ├── SERVLET → AnnotationConfigServletWebServerApplicationContext
     │    ├── REACTIVE → AnnotationConfigReactiveWebServerApplicationContext
     │    └── NONE → AnnotationConfigApplicationContext
     │
     ├── Prepare Context
     │    ├── Apply ApplicationContextInitializers
     │    ├── Notify listeners: contextPrepared()
     │    ├── Register springApplicationArguments bean
     │    ├── Register springBootBanner bean
     │    ├── Load bean definitions (from your @SpringBootApplication class)
     │    └── Notify listeners: contextLoaded()
     │
     ├── Refresh Context (this is where most work happens)
     │    ├── Invoke BeanFactoryPostProcessors
     │    │    └── ConfigurationClassPostProcessor processes:
     │    │         ├── @ComponentScan → find @Component classes
     │    │         ├── @Import → import configurations
     │    │         ├── @ImportResource → XML configs
     │    │         └── @Bean methods
     │    ├── Register BeanPostProcessors
     │    ├── Initialize MessageSource
     │    ├── Initialize ApplicationEventMulticaster
     │    ├── onRefresh() → CREATE EMBEDDED WEB SERVER
     │    ├── Register listeners
     │    ├── Instantiate all non-lazy singleton beans
     │    └── Publish ContextRefreshedEvent
     │
     ├── Notify listeners: started()
     ├── Call ApplicationRunner / CommandLineRunner beans
     └── Notify listeners: ready()
```

### Extension Points During Boot

| Extension Point | When | Use Case |
|----------------|------|----------|
| `SpringApplicationRunListener` | Throughout boot | Custom progress reporting |
| `ApplicationContextInitializer` | Before context refresh | Add property sources, set profiles |
| `BeanFactoryPostProcessor` | After bean defs loaded | Modify bean definitions |
| `BeanPostProcessor` | After bean instantiation | Proxy beans, inject dependencies |
| `ApplicationRunner` | After context ready | Run startup logic |
| `CommandLineRunner` | After context ready | Same, but gets raw String[] args |
| `SmartLifecycle` | On context refresh/close | Manage lifecycle of background tasks |


### .NET Equivalent Mapping

| Spring Boot | .NET Core |
|-------------|-----------|
| `SpringApplication.run()` | `WebApplication.CreateBuilder().Build().Run()` |
| `SpringApplicationRunListener` | `IHostLifecycleNotification` (roughly) |
| `ApplicationContextInitializer` | `IHostBuilder.ConfigureServices()` lambdas |
| `ApplicationRunner` | `IHostedService.StartAsync()` |
| `application.properties` | `appsettings.json` |
| Profiles (`@Profile`) | `ASPNETCORE_ENVIRONMENT` |
| `ContextRefreshedEvent` | `IHostApplicationLifetime.ApplicationStarted` |

---

## 6. Condition Evaluation — @Conditional Internals

The `@Conditional` system is the brain of auto-configuration. It decides which beans and configurations are active.

### Built-in Conditions

| Annotation | Condition | Example |
|-----------|-----------|---------|
| `@ConditionalOnClass` | Class exists on classpath | `@ConditionalOnClass(DataSource.class)` |
| `@ConditionalOnMissingClass` | Class NOT on classpath | Exclude when lib present |
| `@ConditionalOnBean` | Bean of type exists in context | Chain configs |
| `@ConditionalOnMissingBean` | Bean NOT yet registered | Provide defaults |
| `@ConditionalOnProperty` | Property has specific value | Feature flags |
| `@ConditionalOnResource` | Classpath resource exists | `schema.sql` presence |
| `@ConditionalOnWebApplication` | Running as web app | Web-only beans |
| `@ConditionalOnExpression` | SpEL expression evaluates true | Complex conditions |

### How Conditions Are Evaluated Internally

1. `ConditionEvaluator` is invoked during `ConfigurationClassParser` processing
2. Each `@Conditional` annotation specifies a `Condition` class
3. The `Condition.matches(ConditionContext, AnnotatedTypeMetadata)` method is called
4. If ANY condition returns `false`, the entire configuration class (or bean method) is skipped

```java
// Custom condition example
public class OnProductionCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        String env = context.getEnvironment().getProperty("app.env");
        return "production".equals(env);
    }
}

@Configuration
@Conditional(OnProductionCondition.class)
public class ProductionOnlyConfig {
    // only loaded in production
}
```

### Debugging Auto-Configuration

Run your app with `--debug` flag or set `debug=true` in `application.properties`. This prints the **CONDITIONS EVALUATION REPORT** showing:
- **Positive matches** — conditions that passed (config was loaded)
- **Negative matches** — conditions that failed (config was skipped)
- **Exclusions** — explicitly excluded auto-configurations

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource' (OnClassCondition)

Negative matches:
-----------------
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
```

---

## 7. Embedded Server Architecture

One of Spring Boot's key innovations is embedding the server inside the application (vs deploying a WAR to an external Tomcat). This is now the standard in .NET too with Kestrel.

### How It Works


During the `onRefresh()` phase of context initialization:

1. `ServletWebServerApplicationContext` detects a `ServletWebServerFactory` bean
2. The factory (e.g., `TomcatServletWebServerFactory`) creates and configures the server
3. The `DispatcherServlet` is registered as a servlet
4. The server starts listening on the configured port

```java
// The auto-configuration that sets this up:
@AutoConfiguration
@ConditionalOnClass(Servlet.class)
@ConditionalOnWebApplication(type = Type.SERVLET)
public class ServletWebServerFactoryAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public TomcatServletWebServerFactory tomcatServletWebServerFactory() {
        return new TomcatServletWebServerFactory();
    }
}
```

### Available Embedded Servers

| Server | Dependency | Use Case |
|--------|-----------|----------|
| Tomcat | `spring-boot-starter-web` (default) | General purpose |
| Jetty | Replace Tomcat dep with `spring-boot-starter-jetty` | Async-heavy workloads |
| Undertow | Replace with `spring-boot-starter-undertow` | High-performance |
| Netty | `spring-boot-starter-webflux` (default for reactive) | Non-blocking reactive |

### Server Customization

```java
@Component
public class ServerCustomizer implements WebServerFactoryCustomizer<TomcatServletWebServerFactory> {
    @Override
    public void customize(TomcatServletWebServerFactory factory) {
        factory.setPort(9090);
        factory.addConnectorCustomizers(connector -> {
            connector.setMaxPostSize(10 * 1024 * 1024); // 10MB
        });
    }
}
```

### .NET Comparison

| Spring Boot | .NET Core |
|-------------|-----------|
| Tomcat/Jetty/Undertow (embedded) | Kestrel (embedded) |
| `TomcatServletWebServerFactory` | `KestrelServerOptions` |
| `server.port=8080` | `"Urls": "http://+:5000"` |
| `WebServerFactoryCustomizer` | `builder.WebHost.ConfigureKestrel()` |

---

## 8. Spring Boot Starters — Dependency Aggregation

Starters are curated dependency sets. They don't contain code — they're just POMs that pull in the right transitive dependencies and trigger the right auto-configurations.

### How Starters Work

```
spring-boot-starter-web
  ├── spring-boot-starter (core)
  │    ├── spring-boot
  │    ├── spring-boot-autoconfigure  ← auto-config classes live here
  │    ├── spring-core
  │    └── spring-boot-starter-logging (Logback)
  ├── spring-web
  ├── spring-webmvc
  ├── spring-boot-starter-tomcat
  │    └── tomcat-embed-core
  └── spring-boot-starter-json
       └── jackson-databind
```

When `spring-webmvc` is on the classpath → `WebMvcAutoConfiguration` passes its `@ConditionalOnClass(DispatcherServlet.class)` check → MVC gets configured automatically.

### .NET Comparison

This is like how `Microsoft.AspNetCore.App` is a metapackage that bundles MVC, Kestrel, routing, etc. The difference is Spring's approach is more granular — you pick exactly which starters you want.

---

## 9. Externalized Configuration & Property Resolution

Spring Boot's configuration system is more layered than .NET's. It uses a **PropertySource hierarchy** with well-defined precedence.

### Property Source Precedence (highest to lowest)

```
1.  Command-line arguments (--server.port=9090)
2.  SPRING_APPLICATION_JSON (inline JSON)
3.  ServletConfig/ServletContext parameters
4.  JNDI attributes
5.  Java System properties (System.getProperties())
6.  OS environment variables
7.  Profile-specific application-{profile}.properties
8.  application.properties / application.yml
9.  @PropertySource annotations
10. Default properties (SpringApplication.setDefaultProperties())
```


### Relaxed Binding

Spring Boot supports **relaxed binding** for property names:

```properties
# All of these resolve to the same property:
spring.datasource.url
spring.datasource.URL
SPRING_DATASOURCE_URL        # OS env var style
spring.data-source.url       # kebab-case
spring.data_source.url       # underscore
```

### @ConfigurationProperties — Type-Safe Configuration

This is the Spring equivalent of .NET's `IOptions<T>` pattern:

```java
@ConfigurationProperties(prefix = "app.mail")
public class MailProperties {
    private String host;
    private int port = 587;
    private boolean ssl = true;
    private List<String> recipients = new ArrayList<>();
    // getters + setters (or use records in newer versions)
}

// application.yml
// app:
//   mail:
//     host: smtp.example.com
//     port: 465
//     ssl: true
//     recipients:
//       - admin@example.com
//       - ops@example.com
```

Internally, `ConfigurationPropertiesBindingPostProcessor` (a `BeanPostProcessor`) uses the **Binder API** to bind environment properties to your POJO fields, handling type conversion, nested objects, collections, and validation (`@Validated`).

### Profiles

Profiles are the equivalent of .NET's `ASPNETCORE_ENVIRONMENT`:

```java
@Configuration
@Profile("production")
public class ProductionDataSourceConfig {
    @Bean
    public DataSource dataSource() {
        // production HikariCP pool
    }
}

@Configuration
@Profile("dev")
public class DevDataSourceConfig {
    @Bean
    public DataSource dataSource() {
        // H2 in-memory for local dev
    }
}
```

Activated via: `spring.profiles.active=production` (property, env var, or CLI arg).

### .NET Comparison

| Spring Boot | .NET Core |
|-------------|-----------|
| `application.properties` | `appsettings.json` |
| `application-{profile}.properties` | `appsettings.{Environment}.json` |
| `@ConfigurationProperties` | `IOptions<T>` / `IOptionsSnapshot<T>` |
| `@Value("${prop}")` | `IConfiguration["prop"]` |
| Profiles | `ASPNETCORE_ENVIRONMENT` |
| `Environment` abstraction | `IConfiguration` + `IHostEnvironment` |

---

## 10. AOP and Proxying — How Cross-Cutting Concerns Work

Spring AOP is how `@Transactional`, `@Cacheable`, `@Async`, `@Retryable`, and security annotations work. There's no direct equivalent in .NET Core — the closest is middleware + action filters, but Spring AOP is more general.

### How @Transactional Actually Works

When you put `@Transactional` on a method, here's what's really happening:

1. At startup, `BeanPostProcessor` detects `@Transactional` on your class/method
2. It wraps your bean in a **proxy** (either JDK dynamic proxy or CGLIB subclass)
3. At runtime, calls go through the proxy → interceptor → your actual method

```
Caller → Proxy (TransactionInterceptor) → Your Bean Method
              │                                    │
              ├─ Open transaction                   │
              ├─ Call real method ──────────────────┘
              ├─ If success: commit
              └─ If exception: rollback
```

### Two Proxy Strategies

| Strategy | How | When |
|----------|-----|------|
| JDK Dynamic Proxy | Implements same interfaces as your bean | Bean implements an interface |
| CGLIB Proxy | Generates subclass of your bean | No interface (default since Spring Boot 2.0) |


### The Self-Invocation Trap

This is the #1 AOP gotcha that catches everyone:

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder(Order order) {
        // This DOES run in a transaction (called from outside)
        saveOrder(order);
        notifyCustomer(order);  // ← This does NOT get its own transaction!
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void notifyCustomer(Order order) {
        // When called from placeOrder(), the proxy is BYPASSED
        // because it's a self-invocation (this.notifyCustomer())
    }
}
```

Why? The proxy intercepts calls from *outside* the bean. Internal method calls go directly to `this`, bypassing the proxy entirely. Solutions:
- Inject the bean into itself (`@Lazy private OrderService self;`)
- Extract to a separate bean
- Use AspectJ compile-time weaving (rare in practice)

### AOP Concepts Mapped to .NET

| Spring AOP | .NET Equivalent |
|-----------|-----------------|
| `@Aspect` | No direct equivalent (closest: Action Filters, Middleware) |
| `@Before` / `@After` / `@Around` advice | `IActionFilter.OnActionExecuting/Executed` |
| Pointcut expressions | Attribute-based routing + filter scope |
| `@Transactional` | No built-in equivalent (EF uses `DbContext.SaveChanges()` pattern) |
| CGLIB proxy | `DispatchProxy` / Castle.Core `DynamicProxy` |

### Transaction Propagation

| Propagation | Behavior |
|-------------|----------|
| `REQUIRED` (default) | Join existing tx, or create new |
| `REQUIRES_NEW` | Suspend current tx, create new |
| `NESTED` | Create savepoint within existing tx |
| `SUPPORTS` | Run in tx if one exists, otherwise non-tx |
| `NOT_SUPPORTED` | Suspend current tx, run non-tx |
| `MANDATORY` | Must have existing tx or throw |
| `NEVER` | Must NOT have tx or throw |

---

## 11. Spring MVC Request Lifecycle

This is the equivalent of the ASP.NET Core middleware pipeline + MVC pipeline.

### Full Request Flow

```
HTTP Request
  │
  ▼
[Servlet Container (Tomcat)]
  │
  ▼
[Filter Chain]   ← Like .NET Middleware pipeline
  │  ├── CharacterEncodingFilter
  │  ├── SecurityFilterChain (Spring Security)
  │  ├── CorsFilter
  │  └── ... (ordered)
  │
  ▼
[DispatcherServlet]   ← Front Controller (like .NET's routing middleware)
  │
  ├── HandlerMapping.getHandler()         ← Find which controller method handles this URL
  │    └── Returns HandlerExecutionChain (handler + interceptors)
  │
  ├── HandlerAdapter.handle()             ← Invoke the controller method
  │    ├── Argument resolution (@RequestBody, @PathVariable, @RequestParam)
  │    │    └── HttpMessageConverter (Jackson) deserializes request body
  │    ├── Call controller method
  │    └── Return value handling
  │         └── @ResponseBody → HttpMessageConverter serializes to JSON
  │
  ├── HandlerInterceptor.postHandle()     ← Like .NET Action Filters
  │
  ├── ViewResolver (if returning view name, not @ResponseBody)
  │
  └── HandlerExceptionResolver            ← @ExceptionHandler / @ControllerAdvice
       └── Like .NET Exception Filters / ProblemDetails
```

### Key Components Explained

**DispatcherServlet** — The single entry point for all requests (Front Controller pattern). .NET equivalent: `UseRouting()` + `UseEndpoints()` middleware.

**HandlerMapping** — Maps URLs to handler methods. Implementations:
- `RequestMappingHandlerMapping` — processes `@RequestMapping`/`@GetMapping`/etc.
- `RouterFunctionMapping` — for functional endpoints (WebFlux style in MVC)

**HandlerAdapter** — Knows how to invoke different handler types:
- `RequestMappingHandlerAdapter` — invokes `@Controller` methods
- Handles argument resolution, return value handling, async support


**Argument Resolvers** — Convert request data to method parameters:

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping("/{id}")              // ← @PathVariable resolved by PathVariableMethodArgumentResolver
    public Order getOrder(
        @PathVariable Long id,        // from URL path
        @RequestParam(defaultValue = "false") boolean detailed,  // from query string
        @RequestHeader("X-Tenant") String tenant,  // from header
        @AuthenticationPrincipal User user  // from SecurityContext
    ) { ... }

    @PostMapping
    public Order createOrder(
        @RequestBody @Valid CreateOrderRequest request,  // Jackson deserializes JSON body
        BindingResult errors  // validation errors
    ) { ... }
}
```

**Exception Handling** — Global exception handling via `@ControllerAdvice`:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ProblemDetail handleNotFound(EntityNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Resource Not Found");
        return pd;
    }
}
```

### .NET MVC Pipeline Comparison

| Spring MVC | ASP.NET Core |
|-----------|--------------|
| `Filter` (Servlet) | Middleware |
| `DispatcherServlet` | `UseRouting()` + `MapControllers()` |
| `HandlerMapping` | Endpoint routing |
| `HandlerInterceptor` | `IActionFilter` / `IResultFilter` |
| `@ControllerAdvice` | `IExceptionFilter` / `ProblemDetails` |
| `HttpMessageConverter` | Input/Output Formatters |
| `@Valid` + `BindingResult` | `[ApiController]` auto-validation |
| `HandlerMethodArgumentResolver` | Model binding (`IModelBinder`) |

---

## 12. Actuator & Observability Internals

Spring Boot Actuator exposes operational endpoints — similar to .NET's health checks and metrics endpoints, but more comprehensive out of the box.

### Architecture

```
Actuator Endpoints
  ├── /actuator/health        ← HealthIndicator beans aggregated
  ├── /actuator/info          ← Build info, git info
  ├── /actuator/metrics       ← Micrometer metrics (counters, gauges, timers)
  ├── /actuator/env           ← All property sources (sanitized)
  ├── /actuator/beans         ← All beans in the ApplicationContext
  ├── /actuator/conditions    ← Auto-configuration condition evaluation report
  ├── /actuator/configprops   ← All @ConfigurationProperties bindings
  ├── /actuator/threaddump    ← JVM thread dump
  ├── /actuator/heapdump      ← Heap dump download
  ├── /actuator/loggers       ← View/change log levels at runtime
  └── /actuator/mappings      ← All URL → handler mappings
```

### Micrometer — The Metrics Facade

Micrometer is to metrics what SLF4J is to logging. It's a vendor-neutral API that can export to:
- Prometheus, Datadog, New Relic, CloudWatch, InfluxDB, etc.

```java
@Service
public class OrderService {
    private final Counter orderCounter;
    private final Timer orderTimer;

    public OrderService(MeterRegistry registry) {
        this.orderCounter = registry.counter("orders.placed", "region", "us-east");
        this.orderTimer = registry.timer("orders.processing.time");
    }

    public void placeOrder(Order order) {
        orderTimer.record(() -> {
            // ... process order
            orderCounter.increment();
        });
    }
}
```

### .NET Comparison

| Spring Boot Actuator | .NET Core |
|---------------------|-----------|
| `/actuator/health` | `MapHealthChecks("/health")` |
| `HealthIndicator` | `IHealthCheck` |
| Micrometer | `System.Diagnostics.Metrics` / OpenTelemetry |
| `/actuator/loggers` | No built-in equivalent (Serilog dynamic level) |
| `/actuator/env` | No built-in equivalent |
| `/actuator/beans` | No equivalent (no container introspection endpoint) |

---

## 13. Testing Internals

Spring Boot's testing support is powerful but can be confusing because of context caching and slicing.


### @SpringBootTest — Full Integration Test

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OrderIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;  // auto-configured HTTP client

    @MockBean  // replaces real bean in context with Mockito mock
    private PaymentGateway paymentGateway;

    @Test
    void shouldPlaceOrder() {
        when(paymentGateway.charge(any())).thenReturn(PaymentResult.success());

        ResponseEntity<Order> response = restTemplate.postForEntity(
            "/api/orders", new CreateOrderRequest(...), Order.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
    }
}
```

### Test Slices — Loading Only Part of the Context

| Annotation | What it loads | Use case |
|-----------|---------------|----------|
| `@WebMvcTest` | Controllers, filters, converters only | Test HTTP layer |
| `@DataJpaTest` | JPA repos, EntityManager, test DB | Test persistence |
| `@DataMongoTest` | MongoDB repos | Test Mongo layer |
| `@JsonTest` | Jackson ObjectMapper | Test serialization |
| `@RestClientTest` | RestTemplate/WebClient mock server | Test API clients |

### Context Caching

The test framework **caches** `ApplicationContext` instances across test classes. A new context is created only when the configuration changes (different `@MockBean`, different properties, etc.). This is why:
- Adding `@MockBean` to one test can slow down your entire suite (creates new contexts)
- `@DirtiesContext` forces context recreation (expensive, avoid if possible)

### .NET Testing Comparison

| Spring Boot | .NET Core |
|-------------|-----------|
| `@SpringBootTest` | `WebApplicationFactory<Program>` |
| `@MockBean` | Replacing services in `WebApplicationFactory.ConfigureServices()` |
| `@WebMvcTest` | No direct equivalent (partial host possible) |
| `TestRestTemplate` | `HttpClient` from factory |
| Context caching | `WebApplicationFactory` reuse |
| `@DirtiesContext` | Manually disposing factory |

---

## 14. GraalVM Native Image Support

Since Spring Boot 3.0, you can compile Spring Boot apps to native executables using GraalVM. This eliminates the JVM startup time penalty.

### How It Works

GraalVM performs **ahead-of-time (AOT) compilation**:
1. At build time, Spring performs a "dry run" of context initialization
2. It generates:
   - Reflection metadata (what classes are accessed reflectively)
   - Proxy definitions
   - Serialization hints
   - Resource patterns
3. GraalVM's `native-image` compiler uses this to produce a static binary

### Tradeoffs

| Aspect | JVM | Native Image |
|--------|-----|-------------|
| Startup time | 2-10 seconds | 50-200ms |
| Peak throughput | Higher (JIT optimized) | Lower (no JIT) |
| Memory usage | Higher | Lower |
| Build time | Fast | Slow (minutes) |
| Reflection | Unrestricted | Must be declared |
| Dynamic proxies | Unrestricted | Must be declared |
| Classpath scanning | At runtime | At build time |

### .NET Comparison

This is equivalent to .NET's **Native AOT** (`PublishAot=true`). Same tradeoffs: faster startup, lower memory, but reflection limitations and no dynamic code generation.

---

## 15. .NET Core ↔ Spring Boot Concept Map

### Complete Cross-Reference

| Concept | .NET Core | Spring Boot |
|---------|-----------|-------------|
| **Framework** | ASP.NET Core | Spring Boot |
| **Base framework** | .NET Runtime | Spring Framework |
| **DI Container** | Built-in (`IServiceProvider`) | `ApplicationContext` |
| **Register services** | `builder.Services.Add*()` | `@Component` / `@Bean` |
| **Configuration** | `appsettings.json` | `application.properties/yml` |
| **Env-specific config** | `appsettings.{env}.json` | `application-{profile}.properties` |
| **Typed config** | `IOptions<T>` | `@ConfigurationProperties` |
| **Web server** | Kestrel | Tomcat/Jetty/Undertow |
| **Middleware** | `app.Use*()` middleware | Servlet Filters |
| **Routing** | Attribute routing / minimal APIs | `@RequestMapping` |
| **Model binding** | `[FromBody]`, `[FromQuery]` | `@RequestBody`, `@RequestParam` |
| **Validation** | Data Annotations + `FluentValidation` | Bean Validation (`@Valid`) |
| **ORM** | Entity Framework Core | JPA / Hibernate |
| **DB Migrations** | EF Migrations | Flyway / Liquibase |
| **HTTP Client** | `HttpClient` + `IHttpClientFactory` | `RestTemplate` / `WebClient` / `RestClient` |
| **Background jobs** | `IHostedService` / `BackgroundService` | `@Scheduled` / `@Async` / Spring Batch |
| **Auth** | ASP.NET Identity + `[Authorize]` | Spring Security |
| **Health checks** | `IHealthCheck` | `HealthIndicator` |
| **Metrics** | OpenTelemetry / `System.Diagnostics` | Micrometer |
| **Logging** | `ILogger<T>` + Serilog | SLF4J + Logback |
| **Caching** | `IDistributedCache` / `IMemoryCache` | `@Cacheable` + CacheManager |
| **Message queues** | MassTransit / NServiceBus | Spring AMQP / Spring Kafka / JMS |
| **API docs** | Swashbuckle / NSwag | SpringDoc OpenAPI |
| **Testing** | `WebApplicationFactory` | `@SpringBootTest` |
| **Native compilation** | Native AOT | GraalVM Native Image |
| **Reactive** | No built-in (SignalR for push) | Spring WebFlux (Project Reactor) |


### Mental Model Shift for .NET Developers

1. **Annotations over explicit registration** — In .NET, you explicitly register every service. In Spring, `@Component` + classpath scanning handles most of it. Think of it as "convention over configuration" taken further.

2. **Everything is a singleton by default** — Unlike .NET where `AddScoped` is the norm for request-scoped services, Spring defaults to singleton. Be careful with mutable state.

3. **No `IServiceCollection` equivalent** — You don't build up a service collection and then "build" it. The container scans, resolves, and instantiates in one flow. The closest to manual registration is `@Bean` methods in `@Configuration` classes.

4. **Proxies everywhere** — Many annotations work via runtime proxies. If something isn't working (like `@Transactional`), check if you're hitting the self-invocation problem.

5. **The classpath IS your configuration** — Having a JAR on the classpath can activate entire subsystems (auto-configuration). In .NET, you must explicitly call `AddSomething()`. In Spring Boot, adding a dependency might be all you need.

6. **Properties are more powerful** — Spring's property resolution supports placeholders (`${other.prop}`), random values, default values, profile-specific overrides, and relaxed binding. It's more flexible than .NET's configuration system.

7. **No startup.cs pattern** — Spring Boot doesn't have a single file where you wire everything up. Configuration is distributed across auto-configuration classes, your `@Configuration` classes, and component scanning. Use the conditions evaluation report to understand what's active.

---

## Appendix A: Key Packages & Their Roles

```
org.springframework
├── spring-core           → Utilities, type conversion, resources, SpEL
├── spring-beans          → BeanFactory, bean definitions, dependency injection
├── spring-context        → ApplicationContext, events, scheduling, validation
├── spring-aop            → AOP infrastructure, proxies
├── spring-web            → HTTP abstractions, RestTemplate
├── spring-webmvc         → DispatcherServlet, controllers, view resolution
└── spring-tx             → Transaction abstraction, @Transactional

org.springframework.boot
├── spring-boot              → SpringApplication, embedded server support
├── spring-boot-autoconfigure → All auto-configuration classes + conditions
├── spring-boot-actuator     → Management endpoints
└── spring-boot-starter-*    → Dependency aggregation POMs
```

## Appendix B: Essential Debugging Techniques

### 1. See What Auto-Configurations Are Active
```properties
debug=true
# or run with --debug
```

### 2. See All Registered Beans
```java
@Bean
CommandLineRunner printBeans(ApplicationContext ctx) {
    return args -> {
        Arrays.stream(ctx.getBeanDefinitionNames())
              .sorted()
              .forEach(System.out::println);
    };
}
```

### 3. Trace Property Resolution
```properties
logging.level.org.springframework.boot.context.properties=TRACE
```

### 4. Understand Why a Bean Wasn't Created
Hit `/actuator/conditions` endpoint (requires actuator + web exposure).

### 5. Visualize Bean Dependencies
Use Spring Boot DevTools or the `/actuator/beans` endpoint to see the full dependency tree.

### 6. Debug Request Mapping
```properties
logging.level.org.springframework.web.servlet.mvc.method.annotation=TRACE
```
Or hit `/actuator/mappings` to see all registered URL → handler mappings.

---

## Appendix C: Recommended Learning Path

1. **Build a REST API** — Use `spring-boot-starter-web`, `@RestController`, Jackson, validation
2. **Add persistence** — JPA with H2, understand entity lifecycle, lazy loading
3. **Add security** — Spring Security filter chain, OAuth2, JWT
4. **Write a custom auto-configuration** — Create your own starter with `@Conditional`
5. **Profile & tune** — Use Actuator, Micrometer, thread pool tuning
6. **Go reactive** — Spring WebFlux with Project Reactor (optional, for high-concurrency use cases)

---

*This document covers Spring Boot 3.x (Spring Framework 6.x) running on Java 17+.*

---

