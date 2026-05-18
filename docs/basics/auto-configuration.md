# Auto Configuration

## What it means

Spring Boot looks at what's on your classpath and automatically sets up beans you'd otherwise have to configure manually.

Example: add `spring-boot-starter-web` to your pom.xml and Spring Boot automatically configures:

- An embedded Tomcat server
- Jackson for JSON serialization
- A `DispatcherServlet`

You don't write any of that setup code.

---

## How to see what got configured

Add this to `application.properties` to print all auto-configured beans at startup:

```properties
logging.level.org.springframework.boot.autoconfigure=DEBUG
```

---

## Overriding auto-configuration

Auto-config backs off if you define your own bean. For example, if you define your own `DataSource` bean, Spring Boot won't create one automatically.

```java
@Bean
public DataSource dataSource() {
    // your custom datasource
}
```

---

## application.properties

Most auto-config behavior is tunable here without writing Java code:

```properties
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
```