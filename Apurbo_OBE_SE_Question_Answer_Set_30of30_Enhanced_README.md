# 📘 Software Engineering – Software Design
## Complete Question & Answer (Exam Preparation)

<div align="center">

**Mawlana Bhashani Science and Technology University (MBSTU)**

**Department of Information and Communication Technology (ICT)**

</div>

---

## 👨‍🎓 Student Information

| Information | Details |
|---|---|
| **Name** | Apurbo Kumar Roy |
| **Student ID** | IT24008 |
| **Department** | Information and Communication Technology (ICT) |
| **University** | Mawlana Bhashani Science and Technology University |
| **Course** | Software Engineering |
| **Topic** | Software Design |

---

## 📑 Table of Contents

1. [Course Topics and Marks Distribution](#1-course-topics-and-marks-distribution)
2. [Question 1 – Short Questions](#2-question-1--short-questions)
3. [Question 2 – Modularity](#3-question-2--modularity)
4. [Question 3 – CBO and LCOM2 Metrics](#4-question-3--cbo-and-lcom2-metrics)
5. [Question 4 – Architectural Styles](#5-question-4--architectural-styles)
6. [Question 5 – Facade Design Pattern](#6-question-5--facade-design-pattern)
7. [Question 6 – Adapter vs Composite Pattern](#7-question-6--adapter-vs-composite-pattern)
8. [Question 7 – ORM and Inheritance Mapping](#8-question-7--orm-and-inheritance-mapping)
9. [Course Outcomes](#9-course-outcomes)
10. [Final Revision Checklist](#10-final-revision-checklist)

---

# 1. Course Topics and Marks Distribution

| Topic | Slides | Marks | Percentage |
|---|---:|---:|---:|
| GoF Design Patterns (Composite, Adapter, Facade) | 40–80 | 14 | 35% |
| Enterprise Application Architecture Patterns | 81–108 | 10 | 25% |
| Design Quality and CK Metrics | 15–29 | 6 | 15% |
| Design Fundamentals | 2–14 | 5 | 12.5% |
| Architectural Styles | 30–39 | 5 | 12.5% |
| **Total** | | **40** | **100%** |

### Topics Not Included
- More Topics Extension Material (Slides 109–146).
- User Interface Design Chapter (Slides 147–155).

---

# 2. Question 1 – Short Questions (10 Marks)

### Q1(a) Define Coupling. [2 Marks]

**Answer:**

Coupling is a measure of the degree of interdependence between different modules or components in a software system.

- Low coupling means components are less dependent on each other.
- High coupling means components are highly dependent on each other.

**Key Point:** Good software design aims to achieve low coupling.

---

### Q1(b) What does the WMC metric measure? [2 Marks]

**Answer:**

WMC (Weighted Methods per Class) measures the total complexity of all methods in a class.

It can be calculated by adding the complexity of each method in the class.

**Formula:**

`WMC = C1 + C2 + C3 + ... + Cn`

Where:
- C = Complexity of each method.
- n = Total number of methods.

A higher WMC value indicates that the class may be more complex and difficult to maintain.

---

### Q1(c) Name the three components of the MVC architectural style. [2 Marks]

**Answer:**

The three components of the MVC (Model-View-Controller) architectural style are:

1. **Model:** Manages application data and business logic.
2. **View:** Displays information to the user.
3. **Controller:** Handles user input and coordinates between the Model and View.

---

### Q1(d) State the intent of the Composite pattern. [2 Marks]

**Answer:**

The intent of the Composite pattern is to compose objects into tree-like structures to represent part-whole hierarchies.

It allows clients to treat individual objects and groups of objects uniformly.

**Example:** A file system where files and folders are treated through a common interface.

---

### Q1(e) What is the Domain Model pattern? [2 Marks]

**Answer:**

The Domain Model pattern is an object model of a domain that incorporates both data and business behavior.

It represents real-world business concepts as objects containing attributes and methods.

**Example:** In a university management system, Student, Teacher and Course can be represented as domain objects.

---

# 3. Question 2 – Modularity

**Question:** Explain modularity in software design. Why is it good practice to decompose a system into components with well-defined interfaces? [3 Marks]

### Answer:

**Modularity** is the process of dividing a large software system into smaller, independent and manageable components or modules. Each module performs a specific responsibility.

A modular system consists of different components that communicate through well-defined interfaces.

### Why is Modularity Important?

1. **Easy Maintenance:** Changes in one module have minimal impact on other modules.
2. **Reusability:** Modules can be reused in different applications.
3. **Low Coupling:** Modules have fewer dependencies on each other.
4. **High Cohesion:** Each module focuses on a specific responsibility.
5. **Easy Development:** Different developers can work on different modules independently.

### Example:

A university management system can be divided into:

- Student Management Module
- Teacher Management Module
- Course Management Module
- Examination Module

Each module performs a separate task and communicates through defined interfaces.

**Conclusion:** Modularity makes software easier to understand, develop, test, maintain and reuse.

---

# 4. Question 3 – CBO and LCOM2 Metrics

**Question:** Explain what the CBO metric tells us about a class, and what a high CBO value indicates. Write the formula for LCOM2 and explain what the values 0 and 1 mean. [4 Marks]

### Answer:

### (a) CBO (Coupling Between Objects)

CBO measures the number of other classes to which a particular class is coupled or connected.

In simple words, it tells us how many other classes a class depends on.

**High CBO indicates:**

1. The class depends on many other classes.
2. The class has high coupling.
3. Changes in other classes may affect it.
4. Testing and maintenance become more difficult.
5. Reusability may decrease.

**Conclusion:** A lower CBO value generally indicates better maintainability and less dependency.

### (b) LCOM2 (Lack of Cohesion in Methods)

LCOM2 measures the lack of cohesion among the methods of a class.

It indicates how effectively the methods of a class use its attributes.

**Formula:**

`LCOM2 = 1 - [Σ m(Ai) / (m × a)]`

Where:

- `m` = Total number of methods.
- `a` = Total number of attributes.
- `m(Ai)` = Number of methods that access attribute Ai.
- `Σ m(Ai)` = Total method-attribute access relationships.

### Meaning of LCOM2 Values

| LCOM2 Value | Meaning | Cohesion |
|---|---|---|
| 0 | Every method uses every attribute. | Highest cohesion |
| 1 | No method uses any attribute. | Lowest cohesion |

**Conclusion:** A lower LCOM2 value indicates better cohesion in a class.

---

# 5. Question 4 – Architectural Styles

**Question:** Explain the layered and the event-based architectural styles. Give one difference between them. [3 Marks]

### Answer:

### (a) Layered Architectural Style

The Layered Architectural Style organizes a software system into multiple layers.

Each layer provides services to the layer above it and uses services from the layer below it.

**Common Layers:**

1. Presentation Layer – Handles user interfaces.
2. Business Logic Layer – Handles business operations.
3. Data Access Layer – Communicates with the database.
4. Database Layer – Stores application data.

**Example:** A web application with separate presentation, business logic and database layers.

### (b) Event-Based Architectural Style

The Event-Based Architectural Style allows components to communicate by generating and responding to events.

One component produces an event, and other interested components react to that event without requiring direct communication.

**Example:** In an online shopping system, when an order is placed, separate components can respond to the event by updating inventory and sending an email notification.

### Difference Between Layered and Event-Based Architecture

| Layered Architecture | Event-Based Architecture |
|---|---|
| Organized into hierarchical layers. | Organized around events. |
| Components communicate through defined layers. | Components communicate through event notifications. |
| Generally follows a structured call hierarchy. | Components are more loosely coupled. |
| Example: Three-tier application. | Example: Notification system. |

**Conclusion:** Layered architecture focuses on hierarchical organization, whereas event-based architecture focuses on event-driven communication.

---

# 6. Question 5 – Facade Design Pattern

**Question:** Explain the Facade pattern. Describe its intent, its participants, two benefits and one liability. [7 Marks]

### Answer:

### 1. Definition

The Facade pattern is a structural design pattern that provides a unified and simplified interface to a complex subsystem.

It hides the internal complexity of a subsystem and makes it easier for clients to interact with it.

### 2. Intent

The main intent of the Facade pattern is:

"To provide a unified interface to a set of interfaces in a subsystem."

It defines a higher-level interface that makes the subsystem easier to use.

### 3. Participants

There are three main participants in the Facade pattern:

**1. Facade:**
- Provides a simple interface to the subsystem.
- Knows which subsystem classes handle a request.
- Delegates requests to the appropriate subsystem classes.

**2. Subsystem Classes:**
- Perform the actual operations.
- Contain the internal business logic.
- Do not need to know about the Facade.

**3. Client:**
- Communicates with the Facade.
- Does not need to interact directly with all subsystem classes.

### 4. Structure of Facade Pattern

```text
             Client
                |
                v
             Facade
                |
       -------------------
       |        |        |
       v        v        v
   Subsystem  Subsystem  Subsystem
     Class A    Class B    Class C
```

### 5. Benefits of Facade Pattern

**Benefit 1: Simplifies Complexity**

It provides a simple interface and hides the complexity of multiple subsystem classes.

**Benefit 2: Reduces Coupling**

The client does not need to depend directly on multiple subsystem classes. This reduces dependency and makes the system easier to maintain.

**Other Benefits:**
- Improves usability.
- Makes the subsystem easier to understand.
- Provides better separation between clients and subsystems.

### 6. Liability of Facade Pattern

**Increased Complexity of Facade Class:**

The Facade class may become large and difficult to maintain if it handles too many responsibilities or becomes tightly coupled to all subsystem classes.

### 7. Real-Life Example

Consider an online shopping system.

To place an order, a customer may need to interact with:

- Payment System
- Inventory System
- Shipping System
- Notification System

Without a Facade, the client must communicate with each system separately.

With a Facade, the client simply calls:

`placeOrder()`

The Facade coordinates all the necessary operations internally.

**Conclusion:** The Facade pattern simplifies the interaction between clients and complex subsystems by providing a unified interface.

---

# 7. Question 6 – Adapter vs Composite Pattern

**Question:** Differentiate between the Adapter pattern and the Composite pattern in terms of their intent and the way their participants are structured. [5 Marks]

### Answer:

Both Adapter and Composite are structural design patterns in the Gang of Four (GoF) design pattern collection.

However, they solve different design problems.

### 1. Adapter Pattern

**Definition:**

The Adapter pattern converts the interface of an existing class into another interface that clients expect.

It allows incompatible classes to work together.

**Intent:**

To make incompatible interfaces compatible.

**Participants:**

1. **Client:** Uses the Target interface.
2. **Target:** Defines the interface expected by the client.
3. **Adapter:** Implements the Target interface and translates requests.
4. **Adaptee:** The existing class with an incompatible interface.

**Structure:**

```text
       Client
          |
          v
        Target
          ^
          |
        Adapter
          |
          v
        Adaptee
```

**Example:**

A power adapter allows a device with one plug type to connect to a different electrical socket.

### 2. Composite Pattern

**Definition:**

The Composite pattern composes objects into tree-like structures to represent part-whole hierarchies.

It allows clients to treat individual objects and compositions uniformly.

**Intent:**

To represent hierarchical structures and treat individual objects and groups of objects in the same way.

**Participants:**

1. **Component:** Defines the common interface for objects.
2. **Leaf:** Represents an individual object with no children.
3. **Composite:** Contains child components and manages them.

**Structure:**

```text
             Component
                 |
          ----------------
          |              |
          v              v
         Leaf         Composite
                           |
                    -------------
                    |           |
                    v           v
                   Leaf        Leaf
```

**Example:**

In a file system:
- File represents a Leaf.
- Folder represents a Composite.
- Both can be treated through a common Component interface.

### 3. Difference Between Adapter and Composite

| Adapter Pattern | Composite Pattern |
|---|---|
| Converts one interface into another. | Organizes objects into tree structures. |
| Makes incompatible classes work together. | Treats individual objects and groups uniformly. |
| Uses Target, Adapter and Adaptee. | Uses Component, Leaf and Composite. |
| Focuses on interface compatibility. | Focuses on part-whole hierarchy. |
| Example: Power adapter. | Example: File and folder system. |

**Conclusion:** Adapter changes an interface to make incompatible classes work together, whereas Composite builds hierarchical structures where individual objects and groups are treated uniformly.

---

# 8. Question 7 – ORM and Inheritance Mapping

## Q7(a) Explain Object-Relational Mapping (ORM). Describe how a class and its objects are represented in the database. [4 Marks]

### Answer:

### 1. Definition of ORM

Object-Relational Mapping (ORM) is a programming technique that maps objects in an object-oriented programming language to relational database tables.

It allows developers to work with database records as objects instead of writing SQL queries for every operation.

### 2. How ORM Works

ORM connects object-oriented classes with relational database tables.

The mapping works as follows:

1. Each class in the domain model is represented by a corresponding database table.
2. Each object of a class is represented as a row in that table.
3. Class attributes are represented as table columns.
4. Object attribute values are stored in the corresponding columns.

### 3. Example

Consider the following Java class:

```java
class Student {
    int id;
    String name;
    double cgpa;
}
```

Its database representation will be:

**Student Table**

| id | name | cgpa |
|---:|---|---:|
| 101 | Apurbo | 3.50 |
| 102 | Rahim | 3.80 |
| 103 | Karim | 3.60 |

Here:

- Student class → Student table.
- Class attributes → Table columns.
- Student objects → Table rows.

### 4. Benefits of ORM

- Reduces manual SQL coding.
- Simplifies database operations.
- Improves code maintainability.
- Helps developers work with database records as objects.

**Conclusion:** ORM provides a bridge between object-oriented programming and relational databases by mapping classes to tables and objects to rows.

---

## Q7(b) Explain Single Table Inheritance and Class Table Inheritance. Give one disadvantage of each. [4 Marks]

### Answer:

Inheritance mapping is a technique used to represent an object-oriented inheritance hierarchy in a relational database.

Two common inheritance mapping strategies are Single Table Inheritance and Class Table Inheritance.

### 1. Single Table Inheritance (STI)

**Definition:**

Single Table Inheritance stores the entire inheritance hierarchy in a single database table.

The table contains columns for all attributes of the parent class and its child classes.

A discriminator column is generally used to identify the type of object stored in each row.

**Example:**

Suppose we have a parent class `Person` and two child classes `Student` and `Teacher`.

**Person Table**

| id | name | type | student_id | salary |
|---:|---|---|---|---:|
| 1 | Apurbo | Student | 101 | NULL |
| 2 | Rahim | Teacher | NULL | 30000 |
| 3 | Karim | Student | 102 | NULL |

Here:
- All classes are stored in one table.
- The `type` column identifies whether the record is a Student or Teacher.
- Some columns may contain NULL values.

**Disadvantage:**

It can waste database storage space because many columns may contain NULL values for particular object types.

### 2. Class Table Inheritance (CTI)

**Definition:**

Class Table Inheritance stores each class in a separate database table.

The parent class has its own table, and each child class has a separate table linked to the parent through a foreign key.

**Example:**

**Person Table**

| id | name |
|---:|---|
| 1 | Apurbo |
| 2 | Rahim |

**Student Table**

| person_id | student_id |
|---:|---:|
| 1 | 101 |

**Teacher Table**

| person_id | salary |
|---:|---:|
| 2 | 30000 |

Here:
- Person has its own table.
- Student has a separate table.
- Teacher has a separate table.
- `person_id` connects child tables with the parent table.

**Disadvantage:**

Retrieving a complete child object may require multiple JOIN operations between tables, which can increase query complexity and reduce performance.

### 3. Difference Between STI and CTI

| Single Table Inheritance | Class Table Inheritance |
|---|---|
| Stores the entire hierarchy in one table. | Stores each class in a separate table. |
| Uses one common table. | Uses multiple related tables. |
| May contain many NULL values. | Reduces unnecessary NULL columns. |
| Usually requires fewer JOIN operations. | May require multiple JOIN operations. |
| Easy to retrieve complete objects from one table. | Requires joining parent and child tables. |

**Conclusion:** Single Table Inheritance stores all classes in one table, whereas Class Table Inheritance stores each class in a separate table connected through foreign keys.

---

# 9. Course Outcomes (CO)

| CO | Course Outcome | Bloom Level |
|---|---|---|
| CO1 | Recall and explain modularity, coupling and cohesion. | C1, C2 |
| CO2 | Explain design quality using OO metrics (CBO, WMC, LCOM). | C1, C2 |
| CO3 | Describe architectural styles such as Layered, Event-Based and MVC. | C1, C2 |
| CO4 | Explain GoF patterns (Composite, Adapter, Facade). | C1, C2 |
| CO5 | Describe enterprise application patterns such as ORM and inheritance mapping. | C1, C2 |

### Marks Distribution by Course Outcome

| Course Outcome | Marks |
|---|---:|
| CO1 | 5 |
| CO2 | 6 |
| CO3 | 5 |
| CO4 | 14 |
| CO5 | 10 |
| **Total** | **40** |

---

# 10. Final Revision Checklist

Use this checklist before your examination.

### Design Fundamentals
- [ ] Coupling
- [ ] Modularity
- [ ] Cohesion
- [ ] Well-defined interfaces

### Design Quality and CK Metrics
- [ ] CBO
- [ ] WMC
- [ ] LCOM2 formula
- [ ] Meaning of LCOM2 = 0 and 1

### Architectural Styles
- [ ] Layered Architecture
- [ ] Event-Based Architecture
- [ ] MVC Architecture

### GoF Design Patterns
- [ ] Adapter Pattern – Intent and Participants
- [ ] Composite Pattern – Intent and Participants
- [ ] Facade Pattern – Intent, Participants, Benefits and Liability
- [ ] Adapter vs Composite comparison

### Enterprise Application Architecture
- [ ] Domain Model Pattern
- [ ] Object-Relational Mapping (ORM)
- [ ] Single Table Inheritance (STI)
- [ ] Class Table Inheritance (CTI)

---

## 📊 Examination Information

| Description | Details |
|---|---|
| Total Marks | 40 |
| Total Time | 60 Minutes |
| C1 – Knowledge | 10 Marks (25%) |
| C2 – Understanding | 30 Marks (75%) |

### Suggested Time Allocation

| Question | Marks | Time |
|---|---:|---:|
| Q1 | 10 | 8 min |
| Q2 | 3 | 4 min |
| Q3 | 4 | 6 min |
| Q4 | 3 | 5 min |
| Q5 | 7 | 11 min |
| Q6 | 5 | 8 min |
| Q7 | 8 | 13 min |
| Revision | — | 5 min |
| **Total** | **40** | **60 min** |

---

<div align="center">

## ⭐ Prepared By

**Apurbo Kumar Roy**

**Student ID: IT24008**

Department of Information and Communication Technology (ICT)

Mawlana Bhashani Science and Technology University (MBSTU)

---

*Software Design – Complete Exam Preparation Notes*

**Happy Learning & Best of Luck! 🚀**

</div>
