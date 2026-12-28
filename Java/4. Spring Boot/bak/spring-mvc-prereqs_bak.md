# Servlets, Tomcat, and the Foundation of Spring MVC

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
│  └────────────────────────────────┬───────────────────────┘    │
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

The full explanation of Spring's DI, beans, component scanning, and how it eliminates these problems is in **[spring-basics.md](spring-basics.md)** — which picks up exactly where this doc leaves off.

Reading order:
1. `spring-mvc-prereqs.md` (this doc) — understand Servlets and Tomcat ✓
2. `spring-basics.md` — Spring DI, beans, AOP, and Spring Boot
3. `spring-boot-mvc.md` — building REST APIs with Spring Boot
4. `spring-data-jpa.md` — database access with JPA
