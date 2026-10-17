# MCP Tools: Actuator

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## Actuator endpoints

### At a glance

**Find out whether an Actuator endpoint answers, and why it does not.**

- **Call it** through the endpoint tools — there is no separate Actuator tool:
  - [`explyt_find_spring_endpoint`](MCP-Tools-Endpoints#explyt_find_spring_endpoint) for an `/actuator/...` URL;
  - [`explyt_get_spring_http_endpoints`](MCP-Tools-Endpoints#explyt_get_spring_http_endpoints) with `endpointType: ACTUATOR` for the list;
  - [`explyt_get_spring_endpoint_contract`](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract) for one operation's parameters.
- **Give it** the URL as a client sends it, such as `https://shop.example.com/shop/actuator/health`, or the `ACTUATOR` filter.
- **Get back** one record per operation with its verb and path, and three independent answers: `exposed` (is it published over HTTP?), `access` (which requests are granted?) and `beanCondition` (does the endpoint bean exist?).

```mermaid
flowchart LR
    ID["endpoint id<br/>orderstats"] --> EXP{"exposure<br/>include / exclude"}
    EXP -->|NOT_EXPOSED| NF["404"]
    EXP -->|EXPOSED| ACC{"access<br/>of the operation"}
    ACC -->|NONE| NF
    ACC -->|"UNRESTRICTED<br/>or READ_ONLY for a read"| BEAN{"endpoint bean"}
    BEAN -->|"beanCondition: INACTIVE"| NF
    BEAN -->|"active"| OK["served under<br/>/actuator/orderstats"]
```

`exposed` and `access` are read from the configuration files; `beanCondition` describes the bean. A request is served only when it passes all three.

### Example

**Task:** check why `GET /actuator/orderstats` answers 404 in a deployed environment.

The endpoint and its configuration:

```kotlin
@Component
@Profile("ops")
@Endpoint(id = "orderstats")
class OrderStatsEndpoint(private val service: OrderStatsService) {
    @ReadOperation
    fun stats(): OrderStats = service.current()      // line 15

    @WriteOperation
    fun reset(@Selector storeId: String) {            // line 18
        service.reset(storeId)
    }
}
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,orderstats
  endpoint:
    orderstats:
      access: read-only
```

The call:

```json
{ "urlPattern": "/actuator/orderstats" }
```

The answer (abridged):

```json
{
  "status": "OK",
  "revision": "7c3e51a9b0d2f846",
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/actuator/orderstats",
      "controllerClass": "com.example.ops.OrderStatsEndpoint",
      "methodName": "stats",
      "filePath": "src/main/kotlin/.../OrderStatsEndpoint.kt",
      "line": 15,
      "parameters": [],
      "returnType": "com.example.ops.OrderStats",
      "endpointType": "Actuator",
      "produces": ["application/vnd.spring-boot.actuator.v3+json", "application/vnd.spring-boot.actuator.v2+json", "application/json"],
      "producesSource": "BOOT_DEFAULT",
      "exposed": "EXPOSED",
      "access": "READ_ONLY",
      "beanCondition": {
        "state": "INACTIVE",
        "annotation": "org.springframework.context.annotation.Profile",
        "carrier": "com.example.ops.OrderStatsEndpoint",
        "detail": "no active profile matches 'ops'"
      },
      "application": "com.example.OrdersApplication"
    },
    {
      "httpMethods": ["POST"],
      "fullPath": "/actuator/orderstats/{storeId}",
      "controllerClass": "com.example.ops.OrderStatsEndpoint",
      "methodName": "reset",
      "filePath": "src/main/kotlin/.../OrderStatsEndpoint.kt",
      "line": 18,
      "parameters": [
        { "name": "storeId", "source": "PATH", "type": "java.lang.String", "required": true, "defaultValue": null }
      ],
      "returnType": "void",
      "endpointType": "Actuator",
      "producesSource": "NONE",
      "exposed": "EXPOSED",
      "access": "NONE",
      "beanCondition": {
        "state": "INACTIVE",
        "annotation": "org.springframework.context.annotation.Profile",
        "carrier": "com.example.ops.OrderStatsEndpoint",
        "detail": "no active profile matches 'ops'"
      },
      "application": "com.example.OrdersApplication"
    }
  ],
  "basePath": null,
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```

What the agent does next:

- Reads `beanCondition` first: the `ops` profile is not active, so no endpoint bean exists and both operations answer 404, whatever `exposed` and `access` say.
- Once `ops` is active, `GET /actuator/orderstats` is served: the id is `EXPOSED`, and `READ_ONLY` grants read operations.
- Leaves `POST /actuator/orderstats/{storeId}` at 404 on purpose, or grants it: under `access: read-only` the write operation reads `NONE`, and `management.endpoint.orderstats.access: unrestricted` would open it.
- Expects no response body from `reset`: a `void` operation lists no media type (`producesSource: NONE`).

### Reference

#### What is listed

The three endpoint tools also cover Spring Boot Actuator endpoints (`endpointType: "Actuator"`, filter value `ACTUATOR`):

- the project's own `@Endpoint`, `@WebEndpoint`, `@ControllerEndpoint` and `@RestControllerEndpoint` classes;
- **the built-in endpoints** — `health`, `info`, `metrics`, `loggers`, `env` and the rest — found in the actuator libraries of the module, when Spring Boot's endpoint auto-configuration (`EndpointAutoConfiguration`) is on the classpath. Without it Boot registers none of them, so the actuator jar alone lists nothing. A project endpoint that declares the id of a built-in replaces it.

**Listed once per application.** Actuator endpoints belong to the context an application starts, and that application's configuration decides whether they answer:

- built-in endpoints are listed by the modules that declare an application class of their own — `@SpringBootApplication`, or `@EnableAutoConfiguration` without it — under that module's configuration — a library module that merely has the Actuator jar lists none of them;
- a project `@Endpoint` declared in a library module is listed by each application that reaches it, under that application's configuration; the library lists it itself only when no application depends on it;
- two applications reaching the same endpoint give two records, one per application, each with its own `exposed` and `access`;
- every Actuator record names its owner in `application`, the fully-qualified name of the application class whose context lists it (other endpoints have no such key);
- a test source set that declares an application class of its own — a nested test configuration, say — gets its own copy of each built-in endpoint. That copy carries `testSource: true` and follows the production copy in `explyt_find_spring_endpoint`, `explyt_get_spring_http_endpoints` and `explyt_get_spring_endpoint_contract`.

> "An Actuator endpoint names in 'application' the application whose context lists it; a copy listed by an application declared in test sources carries 'testSource': true and follows the production copy."

#### Operations

Each operation is one entry, under `management.endpoints.web.base-path` (`/actuator` by default) and its `path-mapping`, and like every other endpoint it can be found under the application's declared base path: with `server.servlet.context-path: /shop`, `https://shop.example.com/shop/actuator/health` resolves with `basePath: "/shop"`. A JMX-only endpoint has no URL and is not listed.

- **An operation's verb** is the one Boot maps it to: `GET` for `@ReadOperation`, `POST` for `@WriteOperation`, `DELETE` for `@DeleteOperation`;
  - a `@Selector` argument adds a path segment, as in `/actuator/loggers/{name}`,
  - and a last `@Selector(match = ALL_REMAINING)` captures the rest of the path, as in `/actuator/health/{*path}` — which answers `/actuator/health/db` and `/actuator/health/db/primary` alike.
- **A controller endpoint** — `@ControllerEndpoint` or `@RestControllerEndpoint` — declares its operations with `@GetMapping`/`@RequestMapping` methods. Each mapping method is its own record under the endpoint path, with the verbs its mapping declares, and points at the method.
- **An operation of a project `@EndpointWebExtension`** is listed under the endpoint the extension extends and points at the extension method.
  - The extended endpoint is read as Boot discovers it: through a composed annotation, with an `@AliasFor` value or default taking precedence over the value fixed on the meta-annotation, and from an annotation declared on a superclass of the extension; a same-named attribute without `@AliasFor` counts only up to Spring Framework 6.
  - Only an extension that is a bean applies, as Boot collects extensions from bean names: a class outside the component scan or without a stereotype leaves the endpoint's operations as they are.
  - An extension whose bean condition does not match, an inactive `@Profile` included, leaves the endpoint's operations as they are.
  - It replaces the endpoint's own operation when both have the same verb, the same path — path variables compared by position, whatever their names — the same `produces` and the same request-body use, as Boot merges them; otherwise both are listed.
  - A write operation reads a request body when it takes an argument that is not a `@Selector`, so an endpoint write operation taking a body and an extension one taking none stay two operations, which Boot tells apart by the consumed media type.
  - An extension declared in test sources applies only to an endpoint declared in test sources.
  - Web extensions shipped in libraries are not read.
- **An endpoint that declares no operation is not listed**, because Boot does not serve it: it answers 404 and has no link under `/actuator`.
  - The same holds for a controller endpoint without mapping methods.
  - A `@ServletEndpoint` is the exception: Boot serves it under its path for any verb, so it is listed with an empty verb list, which the endpoint tools show as `["ALL"]`, as they do for a controller's bare `@RequestMapping`.
- **Parameters** are bound the way Boot's web operation mapping binds them:
  - a `@Selector` argument is `PATH`,
  - the other arguments of a `@WriteOperation` are `BODY` (fields of its JSON request body),
  - those of a `@ReadOperation` or `@DeleteOperation` are `QUERY`,
  - and an argument Boot supplies itself — the security context, `Principal`, the server namespace, a producible media type, the API version — is `FRAMEWORK`.
  - An argument is `required: false` when it is nullable, as Boot decides it; `FRAMEWORK` arguments have `required: null`.

#### `produces` and `producesSource`

**`produces`** lists the media types Boot answers the operation with, and **`producesSource`** says where they come from:

| `producesSource` | `produces` and when |
|---|---|
| `DECLARED` | the operation's `produces` or `producesFrom`, e.g. `text/plain;charset=UTF-8` for the text form of `/actuator/threaddump`; |
| `NONE` | a `void` (or `Unit`) operation, which answers without a body and so lists no media type; |
| `RESOURCE` | an operation returning a `Resource` or a `WebEndpointResponse<Resource>`: `application/octet-stream`; |
| `BOOT_DEFAULT` | any other operation: `application/vnd.spring-boot.actuator.v3+json`, `application/vnd.spring-boot.actuator.v2+json` and `application/json`; |
| `CUSTOM_ENDPOINT_MEDIA_TYPES` | the same defaults, but the application declares its own `EndpointMediaTypes` bean, whose types are not read and may differ. |

`producesSource` is present on Actuator operations only.

#### `exposed`

**`exposed` says whether the configuration publishes the endpoint over HTTP.** It is present on Actuator records only, and absent on every other endpoint:

- `EXPOSED` / `NOT_EXPOSED` — decided from `management.endpoints.web.exposure.include` and `exclude` the way Spring Boot does it: an id is exposed when it is included and not excluded, so an exclusion always wins; an empty `include` means the default set, which is `health` alone; `*` matches every id; ids are compared as Boot's `EndpointId` compares them, so `heap-dump` matches `heapdump`.
  - The value may be a YAML list, a comma-separated string or indexed keys.
- `UNKNOWN` — the configuration holds an item the IDE cannot read, such as a placeholder no configuration file resolves. An id the readable items already decide keeps its answer; the ids they leave open are `UNKNOWN`.

#### `access`

**`access` says which requests the configuration grants.** It is present on Actuator records only, next to `exposed`, and is decided per operation:

1. `management.endpoint.<id>.access`, else the legacy `management.endpoint.<id>.enabled`;
2. else `management.endpoints.access.default`, else the legacy `management.endpoints.enabled-by-default`;
3. else the endpoint's own `@Endpoint(defaultAccess)` — `NONE` for the built-in `shutdown` and `heapdump`, `UNRESTRICTED` when the annotation leaves it out — or `NONE` for `enableByDefault = false` in Boot 3.x;
4. capped by `management.endpoints.access.max-permitted`, which defaults to `UNRESTRICTED`.

A legacy `enabled` value reads `true` as `UNRESTRICTED` and `false` as `NONE`; setting an `access` key together with its legacy twin makes Boot refuse to start, so that configuration reads `UNKNOWN`, as does a value the IDE cannot read.

- Under `READ_ONLY` Boot serves read operations alone, so a write or delete operation of that endpoint reads `NONE` while its read operations read `READ_ONLY`.
- Before Boot 3.4 there are no `access` keys, and only the legacy ones decide.

| `access` | Requests the configuration grants |
|---|---|
| `UNRESTRICTED` | every operation of the endpoint |
| `READ_ONLY` | read operations; a write or delete operation of the endpoint reads `NONE` |
| `NONE` | none: the operation answers 404 even when it is exposed |
| `UNKNOWN` | cannot be told: a value the IDE cannot read, or an `access` key set together with its legacy twin |

#### Exposure, access and the bean

**Exposure and access are independent configuration gates, not proof of bean existence.** Provided the endpoint bean exists, Boot serves an operation only when it passes both: an exposed operation with `access: NONE` answers 404, and so does an unexposed one with `UNRESTRICTED`.

- With `exposure.include: "*"`, `shutdown` is `EXPOSED` and `NONE` at once until `management.endpoint.shutdown.access` grants it.

**`beanCondition` describes the bean separately.** In all three endpoint tools — find (including `nearestByPrefix`), list (compact and full), and contract — a project Actuator endpoint stays listed when a condition or an inactive `@Profile` excludes its bean,
with `beanCondition: {state: INACTIVE, annotation, carrier, detail}` naming the excluding condition — `org.springframework.context.annotation.Profile` with the declared profile expressions in `detail` for a profile.

- An undecidable bean has `state: UNDECIDED` and `reasons` for every undecided condition; `annotation`, `carrier` and `detail` describe the first undecided condition.
- A project web extension whose condition cannot be decided is applied, and the endpoint's `beanCondition` then reads `UNDECIDED`, naming the extension.
- The key is absent for an active bean and when no verdict exists (including built-ins and non-Actuator endpoints).
- While bean condition evaluation is disabled in the settings only an inactive `@Profile` is reported, and every page of the three tools carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` in its envelope, as `explyt_get_spring_beans` does, so a missing `beanCondition` does not mean the bean is active.
- `exposed` and `access` describe configured exposure and access, not whether the bean exists.

**Nothing is hidden.** Exposure and access are read from configuration files, and a profile or an environment variable can change them at run time, so an endpoint that is not exposed or has no access is listed and found like any other — read `exposed` and `access` instead of concluding that the endpoint does not exist.

#### More examples

<details>
<summary>Example output of <code>explyt_find_spring_endpoint</code> for <code>/actuator/info</code> with the default exposure</summary>

```json
{
  "status": "OK",
  "revision": "1b8d6f20e3c9a475",
  "totalCount": 1,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "endpoints": [
    {
      "httpMethods": ["GET"],
      "fullPath": "/actuator/info",
      "controllerClass": "org.springframework.boot.actuate.info.InfoEndpoint",
      "methodName": "info",
      "filePath": null,
      "library": "spring-boot-actuator-4.1.0.jar",
      "line": 22,
      "parameters": [],
      "returnType": "java.util.Map<java.lang.String,java.lang.Object>",
      "endpointType": "Actuator",
      "produces": ["application/vnd.spring-boot.actuator.v3+json", "application/vnd.spring-boot.actuator.v2+json", "application/json"],
      "producesSource": "BOOT_DEFAULT",
      "exposed": "NOT_EXPOSED",
      "access": "UNRESTRICTED",
      "application": "com.example.OrdersApplication"
    }
  ],
  "basePath": null,
  "assumedPrefix": null,
  "sharedPrefix": null,
  "nearestByPrefix": []
}
```

The configuration grants access, but does not expose the endpoint: a request answers 404 until `info` is added to `management.endpoints.web.exposure.include`. A built-in endpoint is declared in a library, so `filePath` is `null` and `library` names the jar instead. Built-in endpoints are listed even when the Actuator starter is a `runtimeOnly` dependency.
</details>
