Spring Data JPA generates the implementation for you at runtime. Here's how:

1. You write just an interface

java

public interface StudentRepository extends JpaRepository<Student, Long> {
}
2. At startup, Spring scans for interfaces extending JpaRepository

It finds StudentRepository and creates a proxy class at runtime using SimpleJpaRepository as the backing implementation.

3. SimpleJpaRepository already has all the CRUD logic

This is a concrete class Spring provides. It looks roughly like this internally:

java

// Spring's built-in class — you never write this
public class SimpleJpaRepository<T, ID> implements JpaRepository<T, ID> {

    private final EntityManager em;

    public <S extends T> S save(S entity) {
        if (isNew(entity)) {
            em.persist(entity);
        } else {
            em.merge(entity);
        }
        return entity;
    }

    public Optional<T> findById(ID id) {
        return Optional.ofNullable(em.find(domainClass, id));
    }

    public List<T> findAll() {
        return em.createQuery("SELECT e FROM " + domainClass.getName() + " e")
                 .getResultList();
    }

    public void deleteById(ID id) {
        em.remove(findById(id).get());
    }
    // ... and more
}
4. Custom query methods work by name parsing

java

public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findBySubject(String subject);       // WHERE subject = ?
    List<Student> findByAgeGreaterThan(int age);       // WHERE age > ?
    Student findByEmail(String email);                 // WHERE email = ?
}
Spring parses the method name → generates the JPQL query → no implementation needed.

The chain:


Your Interface (StudentRepository)
       ↓ Spring creates proxy at runtime
SimpleJpaRepository (built-in implementation)
       ↓ delegates to
EntityManager (Hibernate)
       ↓ translates to
SQL queries → Database
So you're not writing zero implementation — Spring is writing it for you behind the scenes using SimpleJpaRepository + dynamic proxies. That's the whole point of Spring Data: eliminate boilerplate DAO code.

Elapsed time: 12s


Checkpoint
Restore
where is this SimpleJpaRepository?
Why SimpleJpaRepository?
What are the other types?

Kiro
Where is it?

It's inside the spring-data-jpa JAR that comes with spring-boot-starter-data-jpa. Full class path:


org.springframework.data.jpa.repository.support.SimpleJpaRepository
You can see it in IntelliJ — press Ctrl+N, type SimpleJpaRepository, and you can browse the full source code.

Why "Simple"?

It's the default, general-purpose implementation that handles standard CRUD operations. "Simple" just means it's the basic out-of-the-box implementation — no specialized behavior, works for most cases.

The repository hierarchy:


Repository (marker interface — empty)
    └── CrudRepository (save, findById, delete, findAll)
            └── ListCrudRepository (same but returns List instead of Iterable)
            └── PagingAndSortingRepository (adds pagination + sorting)
                    └── JpaRepository (adds flush, saveAll, batch deletes, JPA-specific methods)
Interface	What it adds	Use when
CrudRepository	Basic CRUD (save, findById, delete)	You need minimal operations
ListCrudRepository	Same as above but returns List<T>	You prefer List over Iterable
PagingAndSortingRepository	findAll(Pageable), findAll(Sort)	You need pagination/sorting
JpaRepository	flush(), saveAllAndFlush(), deleteInBatch()	Most Spring Boot apps — includes everything above
JpaRepository extends all of them, so it's the most common choice. That's what your StudentRepository should extend — you get everything in one shot.

Elapsed time: 9s


Checkpoint
Restore
So SimpleJpaRepository is an implementation of JPARepository?

Kiro
Yes, exactly. SimpleJpaRepository implements JpaRepository (and by extension all the parent interfaces).


Your code:          StudentRepository (interface extends JpaRepository)
                              ↓
Spring Data JPA:    JpaRepository (interface)
                              ↓
Implementation:     SimpleJpaRepository (concrete class — implements JpaRepository)
You define the interface, Spring wires in SimpleJpaRepository as the actual object behind the scenes. When you call studentRepository.save(student), it's SimpleJpaRepository.save() that runs.

It's the only built-in implementation of JpaRepository. If you ever need custom behavior beyond what Spring generates, you can write your own implementation — but for standard CRUD, SimpleJpaRepository covers it.

Elapsed time: 6s


Checkpoint
Restore
I want to know this step in detail

So you're not writing zero implementation — Spring is writing it for you behind the scenes using SimpleJpaRepository + dynamic proxies.

How dynamic proxies work here. how the combination works

Kiro
At startup — what Spring does
Step 1: Scan for repository interfaces

Spring Boot finds all interfaces extending JpaRepository during component scanning.

java

// Spring sees this and thinks: "I need to create a bean for this"
public interface StudentRepository extends JpaRepository<Student, Long> {
}
Step 2: Create a proxy using JpaRepositoryFactoryBean

For each repository interface, Spring uses JpaRepositoryFactoryBean which internally does something like this:

java

// Simplified version of what Spring does internally
StudentRepository proxy = (StudentRepository) Proxy.newProxyInstance(
    StudentRepository.class.getClassLoader(),
    new Class[] { StudentRepository.class },    // your interface
    new JpaRepositoryInvocationHandler(simpleJpaRepository)  // the handler
);
This creates a proxy object that:

Looks like a StudentRepository (implements the interface)
But is not a real class — it's a runtime-generated object
Step 3: Register the proxy as a Spring bean

This proxy gets registered in the application context. When you @Autowired StudentRepository, you get this proxy.

At runtime — when you call a method
java

studentRepository.save(student);
Here's what happens under the hood:


Your code calls: studentRepository.save(student)
        ↓
Proxy intercepts the call (InvocationHandler.invoke())
        ↓
Handler checks: is save() a standard JPA method?
        ↓ YES
Delegates to: SimpleJpaRepository.save(student)
        ↓
SimpleJpaRepository calls: entityManager.persist(student)
        ↓
Hibernate generates: INSERT INTO student (id, name, age...) VALUES (?, ?, ?...)
        ↓
SQL Server executes the query
For custom query methods, the flow is different:

java

studentRepository.findBySubject("Physics");

Proxy intercepts: findBySubject("Physics")
        ↓
Handler checks: is findBySubject() a standard JPA method?
        ↓ NO
Query derivation kicks in:
  - Parses method name: "find" + "By" + "Subject"
  - Generates JPQL: "SELECT s FROM Student s WHERE s.subject = ?1"
        ↓
Hibernate translates to SQL: SELECT * FROM student WHERE subject = 'Physics'
        ↓
SQL Server executes the query
The InvocationHandler — the core of the proxy
This is where the magic sits. Simplified version:

java

public class JpaRepositoryInvocationHandler implements InvocationHandler {

    private final SimpleJpaRepository<?, ?> target;    // the real implementation
    private final QueryLookupStrategy queryStrategy;   // for custom methods

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) {

        // 1. Standard method like save(), findById(), deleteAll()?
        if (target has this method) {
            return method.invoke(target, args);  // delegate to SimpleJpaRepository
        }

        // 2. Custom method like findBySubject()?
        //    Parse method name → build query → execute
        Query query = queryStrategy.deriveQuery(method);
        return query.execute(args);
    }
}
Quick visual summary

@Autowired StudentRepository studentRepository;
        |
        ↓
   ┌──────────────────────────────┐
   │      Proxy Object            │  ← runtime-generated, not a real class
   │   (implements StudentRepo)   │
   │                              │
   │   InvocationHandler.invoke() │  ← every method call goes through here
   │         │          │         │
   │         ↓          ↓         │
   │   Standard?    Custom?       │
   │      │             │         │
   │      ↓             ↓         │
   │  SimpleJpa     Query         │
   │  Repository    Derivation    │
   └──────────────────────────────┘
              │
              ↓
        EntityManager (Hibernate)
              │
              ↓
        SQL → Database
So SimpleJpaRepository handles the known methods (save, findAll, delete, etc.), and the query derivation engine handles any custom methods you define by name. The proxy is the glue that sits in front and routes calls to the right place.

Elapsed time: 17s


Checkpoint
Restore
Can you tell in exact steps and code snippets from how SpringApplicationContext to this JpaRepositoryInvocationHandler is called?

Kiro

Thought complete
The user wants to understand the exact flow from Spring Application Context startup to how JpaRepositoryInvocationHandler gets created and invoked. Let me trace through the actual Spring Data JPA source code step by step. Let me think about the exact flow: 1. `SpringApplication.run()` starts 2. `ApplicationContext` is created and refreshed 3. During `refresh()`, `BeanFactoryPostProcessor`s run 4. `@EnableJpaRepositories` (auto-configured via `JpaRepositoriesAutoConfiguration`) registers `JpaRepositoryFactoryBean` for each repository interface 5. When beans are created, `JpaRepositoryFactoryBean.afterPropertiesSet()` is called 6. This creates a `JpaRepositoryFactory`, which builds a `SimpleJpaRepository` as the target and wraps it in a proxy, with interceptors delegating to `SimpleJpaRepository` or query derivation logic. Tracing further, `@SpringBootApplication` pulls in `@EnableAutoConfiguration`, which triggers `JpaRepositoriesAutoConfiguration` and ultimately `@EnableJpaRepositories`, importing `JpaRepositoriesRegistrar` to handle the registration. This registrar extends `RepositoryBeanDefinitionRegistrarSupport`, scanning for interfaces extending `Repository` and registering `JpaRepositoryFactoryBean` for each one. During bean creation, `afterPropertiesSet()` calls `getRepository()`, which builds the `SimpleJpaRepository` target, creates a `ProxyFactory`, attaches `QueryExecutorMethodInterceptor` as advice, and returns the proxy -- so when a method is invoked, the interceptor checks whether it's a custom query or a standard CRUD call that should delegate straight to `SimpleJpaRepository`. If it's a derived query instead, the method name gets parsed and the generated query executes accordingly. Now I want to lay this out with actual code references to ground each step.
Here's the full chain, step by step, with the actual classes involved.

Step 1: @SpringBootApplication triggers auto-configuration
java

@SpringBootApplication  // includes @EnableAutoConfiguration
public class CrudApplication {
    public static void main(String[] args) {
        SpringApplication.run(CrudApplication.class, args);
    }
}
@EnableAutoConfiguration loads spring.factories / AutoConfiguration.imports, which includes:


org.springframework.boot.autoconfigure.data.jpa.JpaRepositoriesAutoConfiguration
Step 2: JpaRepositoriesAutoConfiguration enables repository scanning
java

// Inside Spring Boot's auto-config
@AutoConfiguration
@ConditionalOnBean(DataSource.class)
@ConditionalOnClass(JpaRepository.class)
@Import(JpaRepositoriesRegistrar.class)   // ← this is the key
public class JpaRepositoriesAutoConfiguration {
}
Step 3: JpaRepositoriesRegistrar scans for repository interfaces
java

class JpaRepositoriesRegistrar extends AbstractRepositoryConfigurationSourceSupport {

    // This scans your base packages for interfaces extending JpaRepository
    @Override
    protected Class<? extends Annotation> getAnnotation() {
        return EnableJpaRepositories.class;
    }
}
It finds StudentRepository and registers a BeanDefinition for it.

Step 4: Bean definition is registered as JpaRepositoryFactoryBean
java

// Spring doesn't register StudentRepository directly.
// It registers JpaRepositoryFactoryBean as the bean class.

BeanDefinitionBuilder builder = BeanDefinitionBuilder
    .rootBeanDefinition(JpaRepositoryFactoryBean.class);  // ← the factory
builder.addConstructorArgValue(StudentRepository.class);   // ← your interface
builder.addPropertyReference("entityManager", "entityManagerFactory");

registry.registerBeanDefinition("studentRepository", builder.getBeanDefinition());
So in the bean registry, studentRepository → JpaRepositoryFactoryBean, not a real StudentRepository.

Step 5: ApplicationContext creates beans — calls afterPropertiesSet()
During ApplicationContext.refresh() → finishBeanFactoryInitialization():

java

// AbstractApplicationContext.java
public void refresh() {
    // ... other steps ...
    invokeBeanFactoryPostProcessors(beanFactory);  // Step 3-4 happened here
    // ... other steps ...
    finishBeanFactoryInitialization(beanFactory);   // ← bean creation happens here
}
Spring creates the JpaRepositoryFactoryBean bean, which implements InitializingBean:

java

// JpaRepositoryFactoryBean.java
public class JpaRepositoryFactoryBean<T extends Repository<S, ID>, S, ID>
        extends TransactionalRepositoryFactoryBeanSupport<T, S, ID> {

    @Override
    public void afterPropertiesSet() {
        // 1. Create the factory
        RepositoryFactorySupport factory = createRepositoryFactory(entityManager);
        // 2. Use factory to create the proxy
        this.repository = factory.getRepository(repositoryInterface);
    }

    @Override
    protected RepositoryFactorySupport createRepositoryFactory(EntityManager em) {
        return new JpaRepositoryFactory(em);  // ← creates the factory
    }
}
Step 6: JpaRepositoryFactory creates SimpleJpaRepository
java

// JpaRepositoryFactory.java
public class JpaRepositoryFactory extends RepositoryFactorySupport {

    @Override
    protected Object getTargetRepository(RepositoryInformation info) {
        // THIS is where SimpleJpaRepository gets created
        SimpleJpaRepository<?, ?> repository =
            new SimpleJpaRepository<>(info.getDomainType(), entityManager);
        return repository;
    }

    @Override
    protected Class<?> getRepositoryBaseClass(RepositoryMetadata metadata) {
        return SimpleJpaRepository.class;
    }
}
Step 7: getRepository() builds the proxy
This is in the parent class RepositoryFactorySupport:

java

// RepositoryFactorySupport.java
public <T> T getRepository(Class<T> repositoryInterface) {

    // 1. Create the target (SimpleJpaRepository)
    Object target = getTargetRepository(information);

    // 2. Create a ProxyFactory
    ProxyFactory proxyFactory = new ProxyFactory();
    proxyFactory.setTarget(target);
    proxyFactory.setInterfaces(repositoryInterface);  // StudentRepository.class

    // 3. Add the query interceptor — this handles derived queries
    proxyFactory.addAdvice(new QueryExecutorMethodInterceptor(
        information, projectionFactory, queries
    ));

    // 4. Add transaction interceptor
    proxyFactory.addAdvice(transactionInterceptor);

    // 5. Return the proxy
    T proxy = (T) proxyFactory.getProxy(classLoader);
    return proxy;  // ← this is what gets registered as "studentRepository" bean
}
Step 8: Your code gets the proxy via @Autowired
java

@Service
public class StudentService {

    private final StudentRepository studentRepository; // ← this is the proxy

    @Autowired
    public StudentService(StudentRepository studentRepository) {
        this.studentRepository = studentRepository;  // proxy injected here
    }
}
Step 9: Method call at runtime — interceptor chain
java

studentRepository.save(student);
The proxy routes through the interceptor chain:

java

// QueryExecutorMethodInterceptor.java
public class QueryExecutorMethodInterceptor implements MethodInterceptor {

    private final Map<Method, RepositoryQuery> queries;  // derived query cache
    private final Object target;  // SimpleJpaRepository instance

    @Override
    public Object invoke(MethodInvocation invocation) throws Throwable {

        Method method = invocation.getMethod();

        // Check: is there a derived/custom query for this method?
        RepositoryQuery query = queries.get(method);

        if (query != null) {
            // Custom method like findBySubject()
            // → execute the derived query
            return query.execute(invocation.getArguments());
        }

        // Standard method like save(), findById()
        // → delegate to SimpleJpaRepository
        return invocation.proceed();  // calls target.save(student)
    }
}
The complete chain

SpringApplication.run()
  ↓
ApplicationContext.refresh()
  ↓
@EnableAutoConfiguration loads JpaRepositoriesAutoConfiguration
  ↓
JpaRepositoriesRegistrar scans packages
  ↓
Finds StudentRepository interface
  ↓
Registers BeanDefinition → JpaRepositoryFactoryBean(StudentRepository.class)
  ↓
finishBeanFactoryInitialization() creates the bean
  ↓
JpaRepositoryFactoryBean.afterPropertiesSet()
  ↓
JpaRepositoryFactory.getTargetRepository()
  → new SimpleJpaRepository<>(Student.class, entityManager)
  ↓
RepositoryFactorySupport.getRepository()
  → ProxyFactory creates proxy
  → adds QueryExecutorMethodInterceptor
  → adds TransactionInterceptor
  ↓
Proxy registered as "studentRepository" bean
  ↓
@Autowired injects proxy into StudentService
  ↓
studentRepository.save(student)
  → Proxy → Interceptor → SimpleJpaRepository.save()
      → entityManager.persist() → Hibernate → SQL → Database
Every step here is real Spring source code you can read. In IntelliJ, Ctrl+click on JpaRepositoryFactoryBean, RepositoryFactorySupport, or SimpleJpaRepository to browse through it yourself.