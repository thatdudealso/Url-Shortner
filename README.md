# URL shortener

Spring Boot URL shortener. The project file is `URLShortener-master/URLShortnerProject/pom.xml`. Its name is `URLShortnerProject` and its description is `URL Shortner`.

## Stack

- Spring Boot 2.2.6
- Java 8
- Thymeleaf and a static page at `src/main/resources/templates/index.html`
- H2 in memory, from `application.properties` (`jdbc:h2:mem:URL`)

From `URLShortener-master/URLShortnerProject`:

```bash
./mvnw spring-boot:run
```

There is a Maven wrapper in that folder. This repository has no separate test suite beyond `UrlShortnerProjectApplicationTests`.
