# GitHub Repository URL
**Repository:** 
https://github.com/it24008-netizen/Software-Engineering-and-Project-Management-AllAssignment/blob/main/Spring%20Boot%20Cognitive%20Skills%20Assessment
---

# Spring Boot Cognitive Skills Assessment

## Student Information

| Information | Details |
|---|---|
| **Name** | Apurbo Kumar Roy |
| **Student ID** | it24008 |
| **Department** | Information and Communication Technology (ICT) |
| **Faculty** | Engineering Faculty |
| **University** | Mawlana Bhashani Science and Technology University (MBSTU) |
| **Assignment** | Spring Boot Cognitive Skills Assessment |
| **Total Questions** | 10 |
| **Total Marks** | 5 |

---

## 1. Introduction

This assignment focuses on the fundamental concepts of the Spring Boot Framework, Dependency Injection, Inversion of Control (IoC), Spring Data JPA, JDBC, and REST API development.

The main objective is to identify errors in the given Java and Spring Boot code, understand why those errors occur, and implement the correct solutions using proper programming practices.

## 2. Topics Covered

1. Spring Boot Framework Basics
2. Stereotype Annotations
3. Dependency Injection
4. Bean Ambiguity
5. Inversion of Control (IoC)
6. JPA Entity Mapping
7. Spring Data JPA Repository
8. JDBC and SQL Injection Prevention
9. REST API Controller
10. HTTP Semantics and Error Handling

---

# Question 1: Framework Basics (Main Class)

### Given Code

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

### Identified Errors

1. The `@SpringBootApplication` annotation is missing.
2. The `SpringApplication` class has not been imported.
3. The `run()` method should receive both the main application class and the command-line arguments.
4. Without `@SpringBootApplication`, Spring Boot cannot perform its normal auto-configuration and component scanning setup.

### Explanation

The `@SpringBootApplication` annotation combines three important annotations:

- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

It enables Spring Boot's main application configuration.

### Corrected Code

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### Conclusion

The application can now start correctly as a Spring Boot application.

---

# Question 2: Annotation (Stereotypes)

### Identified Errors

1. `@Repository` is incorrectly used on `OrderService`.
2. The service class should use `@Service`.
3. `OrderRepository` is not registered as a Spring Bean.
4. The repository class does not extend a Spring Data repository interface.

### Explanation

Spring provides different stereotype annotations:

- `@Component`: General-purpose Spring Bean.
- `@Service`: Used for business logic.
- `@Repository`: Used for database access.
- `@Controller`: Used for MVC controllers.

The `@Autowired` annotation can inject only an available Spring Bean. Since `OrderRepository` is not registered as a Bean, Spring cannot inject it.

### Corrected Code

**OrderService.java**

```java
package com.example.demo.service;

import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import java.util.List;

@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**OrderRepository.java**

```java
package com.example.demo.repository;

import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository
        extends JpaRepository<Order, Long> {
}
```

### Conclusion

Using `@Service` and a Spring Data JPA repository allows Spring to manage and inject the required dependency.

---

# Question 3: Dependency Injection

### Identified Errors

The constructor calls `gateway.init()` before Spring injects the `PaymentGateway` dependency.

Because field injection happens after object construction, `gateway` is still `null` inside the constructor.

### Runtime Error

`NullPointerException`

### Solution 1: Constructor Injection

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Explanation:** Constructor injection ensures that the required dependency is provided before the constructor body executes.

### Solution 2: Lifecycle Callback

```java
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import jakarta.annotation.PostConstruct;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

**Explanation:** `@PostConstruct` runs after Spring has completed dependency injection and before the Bean is made available for normal use.

### Conclusion

Constructor injection is generally preferred because it ensures required dependencies are available when an object is created.

---

# Question 4: Dependency Injection (Ambiguity)

### Identified Errors

There are two implementations of the `Notifier` interface:

1. `EmailNotifier`
2. `SmsNotifier`

Both are registered as Spring Beans using `@Component`.

When Spring tries to inject `Notifier` into `AlertService`, it finds two matching Beans.

### Runtime Exception

`NoUniqueBeanDefinitionException`

### Solution 1: Using @Primary

```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
public class EmailNotifier implements Notifier {

    @Override
    public void send(String msg) {
        // Send email
    }
}
```

The `@Primary` annotation tells Spring to prefer `EmailNotifier` when multiple matching Beans are available.

### Solution 2: Using @Qualifier

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(
        @Qualifier("smsNotifier") Notifier notifier
    ) {
        this.notifier = notifier;
    }
}
```

### Conclusion

`@Primary` selects a default Bean, while `@Qualifier` allows us to specify exactly which Bean should be injected.

---

# Question 5: IoC (Bean Configuration)

### Identified Errors

1. The code manually creates an `AppConfig` object using `new`.
2. The DataSource is created outside the Spring IoC container.
3. Spring cannot manage the manually created object.
4. Multiple DataSource instances may be created unnecessarily.

### Explanation

Inversion of Control (IoC) means that object creation and dependency management are handled by the Spring container instead of the programmer.

The `@Bean` annotation registers an object inside the Spring container.

Manually creating `new AppConfig()` bypasses the container-managed configuration and may create a separate DataSource instance.

### Corrected Code

**AppConfig.java**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import javax.sql.DataSource;
import com.zaxxer.hikari.HikariDataSource;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**ReportService.java**

```java
import org.springframework.stereotype.Service;
import javax.sql.DataSource;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use the injected DataSource
    }
}
```

### Conclusion

Using dependency injection allows Spring to manage the DataSource lifecycle and reuse the container-managed Bean.

---

# Question 6: JPA (Entity Mapping)

### Identified Errors

1. The `@Id` annotation is missing.
2. The `@GeneratedValue` annotation is missing if the ID should be automatically generated.
3. The `@Column` annotation is used without a valid entity identifier mapping.
4. A semicolon is missing after the email field declaration.
5. The entity should have a public or protected no-argument constructor.

### Explanation

In JPA, an entity must have a primary key. The `@Id` annotation identifies the primary key field.

The `@GeneratedValue` annotation specifies how the primary key is generated.

### Corrected Code

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Column;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }
}
```

### Conclusion

A valid JPA entity requires an entity annotation, a primary key, and a valid constructor. The corrected class can now be mapped to a database table.

---

# Question 7: JPA (Repository)

### Identified Errors

1. `JpaRepository` is an interface, not a class.
2. The repository should be declared using the `interface` keyword.
3. `JpaRepository` requires two generic parameters: Entity type and Primary Key type.
4. The derived query method requires both `name` and `age` parameters.
5. The `Student` entity must contain an `age` property for this query method to work.

### Corrected Code

**StudentRepository.java**

```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface StudentRepository
        extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

### Explanation

`JpaRepository<Student, Long>` means:

- `Student`: Entity type.
- `Long`: Primary key type.

Spring Data JPA automatically generates the implementation of repository methods.

The method `findByNameAndAge()` searches for students using both name and age.

### Conclusion

Using the correct interface structure and generic parameters allows Spring Data JPA to generate repository implementations automatically.

---

# Question 8: JDBC

### Identified Errors

There are two major problems in the given code.

**1. SQL Injection Vulnerability**

The query directly concatenates user input into the SQL statement.

An attacker may manipulate the SQL query through the `city` parameter.

**2. Resource Management Problem**

The Connection, Statement, and ResultSet are not closed after use.

This may cause database resource leaks.

### Corrected Code

```java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city)
        throws SQLException {

    String sql = "SELECT name FROM users WHERE city = ?";

    List<String> names = new ArrayList<>();

    try (Connection conn =
             DriverManager.getConnection(url, user, pass);

         PreparedStatement stmt =
             conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {

            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

### Explanation

**PreparedStatement:**

- Prevents SQL injection by treating user input as a parameter.
- Separates SQL commands from user-provided data.

**Try-with-resources:**

- Automatically closes Connection.
- Automatically closes PreparedStatement.
- Automatically closes ResultSet.

### Conclusion

PreparedStatement and try-with-resources make JDBC code safer and more reliable.

---

# Question 9: REST API (Controller)

### Identified Errors

1. `@Controller` is used instead of `@RestController`.
2. `@PathVariable` is missing from the GET method parameter.
3. `@RequestBody` is missing from the POST method parameter.
4. Without `@ResponseBody`, a normal `@Controller` does not automatically serialize returned objects as JSON.

### Explanation

`@RestController` combines `@Controller` and `@ResponseBody`.

`@PathVariable` extracts values from the URL.

`@RequestBody` converts incoming JSON into a Java object.

### Corrected Code

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.beans.factory.annotation.Autowired;

@RestController
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

### Example API Requests

**GET Request**

```http
GET /api/users/5
```

This retrieves the user whose ID is 5.

**POST Request**

```http
POST /api/users
Content-Type: application/json
```

Request Body:

```json
{
    "name": "Apurbo",
    "email": "apurbo@example.com"
}
```

This sends JSON data to create a new user.

### Conclusion

Using `@RestController`, `@PathVariable`, and `@RequestBody` ensures that REST API requests are handled correctly.

---

# Question 10: REST API (HTTP Semantics and Error Handling)

### Identified Errors

**1. Improper Optional Handling**

`repo.findById(id).get()` may throw `NoSuchElementException` if the product does not exist.

**2. Incorrect HTTP Method and URI Convention**

Deleting a product using:

```http
POST /api/products/delete/{id}
```

is not a proper RESTful convention.

The DELETE HTTP method should be used.

**3. Improper Response Status Codes**

Returning a simple string such as `"deleted"` does not clearly communicate the appropriate HTTP response status.

A proper REST API should use suitable HTTP status codes.

### Corrected Code

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.beans.factory.annotation.Autowired;

import java.util.Optional;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(
            @PathVariable Long id) {

        Optional<Product> product = repo.findById(id);

        return product
                .map(ResponseEntity::ok)
                .orElseGet(() ->
                    ResponseEntity.notFound().build()
                );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(
            @PathVariable Long id) {

        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }

        repo.deleteById(id);

        return ResponseEntity.noContent().build();
    }
}
```

### HTTP Status Codes Used

| Status Code | Meaning |
|---|---|
| 200 OK | Request successful |
| 201 Created | A new resource has been created |
| 204 No Content | Request successful, no response body |
| 404 Not Found | Requested resource does not exist |
| 400 Bad Request | Invalid request |

### Example API Requests

**Get Product**

```http
GET /api/products/5
```

**Delete Product**

```http
DELETE /api/products/5
```

If the product exists, the server returns `204 No Content`. If it does not exist, the server returns `404 Not Found`.

### Conclusion

Proper HTTP methods, Optional handling, and response status codes improve REST API design and error handling.

---

# 3. Overall Conclusion

Through this assessment, I learned how to identify and correct common errors in Spring Boot applications.

I gained practical knowledge of:

- Spring Boot application configuration.
- Stereotype annotations and Bean management.
- Dependency Injection and Inversion of Control.
- Handling multiple Bean implementations.
- JPA entity and repository mapping.
- Secure JDBC programming.
- REST API request handling.
- HTTP methods and response status codes.

This assessment helped me understand the importance of writing clean, secure, maintainable, and properly structured Spring Boot applications.

---

# 4. Tools and Technologies

- Java
- Spring Boot
- Spring Framework
- Spring Data JPA
- JDBC
- REST API
- IntelliJ IDEA
- Git
- GitHub

---

# 5. References

- Spring Boot Documentation: https://docs.spring.io/spring-boot/index.html
- Spring Framework Documentation: https://docs.spring.io/spring-framework/reference/
- Spring Data JPA Documentation: https://docs.spring.io/spring-data/jpa/reference/
- Jakarta Persistence Documentation: https://jakarta.ee/specifications/persistence/
- Java Documentation: https://docs.oracle.com/en/java/

---

**Submitted By:** Apurbo Kumar Roy  
**Student ID:** it24008  
**Department:** ICT  
**MBSTU**

**End of Assignment**
