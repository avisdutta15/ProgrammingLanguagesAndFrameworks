# Spring and Spring Boot — From Zero to Understanding

> This guide starts with manual dependency injection in plain Java, introduces Spring's IoC container, and shows how Spring Boot solves Spring's pain points. Gradual, step-by-step, beginner-friendly.

---

## Table of Contents

1. [The Problem — Tightly Coupled Code](#1-the-problem--tightly-coupled-code)
2. [Dependency Injection Without Any Framework](#2-dependency-injection-without-any-framework)
3. [What is Spring?](#3-what-is-spring)
4. [Spring IoC Container and ApplicationContext](#4-spring-ioc-container-and-applicationcontext)
5. [Beans — What Are They?](#5-beans--what-are-they)
6. [Defining Beans — Three Ways](#6-defining-beans--three-ways)
7. [Component Scanning and Stereotype Annotations](#7-component-scanning-and-stereotype-annotations)
8. [Dependency Injection in Spring](#8-dependency-injection-in-spring)
9. [Bean Scopes](#9-bean-scopes)
10. [Bean Lifecycle](#10-bean-lifecycle)
11. [Profiles and Conditional Beans](#11-profiles-and-conditional-beans)
12. [Properties and Configuration](#12-properties-and-configuration)
13. [AOP (Aspect-Oriented Programming)](#13-aop-aspect-oriented-programming)
14. [Events — Decoupled Communication](#14-events--decoupled-communication)
15. [Advanced Bean Concepts](#15-advanced-bean-concepts)
16. [Problems with Spring (Without Boot)](#16-problems-with-spring-without-boot)
17. [Enter Spring Boot — Solving Spring's Pain Points](#17-enter-spring-boot--solving-springs-pain-points)
18. [Spring Boot Auto-Configuration](#18-spring-boot-auto-configuration)
19. [Spring Boot Starters](#19-spring-boot-starters)
20. [Creating a Spring Boot App — Step by Step](#20-creating-a-spring-boot-app--step-by-step)
21. [What Does @SpringBootApplication Do?](#21-what-does-springbootapplication-do)
22. [ApplicationRunner and CommandLineRunner](#22-applicationrunner-and-commandlinerunner)
23. [Environment-Specific Configuration (Multiple Databases)](#23-environment-specific-configuration-multiple-databases)
24. [Spring Boot vs Spring — Summary](#24-spring-boot-vs-spring--summary)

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
