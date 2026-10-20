# MCP Tools: Endpoint Contract

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## `explyt_get_spring_endpoint_contract`

### At a glance

**Read the full request/response contract of one endpoint before you call it or change it.**

- **Call it** before writing a client, a test, a frontend call or an OpenAPI description against one endpoint, and before changing its request or response shape, to see what callers currently depend on.
- **Give it** a `urlPattern` — a URL, a path or a pattern taken from [`explyt_find_spring_endpoint`](MCP-Tools-Endpoints#explyt_find_spring_endpoint) or [`explyt_get_spring_http_endpoints`](MCP-Tools-Endpoints#explyt_get_spring_http_endpoints) — and optionally an `httpMethod`.
- **Get back** every declared handler parameter with the `source` that binds it, the return type and its `responseSchema` as Jackson writes it, `produces`/`consumes`, and the calls the handler makes on injected project beans in `serviceCalls`.

```mermaid
flowchart LR
    Q["urlPattern + httpMethod"] --> H["handler method<br/>OrderController.create"]
    H --> P["parameters<br/>source: PATH · QUERY · BODY · MODEL<br/>FRAMEWORK · UNKNOWN …"]
    H --> MT["produces / consumes"]
    H --> R["returnType"]
    R --> S["responseSchema<br/>as Jackson writes it"]
    S --> N["wire names<br/>@JsonProperty, naming strategy"]
    S --> E["enums<br/>enumValues or jsonValue"]
    S --> V["polymorphic variants"]
    S --> PG["Page / Slice<br/>wireShape"]
    S --> HL["HATEOAS models<br/>HAL: _links · _embedded · page"]
    S --> O["library types<br/>schemaOmitted"]
    H --> SC["serviceCalls<br/>calls on injected beans"]
    SC -.->|"follow the layers"| T["explyt_trace_spring_call_chain"]
```

Solid arrows are what the contract reads from the handler's declaration; the dotted arrow is the tool to call next when the logic behind the handler matters.

### Example

**Task:** write an integration test for `POST /api/stores/{storeId}/orders`.

The handler and its response class (abridged; the comments name the lines of the full files):

```java
@RestController
@RequestMapping("/api/stores/{storeId}/orders")
class OrderController {
    private final StoreResolver storeResolver;
    private final OrderService orderService;

    OrderController(StoreResolver storeResolver, OrderService orderService) {
        this.storeResolver = storeResolver;
        this.orderService = orderService;
    }

    @PostMapping(consumes = "application/json", produces = "application/json")
    OrderResponse create(@PathVariable String storeId,                          // line 41
                         @RequestParam(defaultValue = "web") String channel,
                         @RequestBody CreateOrderRequest body,
                         @AuthenticationPrincipal CurrentUser currentUser,
                         boolean dryRun, Locale locale) {
        Store store = storeResolver.resolve(storeId);                            // line 44
        return orderService.createOrder(store, body, channel, dryRun, locale);   // line 45
    }
}

public class OrderResponse {                 // no nullness annotations
    private Long id;
    private List<OrderItemResponse> items;

    public Long getId() { return id; }
    public List<OrderItemResponse> getItems() { return items; }
}
```

The call:

```json
{ "urlPattern": "/api/stores/{storeId}/orders", "httpMethod": "POST" }
```

The answer (abridged):

```json
{
  "status": "OK",
  "revision": "4fa07c2d81e6b593",
  "totalCount": 1,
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
        { "name": "channel", "source": "QUERY", "type": "java.lang.String", "required": false, "defaultValue": "web" },
        { "name": "body", "source": "BODY", "type": "com.example.api.dto.CreateOrderRequest", "required": true, "defaultValue": null },
        { "name": "currentUser", "source": "UNKNOWN", "type": "com.example.api.CurrentUser", "required": null, "defaultValue": null },
        { "name": "dryRun", "source": "QUERY", "type": "boolean", "required": null, "defaultValue": null },
        { "name": "locale", "source": "FRAMEWORK", "type": "java.util.Locale", "required": null, "defaultValue": null }
      ],
      "returnType": "com.example.api.dto.OrderResponse",
      "responseSchema": {
        "className": "com.example.api.dto.OrderResponse",
        "fields": [
          { "name": "id", "type": "java.lang.Long", "nullable": null, "nested": null },
          { "name": "items", "type": "java.util.List<com.example.api.dto.OrderItemResponse>", "nullable": null,
            "nested": { "className": "com.example.api.dto.OrderItemResponse",
              "fields": [ { "name": "sku", "type": "java.lang.String", "nullable": null, "nested": null } ] } }
        ]
      },
      "produces": ["application/json"],
      "consumes": ["application/json"],
      "serviceCall": { "target": "com.example.service.StoreResolver.resolve", "filePath": "src/main/kotlin/.../StoreResolver.kt", "line": 17, "callLine": 44 },
      "serviceCalls": [
        { "target": "com.example.service.StoreResolver.resolve", "filePath": "src/main/kotlin/.../StoreResolver.kt", "line": 17, "callLine": 44 },
        { "target": "com.example.service.OrderService.createOrder", "filePath": "src/main/kotlin/.../OrderService.kt", "line": 88, "callLine": 45 }
      ],
      "endpointType": "Spring MVC",
      "contractStatus": "COMPLETE",
      "contractUnavailableReason": null
    }
  ],
  "basePath": null,
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```

`dryRun` is an unannotated `boolean`, so Spring binds it as the query parameter `?dryRun=`; `currentUser` carries `@AuthenticationPrincipal`, which a resolver claims, so its wire format has to be read from the source. `OrderResponse` is a Java class with no nullness annotations, so its `nullable` is unknown.

What the agent does next:

- Builds the request from `parameters`: the `storeId` path variable, a JSON `CreateOrderRequest` body, and the optional query parameters `channel` (Spring fills in `web`) and `dryRun`; `locale` is supplied by the container and needs nothing.
- Reads `CurrentUser` in the source, because its `source` is `UNKNOWN`: `@AuthenticationPrincipal` makes it the authenticated principal, so the test has to authenticate the request.
- Asserts on the wire names in `responseSchema` — `id` and `items[].sku` — without asserting that they are non-null, since `nullable: null` means unknown.
- Sees in `serviceCalls` that `StoreResolver.resolve` runs before `OrderService.createOrder`, so a test that mocks the service still needs a store the resolver accepts; [`explyt_trace_spring_call_chain`](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) on line 41 shows what the service calls in turn.

### Reference

#### What the contract holds

Returns the **full API contract** for one endpoint — ideal for backend/frontend integration work.

- Includes:
  - **every declared handler parameter** with its type;
  - the **response schema as Jackson writes it, recursively expanded up to 3 levels** (see [Response schema](#response-schema));
  - the `produces`/`consumes` media types — always present here, empty when the mapping declares none, and read from a composed mapping annotation the way Spring merges it, `@AliasFor` defaults included —
  - and the calls the handler makes on injected project beans (see [Service calls](#service-calls)).
- An [Actuator](MCP-Tools-Actuator#actuator-endpoints) contract also carries `producesSource`, `exposed` and `access`, plus `beanCondition` when its bean is inactive or undecidable.

#### Parameters

Each parameter carries a `source` saying what binds it:

| `source` | Bound by | `name` and `required` |
|---|---|---|
| `PATH`, `QUERY`, `PART`, `BODY`, `HEADER`, `COOKIE`, `MODEL` | The matching Spring annotation. `PART` is a multipart part: a `@RequestPart`, or a `@RequestParam` of a `MultipartFile` or `Part` type in a servlet application. | `name` is the **wire** name, not the Java one — `@CookieValue("sid") String sessionId` is reported as `sid`. `required` is what the annotation declares, except for a `@RequestParam` (`QUERY`, or `PART` for a multipart value) and a `@RequestHeader` (`HEADER`): there it is `false` whenever Spring accepts a request without the value — a `defaultValue` (whatever `required` says), an `Optional`, a `@Nullable` parameter, a Kotlin nullable type or a Kotlin default value. `defaultValue` carries the declared default, `null` when there is none. |
| `QUERY`, `MODEL` without an annotation | Spring's own default for a parameter no annotation claims: `QUERY`, named after the parameter, when its type is simple, and `MODEL` — a form or query object bound field by field — for any other type, a `List` included. | `required` is `null`. |
| `FRAMEWORK` | The container, according to the servlet MVC or WebFlux resolver table below — not every framework type on the classpath. | `required` is `null`. |
| `UNKNOWN` | A parameter whose binding cannot be told: its type does not resolve, it carries an annotation a project-local `HandlerMethodArgumentResolver` may claim, or it is `HttpEntity`, `Pageable` or `Sort`. | `required` is `null`. |

> **`UNKNOWN` does not mean "ignore this".** It means the parameter exists and its wire format has to be read from the source.
>
> - This matters for auditing: a parameter that is simply *missing* from a contract is indistinguishable from one that was never declared, and those have opposite meanings when the parameter is the one carrying authorization.
> - Every declared parameter is now listed, so absence is real absence.
>
> `Pageable`, `Sort` and `HttpEntity` are reported as `UNKNOWN` rather than `FRAMEWORK` on purpose: Spring resolves them, but they carry a client-visible wire format (`?page=&size=&sort=`, the request body), and calling them framework-supplied would suggest there is nothing to send.

`required` is `null` wherever nothing declares it, rather than defaulting to a plausible-looking `true` or `false`.

> **Why `required` follows Spring rather than the attribute.** `@RequestParam(required = true, defaultValue = "7d")` reads as mandatory, but Spring fills in `7d` and never rejects the request. A client or an OpenAPI description generated from `required: true` would make a caller send a value the endpoint does not need.

**`type` is the declared type.** A primitive parameter is reported as `int`, not `java.lang.Integer`: only the wrapper may be absent from a request.

#### Unannotated and framework-supplied parameters

**An unannotated parameter not claimed by the type-based rules below follows Spring’s default binding** — the tail of the resolver chain is the same on servlet MVC and WebFlux.

- A type is simple as Spring's `BeanUtils.isSimpleProperty` defines it: a primitive or its wrapper; `Enum`, `CharSequence`, `Number`, `Date`, `Temporal`, `ZoneId`, `TimeZone`, `File`, `Path`, `Charset`, `Currency` or `InetAddress` and their subtypes; exactly `URI`, `URL`, `UUID`, `Locale`, `Pattern` or `Class`; or an array of any of these.
- `Optional<T>` is read as `T`.
- So `int page` and `String[] tags` are `QUERY`, while `OrderFilter filter` and `List<String> tags` are `MODEL`.
- Validation, formatting and nullability annotations (`@Valid`, `@DateTimeFormat`, `@Nullable`, …) leave the default in place; any other annotation makes the parameter `UNKNOWN`, since a custom resolver may claim it.
- A project `HandlerMethodArgumentResolver` registered for a type can still claim a `QUERY` or `MODEL` parameter.

**Framework-supplied means a resolver accepts this type on this stack.** Subtypes are accepted only where Spring accepts them; exact-type rules do not automatically include subclasses.

| Stack | Resolver classification |
|---|---|
| Servlet MVC | `WebRequest`, `ServletRequest`/`ServletResponse`, `MultipartRequest`, `HttpSession`, `PushBuilder`, `Principal`, streams/readers/writers, `Model`, `RedirectAttributes` and `Errors` accept subtypes as `FRAMEWORK`. `HttpMethod`, `Locale`, `TimeZone`, `ZoneId` and `ServletUriComponentsBuilder` require an exact type. |
| WebFlux | `ServerWebExchange`, reactive `ServerHttpRequest`/`ServerHttpResponse`, `WebSession`, `Principal`, `Errors` and `Model` accept subtypes as `FRAMEWORK`. `HttpMethod`, `Locale`, `TimeZone`, `ZoneId` and `UriBuilder` require an exact type. Servlet request/session/response types are not framework-supplied on this stack: a resolved, otherwise unclaimed complex type falls to `MODEL`. `ModelMap` and its subtypes are `UNKNOWN`. |
| Both | Exact `SessionStatus` and `UriComponentsBuilder` are `FRAMEWORK`; Spring 7’s exact `SemanticApiVersionParser.Version` is too, including `Optional<Version>`. WebFlux also accepts a reactive adapter wrapper around `WebSession`, `Principal` or `Errors`, such as `Mono<WebSession>`. |

An unannotated servlet multipart `Part` is `PART`, not `FRAMEWORK`; outside a known servlet stack it is `UNKNOWN`. Exact-type rules matter: `SimpleTimeZone` and `ZoneOffset` fall through to simple-value `QUERY`, not `FRAMEWORK`.

**Map arguments require no runtime-visible parameter annotation.** On servlet MVC, exact `Map` and `ModelMap` subtypes are `FRAMEWORK`, but a plain `HashMap` falls to `MODEL`.

- On WebFlux, `Map` subtypes other than `ModelMap` are `FRAMEWORK`, including `HashMap`.
- A runtime-retained annotation applicable to a parameter prevents this Map rule: `@Valid Map` falls to `MODEL`, and `@MatrixVariable Map` is `UNKNOWN`.
- JSpecify type-use nullness and Lombok class-retained nullness do not count as runtime parameter annotations; Kotlin’s synthetic nullness does not disqualify a plain Map either.

#### Where the signature is read

**A mapping declared on an implemented interface** is served by the controller method that overrides it, so the contract points at that override.

- Its bindings are read the way Spring's `AnnotatedMethod` reads them: a parameter annotation declared on the interface method — `@RequestPart`, `@CookieValue("sid")` under its wire name, or an annotation a custom resolver may claim, which makes the parameter `UNKNOWN` — counts as if written on the override, and `consumes`/`produces` come from the interface's mapping.

**Servlet or reactive is decided the way Spring Boot decides it.** A `@RequestParam MultipartFile file` binds a multipart part only in a servlet application, so `PART` depends on the web stack.

- A module is a servlet application whenever `DispatcherServlet` is on its classpath — also when WebFlux is there too, as it often is only for `WebClient` — which is the order of Boot's `WebApplicationType.deduce()`.
- Only `DispatcherHandler` without `DispatcherServlet` makes it reactive, and there the same parameter is `QUERY`.
- The `spring.main.web-application-type` property is not read.

A **Kotlin `suspend` handler** is read through its declaration: the coroutine continuation `$completion`, which the compiled method takes as one more parameter and which Spring supplies itself, is not listed, and `returnType` and `responseSchema` describe the type the function declares instead of `Object` — `void` for `Unit`.

An OpenFeign client method whose `@RequestMapping` names no `method` is listed with `httpMethods: ["GET"]`, the verb Feign sends for it.

A Kotlin two-argument `path("/x", handler)` route is listed with `httpMethods: ["ALL"]`, and its contract includes the handler as a `serviceCalls` entry.

- A call-chain trace started at that route reports `ALL /x`, and its `testUrlReferences` list the test requests to `/x` of every HTTP method.
- A Kotlin router DSL route written as a bare path string, `"/x" { handler }`, or on a `String` constant, `ITEMS { handler }`, is listed with `httpMethods: ["ALL"]` too.
- A functional route nested under a verb predicate — `PUT("/a").nest { }`, `nest(RequestPredicates.PUT("/a"), …)`, a `method(PUT)` or `methods(PUT, POST)` nest — is listed only with the verbs Spring serves for it: a route answering any verb takes the nest's verbs instead of `ALL`, a route of another verb is not listed at all, and nested verb predicates narrow each other.
- A verb argument the IDE cannot read restricts nothing.

#### Envelope, paging and `contractStatus`

**Returns** the same `{ status, basePath, assumedPrefix, sharedPrefix, nearestByPrefix, revision, totalCount, offset, truncated, nextOffset, endpoints }` object as `explyt_find_spring_endpoint`, with a contract in place of each endpoint, paged the same way; a contract is large, so `maxChars` defaults to 16000 here.

- A deployed URL is read the same three ways, so the URL of a failing request can be inspected as it was sent: `basePath` names a context path the configuration declares, `assumedPrefix` a guessed one.
- `fullPath` and `pathTemplate` follow the same rules too.
- If several routes match, the most specific path comes first; handlers that share a path and differ only in `consumes`/`produces` are told apart by the `consumes` and `produces` of each record, and the request's `Content-Type` and `Accept` decide between them.
- If none match, `nearestByPrefix` names the routes around the pattern.

| `contractStatus` | Declared by | `parameters` |
|---|---|---|
| `COMPLETE` | a handler method | every declared parameter |
| `PARTIAL` | a functional route (`coRouter`, `router`, `RouterFunctions.route`) or an OpenAPI document | only the path variables its URL template names — empty means "not declared here" |

`contractStatus` is `COMPLETE` when a handler method declares the endpoint, and `PARTIAL` for a functional route (`coRouter`, `router`, `RouterFunctions.route`) or an endpoint declared in an OpenAPI document, which have no handler signature.

- A `PARTIAL` contract reports what the declaration states — the path, the verb, the declaring element, the handler function it delegates to (as the one entry of `serviceCalls`) and the path variables its URL template names — and `contractUnavailableReason` says where the rest has to be read.
- Its empty `parameters` mean "not declared here", never "the endpoint takes nothing".

### Response schema

`responseSchema` describes the value **as Jackson writes it to the wire**, not as the class stores it. A client generated from the stored fields would expect the wrong shape.

#### Objects and wire names

- A DTO is `{ className, fields }`, and each field is `{ name, type, nullable, nested }`, with `nested` the field's own schema up to three levels (each field uses one level; a container keeps the current level).
- **A Java bean is described by what Jackson writes:** its public getters — `getX`, or `isX` returning `boolean` — under Jackson's default property naming, which lower-cases the whole leading run of capitals (`getVetList` → `vetList`, `getURL` → `url`), plus its public fields.
  - In bean-property reading, a private field without a getter is not listed, and a field named differently from its getter is listed under the getter's name.
  - An annotation on the getter or on a same-name eligible field applies to the property.
  - A project Java class with no visible bean properties falls back to field reading, for example for accessors generated by an annotation processor the IDE does not model.
  - A library Java bean never falls back to private fields; records, Kotlin classes and project interfaces keep their own readers.
- `transient` fields, enabled `@JsonIgnore` members and fields declared by a `java.*` class are left out of the schema; public bean getters are read separately.
- A member renamed with `@JsonProperty("order_id")` is listed under that wire name, and `declaredName` carries the name it is declared with. The key is present only when the two differ. The annotation is read from the Java field or getter, a Kotlin `@get:` getter, or the constructor parameter that declares a Kotlin property.
- **The naming strategy a project declares renames the rest.** A field without `@JsonProperty` takes the name Jackson's strategy gives it, translated the way Jackson translates it — in snake case `orderId` is `order_id` and `URLValue` is `urlvalue`.
  - The strategy comes from `@JsonNaming` on the class or a superclass, else from `spring.jackson.property-naming-strategy` in the module's configuration, which also applies to nested classes that declare no `@JsonNaming` of their own; `@JsonProperty` always wins.
  - The schema of a renamed class reports `namingStrategy` — a `PropertyNamingStrategies` constant such as `SNAKE_CASE` — and `namingStrategySource` — `@JsonNaming` or `spring.jackson.property-naming-strategy`.
  - A strategy class the tool cannot translate, such as a project's own, is reported as `UNKNOWN` and leaves the names as declared.
  - **A strategy set in code is not read yet.** A mapper, mapper-builder or builder-customizer bean declared in the project's production sources makes the configured strategy `UNKNOWN`, with `namingStrategySource` naming that declaration (and the property it may override); names stay as declared unless `@JsonProperty` or a class-level `@JsonNaming` supplies them.
- **`nullable`** is `false` for a primitive, a Kotlin non-null type or a `@NotNull`-family annotation; `true` for a Kotlin `T?` or a `@Nullable`-family annotation; and `null` — unknown — for an unannotated Java reference, which a client must not read as a guarantee either way.

**An application-configured mapper makes the naming unknown.** When the application's production sources declare an `ObjectMapper`, a mapper builder or a builder customizer bean, Boot yields to it and what it sets is not read: `namingStrategy` is `UNKNOWN` and `namingStrategySource` names that declaration.

<details>
<summary>Example <code>responseSchema</code> with a naming strategy, a renamed field and two enums</summary>

```kotlin
enum class OrderStatus { PAID, SHIPPED, @JsonProperty("on_hold") ON_HOLD }

enum class Channel(@get:JsonValue val wireName: String) { WEB("web"), STORE("in-store") }

@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy::class)
data class OrderSummary(
    @JsonProperty("id") val orderId: Long,
    val placedAt: Instant?,
    val status: OrderStatus,
    val channel: Channel,
)
```

```json
{
  "className": "com.example.api.dto.OrderSummary",
  "fields": [
    { "name": "id", "declaredName": "orderId", "type": "long", "nullable": false, "nested": null },
    { "name": "placed_at", "declaredName": "placedAt", "type": "java.time.Instant?", "nullable": true, "nested": null },
    { "name": "status", "type": "com.example.api.dto.OrderStatus", "nullable": false,
      "nested": { "className": "com.example.api.dto.OrderStatus", "enumValues": ["PAID", "SHIPPED", "on_hold"] } },
    { "name": "channel", "type": "com.example.api.dto.Channel", "nullable": false,
      "nested": { "className": "com.example.api.dto.Channel", "jsonValue": "wireName", "valueType": "java.lang.String", "enumConstants": ["WEB", "STORE"] } }
  ],
  "namingStrategy": "SNAKE_CASE",
  "namingStrategySource": "@JsonNaming"
}
```

`@JsonNaming` turns `placedAt` into `placed_at`; `@JsonProperty("id")` wins over it for `orderId`, and the single-word `status` and `channel` read the same in snake case.

- On the wire, `status` is `"PAID"`, `"SHIPPED"` or `"on_hold"` — the strategy does not rename enum values — and `channel` is `"web"` or `"in-store"`.
- Those last two values are computed by `wireName`, so the schema names the member instead of listing them, and `enumConstants` names the two constants behind them.
</details>

#### Enums

- **An enum has no `fields`**, because Jackson writes it as a value, not as an object:
  - without annotations, `enumValues` lists what is written for each constant — its name, or the value of a `@JsonProperty` on that constant;
  - with a `@JsonValue` method, field or Kotlin property, `jsonValue` names that member and `valueType` its type.
    - The values are computed in code, so `enumValues` is deliberately absent rather than guessed.
    - `enumConstants` lists the Java constant names, so a client knows how many variants there are — they are **not** the wire values.
    - A plain enum has no `enumConstants`: its `enumValues` already are the wire values.
  - a naming strategy does not rename enum values: Jackson writes the constant, not a property.

#### Library types and containers

- **A non-generic library class is described like a project DTO**, for example Actuator `LoggersEndpoint.LoggersDescriptor` or Spring `ProblemDetail`, subject to the omissions below. A library Java bean exposes only public getters and public fields, not a fallback through private fields.
- **A container is described by its payload, its first type argument:** library `java.`/`kotlin.` types, generic `org.springframework.` types such as `ResponseEntity<T>`, and Reactor `Mono`/`Flux` and Kotlin `Flow`.
  - Spring Data `Page`/`Slice` and Spring HATEOAS `EntityModel`/`CollectionModel`/`PagedModel` are exceptions described by their wire envelopes below.
  - Types such as `String` or `Instant` without a type argument have no schema of their own.
  - A class declared in the project is never a container, even under `org.springframework.`.
- **`ProblemDetail` has the five RFC 9457 members** — `type`, `title`, `status`, `detail` and `instance` — plus `additionalProperties: true`. Spring's Jackson mixin writes its extension-map entries alongside those members: there is **no `properties` field** in the schema. This flag is currently modeled for `ProblemDetail`, not arbitrary `@JsonAnyGetter` declarations.

**An omitted library object schema keeps `className` and reports `schemaOmitted`, with no `fields`.** After container unwrapping and enum handling, the first applicable reason wins in this evaluation order:

| Order | `schemaOmitted` | Applies to |
|---|---|---|
| 1 | `LIBRARY_INFRASTRUCTURE` | a rendered, streamed or bound Spring type: `ModelAndView`, `View`, `Rendering`, `Resource`, `StreamingResponseBody`, `ResponseBodyEmitter` (including `SseEmitter`), `Model` or `ModelMap`. |
| 2 | `JSON_TREE` | a Jackson 2 or Jackson 3 `JsonNode` tree rather than a bean. |
| 3 | `CUSTOM_SERIALIZATION` | a Jackson self-serializing type, a class with `@JsonSerialize` or `@JsonFormat`, or a type with an enabled `@JsonValue` method. |
| 4 | `MAP_TYPE` | a `Map` or `MultiValueMap` subtype, whose entries are not bean properties. |
| 5 | `COLLECTION_TYPE` | an `Iterable` subtype, whose elements are not bean properties. |
| 6 | `ABSTRACT_TYPE` | an interface or abstract library class whose concrete wire shape is unknown. |
| 7 | `NO_VISIBLE_PROPERTIES` | none of the above applies, but reading its visible properties produces no fields. |

#### Spring Data pages and slices

**Spring Data `Page` and `Slice` describe the wire envelope**, with `content` carrying the element schema, rather than reducing the response to its element type:

| `wireShape` | What is written |
|---|---|
| `PAGE_DIRECT` | has the 11 `PageImpl` keys: `content`, `pageable`, `totalPages`, `totalElements`, `last`, `size`, `number`, `sort`, `numberOfElements`, `first`, `empty`. Nested `pageable` describes `pageNumber`, `pageSize`, `sort`, `offset`, `paged`, `unpaged`; nested `sort` describes `empty`, `sorted`, `unsorted`, within the schema depth limit. |
| `PAGED_MODEL` | describes `{content, page: {size, number, totalElements, totalPages}}` under `VIA_DTO`, and for a handler that declares Spring Data's `PagedModel<T>` (`org.springframework.data.web.PagedModel`) as its response in any mode, with `wireShapeSource: DECLARED_TYPE`. Spring HATEOAS `PagedModel` is a HAL document instead, see [HATEOAS models](#hateoas-models). |
| `SLICE_DIRECT` | describes the direct slice envelope: the same keys as `PAGE_DIRECT` without `totalElements` and `totalPages`. |

`wireShapeSource` names where the page mode was read: `DECLARED_TYPE` for a declared `PagedModel<T>`, `@EnableSpringDataWebSupport on <class>`, `spring.data.web.pageable.serialization-mode`, `DEFAULT`, or `UNKNOWN`.

- On a servlet application, a production `@EnableSpringDataWebSupport` overrides the property.
- Declarations are read from every application serving the handler: the handler's module and each module that depends on it and declares a Spring Boot application.
- A declaration in a library jar counts only when that application reaches it: a production configuration the application itself registers `@Import`s it, or the application's component scan covers its package. An auto-configuration is never reached through a scan; a library jar the application does not reach is ignored.
- Several declarations: `DIRECT` registers nothing, so one `VIA_DTO` decides. A `VIA_DTO` declaration that meets another `VIA_DTO` or an unreadable one makes the source `UNKNOWN`, because two `VIA_DTO` declarations fail startup with `BeanDefinitionOverrideException`; with `spring.main.allow-bean-definition-overriding=true` the `VIA_DTO` declaration decides.
- A library auto-configuration the application does not reach makes the source `UNKNOWN` when its mode would change the answer: whether Boot applies it depends on its conditions.
- A class carrying a composed annotation meta-annotated with `@EnableSpringDataWebSupport` counts as declaring it, and the mode is read from the attributes set where the composed annotation is used.
- The source is `UNKNOWN` when a composed annotation on the way declares its own `pageSerializationMode` without `@AliasFor`, or declares an alias of the mode that neither its use site nor any annotation above it sets: Spring Data versions read such defaults differently.
- Otherwise the property is read with the same profile and placeholder rules as `@ConditionalOnProperty`; parsing ignores case and non-alphanumeric separators, and a blank value is Boot's `DIRECT` default with source `DEFAULT`.
- On WebFlux the property is ignored, and the annotation makes the mode `UNKNOWN`.
- An unreadable mode reports `UNKNOWN` with the `PAGE_DIRECT` shape, not a guarantee of the runtime shape.
- Slices have no page-mode source.

| `wireShapeSource` | The page mode was read from |
|---|---|
| `DECLARED_TYPE` | a handler that declares Spring Data's `PagedModel<T>` |
| `@EnableSpringDataWebSupport on <class>` | the annotation, or a composed annotation carrying it, on that production class or on a library class the application reaches |
| `spring.data.web.pageable.serialization-mode` | the property in the module's configuration |
| `DEFAULT` | nothing declares a mode: Boot's `DIRECT` |
| `UNKNOWN` | a mode that cannot be read, competing `VIA_DTO` declarations without bean overriding, or an unreached library auto-configuration that would change the mode; the `PAGE_DIRECT` shape is shown |

- `wireShapeAssumed: true` marks a declared `Page` or `Slice` taken for `PageImpl` or `SliceImpl`, and the nested `pageable` schema, since `Pageable.unpaged()` writes the string `INSTANCE` instead. The flag is absent when that assumption is not made.
- `VIA_DTO` also wraps `PageImpl` subclasses, removing their extra getters from the response; otherwise they keep `PAGE_DIRECT` under their own class name, with their own getters after the page keys.
  - Custom implementations of `Page` and `SliceImpl` subclasses stay direct; a declared `Page` cannot reveal a custom runtime implementation.
  - The remaining limitations — several applications on one shared handler are combined rather than decided one by one, a composed annotation declared in a dependent module, nested and transitive imports — are tracked in [#752](https://github.com/explyt/spring-plugin/issues/752); `spring.main.web-application-type` is tracked in [#737](https://github.com/explyt/spring-plugin/issues/737).

#### HATEOAS models

**A Spring HATEOAS model is described as the HAL document Boot writes by default**, not by its content type. No `wireShape` is reported for it.

| Returned type | Fields of the schema |
|---|---|
| `EntityModel<T>` | the fields of `T` written inline, then `_links` |
| `CollectionModel<T>` | `_embedded` — a map whose one key is the collection relation, holding the list of items — then `_links` |
| HATEOAS `PagedModel<T>` (`org.springframework.hateoas.PagedModel`) | `_embedded`, `_links` and `page: {size, totalElements, totalPages, number}` |

- `_links` is a `Map<String, Link>` keyed by the link relation; the relations themselves are not listed.
- `_embedded`, `_links` and `page` have `nullable: null`: `_embedded` is left out for an empty collection, `_links` when there are no links, and `PagedModel.empty()` writes `page: null`.
- The content of an `EntityModel` and the items under `_embedded` keep their schema — polymorphism, `variants`, `schemaOmitted`, `additionalProperties` — but are written without their `@JsonTypeInfo` type id: no `discriminator`, no `typeId` on the variants.
- An `EntityModel` of a `Map` writes the map entries next to `_links`, reported as `additionalProperties: true`.
- The relation key and the four `page` keys follow the global Jackson naming strategy from Spring Boot 4 on; `_links`, `_embedded`, `page` and the link keys keep their names, and a `@JsonNaming` on the content class does not rename them.

The `_embedded` key is the item's collection relation:

- **`@Relation(collectionRelation = "…")`** on the item class names it.
- **Otherwise** it is the uncapitalized simple class name plus `List`, for example `orderDtoList` for `OrderDto`.
- **Evo Inflector on the runtime classpath** pluralises an undeclared relation by English rules, so the key is not guessed.
- **An abstract, interface or polymorphic item** takes the relation from its runtime class, because `@Relation` is not inherited. The key is named only when the item and every known subtype declare the same `collectionRelation`.

When the key is not named, `_embedded` is described by its map type alone, without `nested`.

`wireShapeAssumed: true` marks a HAL shape that the application may not write:

| Cause | Why |
|---|---|
| a reactive application | Boot's hypermedia auto-configuration needs Spring MVC |
| `spring.hateoas.use-hal-as-default-json-media-type` is `false` or unresolvable | `application/json` then gets plain JSON on Boot 3 and `406` on Boot 4 |
| a Jackson naming strategy that cannot be read | the HAL keys are unknown |
| any Jackson naming strategy below Spring Boot 4 | Spring HATEOAS fails to write HAL under a naming strategy there |
| `_embedded` left unexpanded | Evo Inflector or an untrusted polymorphic relation leaves the key unknown |

For example, a handler returning `CollectionModel<EntityModel<OrderDto>>` with `@Relation(collectionRelation = "orders")` on `OrderDto`:

```json
{
  "className": "org.springframework.hateoas.CollectionModel",
  "fields": [
    { "name": "_embedded", "type": "java.util.Map<java.lang.String,java.util.List<org.springframework.hateoas.EntityModel<com.example.api.OrderDto>>>", "nullable": null, "nested": {
      "className": "java.util.Map",
      "fields": [{ "name": "orders", "type": "java.util.List<org.springframework.hateoas.EntityModel<com.example.api.OrderDto>>", "nullable": false, "nested": {
        "className": "org.springframework.hateoas.EntityModel",
        "fields": [
          { "name": "id", "type": "long", "nullable": false, "nested": null },
          { "name": "total", "type": "java.math.BigDecimal", "nullable": false, "nested": null },
          { "name": "_links", "type": "java.util.Map<java.lang.String,org.springframework.hateoas.Link>", "nullable": null, "nested": null }
        ]
      } }]
    } },
    { "name": "_links", "type": "java.util.Map<java.lang.String,org.springframework.hateoas.Link>", "nullable": null, "nested": null }
  ]
}
```

The remaining limitations — a concrete item whose runtime subclass changes the key, a meta-annotated `@Relation`, subtypes Jackson cannot see, and `@JsonValue`, enum or `List` content inside an `EntityModel` — are tracked in [#755](https://github.com/explyt/spring-plugin/issues/755).

#### Polymorphic types

**Polymorphic project types describe their Jackson variants.** An abstract, interface, sealed or `@JsonSubTypes` type carries `polymorphic: true`.

- When `@JsonTypeInfo` applies, `discriminator` has `use`, `include` and `property`; `property` is omitted for `WRAPPER_OBJECT` and `WRAPPER_ARRAY`, while `include` and `property` are omitted for `DEDUCTION`, and `NONE` produces no discriminator.
- A subtype annotation with `use = NONE` overrides inherited type information.
- `variants` lists known Kotlin sealed subclasses and `@JsonSubTypes` entries with their Jackson `typeId`; Java `permits` subclasses are not listed.
- Variants beyond the three-level schema depth are stubs with `className`, `typeId` and `schemaOmitted: DEPTH_LIMIT`.
- For example, a sealed `Payment` response can expose its wire variants as follows:

```json
{
  "className": "com.example.api.Payment",
  "polymorphic": true,
  "discriminator": { "use": "NAME", "include": "PROPERTY", "property": "@type" },
  "variants": [
    { "className": "com.example.api.CardPayment", "typeId": "card", "fields": [{ "name": "last4", "type": "java.lang.String", "nullable": false, "nested": null }] },
    { "className": "com.example.api.CashPayment", "typeId": "cash", "fields": [{ "name": "currency", "type": "java.lang.String", "nullable": false, "nested": null }] }
  ]
}
```

<details>
<summary>The schema rules as the tool description states them</summary>

In short, the contract tool describes:

> - a non-generic library class such as an Actuator descriptor is expanded like a project DTO, and a library object type that is not carries 'schemaOmitted': LIBRARY_INFRASTRUCTURE, JSON_TREE, CUSTOM_SERIALIZATION, MAP_TYPE, COLLECTION_TYPE, ABSTRACT_TYPE or NO_VISIBLE_PROPERTIES;
> - 'additionalProperties': true when a @JsonAnyGetter map, such as ProblemDetail's, is written next to the fields;
> - a Spring Data Page or Slice is described as Spring Data writes it, with `wireShape`, the page mode in `wireShapeSource`, and `wireShapeAssumed: true` when a declared Page or Slice is taken for PageImpl or SliceImpl, and on the pageable schema
> - a Spring HATEOAS EntityModel, CollectionModel or PagedModel is described as the HAL document Boot writes by default, with `_links`, `_embedded` keyed by the collection relation and, for a PagedModel, `page`, and `wireShapeAssumed: true` when that shape is not certain
</details>

### Service calls

`serviceCalls` lists **every call the handler makes on an injected project bean, in source order**, one entry per callee and call line.

- Each entry has the `target` method, the `filePath` and `line` of the target's declaration, and `callLine`, the line of the call in the handler.
- Calls into the JDK, Kotlin and Spring libraries are never listed.
- **Project code is decided by where the callee is declared, not by its package:** a method declared in the project's sources is listed whatever its package, so a project under `org.springframework.` keeps its service calls, while a method a library declares on a type of its own, such as `toString`, is not.
- A handler commonly resolves a tenant, checks access or normalises an argument through another bean before it calls the service, so the list shows all of them in the order they happen.

- **A repository method the bean's interface inherits is listed**, named after the bean's type — `OwnerRepository.save` for a `save` that `OwnerRepository` inherits from `CrudRepository`. Its declaration lives in the Spring Data jar, so the entry has `filePath: null` and names the jar in `library`.
- **Calls made inside the handler's own helper methods are listed** where the helper makes them, in source order, so a handler that delegates to a private method of its controller does not hide its service calls.
- **A target is named as the source declares it:** a companion-object member after its outer class — `com.example.domain.VmId.parse`, not `VmId.Companion.parse` — and a Kotlin `internal` function without its JVM `$module` suffix. The handler entry of a functional route's `PARTIAL` contract is named the same way.
- **A call the IDE cannot resolve is still listed** — its library jar is not downloaded, or the method does not exist. It carries `resolved: false`, a `target` named after the declared type of the injected bean, and null `filePath` and `line`; the key is absent on every resolved call.

`serviceCall` is the first entry of `serviceCalls`, kept for callers that read only it. It is often such a guard or resolver rather than the service that handles the request. To follow a request through the layers — including the calls the service makes in turn — call [`explyt_trace_spring_call_chain`](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) on the handler.

#### Local copies and callable references

**A call through a local copy of an injected bean is listed too.** Kotlin code commonly copies a nullable bean into a local `val` to smart-cast it.

- A local counts as the bean when it can never hold anything else — a Kotlin `val`, or a Java local that is `final` or never written after its initializer.
- Its initializer is read through parentheses, a cast, `!!`, `requireNotNull`/`checkNotNull`/`Objects.requireNonNull`, and an elvis whose right side leaves the scope (`throw`, `return`, `error(…)`, `TODO()`).
- A `var`, a reassigned Java local, or `x ?: Default()`, which can hold either side, is not a copy.
- "Source order" is the order the handler is walked in: an outer call comes before the calls and references in its arguments.
- [`explyt_trace_spring_call_chain`](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) follows the same rule, so a library call on a copied injected dependency is an `EXTERNAL` leaf there.

**A bean method passed as a callable reference is a call too.** `input.use(validator::validate)` or `orders.forEach(orderStore::save)`, in Kotlin or Java, hands the method to a function that invokes it, so it is listed like `validator.validate(input)` would be, with `callLine` at the reference. The receiver is read the same way as a call's, local copies included. Not listed:

- a reference qualified by a type, such as `String::trim` or `OrderStore::size`: it names no object, so it is never an injected bean;
- `this::normalize`: a helper of the handler's own class, not a bean;
- a property reference such as `orderStore::capacity`, which reads a value although it resolves to a getter;
- a constructor reference such as `::OrderLine`.

<details>
<summary>Example: a guard and a service called through local copies (abridged)</summary>

```kotlin
@GetMapping("/{orderId}/history")
fun history(@PathVariable orderId: Long, request: HttpServletRequest): List<OrderEvent> {
    val history = historyService; val guard = orderGuard
    if (history == null || guard == null) throw ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE)
    guard.requireVisible(orderId, storeResolver.resolve(request))
    return history.events(orderId)
}
```

```json
{
  "serviceCalls": [
    { "target": "com.example.service.OrderGuard.requireVisible", "filePath": "src/main/kotlin/.../OrderGuard.kt", "line": 12, "callLine": 58 },
    { "target": "com.example.service.StoreResolver.resolve", "filePath": "src/main/kotlin/.../StoreResolver.kt", "line": 17, "callLine": 58 },
    { "target": "com.example.service.OrderHistoryService.events", "filePath": "src/main/kotlin/.../OrderHistoryService.kt", "line": 31, "callLine": 59 }
  ]
}
```

`requireVisible` comes before `resolve` because the outer call is walked before its argument.
</details>

<details>
<summary>The service-call rules as the tool description states them</summary>

> - "…a repository method the bean's interface inherits, named after the bean's type like 'OwnerRepository.save', and a call made inside the handler's own helper methods, listed where the helper makes it - in source order…
> - A call on an injected bean whose method the IDE cannot resolve - a missing jar or a method that does not exist - is still listed, with 'resolved': false, a 'target' named after the declared type of the bean and null 'filePath' and 'line';
> - the key is absent on every resolved call."
</details>
