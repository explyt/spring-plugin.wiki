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

---

## Discovery

### `explyt_get_spring_boot_applications`
Lists Spring Boot applications in the current workspace, including detected Spring Boot versions and starters. Use it when an agent first enters a multi-module workspace and needs the right application context before calling the other tools.

### `explyt_get_project_beans_by_spring_boot_application`
Returns the beans for a selected Spring Boot application, with filtering by bean type such as `CONTROLLER`, `REPOSITORY`, `CONFIGURATION`, `COMPONENT`, and more — without searching every source file for stereotypes.

---

## Endpoints

### `explyt_find_spring_endpoint`
**Turn a URL into the exact handler method.** This is the most common entry point for backend work: almost every full-stack task starts from a URL (a browser, frontend code, a bug report).

**Problem it solves.** A plain search for `orders/{orderId}/items` returns **0 results** when the path is composed from a class-level `@RequestMapping` plus a method-level `@GetMapping`. The agent then burns several calls guessing controller file names and reading them.

**Input:** an optional HTTP `method`, a `urlPattern`, and the project path. Matching is forgiving — it matches against the **composed** path, supports substring/fuzzy matching, and ignores path-variable names (`{orderId}` matches `{id}` matches any segment).

**Matches across all endpoint types:** Spring MVC, WebFlux, JAX-RS, HttpExchange, OpenFeign, OpenAPI, message brokers (Kafka/RabbitMQ listeners), and event listeners.

<details>
<summary>Example output</summary>

```json
{
  "endpoints": [
    {
      "httpMethod": "GET",
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH",  "type": "String",  "required": true },
        { "name": "orderId", "source": "PATH",  "type": "String",  "required": true },
        { "name": "page",    "source": "QUERY", "type": "String?", "required": false }
      ],
      "returnType": "OrderItemsResponse"
    }
  ]
}
```
</details>

**Cost:** ~3–5 exploratory calls today → **1 call**.

### `explyt_get_spring_http_endpoints`
Lists **all** HTTP endpoints in the project (or for a given application), optionally filtered by controller class name or endpoint type (`SPRING_MVC`, `SPRING_WEBFLUX`, `SPRING_JAX_RS`, …). Best for "give me the whole API surface."

**Returns** `endpoints` (a per-endpoint summary: HTTP method, full path, controller, method name, return type, file location, endpoint type), `totalCount` (how many matched the filters), and `truncated` (`true` when matches exceed the result cap, so the list is incomplete — narrow it with the filters).

### `explyt_get_spring_endpoint_contract`
Returns the **full API contract** for one endpoint — ideal for backend/frontend integration work. Includes every parameter (path variables, query params, request body, headers) with types and required flags, the **response DTO schema recursively expanded up to 3 levels**, the `produces`/`consumes` media types, and the first service method called from the controller.

<details>
<summary>Example output (abridged)</summary>

```json
{
  "httpMethod": "POST",
  "fullPath": "/api/stores/{storeId}/orders",
  "consumes": ["application/json"],
  "produces": ["application/json"],
  "parameters": [
    { "name": "storeId", "source": "PATH", "type": "String", "required": true },
    { "name": "body", "source": "BODY", "type": "CreateOrderRequest", "required": true }
  ],
  "responseSchema": {
    "type": "OrderResponse",
    "fields": [
      { "name": "id", "type": "Long" },
      { "name": "items", "type": "List<OrderItemResponse>" }
    ]
  },
  "serviceMethod": "OrderService.createOrder"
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
    { "layer": "CONTROLLER", "class": "OrderItemsController", "method": "items",
      "line": 23, "callsInto": [{ "target": "service.listItems", "line": 31 }] },
    { "layer": "SERVICE", "class": "OrderItemsService", "method": "listItems",
      "annotations": ["@Cacheable(ORDER_ITEMS)"],
      "callsInto": [{ "target": "repository.fetchItems", "line": 44 }] },
    { "layer": "REPOSITORY", "class": "OrderItemsRepository", "method": "fetchItems",
      "callsInto": [{ "target": "this.buildItemsQuery", "line": 60 }] }
  ],
  "testReferences": [
    { "filePath": "src/test/kotlin/.../OrderItemsServiceTest.kt",
      "referencedMethods": [{ "method": "service.listItems", "lines": [55, 128] }] }
  ]
}
```
</details>

Advanced behavior: follows constructor-injected fields to resolve concrete bean types, surfaces runtime-affecting annotations (`@Cacheable`, `@Transactional`, `@ConditionalOnProperty`), and stops on circular chains.

---

## Data model

### `explyt_get_spring_data_entities`
**Understand the whole domain model in one call.** Lists all JPA `@Entity` classes (detects both `jakarta.persistence` and `javax.persistence`), with an optional `packageFilter` to restrict to a package subtree.

**Problem it solves.** Building a mental model of a 20-entity data layer otherwise costs 30+ calls: `search_for_text("@Entity")` returns raw lines, then each file is read to extract the table name, columns, and relationships.

**Per entity it returns:** class name, file path and line, resolved `tableName` (from `@Table`/`@Entity(name=…)` or JPA default naming), `fields` (with `column`, type, `primaryKey` from `@Id`/`@EmbeddedId`, and `nullable`), JPA `relationship`s (`ONE_TO_ONE`, `ONE_TO_MANY`, `MANY_TO_ONE`, `MANY_TO_MANY`) with `joinColumn`/`mappedBy` wiring, and table `indexes` (from `@Table(indexes=[...])` / `@Index`).

<details>
<summary>Example output (abridged)</summary>

```json
{
  "entities": [
    {
      "name": "OrderItem", "className": "com.example.domain.OrderItem",
      "tableName": "order_items",
      "fields": [
        { "name": "id", "type": "Long", "column": "id", "primaryKey": true },
        { "name": "sku", "type": "String", "column": "sku", "nullable": false },
        { "name": "order", "type": "Order", "relationship": "MANY_TO_ONE", "joinColumn": "order_id" }
      ],
      "indexes": [{ "name": "idx_order_id", "columns": ["order_id"] }]
    }
  ]
}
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

## Implementation

- [Tool implementation and DTOs](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/SpringMcpProvider.kt)
- [Toolset registration](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/resources/META-INF/mcp-server-plugin.xml)

## Learn more

- [Explyt Spring: Tools for MCP Server plugin (RU)](https://habr.com/ru/articles/986226/)

See also: [Features](Features) · [Native Context Mode](Native-Context-Mode) · [Explyt AI Actions](Explyt-AI-Actions)
