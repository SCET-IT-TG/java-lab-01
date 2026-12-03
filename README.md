# Java Lab 01: Maven Project, `var` & Automated Grading

## Environment
- **JDK:** 27 (`<maven.compiler.release>27</maven.compiler.release>`)
- **Build Tool:** Apache Maven 3.10+

## Task
Implement under package `com.scet`:
- `src/main/java/com/scet/Student.java`: `name`, numeric `marks` (`int` or `double`), parameterized constructor, `getName()`, `getMarks()`.
- `src/main/java/com/scet/Lab01App.java`: use local variable type inference (`var`) inside `main(String[] args)` (and/or `describeStudent`) to instantiate `Student` and print student details cleanly.

> Students do **not** need to write unit tests; Moodle runs its trusted JUnit 5 grading suite automatically against your public GitHub repository.

## Local Verification
```bash
mvn clean compile exec:java
```
