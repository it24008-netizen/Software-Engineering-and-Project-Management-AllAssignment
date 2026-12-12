# Student Management REST API Using Spring Boot

<p align="center">
  <strong>A RESTful Web Application for Managing Student Information</strong>
</p>

---

## Student Information

| Information | Details |
|---|---|
| Student Name | Apurbo Kumar Roy |
| Student ID | it24008 |
| Department | ICT |
| Faculty | Engineering Faculty |
| University | Mawlana Bhashani Science and Technology University (MBSTU) |
| Course Project | Student Management REST API |

---

## 1. Project Overview

The **Student Management REST API** is a simple RESTful web application developed using Java Spring Boot.

The main objective of this project is to manage student information through REST API endpoints. The application supports basic CRUD (Create, Read, Update, Delete) operations.

Users can:

- Add a new student.
- View all students.
- Search for a student by ID.
- Update existing student information.
- Delete a student using their ID.

This application uses an `ArrayList` to store student information temporarily. A database is not required for this project.

## 2. Objectives

The main objectives of this project are:

1. To understand the fundamentals of RESTful web services.
2. To develop REST APIs using Spring Boot.
3. To implement CRUD operations.
4. To understand HTTP methods such as GET, POST, PUT, and DELETE.
5. To handle JSON request and response data.
6. To test REST APIs using Postman.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming Language |
| Spring Boot | Backend Framework |
| Spring Web | REST API Development |
| Maven | Dependency Management |
| ArrayList | Temporary Data Storage |
| Postman | API Testing |
| IntelliJ IDEA | Development Environment |
| Git & GitHub | Version Control |

## 4. Project Configuration

| Configuration | Value |
|---|---|
| Project Name | StudentManagementAPI |
| Project Type | Maven |
| Language | Java |
| Group | com.example |
| Artifact | studentmanagement |
| Package Name | com.example.studentmanagement |
| Packaging | Jar |
| Java Version | 17 |
| Port | 8080 |

## 5. Project Structure

```text
StudentManagementAPI/
│
├── pom.xml
│
├── Dockerfile
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── example/
│       │           └── studentmanagement/
│       │               │
│       │               ├── StudentManagementApiApplication.java
│       │               │
│       │               ├── model/
│       │               │   └── Student.java
│       │               │
│       │               └── controller/
│       │                   └── StudentController.java
│       │
│       └── resources/
│           └── application.properties
│
└── README.md
```

## 6. Maven Configuration (pom.xml)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.7</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>studentmanagement</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <name>StudentManagementAPI</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

## 7. Main Application Class

**File:** `StudentManagementApiApplication.java`

```java
package com.example.studentmanagement;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentManagementApiApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            StudentManagementApiApplication.class,
            args
        );

        System.out.println("Student Management API Started!");
    }
}
```

## 8. Student Model Class

**File:** `model/Student.java`

This class represents the student entity and contains five attributes.

```java
package com.example.studentmanagement.model;

public class Student {

    private int id;
    private String name;
    private String email;
    private String department;
    private String semester;

    public Student() {
    }

    public Student(int id, String name, String email,
                   String department, String semester) {

        this.id = id;
        this.name = name;
        this.email = email;
        this.department = department;
        this.semester = semester;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public String getSemester() {
        return semester;
    }

    public void setSemester(String semester) {
        this.semester = semester;
    }
}
```

## 9. REST Controller Implementation

**File:** `controller/StudentController.java`

The StudentController implements all five required REST API operations.

```java
package com.example.studentmanagement.controller;

import com.example.studentmanagement.model.Student;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;

@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final List<Student> students = new ArrayList<>();

    // 1. Add a Student
    @PostMapping
    public ResponseEntity<Student> addStudent(
            @RequestBody Student student) {

        for (Student s : students) {
            if (s.getId() == student.getId()) {
                return ResponseEntity.status(HttpStatus.CONFLICT)
                        .build();
            }
        }

        students.add(student);

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(student);
    }

    // 2. Get All Students
    @GetMapping
    public ResponseEntity<List<Student>> getAllStudents() {

        return ResponseEntity.ok(students);
    }

    // 3. Get Student By ID
    @GetMapping("/{id}")
    public ResponseEntity<Student> getStudentById(
            @PathVariable int id) {

        for (Student student : students) {

            if (student.getId() == id) {
                return ResponseEntity.ok(student);
            }
        }

        return ResponseEntity.notFound().build();
    }

    // 4. Update Student
    @PutMapping("/{id}")
    public ResponseEntity<Student> updateStudent(
            @PathVariable int id,
            @RequestBody Student updatedStudent) {

        for (Student student : students) {

            if (student.getId() == id) {

                student.setName(updatedStudent.getName());
                student.setEmail(updatedStudent.getEmail());
                student.setDepartment(
                        updatedStudent.getDepartment());
                student.setSemester(
                        updatedStudent.getSemester());

                return ResponseEntity.ok(student);
            }
        }

        return ResponseEntity.notFound().build();
    }

    // 5. Delete Student
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteStudent(
            @PathVariable int id) {

        for (Student student : students) {

            if (student.getId() == id) {

                students.remove(student);

                return ResponseEntity.noContent().build();
            }
        }

        return ResponseEntity.notFound().build();
    }
}
```

## 10. Application Properties

**File:** `src/main/resources/application.properties`

```properties
spring.application.name=StudentManagementAPI

server.port=8080
```

## 11. REST API Endpoints

The application provides the following five REST API endpoints.

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Add a new student |
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{id}` | Retrieve a student by ID |
| PUT | `/api/students/{id}` | Update student information |
| DELETE | `/api/students/{id}` | Delete a student |

### Base URL

```text
http://localhost:8080/api/students
```

## 12. Sample JSON Requests and Responses

### 12.1 Add Student (POST)

**Request URL:**

```text
POST http://localhost:8080/api/students
```

**Request Body:**

```json
{
    "id": 101,
    "name": "Rahim Ahmed",
    "email": "rahim@gmail.com",
    "department": "CSE",
    "semester": "5th"
}
```

**Expected Response:**

```json
{
    "id": 101,
    "name": "Rahim Ahmed",
    "email": "rahim@gmail.com",
    "department": "CSE",
    "semester": "5th"
}
```

**HTTP Status:** `201 Created`

### 12.2 Add Another Student

```json
{
    "id": 102,
    "name": "Karim Hasan",
    "email": "karim@gmail.com",
    "department": "ICT",
    "semester": "3rd"
}
```

**HTTP Status:** `201 Created`

### 12.3 View All Students (GET)

**Request URL:**

```text
GET http://localhost:8080/api/students
```

**Expected Response:**

```json
[
    {
        "id": 101,
        "name": "Rahim Ahmed",
        "email": "rahim@gmail.com",
        "department": "CSE",
        "semester": "5th"
    },
    {
        "id": 102,
        "name": "Karim Hasan",
        "email": "karim@gmail.com",
        "department": "ICT",
        "semester": "3rd"
    }
]
```

**HTTP Status:** `200 OK`

### 12.4 View Student by ID (GET)

**Request URL:**

```text
GET http://localhost:8080/api/students/101
```

**Expected Response:**

```json
{
    "id": 101,
    "name": "Rahim Ahmed",
    "email": "rahim@gmail.com",
    "department": "CSE",
    "semester": "5th"
}
```

**HTTP Status:** `200 OK`

### 12.5 Update Student (PUT)

**Request URL:**

```text
PUT http://localhost:8080/api/students/101
```

**Request Body:**

```json
{
    "id": 101,
    "name": "Rahim Ahmed Updated",
    "email": "rahim.updated@gmail.com",
    "department": "ICT",
    "semester": "6th"
}
```

**Expected Response:**

```json
{
    "id": 101,
    "name": "Rahim Ahmed Updated",
    "email": "rahim.updated@gmail.com",
    "department": "ICT",
    "semester": "6th"
}
```

**HTTP Status:** `200 OK`

### 12.6 Delete Student (DELETE)

**Request URL:**

```text
DELETE http://localhost:8080/api/students/101
```

**Expected Response:**

No response body.

**HTTP Status:** `204 No Content`

### 12.7 Verify Deleted Student

```text
GET http://localhost:8080/api/students/101
```

**Expected HTTP Status:** `404 Not Found`

## 13. Postman API Testing

Postman was used to test all REST API endpoints.

Testing procedures:

1. Open Postman.
2. Create a new HTTP request.
3. Select the appropriate HTTP method.
4. Enter the API endpoint URL.
5. For POST and PUT, select Body → raw → JSON.
6. Enter the JSON request data.
7. Click Send.
8. Check the response and HTTP status code.

### Postman Testing Screenshots

**Test 1: Add Student (POST)**

![POST Student Screenshot](screenshots/postman-post.png)

**Test 2: View All Students (GET)**

![GET All Students Screenshot](screenshots/postman-get-all.png)

**Test 3: View Student by ID (GET)**

![GET Student by ID Screenshot](screenshots/postman-get-by-id.png)

**Test 4: Update Student (PUT)**

![PUT Student Screenshot](screenshots/postman-put.png)

**Test 5: Delete Student (DELETE)**

![DELETE Student Screenshot](screenshots/postman-delete.png)

> Note: Add your actual Postman screenshots inside the `screenshots` folder using the filenames shown above.

## 14. HTTP Status Codes

| Status Code | Meaning | Usage |
|---|---|---|
| 200 | OK | Successful GET and PUT |
| 201 | Created | Student successfully added |
| 204 | No Content | Student successfully deleted |
| 404 | Not Found | Student ID does not exist |
| 409 | Conflict | Duplicate student ID |

## 15. How to Run the Project

### Prerequisites

- Java JDK 17 or later.
- Maven.
- IntelliJ IDEA or another Java IDE.
- Postman.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/StudentManagementAPI.git
```

### Step 2: Open the Project

Open the project folder in IntelliJ IDEA.

### Step 3: Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

Or run the main application class:

```text
StudentManagementApiApplication.java
```

### Step 4: Test the API

Open Postman and use:

```text
http://localhost:8080/api/students
```

The application is now ready to use.

## 16. Docker Configuration (Optional Deployment)

**File:** `Dockerfile`

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .

COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build Docker Image:

```bash
docker build -t student-management-api .
```

Run Docker Container:

```bash
docker run -p 8080:8080 student-management-api
```

## 17. Learning Outcomes

After completing this project, I gained practical knowledge of:

- Creating a Spring Boot application.
- Developing RESTful web services.
- Understanding the MVC architecture.
- Using `@RestController` and request mapping annotations.
- Handling HTTP methods.
- Working with JSON data.
- Implementing CRUD operations.
- Managing data using ArrayList.
- Testing APIs using Postman.
- Understanding HTTP response status codes.

## 18. Limitations

- Student information is stored temporarily in an ArrayList.
- Data is lost when the application restarts.
- No permanent database is connected.
- Authentication and authorization are not implemented.

These limitations are acceptable for this basic assignment because database integration was not mandatory.

## 19. Conclusion

The Student Management REST API project successfully demonstrates the implementation of a RESTful web application using Java Spring Boot.

All five required CRUD operations have been implemented using appropriate HTTP methods. Postman can be used to test the API endpoints and verify their responses.

Through this assignment, I gained practical experience in Spring Boot, REST API development, JSON data handling, HTTP methods, and API testing.

This project provides a foundation for developing more advanced backend applications.

---

## 20. Project References

- [Spring Boot Official Documentation](https://docs.spring.io/spring-boot/index.html)
- [Spring Initializr](https://start.spring.io/)
- [Postman Documentation](https://learning.postman.com/)
- [Java Documentation](https://docs.oracle.com/en/java/)
- [Reference GitHub Repository](https://github.com/rahmanziaur/TestSpringREST)

---

## 21. Project Links

**GitHub Repository:**

[Add Your GitHub Repository URL Here]

**Live Application URL:**

[Add Your Deployed Application URL Here]

---

<p align="center">
  <strong>Submitted by</strong><br>
  Apurbo Kumar Roy<br>
  Student ID: it24008<br>
  Department of ICT<br>
  MBSTU
</p>
