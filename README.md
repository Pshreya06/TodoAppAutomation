# Todo App Automation (Selenium + TestNG + Maven)

Automated test suite for the TodoMVC web application
(https://todomvc.com/examples/react/dist/), built with Java, Selenium WebDriver,
TestNG and Maven in Eclipse.

## Tech stack
- Java 17+
- Selenium WebDriver 4.39.0
- TestNG 7.11.0
- Maven
- Google Chrome

## What is tested (20 tests)
| Class | Tests |
| --- | --- |
| AddTodoTest | Add one todo, add several, reject empty input |
| CompleteTodoTest | Mark complete, items-left counter, un-complete |
| EditDeleteTodoTest | Edit a todo, delete one, delete one of many |
| FilterTest | Active, Completed, All, clear completed, toggle all |
| TodoDataProviderTest | Five text values through a TestNG DataProvider |
| TodoEndToEndTest | Add, edit, complete, filter, clear and delete in one flow |

## Features
- `BaseTest` with `@BeforeMethod` / `@AfterMethod` for browser setup and teardown
- Explicit waits and a page-load timeout to avoid flaky tests
- `TestListener` saves a screenshot to `screenshots/` when a test fails
- Suite configured in `testng.xml`

## Project structure
```
src/main/resources/testng.xml
src/test/java/com/todo/tests/
    BaseTest.java
    AddTodoTest.java
    CompleteTodoTest.java
    EditDeleteTodoTest.java
    FilterTest.java
    TodoDataProviderTest.java
    TodoEndToEndTest.java
    TestListener.java
pom.xml
```

## How to run
1. Clone the repository and import it in Eclipse as an existing Maven project.
2. Right-click the project, then Maven, then Update Project.
3. Install the TestNG plugin for Eclipse if it is not installed.
4. Right-click `testng.xml`, then Run As, then TestNG Suite.

Result of the final run: 20 tests, 20 passed, 0 failed.
