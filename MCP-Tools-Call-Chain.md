# MCP Tools: Call Chain

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## `explyt_trace_spring_call_chain`

### At a glance

**Map a Controller → Service → Repository call chain before you edit it.**

- **Call it** before changing a service method's signature or threading a new parameter through the layers, and after `explyt_find_spring_endpoint` when a task needs the logic behind a route, not only its handler.
- **Give it** a file path and any line of a method.
- **Get back** every project method the change touches, its Spring layer, the line of each call, and the tests that break when you change it.

```mermaid
flowchart LR
    URLTEST[/"OrderItemsControllerTest.kt:41<br/>GET .../orders/{orderId}/items"/]
    MOCKTEST[/"OrderItemsControllerTest.kt:29<br/>mock of OrderItemsService"/]
    IMPLTEST[/"OrderItemsServiceImplTest.kt:55, 128"/]
    START["OrderItemsController.listOrderItems<br/>CONTROLLER · start node"]
    HELPER["OrderItemsController.pageOf<br/>reachedBy: INTERNAL"]
    SERVICE["OrderItemsServiceImpl.listItems<br/>SERVICE · @Transactional"]
    QUERIES["OrderItemsQueries.fetchItems<br/>REPOSITORY · @Cacheable"]
    SQL["OrderItemsQueries.itemsSql<br/>reachedBy: INTERNAL"]
    DATA(["OrderRepository.findById<br/>EXTERNAL · Spring Data"])
    JDBC(["JdbcTemplate.queryForList<br/>EXTERNAL · library"])
    URLTEST -. testUrlReferences .-> START
    START -->|INTERNAL| HELPER
    START -->|"PROJECT · via OrderItemsService.listItems"| SERVICE
    MOCKTEST -. "testReferences (via)" .-> SERVICE
    IMPLTEST -. testReferences .-> SERVICE
    SERVICE -->|EXTERNAL| DATA
    SERVICE -->|PROJECT| QUERIES
    QUERIES -->|INTERNAL| SQL
    QUERIES -->|EXTERNAL| JDBC
```

Solid arrows are `callsInto` entries labelled with their `kind`; rounded leaves are `EXTERNAL` calls that are listed but not followed; dotted arrows are the tests attached to a node.

### Example

**Task:** add a `currency` parameter to `GET /api/stores/{storeId}/orders/{orderId}/items`. `explyt_find_spring_endpoint` reported the handler at `OrderItemsController.kt:23`.

The code (abridged; the comments name the lines of the full files):

```kotlin
@RestController
@RequestMapping("/api/stores/{storeId}/orders/{orderId}/items")
class OrderItemsController(private val service: OrderItemsService) {
    @GetMapping
    fun listOrderItems(                                       // line 23 — passed as `line`
        @PathVariable storeId: Long,
        @PathVariable orderId: Long,
        @RequestParam(defaultValue = "0") page: Int,
    ): List<OrderItem> {
        val pageIndex = pageOf(page)                           // line 26: INTERNAL call
        return service.listItems(storeId, orderId, pageIndex)  // line 27: PROJECT call through the interface
    }

    private fun pageOf(page: Int): Int = page.coerceAtLeast(0) // line 34
}

interface OrderItemsService { fun listItems(storeId: Long, orderId: Long, page: Int): List<OrderItem> }

@Service @Transactional
class OrderItemsServiceImpl(private val orders: OrderRepository, private val queries: OrderItemsQueries) : OrderItemsService {
    override fun listItems(storeId: Long, orderId: Long, page: Int): List<OrderItem> { // line 18
        orders.findById(orderId).orElseThrow()      // line 21: EXTERNAL, implemented by Spring Data
        return queries.fetchItems(orderId, page)    // line 23: PROJECT
    }
}

@Repository
class OrderItemsQueries(private val jdbc: JdbcTemplate) {
    @Cacheable("orderItems")
    fun fetchItems(orderId: Long, page: Int): List<OrderItem> =                  // line 12
        jdbc.queryForList(itemsSql(page), OrderItem::class.java, orderId)       // lines 14–15: INTERNAL, then EXTERNAL

    private fun itemsSql(page: Int): String = "select ... offset ${page * 50}" // line 20
}
```

The call:

```json
{ "filePath": "src/main/kotlin/com/example/api/OrderItemsController.kt", "line": 23, "depth": 3, "includeTests": true }
```

The answer (abridged):

```json
{
  "status": "OK",
  "chainLimitReached": false,
  "revision": "5e2a90c4d1b7f368",
  "totalCount": 5,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "chain": [
    { "id": 0, "layer": "CONTROLLER", "reachedBy": null,
      "className": "com.example.api.OrderItemsController", "methodName": "listOrderItems",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt", "line": 23,
      "parameters": ["storeId", "orderId", "page"],
      "aop": [],
      "callsInto": [
        { "target": "OrderItemsController.pageOf", "kind": "INTERNAL", "line": 26, "node": 1, "via": null },
        { "target": "OrderItemsServiceImpl.listItems", "kind": "PROJECT", "line": 27, "node": 2,
          "via": "OrderItemsService.listItems" }
      ],
      "testReferences": [],
      "testUrlReferences": [
        { "filePath": "src/test/kotlin/.../OrderItemsControllerTest.kt", "lines": [41],
          "endpointPath": "/api/stores/{storeId}/orders/{orderId}/items" }
      ] },
    { "id": 1, "layer": "CONTROLLER", "reachedBy": "INTERNAL",
      "className": "com.example.api.OrderItemsController", "methodName": "pageOf",
      "filePath": "src/main/kotlin/.../OrderItemsController.kt", "line": 34,
      "parameters": ["page"], "aop": [], "callsInto": [], "testReferences": [] },
    { "id": 2, "layer": "SERVICE", "reachedBy": "PROJECT",
      "className": "com.example.service.OrderItemsServiceImpl", "methodName": "listItems",
      "filePath": "src/main/kotlin/.../OrderItemsServiceImpl.kt", "line": 18,
      "parameters": ["storeId", "orderId", "page"],
      "aop": [
        { "annotation": "org.springframework.transaction.annotation.Transactional", "declaredOn": "CLASS" }
      ],
      "callsInto": [
        { "target": "OrderRepository.findById", "kind": "EXTERNAL", "line": 21, "node": null, "via": null },
        { "target": "OrderItemsQueries.fetchItems", "kind": "PROJECT", "line": 23, "node": 3, "via": null }
      ],
      "testReferences": [
        { "filePath": "src/test/kotlin/.../OrderItemsControllerTest.kt", "lines": [29],
          "via": "OrderItemsService.listItems" },
        { "filePath": "src/test/kotlin/.../OrderItemsServiceImplTest.kt", "lines": [55, 128], "via": null }
      ] },
    { "id": 3, "layer": "REPOSITORY", "reachedBy": "PROJECT",
      "className": "com.example.repo.OrderItemsQueries", "methodName": "fetchItems",
      "filePath": "src/main/kotlin/.../OrderItemsQueries.kt", "line": 12,
      "parameters": ["orderId", "page"],
      "aop": [
        { "annotation": "org.springframework.cache.annotation.Cacheable", "declaredOn": "METHOD" }
      ],
      "callsInto": [
        { "target": "OrderItemsQueries.itemsSql", "kind": "INTERNAL", "line": 14, "node": 4, "via": null },
        { "target": "JdbcTemplate.queryForList", "kind": "EXTERNAL", "line": 15, "node": null, "via": null }
      ],
      "testReferences": [] },
    { "id": 4, "layer": "REPOSITORY", "reachedBy": "INTERNAL",
      "className": "com.example.repo.OrderItemsQueries", "methodName": "itemsSql",
      "filePath": "src/main/kotlin/.../OrderItemsQueries.kt", "line": 20,
      "parameters": ["page"], "aop": [], "callsInto": [], "testReferences": [] }
  ]
}
```

What the agent does next:

- Adds `currency` at every call line the chain names: `OrderItemsController.kt:27`, the interface method `OrderItemsService.listItems` named in `via`, its implementation `OrderItemsServiceImpl.kt:18` and the call `OrderItemsServiceImpl.kt:23`.
- Updates the tests **before** compiling: the mock of the interface in `OrderItemsControllerTest.kt:29` (a `testReferences` entry with `via`) and the direct calls in `OrderItemsServiceImplTest.kt:55` and `:128`.
- Adds the new query parameter to the request in `OrderItemsControllerTest.kt:41` (`testUrlReferences`) when it is required.
- Leaves `OrderRepository.findById` and `JdbcTemplate.queryForList` alone — `EXTERNAL` leaves are not project code — and notes that `fetchItems` is `@Cacheable` (`aop`), so a new argument becomes part of its cache key.

### Reference

#### What is traced

Given a file path and any line of a method — its signature, an annotation on it or a line of its body — the tool follows the method's calls through **project code** and labels each class with its Spring stereotype:

| Annotation on the class | `layer` |
|---|---|
| `@Controller` / `@RestController` | `CONTROLLER` |
| `@Service` | `SERVICE` |
| `@Repository` | `REPOSITORY` |
| `@Configuration` | `CONFIGURATION` |
| `@Component` | `COMPONENT` |
| _(none — not a bean, e.g. a Kotlin `object`)_ | `null` |

**Problem it solves.** Threading a new parameter through a stack means tracing each layer by hand (`find_usages` → `read_file`, repeated ~8 times) — and the change still fails to compile because **test files** that mock/verify those methods were missed and only surface in compiler errors.

Which calls appear, at a glance:

| Call | `kind` | Listed in `callsInto` | Followed |
|---|---|---|---|
| Same class, supertype, enclosing or nested class (e.g. a companion), top-level function of the same file | `INTERNAL` | yes | yes, without spending `depth` |
| A project method of another class; an interface call reaches every implementation, `via` names the interface method | `PROJECT` | yes | yes, one `depth` level |
| A library method on an injected dependency; a framework-implemented method of a project interface (Spring Data) | `EXTERNAL` | yes | no |
| A call on an injected dependency the IDE cannot resolve | `EXTERNAL`, `resolved: false` | yes | no |
| A trivial accessor of a project class | `accessor: true` | yes | no, and not counted against the limit |
| Any other JDK, Kotlin standard library or framework-jar call | — | no | no |

The rules behind the table:

- **Project sources only.** Calls into the JDK, the Kotlin standard library and framework jars name nothing you can change, so they are left out — `Instant.now()`, `trim()` or `buildList { }` never become chain nodes.
- **Except where the request leaves the application.** Such a call is listed with `kind: EXTERNAL` and not followed:
  - a library method called on an injected dependency, or on a local copy of one (see [Service calls](MCP-Tools-Endpoint-Contract#service-calls)), e.g. `JdbcTemplate.queryForList` or `KafkaTemplate.send` — calls on an injected JDK or Kotlin type, such as a `Clock`, stay out;
  - a method the framework implements for a project interface, such as a Spring Data repository method. A query method declared in the repository and one inherited from `CrudRepository` look the same, named after the project repository: `OrderRepository.findById`.
- **A method passed as a callable reference is a call.**
  - `input.use(validator::validate)`, `orders.forEach(orderStore::save)` or `names.map(this::normalize)` is listed in `callsInto` at the reference's line, with the same `kind` a written-out call would have.
  - A reference qualified by a type is followed when it reaches a project method — `lines.map(OrderLine::render)` is a `PROJECT` call — and left out like any library call otherwise, as `String::trim` is.
  - Property references (`OrderLine::label`) and constructor references (`::OrderLine`) are not calls.
- **Interfaces are followed to their implementations.** A call written against an interface or an abstract method is followed to every implementation in the project, and `via` names the method it was written against.
- **`depth` counts calls into other classes** (default 3, at most 10). A call to the same class, a supertype, an enclosing or nested class such as a companion, or a top-level function of the same file is still the same unit of code: it costs nothing, and the method it reaches carries `reachedBy: INTERNAL`.
- **The chain is capped at 50 methods**; `chainLimitReached` is `true` when reachable methods were left out.

#### Starting at a functional route

**A trace can start at a functional route.** Given a line that registers a route of `coRouter`, `router` or `RouterFunctions.route()` in a `@Bean` factory, the trace starts at the referenced handler method, or at the factory with only the route lambda's calls. The starting node carries `route`, such as `"GET /api/orders"`, including readable enclosing Kotlin `nest` prefixes.

| Route | `route` on the start node | `testUrlReferences` |
|---|---|---|
| `GET("/api/orders", orderHandler::list)` | `GET /api/orders` | requests of `GET` |
| Kotlin `path("/x", handler)` outside any verb predicate | `ALL /x` | requests of every HTTP method |
| Any-verb route under `PUT("/a").nest { }` | `PUT /a/b` | requests of `PUT` |
| Any-verb route under a `methods(PUT, POST)` nest | `PUT\|POST /a/b` | requests of `PUT` and `POST` |
| A route Spring never serves, e.g. `POST` under a `PUT` nest | absent | absent |
| Java builder route under `path()` or `nest()` | composed, e.g. `GET /a/x` | requests to that path |
| Route under an unreadable Kotlin prefix | absent | absent |

- A Kotlin two-argument `path("/x", handler)` route reads `"ALL /x"` and lists test requests of every HTTP method in `testUrlReferences`; a method-specific route lists only requests of its own methods.
- Under a verb predicate a route reads the verbs Spring serves for it — `"PUT /a/b"` for a route answering any verb under `PUT("/a").nest { }`, several joined with `|`, such as `"PUT|POST /a/b"` under a `methods(PUT, POST)` nest — and lists only test requests of those verbs; a route Spring never serves, such as a `POST` route under a `PUT` nest, has neither `route` nor `testUrlReferences`.
- A Java builder route nested under `path()` or `nest()` reads its composed route, such as `"GET /a/x"`, and lists the test requests to that path in `testUrlReferences`; a builder route outside the chain the `@Bean` factory returns is not composed this way.
- A route under an unreadable Kotlin prefix has neither `route` nor `testUrlReferences`.

#### Arguments

| Argument | Purpose |
|---|---|
| `filePath` | The project-relative source file of the starting method. |
| `line` | Any line of the starting method. A line that belongs to no method is refused with the nearest method declarations in that file. |
| `depth` | How many calls into other classes to follow — 3 by default; values outside 1–10 are clamped. |
| `includeTests` | Whether to search the tests that depend on each traced method — `true` by default. |
| `offset` / `limit` / `maxChars` / `expectedRevision` | Page through a long chain; see **Budget and paging** below. |

#### Tests that a change breaks

**`includeTests: true`** (the default) is the key option: it tells the agent which tests a change to each traced method breaks, so it updates every `mock { on { … } }` / `verify(repo).…(…)` up front and avoids the "edit → compile → fail → fix → repeat" cycle.

| Field | Where | What it lists |
|---|---|---|
| `testReferences` | every node | test files and lines that refer to the method, or to the interface method it was reached through (`via`) |
| `testUrlReferences` | starting node only | test requests whose URL addresses the endpoint the starting method handles |

- `testReferences`, on **every node**: the test files and lines that refer to the method itself (`via: null`), or to the interface or abstract method a call reached it through (`via` names that method).
  - A test that mocks an interface-typed bean holds the second kind.
  - A line already found directly is not listed again through the interface.
  - The test sources searched are those of the starting method's module and of the modules that depend on it.
- `testUrlReferences`, on the **starting node only**: the test requests whose URL addresses the endpoint the starting method handles — the same requests the endpoint gutter's "Navigate To Endpoint Usage" lists, see [which test requests count](Spring-Web-&-OpenApi-rest-client#test-requests-count-as-endpoint-usages):
  - **MockMvc** requests, to any host: MockMvc dispatches inside the JVM, so a host such as `http://brand-a.example` only becomes the request's server name;
  - **WebTestClient**, `java.net.http`, `RestTemplate`, `TestRestTemplate` and `RestClient` requests to this machine only — a relative path, or an absolute URL naming `localhost`, `127.0.0.1`, `0.0.0.0` or `[::1]` with any port. A request to another host is a call to another service.
  - A path under the base path the application declares counts too, and the URL may be built from a string template, a concatenation or `URI.create(...)`.
  - `endpointPath` is the route as the endpoint declares it, not the literal URL the test sends.
  - It is an empty list when the starting method handles no endpoint.
  - A URL match is weaker evidence than a resolved reference, which is why it has a field of its own.
- **Absent means "not requested", empty means "none found".** With `includeTests: false` both keys are absent from every node; with `includeTests: true` an empty list means that no test was found.

<details>
<summary>Edge cases of test references</summary>

- A URL assembled inside a test's own helper from a parameter is not detected.
- **A request is listed once.** A request listed in `testUrlReferences` is not repeated in that node's `testReferences`, even when a URL reference on it resolves to the handler — the bundled JetBrains Spring MVC plugin of IntelliJ IDEA Ultimate puts one on a MockMvc URL string.
  - A direct call of the handler, such as `controller.create(…)`, stays in `testReferences`, even on the same line as a request.

</details>

#### Budget and paging

**Budget and paging.** The answer is `{ status, chainLimitReached, revision, totalCount, offset, truncated, nextOffset, chain }`.

- A page holds at most `limit` nodes (20 by default, range `1`–`50`) within `maxChars` of compact JSON (8000 by default, range `512`–`16000`), measured on the finished document, so a page can end before `limit` is reached.
- The chain is built once per call, and test references are searched only for the nodes a page attempts to serve.
- When `truncated` is `true`, repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`: the pages together serve every node once, and a `node` id on one page refers to the same chain on another.
- `revision` fingerprints the Spring model, the whole answer and the normalized query — `filePath`, `line`, `depth` and `includeTests`. An edit that changes the chain, such as a call added to a handler body, or another query between pages is answered with `RESULT_CHANGED` instead of a slice of a different chain. Indexing, cache drops and edits outside the Spring model, such as a note in a Markdown file, keep the revision, so paging continues; `limit` and `maxChars` may change freely between pages.
- A negative `offset`, a `limit` or `maxChars` out of range, or an `offset` above 0 without `expectedRevision` is refused as `INVALID_ARGUMENT`.
- A single node too large for the budget is answered with `RESPONSE_TOO_LARGE`, which names the `maxChars` that would fetch it.

<details>
<summary>Shape change from earlier builds</summary>

> **Shape change.** Earlier builds answered `{ chain, truncated, testReferences }`: `truncated` flagged the 50-method cap, and the test references were listed once for the whole chain. The cap is now `chainLimitReached`, `truncated` belongs to the page, and the test references sit on each node.

</details>

#### Node fields

Each `chain` node carries:

| Field | Meaning |
|---|---|
| `id` | its position in the chain |
| `layer` | the stereotype of its class |
| `reachedBy` | `INTERNAL` for a helper of the class that called it, `PROJECT` for a method reached from another class, `null` for the method the trace started from |
| `className`, `methodName`, `filePath`, `line` | where the method is declared, named as in the source |
| `parameters` | as declared |
| `receiver` | on an extension function only, its receiver type |
| `aop` | the annotations Spring applies through a proxy |
| `callsInto` | every call the method makes |
| `testReferences`, `testUrlReferences` | see [Tests that a change breaks](#tests-that-a-change-breaks) |
| `route` | on the starting node of a trace started at a functional route |

Details per field:

- `id` — its position in the chain;
- `layer` — the stereotype of its class;
- `reachedBy` — `INTERNAL` for a helper of the class that called it, `PROJECT` for a method reached from another class, `null` for the method the trace started from;
- `className`, `methodName`, `filePath` and `line` — the method name is the one in the source, so a Kotlin `internal` function appears as `itemsSql`, not as the JVM's `itemsSql$module_name`, `line` is the line of that name, and the class of a Kotlin companion member is its outer class — `com.example.domain.VmId`, not `com.example.domain.VmId.Companion`;
- `parameters` — as declared: no `$this$…` receiver of an extension function, no `$completion` of a `suspend` function;
- `receiver` — on an extension function only, its receiver type as written in the source: `BillingAccount`, `T`, `String?`;
- `aop` — the annotations Spring applies through a proxy: `@Transactional` (Spring's, or `jakarta.transaction`/`javax.transaction`), `@Async`, `@Cacheable`, `@CachePut`, `@CacheEvict`, `@CacheConfig` and `@Caching`, declared on the method (`declaredOn: METHOD`) or on its class (`declaredOn: CLASS`), the method's own first.
  - A project annotation meta-annotated with one of them is reported as the annotation it stands for.
  - An empty list means none is declared.
  - **A self-invocation bypasses the proxy:** when a node is reached through a call of `kind: INTERNAL` — `reachedBy: INTERNAL` — its `aop` annotations do not take effect for that call;
- `callsInto` — every call the method makes, including a method passed as a callable reference:
  - `target` — the class and method it reaches, a companion-object member named after its outer class (`VmId.parse`);
  - `kind` — `INTERNAL`, `PROJECT` or `EXTERNAL`;
  - `line` — the line of the **call itself**, where a new argument is threaded through;
  - `node` — the `id` of the chain node it reaches, `null` for an `EXTERNAL` call or a method the trace did not expand;
  - `via` — the interface method it was written against;
- `testReferences` and `testUrlReferences` — see `includeTests` above;
- `route` — on the starting node of a trace started at a functional route, its verb and path; `ALL /x` for a Kotlin two-argument `path("/x", handler)` route that no verb predicate encloses; the verbs Spring serves joined with `|`, such as `PUT|POST /a/b`, for a route served for several methods; absent otherwise, and for a route Spring never serves.
  - `testUrlReferences` is absent on a trace started at a route only when the route's path or methods cannot be read, or when Spring never serves the route.

Methods are listed in the order they were expanded, nearest first, so a helper appears right after its caller.

#### Depth, accessors and unresolved calls

**Depth, accessors and unresolved calls.** `depth` counts calls into other classes from the starting method: `depth: 1` reaches the methods its calls into other classes land in and stops there.

- A call to a trivial accessor of a project class — a getter or setter that only reads or writes a field, a Kotlin default accessor, or an ordinary Lombok-generated getter or setter — carries `accessor: true`: it is listed, not followed, and not counted against the 50-method limit.
- A generated member with no source range is reported on the line of the field it was generated from, rather than line 1.
- A getter generated with `@Getter(lazy = true)` and a method generated for a `@lombok.experimental.Delegate` field are traced like any other project method, not marked `accessor`.
- A call on an injected dependency the IDE cannot resolve (its jar is not downloaded, or the method does not exist) is listed as an `EXTERNAL` leaf named after the declared type with `resolved: false`; the key is absent on resolved calls.

#### More examples

<details>
<summary>Example output for a trace started at a functional route (<code>GET("/api/orders", orderHandler::list)</code>, abridged)</summary>

```json
{
  "status": "OK",
  "chainLimitReached": false,
  "revision": "81d4c2a06e9f3b57",
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "chain": [
    { "id": 0, "layer": "COMPONENT", "reachedBy": null,
      "className": "com.example.api.OrderHandler", "methodName": "list",
      "filePath": "src/main/kotlin/.../OrderHandler.kt", "line": 21,
      "parameters": ["request"], "aop": [],
      "callsInto": [
        { "target": "OrderService.list", "kind": "PROJECT", "line": 22, "node": 1, "via": null }
      ],
      "testReferences": [],
      "testUrlReferences": [
        { "filePath": "src/test/kotlin/.../OrderRoutesTest.kt", "lines": [30], "endpointPath": "/api/orders" }
      ],
      "route": "GET /api/orders" },
    { "id": 1, "layer": "SERVICE", "reachedBy": "PROJECT",
      "className": "com.example.service.OrderService", "methodName": "list",
      "filePath": "src/main/kotlin/.../OrderService.kt", "line": 14,
      "parameters": [], "aop": [], "callsInto": [], "testReferences": [] }
  ]
}
```
</details>

<details>
<summary>Example output for a continuation after the code changed</summary>

```json
{
  "status": "ERROR",
  "error": {
    "code": "RESULT_CHANGED",
    "message": "The model or the query changed since the previous page; start again at offset 0.",
    "choices": [],
    "truncated": false
  }
}
```
</details>
