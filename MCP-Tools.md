# MCP Tools

Explyt Spring ships **Spring-aware MCP tools** for the bundled **JetBrains MCP Server** in **IntelliJ IDEA 2025.2+**. They let agentic AI clients ask the IDE for structured Spring context instead of relying only on generic file search — which means fewer broad tool calls, lower token usage, and more accurate Spring-specific answers.

> Requires IntelliJ IDEA **2025.2+** with the bundled JetBrains MCP Server. Works with AI clients that can connect to the IntelliJ IDEA MCP Server, including Explyt AI.
>
> Looking for AI-augmented editor actions (entity↔DTO, schema→entity, etc.) instead? See [Explyt AI Actions](Explyt-AI-Actions).

## Why this matters

A generic agent answers "which controller handles `GET /api/stores/{storeId}/orders`?" by grepping for the URL — which **fails** when the path is split across annotations:

```kotlin
@RequestMapping("/api/stores/{storeId}/orders")  // on the class
@GetMapping("/{orderId}/items")                   // on the method
```

No text search matches the composed path, so the agent falls back to guessing file names and reading candidates — typically 3–8 exploratory calls per question. Explyt's MCP tools answer the same questions in **one** call, using the IDE's real Spring index:

- Which Spring Boot apps are in this workspace, and which beans do they define?
- Which endpoint handles this URL, and what is its full request/response contract?
- Which service/repository methods does a controller call — and which tests reference them?
- How do JPA entities map to tables, columns, and relationships?

> The example I/O below is **representative** (a neutral `orders` domain) — exact fields may evolve. Tool behavior is implemented in [`SpringMcpProvider.kt`](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/SpringMcpProvider.kt).

<!-- ASSET-TODO [P1] MCP tools in action (this page has NO visual yet; AI/MCP is the #2 GitHub landing page)
     Capture: an AI agent (e.g. JetBrains AI chat) calling explyt_find_spring_endpoint with a URL and jumping to the handler,
     OR explyt_trace_spring_call_chain showing the Controller->Service->Repository chain
     Format: MP4 ~30s | Theme: Darcula | Asset: drag-drop the MP4 into a GitHub issue/PR, paste the user-attachments URL here
     Caption: "An AI agent querying Spring context through Explyt MCP tools" -->

---

## Discovery

### `explyt_get_spring_boot_applications`
Lists Spring Boot applications in the current workspace, including detected Spring Boot versions and starters. Use it when an agent first enters a multi-module workspace and needs the right application context before calling the other tools.

<details>
<summary>Example output</summary>

```json
[
  {
    "fullyQualifiedClassName": "com.example.OrdersApplication",
    "springBootVersion": "3.3.4",
    "springBootStarters": ["spring-boot-starter-web", "spring-boot-starter-data-jpa"],
    "moduleName": "orders-service.main",
    "buildTool": "gradle"
  }
]
```
</details>

### `explyt_get_project_beans_by_spring_boot_application`
Returns the beans for a selected Spring Boot application, filtered by a bean type — `CONTROLLER`, `REPOSITORY`, `CONFIGURATION`, `COMPONENT`, `CONFIGURATION_PROPERTIES`, `AUTO_CONFIGURATION`, `ASPECT`, or `MESSAGE_MAPPING` — without searching every source file for stereotypes. Pass the application's fully-qualified class name (from `explyt_get_spring_boot_applications`) and the `beanType`.

<details>
<summary>Example output (beanType = REPOSITORY)</summary>

```json
[
  { "beanName": "orderRepository",     "className": "com.example.repo.OrderRepository",     "moduleName": "orders-service.main" },
  { "beanName": "orderItemRepository", "className": "com.example.repo.OrderItemRepository", "moduleName": "orders-service.main" }
]
```
</details>

---

## Endpoints

### `explyt_find_spring_endpoint`
**Turn a URL into the exact handler method.** This is the most common entry point for backend work: almost every full-stack task starts from a URL (a browser, frontend code, a bug report).

**When to call it.** When a task starts from a URL — and **right after adding or changing a mapping**, to confirm that the composed path and the bound parameters registered as intended. The second moment is the one agents miss: while writing a route they do not think of themselves as *finding* one, yet a class-level prefix can silently give the new method a different URL than the one written on it.

**Problem it solves.** A plain search for `orders/{orderId}/items` returns **0 results** when the path is composed from a class-level `@RequestMapping` plus a method-level `@GetMapping`. The agent then burns several calls guessing controller file names and reading them.

**Input:** an optional HTTP `method`, a `urlPattern`, and the project path. Matching is forgiving — it matches against the **composed** path, supports substring/fuzzy matching, and ignores path-variable names (`{orderId}` matches `{id}` matches any segment).

**Matches across all endpoint types:** Spring MVC, WebFlux, JAX-RS, HttpExchange, OpenFeign, OpenAPI, message brokers (Kafka/RabbitMQ listeners), and event listeners.

**Returns** `{ totalCount, truncated, endpoints, sharedPrefix, nearestByPrefix }`.

- `endpoints` is ordered **the way Spring picks a handler** — a literal route before a `{template}` one, fewer wildcards first, a `/**` catch-all last — so when several routes match one URL, the first element is the one that dispatches. This is the answer to "`/orders/export` matches both `/orders/{id}` and `/orders/export`, which one runs?".
- `truncated` is `true` when more than 50 routes matched and only the first 50 are listed; narrow the pattern.
- **When `endpoints` is empty**, no such route exists yet, and `nearestByPrefix` lists the existing routes that share the longest leading path with the pattern (in compact form — no `parameters`/`returnType`), with `sharedPrefix` naming that path. That is the controller a new route belongs to and the conventions it has to follow, without a second call. A pattern that shares no leading segment with any route gets an empty `nearestByPrefix` and a `null` `sharedPrefix`.

<details>
<summary>Example output</summary>

```json
{
  "totalCount": 1,
  "truncated": false,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH",  "type": "java.lang.String", "required": true },
        { "name": "orderId", "source": "PATH",  "type": "java.lang.String", "required": true },
        { "name": "page",    "source": "QUERY", "type": "java.lang.String", "required": false }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

<details>
<summary>Example output for a route that does not exist yet (<code>/api/stores/{storeId}/orders/export/preview</code>)</summary>

```json
{
  "totalCount": 0,
  "truncated": false,
  "endpoints": [],
  "sharedPrefix": "/api/stores/{storeId}/orders/export",
  "nearestByPrefix": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/export",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "export",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 58,
      "endpointType": "Spring MVC"
    },
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "byId",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 49,
      "endpointType": "Spring MVC"
    }
  ]
}
```
</details>

**Cost:** ~3–5 exploratory calls today → **1 call**.

### `explyt_get_spring_http_endpoints`
Lists the HTTP endpoints of **one controller** (`controllerFilter`) or of the whole project.

**When to call it.** Before extending an existing controller: the listing shows its class-level prefix, its sibling routes and the parameter conventions a new route has to match — and a literal route that would compete with a `{template}` sibling for the same URL. With `compact=true`, for a first inventory of an API surface you do not know yet.

| Argument | Purpose |
|---|---|
| `controllerFilter` | Substring match on the controller class name. |
| `endpointType` | One of `SPRING_MVC`, `SPRING_WEBFLUX`, `SPRING_JAX_RS`, `SPRING_HTTP_EXCHANGE`, `SPRING_OPEN_FEIGN`, `SPRING_BOOT`, `OPENAPI`. |
| `offset` / `limit` | Page through a large project. |
| `compact` | Omit `parameters` and `returnType` from every entry. |

**Returns** `endpoints` (a per-endpoint summary: HTTP methods, full path, controller, method name, return type, file location, endpoint type), `totalCount` (how many matched the filters), `offset` (the index this page starts at), and `truncated` (`true` when more matches remain after this page). When `truncated` is `true`, either narrow the result with the filters or request the next page with `offset` + the number of endpoints returned.

> **Reach for `compact` on the first call.** The `parameters` arrays are the bulk of the payload — on a 136-endpoint project the full form is roughly 120 KB of single-line JSON, which a line-based reader cannot chunk — and the filters cannot help you before you know which controllers exist. `compact` omits `parameters` and `returnType` (**absent**, not empty, so a projection is never mistaken for an endpoint that takes no parameters) and skips computing them, so it is faster as well as smaller. Then call `explyt_get_spring_endpoint_contract` on the handful of endpoints you actually care about.

<details>
<summary>Example output</summary>

```json
{
  "totalCount": 2,
  "truncated": false,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    },
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "create",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 41,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "endpointType": "Spring MVC"
    }
  ]
}
```
</details>

<details>
<summary>Example output with <code>compact: true</code></summary>

```json
{
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "endpointType": "Spring MVC"
    },
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "create",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 41,
      "endpointType": "Spring MVC"
    }
  ]
}
```
</details>

### `explyt_get_spring_endpoint_contract`
Returns the **full API contract** for one endpoint — ideal for backend/frontend integration work. Includes **every declared handler parameter** with its type, the **response DTO schema recursively expanded up to 3 levels** (each `DtoSchemaJson` has a `className` and `fields`; nested DTOs hang off each field's `nested`), the `produces`/`consumes` media types, and the first service method called from the controller (`serviceCall`).

Each parameter carries a `source` saying what binds it:

| `source` | Bound by | `name` and `required` |
|---|---|---|
| `PATH`, `QUERY`, `BODY`, `HEADER`, `COOKIE`, `MODEL` | The matching Spring annotation. | `name` is the **wire** name, not the Java one — `@CookieValue("sid") String sessionId` is reported as `sid`. `required` is what the annotation declares. |
| `FRAMEWORK` | The container — `WebRequest`, `Principal`, `Locale`, `Errors`, servlet types, … | `required` is `null`. |
| `UNKNOWN` | Something the tool cannot identify, usually a project-local `HandlerMethodArgumentResolver`. | `required` is `null`. |

> **`UNKNOWN` does not mean "ignore this".** It means the parameter exists and its wire format has to be read from the source. This matters for auditing: a parameter that is simply *missing* from a contract is indistinguishable from one that was never declared, and those have opposite meanings when the parameter is the one carrying authorization. Every declared parameter is now listed, so absence is real absence.
>
> `Pageable`, `Sort` and `HttpEntity` are reported as `UNKNOWN` rather than `FRAMEWORK` on purpose: Spring resolves them, but they carry a client-visible wire format (`?page=&size=&sort=`, the request body), and calling them framework-supplied would suggest there is nothing to send.

`required` is `null` wherever nothing declares it, rather than defaulting to a plausible-looking `true` or `false`.

**Returns** the same `{ totalCount, truncated, endpoints, sharedPrefix, nearestByPrefix }` object as `explyt_find_spring_endpoint`, with a contract in place of each endpoint. If several routes match, the one Spring dispatches to comes first; if none match, `nearestByPrefix` names the routes around the pattern.

<details>
<summary>Example output (abridged)</summary>

```json
{
  "totalCount": 1,
  "truncated": false,
  "endpoints": [
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "create",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 41,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true },
        { "name": "currentUser", "source": "UNKNOWN", "type": "com.example.api.CurrentUser", "required": null },
        { "name": "locale", "source": "FRAMEWORK", "type": "java.util.Locale", "required": null }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "responseSchema": {
        "className": "com.example.api.dto.OrderResponse",
        "fields": [
          { "name": "id", "type": "java.lang.Long", "nullable": false, "nested": null },
          { "name": "items", "type": "java.util.List<com.example.api.dto.OrderItemResponse>", "nullable": false,
            "nested": { "className": "com.example.api.dto.OrderItemResponse",
              "fields": [ { "name": "sku", "type": "java.lang.String", "nullable": false, "nested": null } ] } }
        ]
      },
      "produces": ["application/json"],
      "consumes": ["application/json"],
      "serviceCall": { "target": "com.example.service.OrderService.createOrder", "line": 88 },
      "endpointType": "Spring MVC"
    }
  ],
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

---

## Call chain

### `explyt_trace_spring_call_chain`
**Map a Controller → Service → Repository call chain before you edit it.** Given a file path and line, the tool recursively follows method calls via UAST and labels each layer using Spring stereotypes:

| Annotation | Layer |
|---|---|
| `@Controller` / `@RestController` | `CONTROLLER` |
| `@Service` | `SERVICE` |
| `@Repository` | `REPOSITORY` |
| `@Component` | `COMPONENT` |
| _(none — private method in the same class)_ | `INTERNAL` |

**Problem it solves.** Threading a new parameter through a stack means tracing each layer by hand (`find_usages` → `read_file`, repeated ~8 times) — and the change still fails to compile because **test files** that mock/verify those methods were missed and only surface in compiler errors.

**`includeTests: true`** is the key option: it runs usage search on each discovered method and reports the **test files + line numbers** that reference them, so the agent updates every `mock { on { … } }` / `verify(repo).…(…)` up front and avoids the "edit → compile → fail → fix → repeat" cycle.

<details>
<summary>Example output (abridged)</summary>

```json
{
  "chain": [
    { "layer": "CONTROLLER", "className": "com.example.api.OrderItemsController", "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt", "line": 23,
      "parameters": ["storeId", "orderId", "page"],
      "callsInto": [{ "target": "com.example.service.OrderItemsService.listItems", "line": 31 }] },
    { "layer": "SERVICE", "className": "com.example.service.OrderItemsService", "methodName": "listItems",
      "filePath": "src/main/kotlin/.../OrderItemsService.kt", "line": 18,
      "parameters": ["storeId", "orderId", "page"],
      "callsInto": [{ "target": "com.example.repo.OrderItemsRepository.fetchItems", "line": 44 }] },
    { "layer": "REPOSITORY", "className": "com.example.repo.OrderItemsRepository", "methodName": "fetchItems",
      "filePath": "src/main/kotlin/.../OrderItemsRepository.kt", "line": 12,
      "parameters": ["storeId", "orderId", "page"],
      "callsInto": [{ "target": "this.buildItemsQuery", "line": 60 }] }
  ],
  "testReferences": [
    { "filePath": "src/test/kotlin/.../OrderItemsServiceTest.kt",
      "referencedMethods": [{ "method": "listItems", "lines": [55, 128] }] }
  ]
}
```
</details>

Each `chain` node carries `layer`, `className`, `methodName`, `filePath`, `line`, `parameters`, and `callsInto` (each call target with its `line`). The traversal follows constructor-injected fields to resolve concrete bean types and stops on circular chains.

---

## Data model

### `explyt_get_spring_data_entities`
**Understand the whole domain model in one call.** Lists all JPA `@Entity` classes (detects both `jakarta.persistence` and `javax.persistence`), with an optional `packageFilter` to restrict to a package subtree.

**Problem it solves.** Building a mental model of a 20-entity data layer otherwise costs 30+ calls: `search_for_text("@Entity")` returns raw lines, then each file is read to extract the table name, columns, and relationships.

**Per entity it returns:** class name, file path and line, resolved `tableName` (from `@Table`/`@Entity(name=…)` or JPA default naming), `fields` (with `column`, type, `primaryKey` from `@Id`/`@EmbeddedId`, and `nullable`), JPA `relationship`s (`ONE_TO_ONE`, `ONE_TO_MANY`, `MANY_TO_ONE`, `MANY_TO_MANY`) with `joinColumn`/`mappedBy` wiring, and table `indexes` (from `@Table(indexes=[...])` / `@Index`).

<details>
<summary>Example output (a bare array of entities, abridged)</summary>

```json
[
  {
    "name": "OrderItem",
    "className": "com.example.domain.OrderItem",
    "filePath": "src/main/kotlin/.../OrderItem.kt",
    "line": 12,
    "tableName": "order_items",
    "fields": [
      { "name": "id",    "type": "java.lang.Long",   "column": "id",      "primaryKey": true,  "nullable": false, "relationship": null,         "joinColumn": null,       "mappedBy": null },
      { "name": "sku",   "type": "java.lang.String", "column": "sku",     "primaryKey": false, "nullable": false, "relationship": null,         "joinColumn": null,       "mappedBy": null },
      { "name": "order", "type": "com.example.domain.Order", "column": null, "primaryKey": false, "nullable": true, "relationship": "MANY_TO_ONE", "joinColumn": "order_id", "mappedBy": null }
    ],
    "indexes": [ { "name": "idx_order_id", "columns": ["order_id"], "unique": false } ]
  }
]
```
</details>

Why it's valuable: column-name mapping bridges Kotlin field names ↔ SQL columns for repository/query work; the relationship graph drives correct JOINs; existing indexes/constraints prevent migration conflicts; and the entity shape is the starting point for DTO design.

---

## How the tools work together

For a full-stack change they form a pipeline — **route → logic → data model**:

1. `explyt_find_spring_endpoint` — find the controller that handles a URL.
2. `explyt_trace_spring_call_chain` — trace Controller → Service → Repository (and the tests to update).
3. `explyt_get_spring_data_entities` — reveal the entities/tables the repository operates on.

`explyt_get_spring_http_endpoints` and `explyt_get_spring_endpoint_contract` add the API-surface and per-endpoint contract views on top.

## Telling your agent when to call them

Having the tools connected is not enough: an agent decides whether to call a tool from its description and from your project instructions, and both are read as *lookups*. A category line such as "prefer `explyt_*` for endpoint discovery, bean wiring, entity mapping" is a taxonomy the agent has to map its situation onto, and while it is *writing* a route it does not think of itself as *discovering* one. We watched an agent extend a controller, reason about the composed path and sixteen query parameters by hand, and call `explyt_find_spring_endpoint` only at the very end — where it confirmed everything in one call.

Imperatives bound to a **moment** bind far harder. Paste this into your `CLAUDE.md`, `AGENTS.md`, Cursor rules or the equivalent:

```markdown
## Spring tools (Explyt MCP)

- Before editing a Spring controller, run `explyt_get_spring_http_endpoints` with `controllerFilter=<ControllerName>`
  to see its prefix, sibling routes and parameter conventions.
- After adding or changing a mapping, run `explyt_find_spring_endpoint` on the new path to confirm the composed URL
  and the bound parameters registered as you assumed. Empty `endpoints` means the route does not exist;
  `nearestByPrefix` then shows the controller it belongs to.
- Given a URL from a bug report, a frontend call or a log line, start with `explyt_find_spring_endpoint`, then
  `explyt_trace_spring_call_chain` on the handler for the logic behind it.
- Before writing a client, a test or a frontend call against an endpoint, run `explyt_get_spring_endpoint_contract`.
- Before writing a query, a migration or a DTO, run `explyt_get_spring_data_entities` with `packageFilter`.
- Before adding a bean, run `explyt_get_project_beans_by_spring_boot_application` for its stereotype to see what
  already exists; take the application class from `explyt_get_spring_boot_applications`.
- When briefing a subagent about Spring code, tell it to prefer the `explyt_*` tools. A brief that says
  "read the files and quote file:line" steers it to grep even when the tools are connected.
```

The last line is the one most often missing. Tool visibility is not only a description problem: an orchestrator that prescribes grep-and-read in a subagent's brief has already decided for it.

If you ask your agent for a one-line note on which tools it used, ask for the symmetric one — *which `explyt_*` tools it called, or why none fit* — so that skipping a tool costs the same as using one.

## Implementation

- [Tool implementation and DTOs](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/SpringMcpProvider.kt)
- [Toolset registration](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/resources/META-INF/mcp-server-plugin.xml)

## Learn more

- [Explyt Spring: Tools for MCP Server plugin (RU)](https://habr.com/ru/articles/986226/)

See also: [Features](Features) · [Native Context Mode](Native-Context-Mode) · [Explyt AI Actions](Explyt-AI-Actions)
