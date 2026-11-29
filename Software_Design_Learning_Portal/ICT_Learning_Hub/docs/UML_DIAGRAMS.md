# UML Diagrams — ICT Learning Hub

**Project:** ICT Learning Hub  
**Developer:** Apurbo Kumar Roy  
**Student ID:** IT24008  
**Department:** Information and Communication Technology (ICT)  
**University:** Mawlana Bhashani Science and Technology University (MBSTU)

This document contains four UML-style diagrams for the current learning-portal prototype and its planned full version. GitHub renders the Mermaid diagrams directly.

> **Implementation note:** The current project is a front-end prototype. Login, teacher/admin roles, central database storage, and server-side exam processing are proposed future features, not implemented features.

## 1. Use Case Diagram

**Prepared by:** Apurbo Kumar Roy  
**Student ID:** IT24008  
**Department:** Information and Communication Technology (ICT)  
**University:** Mawlana Bhashani Science and Technology University (MBSTU)


Shows the main interactions of students, teachers, and administrators with the planned complete system.

```mermaid
flowchart LR
    Student([Student])
    Teacher([Teacher])
    Admin([Administrator])

    subgraph System["ICT Learning Hub | Apurbo Kumar Roy | IT24008 | ICT, MBSTU"]
        UC1([View Theory Materials])
        UC2([Complete Lab Tasks])
        UC3([Practice MCQs])
        UC4([Take Online Exam])
        UC5([View Progress and Results])
        UC6([Manage Theory Materials])
        UC7([Create Lab Assignments])
        UC8([Create Questions and Exams])
        UC9([Evaluate Submissions])
        UC10([Manage Users and Courses])
    end

    Student --> UC1
    Student --> UC2
    Student --> UC3
    Student --> UC4
    Student --> UC5
    Teacher --> UC6
    Teacher --> UC7
    Teacher --> UC8
    Teacher --> UC9
    Admin --> UC10
```

## 2. Class Diagram

**Prepared by:** Apurbo Kumar Roy  
**Student ID:** IT24008  
**Department:** Information and Communication Technology (ICT)  
**University:** Mawlana Bhashani Science and Technology University (MBSTU)


Shows the main domain classes proposed for a future backend implementation.

```mermaid
classDiagram
    note for User "Prepared by: Apurbo Kumar Roy | ID: IT24008 | ICT, MBSTU"
    class User {
        +Long id
        +String name
        +String email
        +String passwordHash
        +login()
        +logout()
    }
    class Student {
        +String studentId
        +viewProgress()
        +takeExam()
        +submitLab()
    }
    class Teacher {
        +String employeeId
        +createMaterial()
        +createExam()
        +evaluateSubmission()
    }
    class Admin {
        +manageUsers()
        +manageCourses()
    }
    class Course {
        +Long courseId
        +String title
        +String courseCode
    }
    class LearningMaterial {
        +Long materialId
        +String title
        +String content
        +String materialType
    }
    class LabTask {
        +Long taskId
        +String title
        +String instructions
        +String deadline
    }
    class Exam {
        +Long examId
        +String title
        +int durationMinutes
    }
    class Question {
        +Long questionId
        +String questionText
        +String correctAnswer
        +int marks
    }
    class Submission {
        +Long submissionId
        +String answer
        +double marksObtained
        +String submittedAt
    }

    User <|-- Student
    User <|-- Teacher
    User <|-- Admin
    Teacher "1" --> "0..*" LearningMaterial : creates
    Teacher "1" --> "0..*" LabTask : assigns
    Teacher "1" --> "0..*" Exam : prepares
    Course "1" --> "0..*" LearningMaterial : contains
    Course "1" --> "0..*" LabTask : includes
    Course "1" --> "0..*" Exam : schedules
    Exam "1" *-- "1..*" Question : contains
    Student "1" --> "0..*" Submission : makes
    Submission "*" --> "1" LabTask : for
    Submission "*" --> "0..1" Exam : for
```

## 3. Activity Diagram — Student Learning Workflow

**Prepared by:** Apurbo Kumar Roy  
**Student ID:** IT24008  
**Department:** Information and Communication Technology (ICT)  
**University:** Mawlana Bhashani Science and Technology University (MBSTU)


Shows a typical path a student follows from opening the portal to reviewing progress.

```mermaid
flowchart TD
    Start([Start]) --> Open[Open ICT Learning Hub]
    Open --> Choose{Choose a section}
    Choose -->|Theory| Read[Read topic materials]
    Choose -->|Lab| Lab[Open lab task and follow steps]
    Choose -->|Practice| Practice[Attempt practice questions]
    Choose -->|Exam| Exam[Start timed mock exam]
    Read --> Continue{Continue learning?}
    Lab --> Continue
    Practice --> Continue
    Exam --> Submit[Submit answers or timer expires]
    Submit --> Result[View exam result and explanations]
    Result --> Progress[Review learning progress]
    Continue -->|Yes| Choose
    Continue -->|No| Progress
    Progress --> End([Finish])
```

## 4. Sequence Diagram — Taking an Online Exam

**Prepared by:** Apurbo Kumar Roy  
**Student ID:** IT24008  
**Department:** Information and Communication Technology (ICT)  
**University:** Mawlana Bhashani Science and Technology University (MBSTU)


Shows the planned interaction between a student, the web interface, exam service, and database in a future full-stack version.

```mermaid
sequenceDiagram
    actor Student
    participant UI as Web Interface
    participant ExamService as Exam Service
    participant DB as Database

    Student->>UI: Select an exam
    UI->>ExamService: Request exam details
    ExamService->>DB: Load exam and questions
    DB-->>ExamService: Return exam data
    ExamService-->>UI: Send exam questions
    UI-->>Student: Display questions and timer
    Student->>UI: Submit answers
    UI->>ExamService: Send submitted answers
    ExamService->>ExamService: Calculate score
    ExamService->>DB: Save attempt and result
    DB-->>ExamService: Confirm saved result
    ExamService-->>UI: Return score and feedback
    UI-->>Student: Display result
```

## Diagram Summary

| No. | Diagram | Purpose |
|---|---|---|
| 1 | Use Case Diagram | Identifies system actors and their functions |
| 2 | Class Diagram | Describes proposed classes and relationships |
| 3 | Activity Diagram | Explains the student learning workflow |
| 4 | Sequence Diagram | Explains the online examination interaction |

## How to View

- Open this file on GitHub to see the Mermaid diagrams rendered.
- Use a Markdown editor that supports Mermaid to preview the diagrams locally.
- Edit the Mermaid code blocks to update the diagrams.
