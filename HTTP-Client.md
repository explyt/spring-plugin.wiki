# HTTP Client

Explyt brings a built-in HTTP client to IntelliJ IDEA Community Edition. There are **two ways** to test HTTP requests — pick the one that fits your workflow.

## 1. Swagger UI from Spring annotations

Define requests with familiar **Spring Web annotations**; the plugin generates OpenAPI and opens **Swagger UI inside the IDE**. Best for Spring Web (Java/Kotlin) methods. Swagger UI needs the IDE's embedded browser (JCEF), so it is not available in IDEs without JCEF, such as Android Studio.

→ [Spring Web & OpenAPI REST client](Spring-Web-&-OpenApi-rest-client)

## 2. `.http` / `.rest` files (RFC 7230)

Run `.http`/`.rest` files with the **JetBrains HttpClient CLI** or **httpYac**. Best if you already use request files.

→ [`.http` / `.rest` files (RFC 7230)](Rest-Client-RFC-7230)

## Generate request code

From **Code → Generate** (`Alt+Insert` / `⌘N`): **Spring Web Method** or standalone **HttpClient Method** from a URL/cURL (Java & Kotlin). See [Code Generations](Code-Generations).

## Learn more

- [HTTP client via annotations and Swagger UI (RU)](https://habr.com/ru/companies/explyt/articles/874236/)
- [HTTP client via httpYac and JetBrains HttpClient (RU)](https://habr.com/ru/companies/explyt/articles/884280/)

See also: [Features](Features) · [Usage](Usage)
