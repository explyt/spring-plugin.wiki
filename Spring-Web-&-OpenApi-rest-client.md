# Spring Web & OpenAPI REST client

Turn Spring Web–annotated methods into a runnable REST client — generate OpenAPI from your annotations and execute requests through **Swagger UI inside the IDE**. No custom DSL: you reuse Spring Web, OpenAPI, and Swagger UI.

## How it works

1. **Define an HTTP method** with a standard Spring Web annotation (the body can stay empty):
   ```java
   @GetMapping("https://api.openweathermap.org/data/2.5/weather")
   public String getWeather() {
       // Implementation is not important
   }
   ```
2. The plugin **generates an OpenAPI** definition from your annotated methods.
3. Click the **Run** gutter icon (*Explyt: Open in Swagger UI*) next to a request-mapping method — with an absolute URL or with a path of your own controller — or next to a `@Controller`/`@FeignClient` class, to **launch Swagger UI** in the IDE.
4. Fill in parameters, **execute**, inspect responses/headers, and copy the generated cURL.

You can also **edit the generated OpenAPI files** directly, with completion and validation. A custom request handler bypasses CORS in the embedded browser.

> **Requires JCEF.** Swagger UI runs in the IDE's embedded browser (JCEF). In an IDE without the JCEF module, such as Android Studio, the plugin installs and works, but the Swagger UI preview is not available. There the *Explyt: Open in Swagger UI* gutters on Spring, JAX-RS and Retrofit methods and the *Open in UI* gutters on OpenAPI JSON/YAML operations are not shown. **Generate OpenApi Doc** is still available.

## Requests go where the application serves them

The generated OpenAPI describes the paths and servers the running application answers on, not the literal text of the annotations:

- **Property placeholders in mapping paths are resolved.** `@RequestMapping("${shop.receipts-path:/r}")` on a controller is read the way Spring registers it: the value of `shop.receipts-path` from the module's configuration files — an active profile's file over the profile-less one, production resources over test resources — else the default after the colon (`/r`). A placeholder with neither stays as written. The value comes from configuration files, not from a running application, so a profile or an environment variable can still override it at runtime.
- **The servers carry the application's base path.** For a Spring MVC application the offered servers are `http://localhost:<port>` for each configured `server.port` (and `8080`), followed by `server.servlet.context-path` and then `spring.mvc.servlet.path`; for a WebFlux application, by `spring.webflux.base-path`. With `server.servlet.context-path: /shop`, a request to `/api/orders` goes to `http://localhost:8080/shop/api/orders` instead of answering 404. A placeholder in the base path is resolved the same way; a root `/`, a value only an environment variable supplies, and a key of the other web stack are not used as a prefix. A plain `http://localhost:8080` is still listed after these servers.
- **Placeholders in `server.port` are resolved, nested ones included.** `server.port: ${SERVER_PORT:${app.server.port:9317}}` offers `http://localhost:9400` when `app.server.port=9400` is set, else `http://localhost:9317`, as Spring resolves it. A port that stays unresolved or is not a number is left out of the servers instead of producing a broken URL.
- **Mappings declared on an interface are served by the controller.** When a controller implements an interface whose methods carry `@GetMapping` and the rest, the gutter on the controller's override opens Swagger UI and the generated OpenAPI describes it with the interface's class-level prefix, parameter annotations and media types, as Spring registers it. Only `@Controller` and `@FeignClient` classes get these gutters.
- **One mapping per handler method.** Spring registers a single mapping annotation per method — a direct `@RequestMapping`, else the nearest composed mapping annotation, the first in source order on a tie — and reads it with its merged values: an `@AliasFor` default of a composed annotation, a value set at the use site, a second composed level, and before Spring Framework 7 a same-named `path` attribute without `@AliasFor`. The gutter, Swagger UI and the generated OpenAPI use that one mapping, so `@GetMapping("/a") @PostMapping("/b")` on one method describes only `GET /a`, as the running application serves it.
- **No URL for a path that cannot be evaluated.** When a handler declares a path the plugin cannot evaluate — an unresolved constant such as `@GetMapping(Missing.PATH)` or a Kotlin `val` that is not `const` — the Endpoint Actions and Run in Swagger gutters and the generated OpenAPI leave that method out instead of offering the controller's class-level prefix as its URL. A method that declares no path keeps the class-level prefix, as Spring maps it.
- **Optional parameters are not marked required.** A `@RequestParam` or `@RequestHeader` with a `defaultValue` — whatever its `required` attribute says — or one declared `Optional`, `@Nullable`, as a Kotlin nullable type or with a Kotlin default value, is written with `required: false`, next to its `default`. Spring accepts a request without such a value, and a client generated from `required: true` would make the caller send one it does not need.

The same resolved paths are shown in the [Explyt Endpoints](Usage#explyt-endpoints) tool window and by the [MCP tools](MCP-Tools), URL navigation from MockMvc and WebClient calls reaches controllers declared this way, and [test requests](#test-requests-count-as-endpoint-usages) to them count as usages; the same base path is offered by the `.http` URL completion ([Rest Client RFC 7230](Rest-Client-RFC-7230)). Placeholders are resolved in Spring MVC and WebFlux `@RequestMapping` paths and in OpenFeign clients, whose paths Spring resolves too; JAX-RS `@Path` and `@HttpExchange` paths are used as written.

## Functional route prefixes

Functional routes use the same prefix rule in the Kotlin DSL and the Java `RouterFunctions.Builder`. `RequestPredicates.path("/a")`, `path("/a")`, a string receiver, and composed `and` predicates such as `path("/a") and accept(…)` or `accept(…).and(path("/a"))` contribute `/a`; verb predicates such as `GET("/a").nest { … }` and `RequestPredicates.GET("/a")` do too. Path-free conditions — `accept`, `contentType`, `headers`, `method`/`methods`, `all`, `param`/`queryParam`, and Spring 7 `version` — keep the inner route path unchanged.

A verb predicate also restricts the routes nested under it, as Spring dispatches them: under `PUT("/a").nest { … }`, `nest(RequestPredicates.PUT("/a"), …)`, `method(HttpMethod.PUT)` or `methods(PUT, POST)`, an inner route of another verb is never served, so it is neither listed nor marked in the gutter, and nested verb predicates narrow each other. A route that answers any HTTP method — `path("/b", handler)` or `"/b" { handler }` — is listed under such a nest with the nest's verbs instead of `ALL`. A verb argument the IDE cannot resolve, such as `method(someVariable)`, restricts nothing, so the inner routes stay listed.

A variable, helper, `or`, `negate`, or unresolved condition is undecidable: only that nest's routes are hidden, while sibling routes remain visible. A one-argument verb predicate is a condition, not a route, so it is not listed by itself. The Kotlin two-argument `path("/x", handler)` form is listed as a route accepting every HTTP method, because Spring builds it from `RequestPredicates.path("/x")`; enclosing `nest` prefixes apply. So is a route written as a bare path string, `"/x" { handler }`, or on a `String` constant, `ITEMS { handler }`, in `coRouter`, reactive `router` and servlet `router`: one `ALL` row under the prefix of its enclosing `nest`, with an Endpoint Actions gutter on the string or the constant. A string `nest` and a project's own `operator fun String.invoke` are not routes.

A prefix and an inner path join the way Spring joins them: `"/a".nest { GET("b") }` serves `/a/b`, and `"/a/"` with `"/b"` serves `/a/b` rather than `/a//b`. A `nest` whose prefix values and inner paths combine into more than 100 paths is undecidable, so its routes are not listed — in the Kotlin DSL and in the Java builder alike.

A route nested in a Java `RouterFunctions.route()` builder under `path()` or `nest()` shows its composed path in its gutter, as in the Endpoints tool window, and the [MCP call trace](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) reports that path as its `route`. A request predicate passed as an argument of a builder route gets no marker of its own. A route outside the builder chain the `@Bean` factory returns is not composed this way, and a route added through the builder's `route(predicate, handler)` or `add(…)` is not listed yet.

## Actuator endpoints are endpoints too

Spring Boot's built-in Actuator endpoints — `health`, `info`, `metrics`, `loggers`, `env` and the rest — are part of the same endpoint model as your controllers whenever Boot's endpoint auto-configuration is on the classpath, next to the project's own `@Endpoint` classes. A project endpoint that declares a built-in id replaces the built-in one, as it does in Boot. They belong to the application that starts them: built-in endpoints are listed once per module declaring a `@SpringBootApplication` or `@EnableAutoConfiguration` class, under that module's configuration, and an `@Endpoint` declared in a library module is listed by the application that reaches it. An `@RestControllerEndpoint` or `@ControllerEndpoint` lists each `@GetMapping`/`@RequestMapping` method as its own operation with its own verbs. The operations of a project `@EndpointWebExtension` are listed under the endpoint it extends, read as Boot discovers it: through a composed annotation, with an `@AliasFor` value or default taking precedence over the value fixed on the meta-annotation, and from an annotation declared on a superclass of the extension; a same-named attribute without `@AliasFor` counts only up to Spring Framework 6. An extension whose bean condition does not match leaves the endpoint's operations as they are, and one whose condition cannot be decided is applied while the endpoint's bean condition reads undecided, naming the extension. An extension operation with the same verb, path, `produces` and request-body use replaces the endpoint's own, as Boot merges them — a write operation reads a request body when it takes an argument that is not a `@Selector`, so an endpoint write operation taking a body and an extension one taking none stay two operations, which Boot tells apart by the consumed media type — and an extension declared in test sources applies only to an endpoint declared in test sources. An endpoint that declares no operation is not listed, because Boot does not serve it; a `@ServletEndpoint` is listed as one `ALL` row. Each operation is listed under `management.endpoints.web.base-path` (`/actuator` by default) with its `path-mapping`, so `/actuator/health` shows up in the [Explyt Endpoints](Usage#explyt-endpoints) tool window and the [MCP endpoint tools](MCP-Tools-Actuator#actuator-endpoints) find it, also under a declared context path. A `@Selector(match = ALL_REMAINING)` argument becomes a capture-the-rest variable named after it, so the health group path reads `/actuator/health/{*path}` and matches any number of trailing segments, none included; a more specific route still wins over it.

Project `@Endpoint` classes in a dependency module are discovered even when that module’s Actuator dependency is non-exported `implementation` and the application has Actuator only as `runtimeOnly`: the application lists the endpoint once, and `management.endpoint.<id>.access` resolves when the Actuator access API is available.

A MockMvc or WebTestClient URL in a test resolves to an Actuator endpoint like any other: `get("/actuator/health")` navigates to it, under the application's base path too. A test module without an application of its own resolves through the application module it depends on, and endpoints of two different applications at one URL stay ambiguous. A project `@Endpoint` operation has an Endpoint Actions gutter listing the [test requests](#test-requests-count-as-endpoint-usages) to it; "Generate OpenApi Doc" is not offered there.

When an operation declares no media types, the endpoint reports the ones Boot answers with: the Actuator v3 and v2 JSON types and `application/json`, nothing for a `void` operation, and `application/octet-stream` for a `Resource`. A declared `produces` or `producesFrom` wins over these defaults.

Provided the endpoint bean exists, Boot serves an operation only when two independent configuration gates pass:

- **exposure** — `management.endpoints.web.exposure.include` and `exclude`, read the way Boot reads them: an exclusion always wins, an empty `include` means `health` alone, `*` means every endpoint, and `heap-dump` matches `heapdump`;
- **access** — `management.endpoint.<id>.access`, else `management.endpoints.access.default`, else the endpoint's declared default, capped by `management.endpoints.access.max-permitted`; the legacy `enabled` keys are read too. `shutdown` and `heapdump` declare no access, so they answer 404 even when `exposure.include: "*"` exposes them, and under `read-only` access a write or delete operation is not served.

The result is shown, never used to hide anything:

- the tool window lists an operation the configuration does not publish in grey, with the note *not exposed over HTTP*, one without access with *access none*, and one that depends on a value it cannot read, such as an unresolved placeholder, with *exposure unknown* or *access unknown*;
- the MCP tools report the same facts as `exposed` and `access`; these are not proof of bean existence. A project Actuator endpoint whose bean is excluded or undecidable stays listed with `beanCondition` describing that verdict (see [MCP Actuator endpoints](MCP-Tools-Actuator#actuator-endpoints)).

A profile or an environment variable can change exposure and access when the application runs, which is why such an endpoint stays listed.

Boot allows one web extension bean per endpoint. When two or more `@EndpointWebExtension` beans extend the same endpoint, Boot fails at startup with *Found multiple extensions for the endpoint bean* — but only for an endpoint it exposes over HTTP; an unexposed endpoint is never compared, and `management.endpoint.<id>.access=none` or `enabled=false` does not prevent the failure. The **Duplicate Actuator web extension** inspection reports every colliding extension on its extension annotation, naming the others: an error when the endpoint is exposed and at least two extension beans are certain to be registered, a warning when the exposure cannot be decided or fewer than two are certain, and nothing for an unexposed endpoint, without a web application stack, or for an extension class that is not a bean. A bean subclass of an extension bean counts as a second extension.

Only extension beans extend an endpoint, as Boot collects them from bean names: an `@EndpointWebExtension` class outside the component scan or without a stereotype leaves the endpoint's operations as they are in the tool window, the gutters and the MCP tools.

## Generate OpenAPI documentation from endpoints

The **Generate OpenApi Doc** action of the endpoint gutter writes one operation per HTTP method. A route that answers any HTTP method — a bare `@RequestMapping("/x")`, a Kotlin two-argument `path("/x", handler)` or an `@HttpExchange` without a method — is described the way springdoc describes it: as seven operations, `get`, `post`, `put`, `patch`, `delete`, `options` and `head`, without `trace`. The action is offered while one of them is not yet documented for the path, and it adds only the missing ones. A handler that lists several verbs is treated the same way: with `method = {GET, POST}` and only `post` documented, the action is still offered and adds `get`. When a handler of the same module that lists its verbs serves the same path, such as `@GetMapping("/x")` next to `@RequestMapping("/x")`, Spring sends that verb to the listed handler, so its operation belongs to that handler and every operation is written once. The project action **Generate OpenApi Specification** and the Swagger UI opened from the gutter describe such routes the same way.

The action reads and writes both JSON and YAML OpenAPI documents. When the endpoint path already exists, it appends only operations missing from that path and keeps existing operations. Template parameter names do not prevent a match: `/items/{id}` and `/items/{itemId}` are treated as the same path, and the names already used by the specification are preserved. **Generate OpenApi Specification** groups handlers by the path as written, so there `/items/{id}` and `/items/{itemId}` stay two path keys. Flow-style YAML and documents whose `paths` value is not an object are left untouched.

## Kotlin `suspend` handlers

A Kotlin `suspend` function compiles to a method with one more, last parameter — the coroutine continuation — and the return type `Object`. Spring supplies the continuation itself and answers with the type the function declares, and so does the plugin:

- the endpoint gutter's "Generate OpenApi Doc", the "Open in Swagger UI" gutter and the generated OpenAPI describe the response of `suspend fun find(@PathVariable id: Long): ResponseEntity<OrderResponse>` as `OrderResponse`, not as `object`; a `suspend` function returning `Unit` has no response body, like a non-`suspend` one;
- a Kotlin JAX-RS resource finds its request body — the un-annotated parameter — and never takes the continuation for it;
- Retrofit and `@HttpExchange` `suspend` client methods are read the same way.

## `@HttpExchange` clients

An `@HttpExchange` client interface is read the way Spring creates the client. A composed annotation contributes its merged values — an `@AliasFor` default such as a `url` that defaults to `/items`, a value set at the use site, a second composed level, an alias to `accept` — and before Spring Framework 7 also a same-named `url` attribute without `@AliasFor`. A composed `@HttpExchange` on the interface is its class-level prefix, so `@ApiPrefix` with `url = "/prefix"` and a method mapped to `/x` serve `/prefix/x`.

From spring-web 6.1.4, Spring cannot create a client for a method or an interface that carries two `@HttpExchange` annotations differing in any attribute (`url`, `method`, `contentType`, `accept`, `headers`, and `version` on Spring 7): `HttpServiceProxyFactory.createClient` fails with *Multiple @HttpExchange annotations found*. Such a method gets no endpoint row and no gutter, and such an interface lists none of its methods; annotations equal in every attribute count as one. Before 6.1.4 Spring reads one annotation — a direct `@HttpExchange`, otherwise the first one declared — and the plugin lists that one; so it does when the module's Spring version is unknown. An annotation whose values cannot be evaluated keeps the method listed as before.

## Test requests count as endpoint usages

The endpoint gutter's **Navigate To Endpoint Usage** lists the tests that send a request to the endpoint, and the [MCP call trace](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) reports the same requests as `testUrlReferences`. Actuator endpoints count the same way. A route that answers any HTTP method — a bare `@RequestMapping` or a Kotlin two-argument `path("/x", handler)` — counts requests of every verb; a route that lists its verbs counts only requests of those verbs. Only the URL argument of a request call is read — a list of path-like strings handed to a classifier in a test is data, not a request, and is never listed.

| Client | Counts when the URL names | HTTP method read from |
|---|---|---|
| **MockMvc** request builders (`get`, `post`, …, `request`), with a String or `URI` URL | **any host**: MockMvc dispatches inside the JVM to the controller under test, and the host only becomes the request's server name and `Host` header — a multi-tenant or multi-brand test sets it on purpose | the builder method, or its `HttpMethod` argument |
| **WebTestClient** `uri(…)`, with a String, a `URI` or a `UriBuilder` lambda | this machine only | the call it is made on: `get()`, `post()`, `method(HttpMethod.X)` |
| **`java.net.http`** `HttpRequest.newBuilder(URI)` and `HttpRequest.Builder.uri(URI)` | this machine only | the builder chain — `.POST(…)`, `.DELETE()`, … — and GET when the chain is built with `build()` without naming one |
| **`RestClient`** `uri(…)`, with a String, a `URI` or a `UriBuilder` lambda | this machine only | the call it is made on: `get()`, `post()`, `method(HttpMethod.X)` |
| **`RestTemplate`**, **`TestRestTemplate`**, any `RestOperations` | this machine only | the method name — `getForObject`, `postForEntity`, `put`, `delete`, … — or the `HttpMethod` argument of `exchange` and `execute` |

"This machine" is a relative path, or an absolute URL naming `localhost`, `127.0.0.1`, `0.0.0.0` or `[::1]`, with any port — the `http://localhost:$port/…` of a `@SpringBootTest(webEnvironment = RANDOM_PORT)` test. A real client calling another host calls another service, not the project. WebTestClient follows the same rule because whether it is bound to a controller or to a running server is decided where the client is built — usually an injected field — not in the expression that sends the request.

A path under the base path the application declares counts too. The URL may be written as a constant, a Kotlin string template (`"/api/orders/$id"`, `"${base}/orders"`), a Java concatenation (`"/api/orders/" + id`), `URI.create(…)` or `new URI(…)`; every part known only at run time counts as one path segment, so `"/api/orders/$id"` reaches `/api/orders/{orderId}` but not `/api/orders/{orderId}/items`. A URL assembled inside the test's own helper from a parameter — `"http://localhost:$port$path"` — is not found.

A `UriBuilder` lambda — `webTestClient.get().uri { it.path("/api/orders/status").queryParam("id", id).build() }`, or the same `uri(Function<UriBuilder, URI>)` of a `RestClient` — counts too. Its path is composed from the `path`, `pathSegment` and `replacePath` calls on the builder, in order; the query takes no part in dispatching and is ignored, and a lambda that names no path addresses no endpoint.

## Generate OpenAPI doc from Spring Web controllers/methods

https://github.com/user-attachments/assets/ea20293c-a75e-488a-8687-5f04f075456a

## Use OpenAPI & Swagger as a REST client

https://github.com/user-attachments/assets/f2087617-21bc-4f32-834e-9fb7ecf80d54

## Prefer plain request files?

If you'd rather write requests directly, use `.http`/`.rest` files — see [Rest Client RFC 7230](Rest-Client-RFC-7230).

## Learn more

- [HTTP client via annotations and Swagger UI (RU)](https://habr.com/ru/companies/explyt/articles/874236/)

See also: [Code Generations](Code-Generations) · [Features](Features) · [Usage](Usage)
