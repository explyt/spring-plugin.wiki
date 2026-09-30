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

**Answers from one chosen model.** Optional `source` (`AUTO`, `STATIC`, `NATIVE_SNAPSHOT`, default `AUTO`) and `contextId` pick that model, the same way `explyt_find_spring_bean` does — so the two tools describe one application rather than two differently-scoped estimates of it. When the choice is ambiguous (several recorded contexts) or the application class matches nothing, the tool **fails with a message naming the choices** instead of returning an empty array that reads as "this application has no beans".

**One row per name.** A bean declared as `@Bean(name = {"systemClock", "utcClock"})` appears as two rows. That is this tool's long-standing enumeration and it is kept deliberately: `explyt_find_spring_bean` counts the same bean as **one identity** with an alias. Enumerating names and counting beans are different questions — do not compare the two counts.

**A `@Bean` whose type comes from a library is listed.** `@Bean Clock systemClock()` used to fall out of this listing because `java.time.Clock` has no module of its own; the declaring factory method now supplies the module. `moduleName` is `""` when the bean genuinely has no project sources (a library or native-only bean) — the row is still returned, never dropped.

The successful response shape is unchanged: a bare array of `{ beanName, className, moduleName }`.

<details>
<summary>Example output (beanType = REPOSITORY)</summary>

```json
[
  { "beanName": "orderRepository",     "className": "com.example.repo.OrderRepository",     "moduleName": "orders-service.main" },
  { "beanName": "orderItemRepository", "className": "com.example.repo.OrderItemRepository", "moduleName": "orders-service.main" }
]
```
</details>

### `explyt_find_spring_bean`
**Ask about one bean, or about one injection point — inside a chosen application model.** The listing above answers "what exists, by stereotype"; this tool answers "is there a bean for *this* type or name" and "what would satisfy *this* constructor parameter".

**When to call it.** Before adding a bean of some type, to see whether one already exists and whether it is unique. And **after writing a constructor or a field**, to check what the container has to offer for that parameter — the moment agents skip, because while writing a dependency they do not think of themselves as *looking one up*.

**Problem it solves.** "Will Spring inject this `Clock`?" cannot be answered by grep: the answer depends on the beans of the *selected* application, on `@Primary`/`@Qualifier`, on the declared shape (`List<T>`, `Optional<T>`, `ObjectProvider<T>`), and — for a Kotlin parameter with a default — on whether the parameter has to be satisfied at all. A text search shows the annotations and tells you nothing about what the container resolves.

**Two mutually exclusive modes.**

| Mode | Arguments | Question |
|---|---|---|
| `LOOKUP` | `typeFqn` **or** `beanName` | Which beans of this type / under this name exist? |
| `INJECTION` | `filePath` + `line` (+ `column`) | What would satisfy this injection point? |

Passing both a selector and a file, or neither, is refused as `INVALID_ARGUMENT` before any model is read. `column` only applies to `INJECTION`, and is needed when one line declares several parameters — otherwise the tool answers `INJECTION_POINT_REQUIRED` with the candidate positions rather than silently picking the first. A place Spring does not inject into — a plain field, a local variable — is `UNSUPPORTED_INJECTION_POINT`, which is a different statement from "no bean exists".

**The answer is relative to a model, and says which one.** `model.source` is either `STATIC` (`precision: MODULE_ESTIMATE` — the IDE's static model, scoped to the application's module) or `NATIVE_SNAPSHOT` (`precision: SELECTED_SNAPSHOT` — a context recorded by [Native Context Mode](Native-Context-Mode), which can be out of date; `NATIVE_SNAPSHOT_NOT_LIVE` then appears in `model.limitations`). **Neither proves that the application starts or that injection succeeds** — they describe what the IDE knows, not a running container. Nothing is launched or refreshed to answer.

**Outcomes.** Uncertainty outranks counting: if the match could not be computed completely (`matchCompleteness: PARTIAL`), the outcome is `INDETERMINATE` whatever the number of candidates, and `model.limitations` says why.

| Mode / shape | 0 candidates | 1 candidate | Several |
|---|---|---|---|
| `LOOKUP` | `NONE` | `SINGLE` | `MULTIPLE` |
| `INJECTION` `SINGLE`/`OPTIONAL` | `NO_CANDIDATE` | `RESOLVED` | `AMBIGUOUS` |
| `INJECTION` `COLLECTION` | `CANDIDATE_SET` | `CANDIDATE_SET` | `CANDIDATE_SET` |
| `INJECTION` `PROVIDER` | `DEFERRED` | `DEFERRED` | `DEFERRED` |

Three answers are easy to confuse and mean different things:

- `NONE` / `NO_CANDIDATE` — **nothing matched in this model.** Not proof that no declaration exists anywhere: a bean excluded by a condition, or one belonging to another application, is simply not in this set.
- `INDETERMINATE` — **not established.** A subtype that could not be resolved, an unsupported form, an identity a native export did not preserve. The known candidates are still returned; the verdict is withheld rather than guessed.
- `CANDIDATE_SET` describes what a `List<T>` would receive in this model, and `DEFERRED` says an `ObjectProvider<T>` resolves later — neither is "ambiguous", and neither promises that a later `getObject()` succeeds.

A type search returns **every** compatible bean: `@Primary` does not shorten an inventory. `@Primary`, `@Qualifier` and priority are applied for an injection point, where they are the rule Spring itself uses.

**`required` and `hasDefaultValue` are independent facts**, reported next to the candidates and never derived from them. `null` means *unknown*, not *optional*. This is what makes the Kotlin case answerable: for `clock: Clock = Clock.systemUTC()`, no bean gives `NO_CANDIDATE` with `required: false, hasDefaultValue: true` — a working constructor, not a failure — while one bean gives `RESOLVED`, because a default does not stop Spring from injecting one. `basis` names the evidence behind the pair; the default expression is never evaluated.

**Budget and paging.** The default answer targets **1800 characters** of JSON (`maxChars`, range `512`–`16000`) with `limit: 5` candidates per page (range `1`–`50`). Continue with `offset` plus the `revision` you received as `expectedRevision`; `revision` fingerprints both the model and the normalized query, so changing the selector, the context or `includeDetails` between pages is refused with `RESULT_CHANGED` rather than answered from a mixed set. `limit` and `maxChars` may change freely between pages. If even one candidate cannot fit, you get a small `RESPONSE_TOO_LARGE` naming the `maxChars` that would — values are never truncated and no candidate is silently skipped.

**`includeDetails: true`** adds a `details` object per candidate with the declaration evidence: `aliases`, `qualifiers`, `primary`, `profiles`, `conditions` (annotation FQNs with their constant attributes) and `module`. These are *declarations*, not condition outcomes — `profiles` is not the set of active profiles. A known-absent list stays `[]` and a known `primary: false` stays `false`, while an unknown field is omitted, so "the model did not look" is never rendered as "the declaration says no".

<details>
<summary>Example output (LOOKUP by name, matched through an alias)</summary>

```json
{
  "status": "OK",
  "mode": "LOOKUP",
  "model": {
    "source": "STATIC",
    "precision": "MODULE_ESTIMATE",
    "application": "com.example.OrdersApplication",
    "module": "orders-service.main",
    "limitations": [
      "STATIC_CONTEXT_APPROXIMATE"
    ]
  },
  "revision": "3f9c1b2e4d8a7c60",
  "outcome": "SINGLE",
  "matchCompleteness": "COMPLETE",
  "unresolvedCount": 0,
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "candidates": [
    {
      "id": "b-7c1a",
      "name": "systemClock",
      "type": "java.time.Clock",
      "kind": "BEAN_METHOD",
      "matchedName": "utcClock",
      "declaration": {
        "filePath": "src/main/java/com/example/config/TimeConfig.java",
        "line": 18
      }
    }
  ]
}
```

`name` is the canonical name and `matchedName` the one you asked by. `kind` is one of `COMPONENT`, `BEAN_METHOD`, `REGISTERED`, `LIBRARY`, `UNKNOWN`. A library declaration carries `sourceUrl` instead of `filePath`; a bean with no declaration at all keeps its row without the `declaration` field.
</details>

<details>
<summary>Example output (INJECTION on a Kotlin parameter with a default, no bean in this model)</summary>

```json
{
  "status": "OK",
  "mode": "INJECTION",
  "model": {
    "source": "STATIC",
    "precision": "MODULE_ESTIMATE",
    "application": "com.example.OrdersApplication",
    "module": "orders-service.main",
    "limitations": [
      "STATIC_CONTEXT_APPROXIMATE"
    ]
  },
  "revision": "a10d4e77b3c2f519",
  "outcome": "NO_CANDIDATE",
  "matchCompleteness": "COMPLETE",
  "unresolvedCount": 0,
  "injection": {
    "name": "clock",
    "type": "java.time.Clock",
    "shape": "SINGLE",
    "required": false,
    "hasDefaultValue": true,
    "basis": "KOTLIN_DEFAULT_SUPPORTED"
  },
  "totalCount": 0,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "candidates": []
}
```

Read the two halves together: there is no bean, **and** the parameter does not need one. The same parameter with one matching bean answers `RESOLVED` — a default does not stop Spring from injecting.
</details>

> **Not supported.** Reverse lookup — "which injection points consume this bean?" — is not part of this tool, and no answer here promises anything about a running container.

---

## Endpoints

### `explyt_find_spring_endpoint`
**Turn a URL into the exact handler method.** This is the most common entry point for backend work: almost every full-stack task starts from a URL (a browser, frontend code, a bug report).

**When to call it.** When a task starts from a URL — and **right after adding or changing a mapping**, to confirm that the composed path and the bound parameters registered as intended. The second moment is the one agents miss: while writing a route they do not think of themselves as *finding* one, yet a class-level prefix can silently give the new method a different URL than the one written on it.

**Problem it solves.** A plain search for `orders/{orderId}/items` returns **0 results** when the path is composed from a class-level `@RequestMapping` plus a method-level `@GetMapping`. The agent then burns several calls guessing controller file names and reading them.

**Input:** a `urlPattern`, an optional `httpMethod` filter, and the project path. Matching is forgiving — it matches against the **composed** path, supports substring matching, and ignores path-variable names (`{orderId}` matches `{id}` matches any segment).

**A deployed URL can be pasted as is.** A URL copied from a browser, a log line or a curl — `https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2` — is reduced to its request path: the scheme, host, query and fragment are ignored.

**Matches across all endpoint types:** Spring MVC, WebFlux, JAX-RS, HttpExchange, OpenFeign, OpenAPI, message brokers (Kafka/RabbitMQ listeners), and event listeners.

**Returns** `{ totalCount, truncated, endpoints, assumedPrefix, sharedPrefix, nearestByPrefix }`.

- `endpoints` is ordered by how closely each route answers the URL — an exact path, then one matching it as a pattern, then one merely containing it — and within each group **the way Spring picks a handler**: a literal route before a `{template}` one, fewer wildcards first, a `/**` catch-all last. So when several routes match one URL, the first element is the one that dispatches. This is the answer to "`/orders/export` matches both `/orders/{id}` and `/orders/export`, which one runs?".
- `truncated` is `true` when more than 50 routes matched and only the first 50 are listed; narrow the pattern.
- `line` is the line the handler's **name** is declared on, not the first line of its KDoc or Javadoc — the same line `explyt_trace_spring_call_chain` accepts and reports.
- `assumedPrefix` covers the prefix a deployment adds. A servlet context path or a gateway prefix usually lives only in deployment configuration, so no route declares it. When no route answers the path as written, leading segments are dropped one at a time until one does, and the dropped part is reported here — `"/ctx"` for the URL above. It is `null` when the path matched as written. Treat a non-null value as a guess, not as a declared context path. Four rules keep the guess honest:
  - under an assumed prefix, a route counts only if it opens with the same **literal** segment as the rest of the URL — a route opening with a `{template}` would otherwise absorb whatever the dropped prefix left;
  - only a whole-path match counts, never a substring — the fragment was cut by the tool, not typed by you;
  - the reading is settled by the path **before** the `httpMethod` filter applies, so a URL that exists only for another verb reports no match instead of dropping one more segment and answering a different URL;
  - a miss is still read under the prefix that shares the most with the existing routes, so `nearestByPrefix` is not left empty just because the URL carries a context path; `assumedPrefix` then names the prefix the neighbourhood was read under.
- **When `endpoints` is empty**, no route answers the URL — not as written and not after dropping a leading prefix. `nearestByPrefix` then lists the existing routes that share the longest leading path with it (in compact form — no `parameters`/`returnType`), and `sharedPrefix` names that path the way the routes declare it, with their `{templates}` rather than the values from your URL. That is the controller a new route belongs to and the conventions it has to follow, without a second call. A pattern that shares no leading segment with any route gets an empty `nearestByPrefix` and a `null` `sharedPrefix`.
- Parameters report `required` the way Spring enforces it; see [`explyt_get_spring_endpoint_contract`](#explyt_get_spring_endpoint_contract) for the rules.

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
        { "name": "storeId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "orderId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "page",    "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "0" }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

<details>
<summary>Example output for a deployed URL (<code>https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2</code>)</summary>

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
        { "name": "storeId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "orderId", "source": "PATH",  "type": "java.lang.String", "required": true,  "defaultValue": null },
        { "name": "page",    "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "0" }
      ],
      "returnType": "com.example.api.dto.OrderItemsResponse",
      "endpointType": "Spring MVC"
    }
  ],
  "assumedPrefix": "/ctx",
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

**Returns** `endpoints` (a per-endpoint summary: HTTP methods, full path, controller, method name, parameters, return type, file location, endpoint type), `totalCount` (how many matched the filters), `offset` (the index this page starts at), and `truncated` (`true` when more matches remain after this page). Parameters are extracted the same way as in [`explyt_get_spring_endpoint_contract`](#explyt_get_spring_endpoint_contract), so `required` follows the same rules. When `truncated` is `true`, either narrow the result with the filters or request the next page with `offset` + the number of endpoints returned.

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
| `PATH`, `QUERY`, `BODY`, `HEADER`, `COOKIE`, `MODEL` | The matching Spring annotation. | `name` is the **wire** name, not the Java one — `@CookieValue("sid") String sessionId` is reported as `sid`. `required` is what the annotation declares, except for `QUERY` and `HEADER`: there it is `false` whenever Spring accepts a request without the value — a `defaultValue` (whatever `required` says), an `Optional`, a `@Nullable` parameter, a Kotlin nullable type or a Kotlin default value. `defaultValue` carries the declared default, `null` when there is none. |
| `FRAMEWORK` | The container — `WebRequest`, `Principal`, `Locale`, `Errors`, servlet types, … | `required` is `null`. |
| `UNKNOWN` | Something the tool cannot identify, usually a project-local `HandlerMethodArgumentResolver`. | `required` is `null`. |

> **`UNKNOWN` does not mean "ignore this".** It means the parameter exists and its wire format has to be read from the source. This matters for auditing: a parameter that is simply *missing* from a contract is indistinguishable from one that was never declared, and those have opposite meanings when the parameter is the one carrying authorization. Every declared parameter is now listed, so absence is real absence.
>
> `Pageable`, `Sort` and `HttpEntity` are reported as `UNKNOWN` rather than `FRAMEWORK` on purpose: Spring resolves them, but they carry a client-visible wire format (`?page=&size=&sort=`, the request body), and calling them framework-supplied would suggest there is nothing to send.

`required` is `null` wherever nothing declares it, rather than defaulting to a plausible-looking `true` or `false`.

> **Why `required` follows Spring rather than the attribute.** `@RequestParam(required = true, defaultValue = "7d")` reads as mandatory, but Spring fills in `7d` and never rejects the request. A client or an OpenAPI description generated from `required: true` would make a caller send a value the endpoint does not need.

**Returns** the same `{ totalCount, truncated, endpoints, assumedPrefix, sharedPrefix, nearestByPrefix }` object as `explyt_find_spring_endpoint`, with a contract in place of each endpoint. A deployed URL is read the same way, so the URL of a failing request can be inspected as it was sent, and `assumedPrefix` reports a guessed context path. If several routes match, the one Spring dispatches to comes first; if none match, `nearestByPrefix` names the routes around the pattern.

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
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null },
        { "name": "channel", "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "web" },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true, "defaultValue": null },
        { "name": "currentUser", "source": "UNKNOWN", "type": "com.example.api.CurrentUser", "required": null, "defaultValue": null },
        { "name": "locale", "source": "FRAMEWORK", "type": "java.util.Locale", "required": null, "defaultValue": null }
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
      "serviceCall": { "target": "com.example.service.OrderService.createOrder", "filePath": "src/main/kotlin/.../OrderService.kt", "line": 88 },
      "endpointType": "Spring MVC"
    }
  ],
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```
</details>

---

## Call chain

### `explyt_trace_spring_call_chain`
**Map a Controller → Service → Repository call chain before you edit it.** Given a file path and any line of a method — its signature, an annotation on it or a line of its body — the tool follows the method's calls through **project code** and labels each class with its Spring stereotype:

| Annotation on the class | `layer` |
|---|---|
| `@Controller` / `@RestController` | `CONTROLLER` |
| `@Service` | `SERVICE` |
| `@Repository` | `REPOSITORY` |
| `@Configuration` | `CONFIGURATION` |
| `@Component` | `COMPONENT` |
| _(none — not a bean, e.g. a Kotlin `object`)_ | `null` |

**Problem it solves.** Threading a new parameter through a stack means tracing each layer by hand (`find_usages` → `read_file`, repeated ~8 times) — and the change still fails to compile because **test files** that mock/verify those methods were missed and only surface in compiler errors.

**What is traced.**

- **Project sources only.** Calls into the JDK, the Kotlin standard library and framework jars name nothing you can change, so they are left out — `Instant.now()`, `trim()` or `buildList { }` never become chain nodes.
- **Except where the request leaves the application.** Such a call is listed with `kind: EXTERNAL` and not followed:
  - a library method called on an injected dependency, e.g. `JdbcTemplate.queryForList` or `KafkaTemplate.send` — calls on an injected JDK or Kotlin type, such as a `Clock`, stay out;
  - a method the framework implements for a project interface, such as a Spring Data repository method. A query method declared in the repository and one inherited from `CrudRepository` look the same, named after the project repository: `OrderRepository.findById`.
- **Interfaces are followed to their implementations.** A call written against an interface or an abstract method is followed to every implementation in the project, and `via` names the method it was written against.
- **`depth` counts calls into other classes** (default 3, at most 10). A call to the same class, a supertype, an enclosing or nested class such as a companion, or a top-level function of the same file is still the same unit of code: it costs nothing, and the method it reaches carries `reachedBy: INTERNAL`.
- **The chain is capped at 50 methods**; `truncated` is `true` when reachable methods were left out.

**`includeTests: true`** (the default) is the key option: it searches the test sources for calls to each traced project method and reports the **test files + line numbers**, so the agent updates every `mock { on { … } }` / `verify(repo).…(…)` up front and avoids the "edit → compile → fail → fix → repeat" cycle. References are searched on the traced methods themselves: a test that reaches a method only through its interface or over HTTP is not listed yet ([#452](https://github.com/explyt/spring-plugin/issues/452)).

<details>
<summary>Example output (abridged)</summary>

```json
{
  "chain": [
    { "id": 0, "layer": "CONTROLLER", "reachedBy": null,
      "className": "com.example.api.OrderItemsController", "methodName": "items",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt", "line": 23,
      "parameters": ["storeId", "orderId", "page"],
      "callsInto": [
        { "target": "OrderItemsController.pageOf", "kind": "INTERNAL", "line": 26, "node": 1, "via": null },
        { "target": "OrderItemsServiceImpl.listItems", "kind": "PROJECT", "line": 27, "node": 2,
          "via": "OrderItemsService.listItems" }
      ] },
    { "id": 1, "layer": "CONTROLLER", "reachedBy": "INTERNAL",
      "className": "com.example.api.OrderItemsController", "methodName": "pageOf",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt", "line": 34,
      "parameters": ["page"], "callsInto": [] },
    { "id": 2, "layer": "SERVICE", "reachedBy": "PROJECT",
      "className": "com.example.service.OrderItemsServiceImpl", "methodName": "listItems",
      "filePath": "src/main/kotlin/.../OrderItemsServiceImpl.kt", "line": 18,
      "parameters": ["storeId", "orderId", "page"],
      "callsInto": [
        { "target": "OrderRepository.findById", "kind": "EXTERNAL", "line": 21, "node": null, "via": null },
        { "target": "OrderItemsQueries.fetchItems", "kind": "PROJECT", "line": 23, "node": 3, "via": null }
      ] },
    { "id": 3, "layer": "REPOSITORY", "reachedBy": "PROJECT",
      "className": "com.example.repo.OrderItemsQueries", "methodName": "fetchItems",
      "filePath": "src/main/kotlin/.../OrderItemsQueries.kt", "line": 12,
      "parameters": ["orderId", "page"],
      "callsInto": [
        { "target": "OrderItemsQueries.itemsSql", "kind": "INTERNAL", "line": 14, "node": 4, "via": null },
        { "target": "JdbcTemplate.queryForList", "kind": "EXTERNAL", "line": 15, "node": null, "via": null }
      ] },
    { "id": 4, "layer": "REPOSITORY", "reachedBy": "INTERNAL",
      "className": "com.example.repo.OrderItemsQueries", "methodName": "itemsSql",
      "filePath": "src/main/kotlin/.../OrderItemsQueries.kt", "line": 20,
      "parameters": ["page"], "callsInto": [] }
  ],
  "truncated": false,
  "testReferences": [
    { "filePath": "src/test/kotlin/.../OrderItemsServiceImplTest.kt",
      "referencedMethods": [{ "method": "OrderItemsServiceImpl.listItems", "lines": [55, 128] }] }
  ]
}
```
</details>

Each `chain` node carries:

- `id` — its position in the chain;
- `layer` — the stereotype of its class;
- `reachedBy` — `INTERNAL` for a helper of the class that called it, `PROJECT` for a method reached from another class, `null` for the method the trace started from;
- `className`, `methodName`, `filePath` and `line` — the method name is the one in the source, so a Kotlin `internal` function appears as `itemsSql`, not as the JVM's `itemsSql$module_name`, and `line` is the line of that name;
- `parameters` — as declared: no `$this$…` receiver of an extension function, no `$completion` of a `suspend` function;
- `callsInto` — every call the method makes:
  - `target` — the class and method it reaches;
  - `kind` — `INTERNAL`, `PROJECT` or `EXTERNAL`;
  - `line` — the line of the **call itself**, where a new argument is threaded through;
  - `node` — the `id` of the chain node it reaches, `null` for an `EXTERNAL` call or a method the trace did not expand;
  - `via` — the interface method it was written against.

Methods are listed in the order they were expanded, nearest first, so a helper appears right after its caller.

---

## Data model

### `explyt_get_spring_data_entities`
**Pick an entity from an inventory, then ask for its schema.** Answers in two steps: by default a compact list of the project's JPA `@Entity` classes (`jakarta.persistence` and `javax.persistence` alike) carrying only what you need to choose one, and — with `includeDetails: true` — that entity's columns, relationships and indexes.

**When to call it.** Before writing a query, a migration, a DTO or a projection, and before adding a field to an entity.

**Problem it solves.** A column whose name differs from its field, and a relationship's owning side, are exactly what a query written from the Java field names gets wrong. `search_for_text("@Entity")` returns raw lines, and each file then has to be read to recover the table name, the columns and the wiring.

> **Breaking change.** This tool used to answer with a bare array of fully expanded entities. It now answers `{status, revision, totalCount, offset, truncated, nextOffset, entities}`, and a listing record no longer carries `fields`/`indexes` unless you ask. A client that indexed the old top-level array has to read `entities` instead.

**The inventory carries** `name`, `className`, `tableName` (from `@Table`, then `@Entity(name=…)`, then the class name) and the source location as `filePath`/`line` — enough to select an entity without expanding any schema. A listing record has **no** `fields` and **no** `indexes` key at all, so "not requested" can never be read as "this entity has none".

**Details add** `fields` — each with `column`, `type`, `primaryKey` (`@Id`), `nullable`, and, for an association, `relationship` (`ONE_TO_ONE`, `ONE_TO_MANY`, `MANY_TO_ONE`, `MANY_TO_MANY`) with its `joinColumn`/`mappedBy` — and `indexes` from `@Table(indexes = […])`. `nullable` follows `@Column(nullable=…)` when it is declared and otherwise reports whether a `NotNull` annotation is present, so a plain column reads as nullable. `static`, `transient` and `@Transient` fields are left out. An entity that genuinely declares no index keeps `"indexes": []`.

**Arguments.** `projectPath` is optional while a single project is open. `packageFilter` narrows the inventory by package prefix; `className` selects exactly one entity by its exact FQN. Passing **both is refused** as `INVALID_ARGUMENT` — they narrow the same choice, and guessing a winner would be worse. A `className` nothing declares is an **empty answer** with `totalCount: 0`, not an error: the entity may simply not be written yet.

**Budget and paging.** A page holds at most `limit` entities (5 by default, range `1`–`50`) within `maxChars` of compact JSON (1800 by default, range `512`–`16000`). The budget is measured on the **finished document** — metadata, escaping and continuation included — so a page can end before `limit` is reached when the packages are deep and the column names long. When `truncated` is `true`, repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`; `revision` fingerprints the PSI state and the normalized query, so editing an entity or changing `packageFilter`/`className`/`includeDetails` between pages is refused with `RESULT_CHANGED` instead of serving a slice of a different result set. `limit` and `maxChars` may change freely between pages. **The old silent 500-entity cutoff is gone** — every entity stays reachable through `offset`.

If a single entity cannot fit the budget, you get `RESPONSE_TOO_LARGE` naming the `maxChars` that would fetch it. Nothing is truncated and no entity, field or index is silently dropped. This is a real case, not a theoretical one: a deep package with twelve long column names expands to roughly 2800 characters, which is why details are requested one entity at a time.

<details>
<summary>Example output (inventory, first page of a larger set)</summary>

```json
{
  "status": "OK",
  "revision": "9b31c0af57d2e148",
  "totalCount": 23,
  "offset": 0,
  "truncated": true,
  "nextOffset": 5,
  "entities": [
    { "name": "Address", "className": "com.example.domain.Address", "tableName": "addresses",
      "filePath": "src/main/kotlin/com/example/domain/Address.kt", "line": 14 },
    { "name": "Customer", "className": "com.example.domain.Customer", "tableName": "customers",
      "filePath": "src/main/kotlin/com/example/domain/Customer.kt", "line": 19 },
    { "name": "OrderEntity", "className": "com.example.domain.OrderEntity", "tableName": "orders",
      "filePath": "src/main/java/com/example/domain/OrderEntity.java", "line": 28 },
    { "name": "OrderItem", "className": "com.example.domain.OrderItem", "tableName": "order_items",
      "filePath": "src/main/kotlin/com/example/domain/OrderItem.kt", "line": 12 },
    { "name": "Shipment", "className": "com.example.domain.Shipment", "tableName": "Shipment",
      "filePath": "src/main/java/com/example/domain/Shipment.java", "line": 16 }
  ]
}
```

`Shipment` declares no `@Table`, so its table name falls back to the class name rather than going missing. Continue with `offset: 5` and `expectedRevision: "9b31c0af57d2e148"`.
</details>

<details>
<summary>Example output (details for one entity, selected by className)</summary>

```json
{
  "status": "OK",
  "revision": "c4e07a915f6b3d22",
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "entities": [
    {
      "name": "OrderEntity",
      "className": "com.example.domain.OrderEntity",
      "tableName": "orders",
      "filePath": "src/main/java/com/example/domain/OrderEntity.java",
      "line": 28,
      "fields": [
        { "name": "id", "type": "java.lang.Long", "column": "id", "primaryKey": true, "nullable": true,
          "relationship": null, "joinColumn": null, "mappedBy": null },
        { "name": "reference", "type": "java.lang.String", "column": "reference", "primaryKey": false, "nullable": false,
          "relationship": null, "joinColumn": null, "mappedBy": null },
        { "name": "demo", "type": "com.example.domain.DemoEntity", "column": null, "primaryKey": false, "nullable": true,
          "relationship": "MANY_TO_ONE", "joinColumn": "demo_id", "mappedBy": null }
      ],
      "indexes": [
        { "name": "ix_orders_placed_at", "columns": ["placed_at"], "unique": false },
        { "name": "ux_orders_reference", "columns": ["reference"], "unique": true }
      ]
    }
  ]
}
```

The `demo` field is an association, so it has no `column` of its own: `joinColumn` names the foreign key it owns. `id` reports `nullable: true` because nothing declares otherwise — `@Column(nullable = false)` on `reference` is what makes it `false`.
</details>

Why it's valuable: the inventory answers "which entities exist and which tables they map to" without paying for every schema in the project, and the details then bridge field names ↔ SQL columns for repository work, expose the owning side that drives correct JOINs, and surface existing indexes before a migration conflicts with one.

---

## How the tools work together

For a full-stack change they form a pipeline — **route → logic → data model**:

1. `explyt_find_spring_endpoint` — find the controller that handles a URL.
2. `explyt_trace_spring_call_chain` — trace Controller → Service → Repository (and the tests to update).
3. `explyt_get_spring_data_entities` — list the entities the repository operates on, then request the
   columns and relationships of the one you are about to query with `className` + `includeDetails`.

`explyt_get_spring_http_endpoints` and `explyt_get_spring_endpoint_contract` add the API-surface and per-endpoint contract views on top.

Wiring work runs along the other axis — **application → beans → one bean or one injection point**:

1. `explyt_get_spring_boot_applications` — pick the application; its class name scopes everything below.
2. `explyt_get_project_beans_by_spring_boot_application` — see what already exists in a stereotype.
3. `explyt_find_spring_bean` — ask whether a specific type or name is there, or what a constructor parameter would get.

The two chains meet at step 2 of the first one: `explyt_trace_spring_call_chain` follows calls into injected beans, and `explyt_find_spring_bean` explains which bean an injection point resolves to in the first place.

## Telling your agent when to call them

Having the tools connected is not enough: an agent decides whether to call a tool from its description and from your project instructions, and both are read as *lookups*. A category line such as "prefer `explyt_*` for endpoint discovery, bean wiring, entity mapping" is a taxonomy the agent has to map its situation onto, and while it is *writing* a route it does not think of itself as *discovering* one. We watched an agent extend a controller, reason about the composed path and sixteen query parameters by hand, and call `explyt_find_spring_endpoint` only at the very end — where it confirmed everything in one call.

Imperatives bound to a **moment** bind far harder. Paste this into your `CLAUDE.md`, `AGENTS.md`, Cursor rules or the equivalent:

```markdown
## Spring tools (Explyt MCP)

- Before editing a Spring controller, run `explyt_get_spring_http_endpoints` with `controllerFilter=<ControllerName>`
  to see its prefix, sibling routes and parameter conventions.
- After adding or changing a mapping, run `explyt_find_spring_endpoint` on the new path to confirm the composed URL
  and the bound parameters registered as you assumed. Empty `endpoints` means no route answers the URL, even
  without a leading prefix; `nearestByPrefix` then shows the controller it belongs to.
- Given a URL from a bug report, a frontend call or a log line, start with `explyt_find_spring_endpoint` — paste
  the URL as is, scheme, host and query included — then `explyt_trace_spring_call_chain` on the handler for the
  logic behind it. A non-null `assumedPrefix` means a leading context path was guessed and dropped, not declared.
- Before writing a client, a test or a frontend call against an endpoint, run `explyt_get_spring_endpoint_contract`.
- Before writing a query, a migration or a DTO, run `explyt_get_spring_data_entities` with `packageFilter` to
  list the entities, then call it again with `className` and `includeDetails: true` for the one you are
  touching — the listing deliberately carries no columns, and an absent `fields` key does not mean the
  entity has none. Continue a truncated page with `offset` = `nextOffset` and `expectedRevision` = `revision`.
- Before adding a bean, run `explyt_get_project_beans_by_spring_boot_application` for its stereotype to see what
  already exists; take the application class from `explyt_get_spring_boot_applications`.
- Before adding a bean of some type, and after writing a constructor parameter or an injected field, run
  `explyt_find_spring_bean` — by `typeFqn`/`beanName`, or by `filePath`+`line` for that injection point. It reports
  `required` and `hasDefaultValue` separately from the candidates, which is what answers "will this parameter be
  satisfied?". `NONE` means "not in this model", `INDETERMINATE` means "not established" — neither means the
  declaration does not exist.
- When briefing a subagent about Spring code, tell it to prefer the `explyt_*` tools. A brief that says
  "read the files and quote file:line" steers it to grep even when the tools are connected.
```

The last line is the one most often missing. Tool visibility is not only a description problem: an orchestrator that prescribes grep-and-read in a subagent's brief has already decided for it.

If you ask your agent for a one-line note on which tools it used, ask for the symmetric one — *which `explyt_*` tools it called, or why none fit* — so that skipping a tool costs the same as using one.

## Implementation

- [Tool implementation and DTOs](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/SpringMcpProvider.kt)
- [Bean lookup toolset](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/beans/SpringBeanMcpToolset.kt)
- [Toolset registration](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/resources/META-INF/mcp-server-plugin.xml)

## Learn more

- [Explyt Spring: Tools for MCP Server plugin (RU)](https://habr.com/ru/articles/986226/)

See also: [Features](Features) · [Native Context Mode](Native-Context-Mode) · [Explyt AI Actions](Explyt-AI-Actions)
