# MCP Tools: Endpoints

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## `explyt_find_spring_endpoint`

### At a glance

**Turn a URL into the exact handler method.**

- **Call it** when a task starts from a URL — a browser, a log line, a curl — and right after adding or changing a mapping, to confirm that the composed path and the bound parameters registered as intended.
- **Give it** a `urlPattern`: a full deployed URL, a path, a path with `{templates}`, or just a fragment such as `requests`; optionally an `httpMethod`.
- **Get back** the matching endpoints, ranked the way Spring dispatches, each with its handler file and line, its parameters and return type, plus how the URL was read: `basePath` or `assumedPrefix`.

```mermaid
flowchart TD
    IN["Pasted URL<br/>https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2"]
    IN -->|"scheme, host and query dropped"| P["path /ctx/api/stores/42/orders/7/items"]
    P --> R1{"1 · as written"}
    R1 -->|no route| R2{"2 · under the declared base path"}
    R2 -->|no route| R3{"3 · under a guessed prefix"}
    R1 -->|answers| E
    R2 -->|"answers · basePath set"| E
    R3 -->|"answers · assumedPrefix /ctx"| E["endpoints, ranked as Spring dispatches"]
    R3 -->|nothing answers| N["nearestByPrefix and sharedPrefix"]
    E --> H["OrderItemsController.items<br/>OrderItemsController.kt:23"]
```

Each reading is tried only when the previous one finds no route; a reading answered only by catch-all routes gives way to a later reading answered by a specific route.

### Example

**Task:** a bug report says `GET https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2` answers 500. No file in the project mentions `/ctx`.

The handler, as the project declares it:

```kotlin
@RestController
@RequestMapping("/api/stores/{storeId}/orders/{orderId}/items")
class OrderItemsController(private val service: OrderItemsService) {
    @GetMapping
    fun items(                                              // line 23
        @PathVariable storeId: String,
        @PathVariable orderId: String,
        @RequestParam(defaultValue = "0") page: String,
    ): OrderItemsResponse = service.items(storeId, orderId, page.toInt())
}
```

The call:

```json
{ "urlPattern": "https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2", "httpMethod": "GET" }
```

The answer:

```json
{
  "status": "OK",
  "revision": "7d2e94b0c3a1f586",
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "orderId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "page",    "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "0" }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "basePath": null,
  "assumedPrefix": "/ctx",
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```

What the agent does next:

- Opens `OrderItemsController.kt:23` — no grep for the composed path, which no file contains.
- Treats `assumedPrefix: "/ctx"` as a guess: a gateway prefix or a context path set only in deployment configuration, not a fact of the project.
- Notes that `page` is a `QUERY` parameter with default `"0"` that is parsed with `toInt()` — a candidate cause of the 500 for a non-numeric value.
- Calls [`explyt_get_spring_endpoint_contract`](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract) for the response shape, and [`explyt_trace_spring_call_chain`](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) with line 23 for the logic behind it.

### Reference

How a URL is read:

| Reading | What is stripped | Reported as |
|---|---|---|
| 1. As written | nothing | `basePath` and `assumedPrefix` are both `null` |
| 2. Under the base path the application declares | `server.servlet.context-path` + `spring.mvc.servlet.path`, or `spring.webflux.base-path` | `basePath` — a declared fact |
| 3. Under a guessed prefix | leading segments, one at a time, until a route answers | `assumedPrefix` — a guess |

How `endpoints` is ordered:

| Order | Rule |
|---|---|
| By match | an exact path, then one matching the URL as a pattern, then one merely containing it |
| Within a match group | by path specificity, as Spring ranks patterns: a literal route before a `{template}` one, fewer wildcards first, a `/**` catch-all last |
| Handlers sharing a verb and a path | no order — Spring picks one by `Content-Type`, `Accept` or headers; read `consumes` and `produces` |

How `endpointType` is decided for the stacks shown on this page:

| Declared as | `endpointType` |
|---|---|
| `@RestController` / `@Controller` in a servlet application | `Spring MVC` |
| `@RestController` / `@Controller` in a reactive application — `DispatcherHandler` without `DispatcherServlet` | `WebFlux` |
| A functional route | the stack of the `RouterFunction` it builds |
| An operation of an OpenAPI document | `OpenAPI`, with a `PARTIAL` contract |
| An Actuator endpoint | `Actuator`, see [Actuator endpoints](MCP-Tools-Actuator#actuator-endpoints) |

#### Rules

**Turn a URL into the exact handler method.** This is the most common entry point for backend work: almost every full-stack task starts from a URL (a browser, frontend code, a bug report).

**When to call it.** When a task starts from a URL — and **right after adding or changing a mapping**, to confirm that the composed path and the bound parameters registered as intended.

- The second moment is the one agents miss: while writing a route they do not think of themselves as *finding* one, yet a class-level prefix can silently give the new method a different URL than the one written on it.

**Problem it solves.** A plain search for `orders/{orderId}/items` returns **0 results** when the path is composed from a class-level `@RequestMapping` plus a method-level `@GetMapping`. The agent then burns several calls guessing controller file names and reading them.

**Input:** a `urlPattern`, an optional `httpMethod` filter (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` or `OPTIONS`, case-insensitive; any other value is rejected, see [Choice arguments](#choice-arguments)), the paging arguments `offset`, `maxChars` and `expectedRevision`, and the project path.

- Matching is forgiving — it matches against the **composed** path, supports substring matching, and ignores path-variable names (`{orderId}` matches `{id}` matches any segment).

**A deployed URL can be pasted as is.** A URL copied from a browser, a log line or a curl — `https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2` — is reduced to its request path: the scheme, host, query and fragment are ignored.

**Matches across all endpoint types:** Spring MVC, WebFlux, JAX-RS, HttpExchange, OpenFeign, OpenAPI, message brokers (Kafka/RabbitMQ listeners), event listeners, and [Actuator](MCP-Tools-Actuator#actuator-endpoints) — the project's own `@Endpoint` classes and the built-in ones such as `/actuator/health`.

- An endpoint declared in an OpenAPI document is found with `endpointType: "OpenAPI"`, and its contract is `PARTIAL`.
- [`explyt_get_spring_http_endpoints`](#explyt_get_spring_http_endpoints) lists HTTP handlers only and leaves the OpenAPI, message-broker and event-listener endpoints out.

**Returns** `{ status, basePath, assumedPrefix, sharedPrefix, nearestByPrefix, revision, totalCount, offset, truncated, nextOffset, endpoints }`. While bean condition evaluation is disabled in the settings, every page also carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` (see [Actuator endpoints](MCP-Tools-Actuator#actuator-endpoints)); the key is absent while conditions are evaluated.

- `endpointType` names the stack that serves the route.
  - An annotated controller (`@RestController`, `@Controller`) is `Spring MVC` in a servlet application and `WebFlux` in a reactive one, decided the way Spring Boot decides it: a module is reactive only when `DispatcherHandler` is on its classpath without `DispatcherServlet`, so a classpath carrying both stacks — WebFlux kept only for `WebClient` — stays `Spring MVC`.
  - A functional route is typed by the `RouterFunction` it builds.
- `endpoints` is ordered by how closely each route answers the URL — an exact path, then one matching it as a pattern, then one merely containing it — and within each group **by path specificity, the way Spring ranks path patterns**: a literal route before a `{template}` one, fewer wildcards first, a `/**` catch-all last.
  - A `/**` or a `{*name}` segment matches any number of segments, none included.
  - So when routes with different paths match one URL, the first element is the one that dispatches.
  - This is the answer to "`/orders/export` matches both `/orders/{id}` and `/orders/export`, which one runs?".
- **The order says nothing about handlers that share a path.** Two handlers can map the same verb and path and differ only in `consumes`, `produces`, `headers` or `params` — say a `POST /api/orders/import` taking `application/json` and another taking `multipart/form-data`.
  - Spring then picks one by the request's `Content-Type`, `Accept` or headers, not by position.
  - Each record carries `consumes` and `produces` when its mapping declares media types, so such a pair reads as two handlers for two media types, not as a duplicate mapping.
  - A record without them declares none and accepts any media type.
  - `headers` and `params` conditions are not reported.
- **Budget and paging.** A page holds at most 50 endpoints within `maxChars` of compact JSON (range `512`–`16000`, 8000 by default) and can end earlier, because the budget is measured on the finished document.
  - `totalCount` counts every matching endpoint and `truncated` is `true` when more remain after this page: repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`, and every endpoint is reached page by page.
  - `nextOffset` is `null` on the last page.
  - Another `urlPattern` or `httpMethod`, or an edit that changes the answer — a mapping, a path constant, a handler — answers `RESULT_CHANGED`; indexing, cache drops and edits outside the Spring model keep the revision. An `offset` above 0 without `expectedRevision` is refused as `INVALID_ARGUMENT`; one endpoint larger than `maxChars` answers `RESPONSE_TOO_LARGE`, naming the `maxChars` that fetches it.
  - `nearestByPrefix` is served on the first page only, nearest routes first and as many as fit; `nearestByPrefixTruncated: true` says some were left out, and the key is absent otherwise.
- `fullPath` is the path the application serves.
  - A mapping declared with a configuration placeholder, such as `@RequestMapping("${shop.receipts-path:/r}")`, is reported with the placeholder replaced by its value from the module's configuration files — an active profile over the profile-less file, production over test resources — else by its default; a placeholder with neither stays as written.
  - `pathTemplate` then carries the endpoint path with mapping prefixes and values joined and normalised, before configuration placeholders are resolved — not a verbatim annotation string.
  - The key is present only when the two differ, so an endpoint without a placeholder keeps its usual shape.
  - The value is read from configuration files, not from a running application, so a profile or an environment variable can still override it at runtime.
  - Placeholders are resolved for annotated controllers and OpenFeign clients, whose paths Spring resolves too; a JAX-RS, `@HttpExchange` or functional route is reported as declared.
- **An `@HttpExchange` client method is read as Spring reads it.** A composed annotation such as `@GetExchange`, or one of your own, contributes its `@AliasFor` defaults, the values set where it is used and the values fixed on its meta-annotation; a same-named attribute without `@AliasFor` counts only up to Spring Framework 6.
  - A composed `@HttpExchange` on the interface is the prefix of its methods.
  - From spring-web 6.1.4, Spring refuses to create a client whose method or interface carries two `@HttpExchange` annotations that differ in any attribute, so such a method is not listed, and an interface whose own annotations differ lists none of its methods.
  - Before 6.1.4, and when the Spring version is unknown, the one annotation Spring reads is listed: a direct `@HttpExchange`, else the first declared composed one.
  - A method with a value the IDE cannot read is listed from its declared values, as before.
- `line` is the line the handler's **name** is declared on, not the first line of its KDoc or Javadoc — the same line `explyt_trace_spring_call_chain` accepts and reports.
- **A URL is read three ways, and the first reading a route answers wins** — unless only catch-all routes (`/**`, or a `{*name}` capture of the rest of the path) answer it.
  - A later reading answered by a specific route wins over it, so with a declared `/shop` context path `/shop/actuator/health` finds the health endpoint even when a root `/**` controller exists; the catch-all answer is kept only when no reading has a specific one:
  1. as written;
  2. under the **base path the application declares** — `server.servlet.context-path` followed by `spring.mvc.servlet.path` for a Spring MVC application, `spring.webflux.base-path` for a WebFlux one, with placeholders resolved.
     - The URL has to start with it at a segment boundary, a longer base path is tried before a shorter one, and only the routes of a module that declares that very base path count — another application does not serve under it.
     - The stripped part is reported as `basePath`, a declared fact;
  3. under a **guessed prefix** — a gateway prefix, or a context path set only in deployment configuration, which no route and no configuration file declares. Leading segments are dropped one at a time until a route answers, and the dropped part is reported as `assumedPrefix` — `"/ctx"` for the URL above. Treat it as a guess, not as a declared context path.

  Both are `null` when the path matched as written, and at most one of them is set. Three more rules keep a stripped prefix from inventing a match:
  - under a guessed prefix, a route counts only if it opens with the same **literal** segment as the rest of the URL — a route opening with a `{template}` would otherwise absorb whatever the dropped prefix left;
  - once a prefix is stripped, declared or guessed, only a whole-path match counts, never a substring — the fragment was cut by the tool, not typed by you;
  - the reading is settled by the path **before** the `httpMethod` filter applies, so a URL that exists only for another verb reports no match instead of dropping one more segment and answering a different URL.
- **When `endpoints` is empty**, no route answers the URL in any of the three readings.
  - `nearestByPrefix` then lists the existing routes that share the longest leading path with it (in compact form — no `parameters`/`returnType`).
  - It is read the way that shares the most, so a URL carrying a context path still gets its neighbourhood, and `basePath` or `assumedPrefix` names what was stripped for it.
  - `sharedPrefix` names the shared path the way the routes declare it, with their `{templates}` rather than the values from your URL.
  - That is the controller a new route belongs to and the conventions it has to follow, without a second call.
  - A pattern that shares no leading segment with any route gets an empty `nearestByPrefix` and a `null` `sharedPrefix`.
- Parameters report `source` and `required` the way Spring binds and enforces them; see [`explyt_get_spring_endpoint_contract`](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract) for the rules.
- **A Kotlin `suspend` handler is reported as declared.** Its compiled method takes one more, last parameter — the coroutine continuation `$completion` — and returns `Object`.
  - Spring supplies the continuation itself and answers with the type the function declares.
  - So `parameters` lists only the declared parameters, and `returnType` is the declared type: `org.springframework.http.ResponseEntity<com.example.api.dto.OrderResponse>` for `suspend fun create(…): ResponseEntity<OrderResponse>`, and `void` for a function returning `Unit`.

**Cost:** ~3–5 exploratory calls today → **1 call**.

**Test-source endpoints and inherited mappings.** An endpoint declared in a test source root (a probe controller in a test) is listed after every production endpoint and carries `testSource: true`; the key is absent otherwise.

- Two controllers inheriting the same mapping from a common base are both listed, each under its own class.
- Paths are project-relative; a module outside the project directory gets a `../` path, which every tool also accepts as input.

#### More examples

<details>
<summary>Example output</summary>

```json
{
  "status": "OK",
  "revision": "a41c07e95b2d8f63",
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "orderId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "page",    "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "0" }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "basePath": null,
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

<details>
<summary>Example output for a declared context path and a placeholder mapping (<code>https://shop.example.com/shop/r/7/receipt</code>, with <code>server.servlet.context-path: /shop</code> and <code>@RequestMapping("${shop.receipts-path:/r}")</code> on the controller)</summary>

```json
{
  "status": "OK",
  "revision": "c90b3e17d4a2f865",
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/r/{orderId}/receipt",
      "pathTemplate": "/${shop.receipts-path:/r}/{orderId}/receipt",
      "controllerClass": "com.example.api.ReceiptController",
      "methodName": "receipt",
      "filePath": "src/main/kotlin/.../ReceiptController.kt",
      "line": 19,
      "parameters": [
        { "name": "orderId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.ReceiptResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "basePath": "/shop",
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

<details>
<summary>Example output for a route that does not exist yet (<code>/api/stores/{storeId}/orders/export/preview</code>)</summary>

```json
{
  "status": "OK",
  "revision": "e5f82a1c09d7b364",
  "totalCount": 0,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [],
  "basePath": null,
  "assumedPrefix": null,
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

## `explyt_get_spring_http_endpoints`

### At a glance

**List one controller's routes, or the whole HTTP API surface.**

- **Call it** before extending an existing controller: the listing shows its class-level prefix, its sibling routes and the parameter conventions a new route must match, and a literal route that would compete with a `{template}` sibling. With `compact=true`, for a first inventory of an API you do not know yet.
- **Give it** a `controllerFilter` (a substring of the controller class name), optionally an `endpointType` and `compact`.
- **Get back** every route with its HTTP methods, composed path, handler location, and — unless `compact` — its parameters and return type.

```mermaid
flowchart LR
    Q["controllerFilter: OrderController"] --> C["OrderController<br/>class prefix /api/stores/…/orders"]
    C --> A["POST …/orders · create"]
    C --> B["GET …/orders/orderId · byId · template"]
    C --> X["GET …/orders/export · export · literal"]
    NEW["new route GET …/orders/orderId/status"] -.->|"same prefix and parameter conventions"| C
```

`…/orders/export` is a literal route, so Spring dispatches `/export` to it before the `{orderId}` template sibling.

### Example

**Task:** add `GET /api/stores/{storeId}/orders/{orderId}/status` next to the existing order routes.

The controller today:

```kotlin
@RestController
@RequestMapping("/api/stores/{storeId}/orders")
class OrderController(private val orders: OrderService) {
    @PostMapping
    fun create(@PathVariable storeId: String, @RequestBody body: CreateOrderRequest): OrderResponse = // line 41
        orders.create(storeId, body)

    @GetMapping("/{orderId}")
    fun byId(@PathVariable storeId: String, @PathVariable orderId: String): OrderResponse =          // line 49
        orders.byId(storeId, orderId)

    @GetMapping("/export")
    fun export(@PathVariable storeId: String): OrderExportResponse = orders.export(storeId)           // line 58
}
```

The call:

```json
{ "controllerFilter": "OrderController" }
```

The answer (abridged):

```json
{
  "status": "OK",
  "revision": "4b7e19c2d05a8f31",
  "totalCount": 3,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "create",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 41,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "endpointType": "Spring MVC"
    },
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "byId",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 49,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null },
        { "name": "orderId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "endpointType": "Spring MVC"
    },
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/export",
      "controllerClass": "com.example.api.OrderController",
      "methodName": "export",
      "filePath": "src/main/kotlin/.../OrderController.kt",
      "line": 58,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.OrderExportResponse",
      "endpointType": "Spring MVC"
    }
  ]
}
```

What the agent does next:

- Adds the new handler to `OrderController`, so it inherits the class prefix `/api/stores/{storeId}/orders` and only declares `/{orderId}/status`.
- Binds `storeId` and `orderId` as `String` path variables, as every sibling does.
- Checks that the new literal segment does not compete with a sibling: `/{orderId}/status` is one segment deeper than `/{orderId}` and `/export`.
- Calls [`explyt_find_spring_endpoint`](#explyt_find_spring_endpoint) with the new URL right after adding it, to confirm the composed path.

### Reference

Lists the HTTP endpoints of **one controller** (`controllerFilter`) or of the whole project.

**When to call it.** Before extending an existing controller: the listing shows its class-level prefix, its sibling routes and the parameter conventions a new route has to match — and a literal route that would compete with a `{template}` sibling for the same URL. With `compact=true`, for a first inventory of an API surface you do not know yet.

| Argument | Purpose |
|---|---|
| `controllerFilter` | Substring match on the controller class name. |
| `endpointType` | One of `SPRING_MVC` (annotated controllers of a servlet application, and Spring MVC functional routes), `SPRING_WEBFLUX` (annotated controllers of a reactive application, and WebFlux functional routes), `SPRING_JAX_RS`, `SPRING_HTTP_EXCHANGE`, `SPRING_OPEN_FEIGN` or `ACTUATOR` (see [Actuator endpoints](MCP-Tools-Actuator#actuator-endpoints)). Leave it empty for all. Matched case-insensitively; any other value, `SPRING_BOOT` and `OPENAPI` included, is rejected with an error naming the valid ones (see [Choice arguments](#choice-arguments)). |
| `offset` / `limit` | Page through a large project — `limit` is 500 by default and at most 2000; continue with `offset` = `nextOffset`. |
| `maxChars` | Budget of the whole compact JSON answer, `512`–`16000`, 16000 by default. |
| `expectedRevision` | The `revision` of the previous page, to keep continuing the same answer; a different one answers `RESULT_CHANGED`. Optional for this tool. |
| `compact` | Omit `parameters` and `returnType` from every entry. |

**Returns** `endpoints` — one record per endpoint — and the paging envelope.

- Each record is a per-endpoint summary: HTTP methods, full path, controller, method name, parameters, return type, file location, endpoint type.
  - It also carries `consumes`/`produces` when the mapping declares media types or an Actuator operation answers with some, and `producesSource`, `exposed` and `access` on an Actuator record, plus `beanCondition` when its bean is inactive or undecidable — in the compact form too.
- The envelope: `status`, `revision`, `totalCount` (how many matched the filters), `offset` (the index this page starts at), `truncated` (`true` when more matches remain after this page) and `nextOffset` (`null` on the last page), plus `limitations: ["CONDITIONS_NOT_EVALUATED"]` on every page while bean condition evaluation is disabled.

- Two handlers sharing a path and a verb are told apart by `consumes` and `produces`, not by their order.
- Parameters are extracted the same way as in [`explyt_get_spring_endpoint_contract`](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract), so `source` and `required` follow the same rules, and a Kotlin `suspend` handler is reported without its continuation and with its declared return type.
- `fullPath` has configuration placeholders resolved, and `pathTemplate` carries the joined, normalised path before placeholder resolution only when it differs, exactly as in [`explyt_find_spring_endpoint`](#explyt_find_spring_endpoint) — in the compact form too.
- A page holds at most `limit` endpoints within `maxChars` and can end earlier, because the budget is measured on the finished document.
- When `truncated` is `true`, either narrow the result with the filters or repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`; another filter, another `compact` or an edited project answers `RESULT_CHANGED`, and one endpoint larger than `maxChars` answers `RESPONSE_TOO_LARGE`, naming the `maxChars` that fetches it.
- Endpoints come in a stable order, so pages never overlap: production before test sources, then by controller class, file and declaration position, path and HTTP methods, then application.
- The listing covers HTTP handlers only: endpoints declared in an OpenAPI document, message-broker listeners and event listeners are left out, although [`explyt_find_spring_endpoint`](#explyt_find_spring_endpoint) finds them.
- `@HttpExchange` client methods are listed by the same rules as there: merged composed values, and no row for a method or interface Spring cannot create a client for.

> **Reach for `compact` on the first call.** The `parameters` arrays are the bulk of the payload — on a 136-endpoint project the full form is roughly 120 KB of JSON, many pages at the default budget — and the filters cannot help you before you know which controllers exist.
>
> - `compact` omits `parameters` and `returnType` (**absent**, not empty, so a projection is never mistaken for an endpoint that takes no parameters) and skips computing them, so it is faster as well as smaller.
> - Then call `explyt_get_spring_endpoint_contract` on the handful of endpoints you actually care about.

#### More examples

<details>
<summary>Example output</summary>

```json
{
  "status": "OK",
  "revision": "9e3c51b7a0d2f846",
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/api/stores/{storeId}/orders/{orderId}/items",
      "controllerClass": "com.example.api.OrderItemsController",
      "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt",
      "line": 23,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null }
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
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "endpointType": "Spring MVC"
    }
  ]
}
```
</details>

<details>
<summary>Example output with <code>compact: true</code>, including two handlers that share a path and differ by <code>consumes</code></summary>

```json
{
  "status": "OK",
  "revision": "62d4e8a3f1b70c95",
  "totalCount": 4,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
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
    },
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders/import",
      "controllerClass": "com.example.api.OrderImportController",
      "methodName": "importJson",
      "filePath": "src/main/kotlin/.../OrderImportController.kt",
      "line": 27,
      "endpointType": "Spring MVC",
      "consumes": ["application/json"]
    },
    {
      "httpMethods": ["POST"],
      "fullPath": "/api/stores/{storeId}/orders/import",
      "controllerClass": "com.example.api.OrderImportController",
      "methodName": "importCsv",
      "filePath": "src/main/kotlin/.../OrderImportController.kt",
      "line": 34,
      "endpointType": "Spring MVC",
      "consumes": ["multipart/form-data"]
    }
  ]
}
```

The two `import` handlers are not a duplicate mapping: a request with `Content-Type: application/json` reaches `importJson`, a multipart upload reaches `importCsv`.
</details>

## Choice arguments

The arguments that take one of a fixed set of values — `endpointType` of `explyt_get_spring_http_endpoints`, `httpMethod` of `explyt_find_spring_endpoint` and `explyt_get_spring_endpoint_contract`, and `beanType` and `source` of the bean tools — are trimmed and matched case-insensitively; where the argument is optional, an empty value means "no filter".

- **Any other value is rejected** with the valid values named, instead of being answered with nothing: an agent whose tool schema was read before a value was dropped would otherwise read an empty list as "this project has none".
- `SPRING_BOOT`, which the listing once advertised and which never matched anything, is rejected the same way rather than kept as an alias.
- A route that answers every HTTP method — one shown as `httpMethods: ["ALL"]` — matches any `httpMethod` filter value, so it is returned for every verb passed.

<details>
<summary>Example error (<code>endpointType = SPRING_BOOT</code>)</summary>

```text
Unknown endpointType 'SPRING_BOOT'. Valid values: SPRING_MVC, SPRING_HTTP_EXCHANGE, SPRING_JAX_RS, SPRING_WEBFLUX, SPRING_OPEN_FEIGN, ACTUATOR.
```
</details>
