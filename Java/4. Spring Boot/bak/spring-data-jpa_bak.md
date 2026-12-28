# Spring Data JPA — Complete Tutorial

> A step-by-step guide from JDBC pain to Spring Data JPA productivity. No prior Hibernate knowledge required — everything explained from scratch.

---

## Table of Contents

1. [Why JPA? — The Problem with JDBC](#1-why-jpa--the-problem-with-jdbc)
2. [What is JPA and How It Relates to Hibernate](#2-what-is-jpa-and-how-it-relates-to-hibernate)
3. [Setup — Dependencies and Configuration](#3-setup--dependencies-and-configuration)
4. [Entities — Mapping Java Classes to Tables](#4-entities--mapping-java-classes-to-tables)
5. [ID Generation Strategies](#5-id-generation-strategies)
6. [Column Mapping and Constraints](#6-column-mapping-and-constraints)
7. [Repositories — The Magic of Spring Data](#7-repositories--the-magic-of-spring-data)
8. [CRUD Operations](#8-crud-operations)
9. [Query Methods — Derive SQL from Method Names](#9-query-methods--derive-sql-from-method-names)
10. [Custom Queries with @Query (JPQL and Native SQL)](#10-custom-queries-with-query)
11. [Relationships — @ManyToOne, @OneToMany, @ManyToMany](#11-relationships)
12. [Fetch Strategies — Lazy vs Eager Loading](#12-fetch-strategies--lazy-vs-eager-loading)
13. [The N+1 Problem and How to Fix It](#13-the-n1-problem-and-how-to-fix-it)
14. [Transactions (@Transactional)](#14-transactions-transactional)
15. [Pagination and Sorting](#15-pagination-and-sorting)
16. [Auditing — Created/Updated Timestamps](#16-auditing--createdupdated-timestamps)
17. [DTOs and Projections](#17-dtos-and-projections)
18. [Entity Lifecycle and Persistence Context](#18-entity-lifecycle-and-persistence-context)
19. [Cascade and Orphan Removal](#19-cascade-and-orphan-removal)
20. [Enums, Embedded Objects, and Custom Types](#20-enums-embedded-objects-and-custom-types)
21. [Common Errors and Troubleshooting](#21-common-errors-and-troubleshooting)
22. [Best Practices](#22-best-practices)
23. [JPA Specifications — Composable Dynamic Queries](#23-jpa-specifications--composable-dynamic-queries)
24. [Criteria API — Programmatic Query Building](#24-criteria-api--programmatic-query-building)
25. [QueryDSL — Type-Safe Fluent Queries](#25-querydsl--type-safe-fluent-queries)
26. [Comparing All Three — When to Use What](#26-comparing-all-three--when-to-use-what)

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
