# Code Generations

Explyt adds Spring-aware generators to **Code → Generate** (`Alt+Insert` / `⌘N`). Available in Java and Kotlin where applicable.

## Generators

- **Spring Web Method** from URL/cURL — generate a Spring Web annotated method.
- **HttpClient Method** from URL/cURL — generate standalone `java.net.http.HttpClient` code (Java 11+), useful outside Spring.
- **JPA `equals`/`hashCode`** for Java entities — proxy-safe Hibernate approach (`final`, type check, non-null `@Id`).
- **OpenAPI generation** for a project (see [Spring Web & OpenAPI REST client](Spring-Web-&-OpenApi-rest-client)).
- **Properties ↔ YAML** conversion (editor popup menu).
- **`@PostConstruct` / `@PreDestroy`** lifecycle method stubs.

## Spring `@PostConstruct` & `@PreDestroy`

https://github.com/user-attachments/assets/f584714d-27f2-47a9-9431-30cdf863d32a

## JPA `equals` & `hashCode` — best practice

https://github.com/user-attachments/assets/0b4e31f4-5bd3-4991-a7c2-5f83c5301c77

## Spring Web methods by URL & cURL

https://github.com/user-attachments/assets/138ad5e3-c429-4a5b-9665-83bbed22c859

See also: [Features](Features) · [Usage](Usage)
