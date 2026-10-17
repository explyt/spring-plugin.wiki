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

> The example I/O on the tool pages is **representative** (a neutral `orders` domain) — exact fields may evolve. Tool behavior is implemented in [`SpringMcpProvider.kt`](https://github.com/explyt/spring-plugin/blob/main/modules/spring-ai/src/main/kotlin/com/explyt/spring/ai/mcp/SpringMcpProvider.kt).

<!-- ASSET-TODO [P1] MCP tools in action (this page has NO visual yet; AI/MCP is the #2 GitHub landing page)
     Capture: an AI agent (e.g. JetBrains AI chat) calling explyt_find_spring_endpoint with a URL and jumping to the handler,
     OR explyt_trace_spring_call_chain showing the Controller->Service->Repository chain
     Format: MP4 ~30s | Theme: Darcula | Asset: drag-drop the MP4 into a GitHub issue/PR, paste the user-attachments URL here
     Caption: "An AI agent querying Spring context through Explyt MCP tools" -->

---

## Tools

Eight tools, grouped by the question they answer. Each group has its own page with the full reference and example I/O.

Which tool to call first depends on what the task starts from:

```mermaid
flowchart TD
    TASK{"What does the task start from?"}
    TASK -->|"a URL, a log line or a curl"| FIND["explyt_find_spring_endpoint"]
    FIND --> CONTRACT["explyt_get_spring_endpoint_contract"]
    CONTRACT --> TRACE["explyt_trace_spring_call_chain"]
    TASK -->|"changing a service method signature"| TRACE
    TASK -->|"adding or injecting a bean"| APPS["explyt_get_spring_boot_applications"]
    APPS --> BEANS["explyt_get_spring_beans"]
    APPS --> BEAN["explyt_find_spring_bean"]
    TASK -->|"extending a controller"| LIST["explyt_get_spring_http_endpoints"]
    TASK -->|"writing a query, a migration or a DTO"| ENTITIES["explyt_get_spring_data_entities"]
```

| Tool | When to call | Page |
|---|---|---|
| `explyt_get_spring_boot_applications` | Lists Spring Boot applications in the current workspace, including detected Spring Boot versions and starters. | [Beans](MCP-Tools-Beans#explyt_get_spring_boot_applications) |
| `explyt_get_spring_beans` | Returns the beans for a selected Spring Boot application, filtered by a bean type — `CONTROLLER`, `REPOSITORY`, `CONFIGURATION`, `COMPONENT`, `CONFIGURATION_PROPERTIES`, `AUTO_CONFIGURATION`, `ASPECT`, or `MESSAGE_MAPPING` — without searching every source file for stereotypes. | [Beans](MCP-Tools-Beans#explyt_get_spring_beans) |
| `explyt_find_spring_bean` | Before adding a bean of some type, to see whether one already exists and whether it is unique. | [Beans](MCP-Tools-Beans#explyt_find_spring_bean) |
| `explyt_find_spring_endpoint` | When a task starts from a URL — and **right after adding or changing a mapping**, to confirm that the composed path and the bound parameters registered as intended. | [Endpoints](MCP-Tools-Endpoints#explyt_find_spring_endpoint) |
| `explyt_get_spring_http_endpoints` | Before extending an existing controller: the listing shows its class-level prefix, its sibling routes and the parameter conventions a new route has to match — and a literal route that would compete with a `{template}` sibling for the same URL. | [Endpoints](MCP-Tools-Endpoints#explyt_get_spring_http_endpoints) |
| Actuator endpoints | The three endpoint tools also cover Spring Boot Actuator endpoints (`endpointType: "Actuator"`, filter value `ACTUATOR`). | [Actuator](MCP-Tools-Actuator#actuator-endpoints) |
| `explyt_get_spring_endpoint_contract` | Returns the **full API contract** for one endpoint — ideal for backend/frontend integration work. | [Endpoint Contract](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract) |
| `explyt_trace_spring_call_chain` | **Map a Controller → Service → Repository call chain before you edit it.** | [Call Chain](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain) |
| `explyt_get_spring_data_entities` | Before writing a query, a migration, a DTO or a projection, and before adding a field to an entity. | [Data Entities](MCP-Tools-Data-Entities#explyt_get_spring_data_entities) |

### `explyt_get_spring_boot_applications`

See [Beans](MCP-Tools-Beans#explyt_get_spring_boot_applications).

### `explyt_get_spring_beans`

See [Beans](MCP-Tools-Beans#explyt_get_spring_beans).

### `explyt_find_spring_bean`

See [Beans](MCP-Tools-Beans#explyt_find_spring_bean).

### `explyt_find_spring_endpoint`

See [Endpoints](MCP-Tools-Endpoints#explyt_find_spring_endpoint).

### `explyt_get_spring_http_endpoints`

See [Endpoints](MCP-Tools-Endpoints#explyt_get_spring_http_endpoints).

### Choice arguments

See [Endpoints](MCP-Tools-Endpoints#choice-arguments).

### Actuator endpoints

See [Actuator](MCP-Tools-Actuator#actuator-endpoints).

### `explyt_get_spring_endpoint_contract`

See [Endpoint Contract](MCP-Tools-Endpoint-Contract#explyt_get_spring_endpoint_contract).

#### Response schema

See [Endpoint Contract](MCP-Tools-Endpoint-Contract#response-schema).

#### Service calls

See [Endpoint Contract](MCP-Tools-Endpoint-Contract#service-calls).

### `explyt_trace_spring_call_chain`

See [Call Chain](MCP-Tools-Call-Chain#explyt_trace_spring_call_chain).

### `explyt_get_spring_data_entities`

See [Data Entities](MCP-Tools-Data-Entities#explyt_get_spring_data_entities).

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
2. `explyt_get_spring_beans` — see what already exists in a stereotype.
3. `explyt_find_spring_bean` — ask whether a specific type or name is there, or what a constructor parameter would get.

The two chains meet at step 2 of the first one: `explyt_trace_spring_call_chain` follows calls into injected beans, and `explyt_find_spring_bean` explains which bean an injection point resolves to in the first place.

## Telling your agent when to call them

Having the tools connected is not enough: an agent decides whether to call a tool from its description and from your project instructions, and both are read as *lookups*.
A category line such as "prefer `explyt_*` for endpoint discovery, bean wiring, entity mapping" is a taxonomy the agent has to map its situation onto, and while it is *writing* a route it does not think of itself as *discovering* one.
We watched an agent extend a controller, reason about the composed path and sixteen query parameters by hand, and call `explyt_find_spring_endpoint` only at the very end — where it confirmed everything in one call.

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
  logic behind it. A non-null `basePath` is the context path the configuration declares; a non-null
  `assumedPrefix` means a leading path was guessed and dropped, not declared.
- Before changing a service method's signature or threading a parameter through the layers, run
  `explyt_trace_spring_call_chain` on it: each node's `testReferences` lists the tests the change breaks, including
  the ones that mock an interface; the handler's `testUrlReferences` lists the tests that call it by URL. Continue a truncated page with `offset` = `nextOffset` and `expectedRevision` =
  `revision`.
- Before writing a client, a test or a frontend call against an endpoint, run `explyt_get_spring_endpoint_contract`.
  Two handlers on one path and verb that differ only in `consumes`/`produces` are not a duplicate: compare the
  `consumes` and `produces` each record carries before "fixing" the mapping. Read `responseSchema` as the JSON the
  client receives, and `serviceCalls` — not `serviceCall` alone — for the beans the handler calls.
- An Actuator endpoint such as `/actuator/health` is found like any other route; its `exposed` says whether the
  configuration publishes it over HTTP and its `access` what the configuration grants. `NOT_EXPOSED` means "add it
  to `management.endpoints.web.exposure.include`" and `access: NONE` means "grant it with
  `management.endpoint.<id>.access`" — neither means "it does not exist", and either alone makes it answer 404.
- Before writing a query, a migration or a DTO, run `explyt_get_spring_data_entities` with `packageFilter` to
  list the entities, then call it again with `className` and `includeDetails: true` for the one you are
  touching — the listing deliberately carries no columns, and an absent `fields` key does not mean the
  entity has none. Continue a truncated page with `offset` = `nextOffset` and `expectedRevision` = `revision`.
- Before adding a bean, run `explyt_get_spring_beans` for its stereotype to see what already
  exists; take the application class from `explyt_get_spring_boot_applications`.
- Before adding a bean of some type, and after writing a constructor parameter or an injected field, run
  `explyt_find_spring_bean` — by `typeFqn`/`beanName`, or by `filePath`+`line` for that injection point. It reports
  `required` and `hasDefaultValue` separately from the candidates, which is what answers "will this parameter be
  satisfied?". `NONE` means "not in this model", `INDETERMINATE` means "not established" — neither means the
  declaration does not exist. When the answer comes from a recorded context (`model.source: NATIVE_SNAPSHOT`) and
  the code changed after `model.snapshotImportedAt`, ask again with `source=STATIC`.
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
