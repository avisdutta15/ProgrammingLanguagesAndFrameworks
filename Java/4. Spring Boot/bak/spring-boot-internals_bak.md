# Spring Boot Internals — A Staff-Level Deep Dive

> Audience: Senior/Staff engineers coming from .NET Core who need to understand how Spring Boot works under the hood, not just how to use it.

---

## Table of Contents

1. [The Spring Foundation — IoC and DI](#1-the-spring-foundation--ioc-and-di)
2. [The ApplicationContext — Spring's Service Provider](#2-the-applicationcontext--springs-service-provider)
3. [Bean Lifecycle — From Definition to Destruction](#3-bean-lifecycle--from-definition-to-destruction)
4. [Spring Boot Auto-Configuration — The Magic Demystified](#4-spring-boot-auto-configuration--the-magic-demystified)
5. [The SpringApplication Boot Sequence](#5-the-springapplication-boot-sequence)
6. [Condition Evaluation — @Conditional Internals](#6-condition-evaluation--conditional-internals)
7. [Embedded Server Architecture](#7-embedded-server-architecture)
8. [Spring Boot Starters — Dependency Aggregation](#8-spring-boot-starters--dependency-aggregation)
9. [Externalized Configuration & Property Resolution](#9-externalized-configuration--property-resolution)
10. [AOP and Proxying — How Cross-Cutting Concerns Work](#10-aop-and-proxying--how-cross-cutting-concerns-work)
11. [Spring MVC Request Lifecycle](#11-spring-mvc-request-lifecycle)
12. [Actuator & Observability Internals](#12-actuator--observability-internals)
13. [Testing Internals](#13-testing-internals)
14. [GraalVM Native Image Support](#14-graalvm-native-image-support)
15. [.NET Core ↔ Spring Boot Concept Map](#15-net-core--spring-boot-concept-map)

---

## 1. The Spring Foundation — IoC and DI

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

Key difference: In .NET, `Scoped` is tied to the DI scope (usually a request). In Spring, the default is **singleton** — one instance for the entire application lifecycle. This catches .NET developers off guard because mutable state in a singleton is shared across all requests.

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
