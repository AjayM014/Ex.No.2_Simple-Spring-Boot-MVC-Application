# Experiment 2 – Simple Spring Boot MVC Application
## NAME : AJAY M
## REG NO : 212223040009

## AIM

To develop a simple Spring Boot MVC (Model-View-Controller) application that uses a Controller to handle HTTP requests, a Model to pass data, and a View (Thymeleaf) to render dynamic HTML pages.

## ALGORITHM

1. Create a new Spring Boot project using Spring Initializr.
2. Add the following dependencies:
   - Spring Web
   - Thymeleaf
3. Set up the project structure:
   - Create the main class annotated with `@SpringBootApplication`.
   - Create a Controller class annotated with `@Controller`.
   - Create HTML templates inside `src/main/resources/templates`.
4. Create a Controller:
   - Define a method to handle HTTP GET requests using `@GetMapping`.
   - Pass data to the view using the `Model` object.
   - Return the view name from the controller.
5. Create a View:
   - Create an HTML file named `index.html` inside the `templates` folder.
   - Use Thymeleaf syntax to display dynamic content.
6. Configure the application port as `8081` in `application.properties`.
7. Run the Spring Boot application.
8. Open a browser and navigate to `http://localhost:8081/`.
9. Verify that the welcome message is displayed.

## PROGRAM

### Project Structure

```text
spring-mvc-demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/mvc/
│       │       ├── MvcApplication.java
│       │       └── HomeController.java
│       └── resources/
│           ├── templates/
│           │   └── index.html
│           └── application.properties
└── pom.xml
```

### 1. pom.xml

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
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>spring-mvc-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>Spring MVC Demo</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Thymeleaf -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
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

### 2. MvcApplication.java (Main Class)

```java
package com.example.mvc;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MvcApplication {

    public static void main(String[] args) {
        SpringApplication.run(MvcApplication.class, args);
    }
}
```

### 3. HomeController.java (Controller)

```java
package com.example.mvc;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {

    @GetMapping("/")
    public String homePage(Model model) {

        model.addAttribute("message",
                "Welcome to Spring Boot MVC!");

        return "index";
    }
}
```

### 4. index.html (View)

Location: `src/main/resources/templates/index.html`

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Spring MVC</title>
</head>
<body>

    <h1 th:text="${message}">Default Message</h1>

</body>
</html>
```

### 5. application.properties

Location: `src/main/resources/application.properties`

```properties
server.port=8081
```

## OUTPUT

When the application is executed successfully, open the following URL in your browser:

**http://localhost:8081/**

The browser displays:


<img width="956" height="413" alt="image" src="https://github.com/user-attachments/assets/6bd2055a-28d4-4a21-a397-b5dbdff233b8" />


## RESULT

Thus, a simple Spring Boot MVC application was successfully developed and executed using Spring Web and Thymeleaf. The Controller handles HTTP requests, the Model transfers data, and the View displays dynamic content.

---

**Technologies Used:**
- Java 17
- Spring Boot
- Spring Web
- Thymeleaf
- Maven
- HTML
