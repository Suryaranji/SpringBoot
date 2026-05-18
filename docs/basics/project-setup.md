# Project Setup

## Creating a project with Spring Initializr

Go to [start.spring.io](https://start.spring.io), pick:

- **Project**: Maven
- **Language**: Java
- **Spring Boot**: latest stable
- **Dependencies**: Spring Web (add more as needed)

Download, unzip, open in IDE.

---

## The main class

```java
@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```

`@SpringBootApplication` is three annotations combined:

- `@Configuration` — this class can define beans
- `@EnableAutoConfiguration` — let Spring Boot auto-configure things
- `@ComponentScan` — scan this package and sub-packages for components

---

## Running

```bash
./mvnw spring-boot:run
```

Or run the main class directly from your IDE.