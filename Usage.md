# Usage

Everyday workflows with Explyt Spring. New to the plugin? Do the [Installation Guide](Installation-Guide) first.

## Three core workflows

1. **Understand beans** — open **Explyt Spring** → **Link Explyt Spring Boot Project From RunConfiguration** → **Load Beans** → open **Bean Analyzer**.
2. **Navigate APIs** — open **Explyt Endpoints** → filter routes/listeners → jump to handler code.
3. **Test HTTP** — run Spring Web methods in Swagger UI, or execute `.http`/`.rest` requests.

## Tool windows

### Explyt Spring (beans & context)
Open the **Explyt Spring** tool window (right sidebar). Link a Spring Boot run configuration, then click **Load Beans** / **Refresh**. Browse contexts, beans, aspects, inactive beans, and library beans. See [Native Context Mode](Native-Context-Mode) for how the bean data is built.

- **Bean Analyzer** — click the toolbar action to open the Dependency Analyzer view for the current context and navigate between related beans.

<!-- ASSET-TODO [P2] Beans in Search Everywhere — short GIF (reuse the Features asset if already shot)
     Capture: Shift Shift -> Beans tab -> type a bean name -> navigate to its declaration
     Format: GIF ~8-12s | Theme: Darcula | Asset: drag-drop->user-attachments. Alt: "Beans tab in Search Everywhere" -->

### Explyt Endpoints
Open **Explyt Endpoints** to browse and navigate Spring MVC/WebFlux endpoints, router functions, JAX-RS endpoints, and message-broker listeners (Kafka/RabbitMQ). Filter and jump straight to handler code. The annotated controllers of a WebFlux application are grouped under **WebFlux**; a module carrying both stacks runs servlet MVC, the way Spring Boot decides it, and its controllers stay under **Spring MVC**. A route that answers any HTTP method — a controller method with a bare `@RequestMapping`, a Kotlin router `path("/x", handler)` or bare-string `"/x" { handler }` route, an `@HttpExchange` method without a verb, or an Actuator `@ServletEndpoint` — is listed as a single `ALL` row, which every HTTP-method filter keeps. An OpenFeign client method whose `@RequestMapping` names no `method` is listed as `GET`, the verb Feign sends.

The search field takes a URL as well as a fragment of a route. A text containing `/` is matched the way the application dispatches it — `/api/stores/42/orders` finds `/api/stores/{storeId}/orders` — and a URL pasted from a browser, a log line or a curl, such as `https://shop.example.com/shop/api/stores/42/orders?page=2`, is read without its scheme, host, query and fragment, then under the base path the application declares (`server.servlet.context-path`, `spring.mvc.servlet.path`, `spring.webflux.base-path`), and failing that under a leading prefix only the deployment knows. Any other text finds the routes that contain it. The HTTP-method and endpoint-type filters narrow the result afterwards, so a URL that exists only for another verb shows nothing rather than a different route; an `ALL` row passes every verb filter.

**Actuator endpoints are listed too:** the project's own `@Endpoint` classes and, when Spring Boot's endpoint auto-configuration is on the classpath, the built-in ones (`/actuator/health`, `/actuator/info`, `/actuator/metrics`, …), under `management.endpoints.web.base-path` and its `path-mapping`. They are listed once per Spring Boot application, under that application's configuration: by the module that declares the application — a `@SpringBootApplication` or `@EnableAutoConfiguration` class — not again by a library module that merely has the Actuator jar. An `@RestControllerEndpoint` or `@ControllerEndpoint` lists each mapping method with its own verbs, the operations of a project `@EndpointWebExtension` are listed under the endpoint it extends, and an endpoint that declares no operation is not listed, because Boot does not serve it. Whether the configuration publishes an endpoint over HTTP is read from `management.endpoints.web.exposure.include` and `exclude` (by default only `health`), and which requests it grants from `management.endpoint.<id>.access` and its defaults — `shutdown` and `heapdump` have none unless granted. An endpoint that is not exposed stays in the list, shown in grey with the note *not exposed over HTTP*; one without access is shown in grey with *access none*; one depending on a value the IDE cannot read, such as an unresolved placeholder, is marked *exposure unknown* or *access unknown*. No endpoint is hidden for its exposure or access, because a profile or an environment variable can change them when the application runs.

<!-- ASSET-TODO [P2] Endpoints tool window — static screenshot (reuse the Features asset if already shot)
     Capture: Explyt Endpoints panel with MVC routes + a Kafka/Rabbit listener; filter box visible
     Format: PNG | Theme: Darcula | Asset: drag-drop->user-attachments. Alt: "Explyt Endpoints tool window" -->

## Built-in HTTP client

Two ways to test requests:

- **Swagger UI from Spring annotations** — add Spring Web annotations to a method and click the **Run** gutter icon to open Swagger UI in the IDE. See [Spring Web & OpenAPI REST client](Spring-Web-&-OpenApi-rest-client).
- **`.http` / `.rest` files** — run requests with the **▶️ Run** icon. See [`.http` / `.rest` files (RFC 7230)](Rest-Client-RFC-7230).

## Inspections & quick fixes

The plugin highlights potential issues in your Spring application. Press `Alt+Enter` on a highlight to see Spring-aware quick fixes.

## Code completion & navigation

Improved completion across properties files and annotations; navigate easily between beans, configurations, and endpoints. Gutter icons mark Spring components, endpoints, and scheduled tasks — click to jump to related code.

## Code generation

From **Code → Generate** (`Alt+Insert` / `⌘N`): Spring Web Method from URL/cURL, standalone `java.net.http.HttpClient` method, JPA `equals`/`hashCode`, OpenAPI generation, and Properties ↔ YAML. Full list with demos: [Code Generations](Code-Generations).

## Productivity extras

- **Beans in Search Everywhere** — press `Shift` twice → **Beans** tab → jump to any bean by name.
- **Mark directory as Spring Application Property Folder** — Project View → right-click a directory → **Mark Directory as** → **Spring Application Property Folder** to enable completion/validation in non-standard config locations.
- **Inlay hints & Code Vision** — `@Profile` expression results inline, and runtime property values during Explyt debug sessions (see [Spring Debugger](Spring-Debugger)).
- **Kotlin support** — specialized inspections for Kotlin Spring applications (see [Features](Features)).

See also: [Features](Features) · [Native Context Mode](Native-Context-Mode) · [MCP Tools](MCP-Tools)
