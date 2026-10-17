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

Lists Spring Boot applications in the current workspace, including detected Spring Boot versions and starters. An application is a class annotated with `@SpringBootApplication` or `@EnableAutoConfiguration`, directly or through a meta-annotation; annotation types themselves are excluded. Production-source applications are listed before applications declared in test sources; a test-source application carries `testSource: true`. The bean tools and the built-in [Actuator endpoints](#actuator-endpoints) accept both kinds. As in Spring Boot, a class with `@EnableAutoConfiguration` alone scans packages only when it also carries `@ComponentScan`. Use it when an agent first enters a multi-module workspace and needs the right application context before calling the other tools.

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

### `explyt_get_spring_beans`

**Condition-aware listing.** Project and unknown-origin beans excluded by a condition or by an inactive `@Profile` are listed last with `condition: {state: INACTIVE, annotation, carrier, detail}`. Without an origin filter, excluded library beans are counted only in `inactiveLibraryCount` (absent when zero), not in `totalCount`. With `origin=LIBRARY`, they are listed after active library rows and count toward `totalCount`; `origin=PROJECT` omits them without that count. An undecidable condition keeps its row in normal order with `condition: {state: UNDECIDED, reasons, annotation, carrier, detail}`. Active beans have no `condition`. A bean inactive by `@Profile` has `annotation: "org.springframework.context.annotation.Profile"`, the class or `@Bean` method carrying the profile as `carrier` — the configuration class for the `@Bean` methods of a profile-inactive configuration — and the declared profile expressions in `detail`, such as `no active profile matches 'dev'`. A bean excluded by a `@Conditional` keeps that condition as its reason even when its `@Profile` is inactive too. Native snapshot answers are unchanged. If static condition evaluation is disabled, the envelope carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` and only `@Profile` exclusions are listed as inactive; otherwise that envelope field is absent.
> Formerly `explyt_get_project_beans_by_spring_boot_application`; renamed so MCP clients that cap a prefixed tool name at 64 characters do not truncate it. No alias is kept — a saved allow-list or prompt has to use the new name.

Returns the beans for a selected Spring Boot application, filtered by a bean type — `CONTROLLER`, `REPOSITORY`, `CONFIGURATION`, `COMPONENT`, `CONFIGURATION_PROPERTIES`, `AUTO_CONFIGURATION`, `ASPECT`, or `MESSAGE_MAPPING` — without searching every source file for stereotypes. Pass the application's fully-qualified class name (from `explyt_get_spring_boot_applications`) and the `beanType`. A nested application class may be written either way Java spells it — the binary `Outer$Inner` of a stack trace or a run configuration, or the canonical `Outer.Inner` — and `explyt_find_spring_bean` accepts both too. An unknown `beanType` or `source` is rejected with the valid values (see [Choice arguments](#choice-arguments)).

**Answers from one chosen model.** Optional `source` (`AUTO`, `STATIC`, `NATIVE`, case-insensitive, default `AUTO`) and `contextId` pick that model, the same way `explyt_find_spring_bean` does — so the two tools describe one application rather than two differently-scoped estimates of it. `AUTO` prefers a loaded [native context](Native-Context-Mode) and never switches to the static model by itself. When the choice is ambiguous (several recorded contexts), the tool **fails with a message naming the choices**. When the application class matches nothing, it fails with a class-not-found message. Neither failure is returned as an empty listing that reads as "this application has no beans".

**One row per name.** A bean declared as `@Bean(name = {"systemClock", "utcClock"})` appears as two rows. That is this tool's long-standing enumeration and it is kept deliberately: `explyt_find_spring_bean` counts the same bean as **one identity** with an alias. Enumerating names and counting beans are different questions — do not compare the two counts.

**A `@Bean` whose type comes from a library is listed.** `@Bean Clock systemClock()` used to fall out of this listing because `java.time.Clock` has no module of its own; the declaring factory method now supplies the module. `moduleName` is `""` when the bean genuinely has no project sources (a library or native-only bean) — the row is still returned, never dropped.

**What the static model counts as a bean.** It follows Spring on the points that most often make a listing wrong, and `explyt_find_spring_bean` reads the same model:

- `@Bean(name = …)` names the bean: the first name is the bean name and the others are aliases, and a `@Qualifier` with one of them matches it;
- an overriding `@Bean` method and same-name overloads are one bean; two methods with different names that declare one bean name stay two records; an override in a subclass that narrows the return type keeps the name and annotations of the superclass declaration and is typed by the override's return type, so it autowires by that narrower type;
- an abstract class without a `@Lookup` method and a non-static inner class are not beans, even when annotated as components; a component interface stays a candidate;
- `@Profile` values are alternatives — the bean is active when any value, direct or from a meta-annotation, matches — and constants such as `Profiles.DEV` are read by their value;
- `@ConditionalOnProperty` and `@ConditionalOnBooleanProperty` are evaluated as Spring Boot evaluates them against the module's configuration files, an active profile's file overriding the default one;
- a `@ConditionalOnBean`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` or `@ConditionalOnWebApplication` declared through a composed annotation is read the way Boot reads it — the `@AliasFor` defaults, the values set where the composed annotation is used and the values fixed on the meta-annotation — and a same-named attribute without `@AliasFor` counts only up to Spring Framework 6.

A profile or a condition the IDE cannot decide — a constant that does not resolve, a placeholder no file defines — keeps the bean listed rather than hiding it. The one exception is a `@Profile` member the IDE cannot place in any module: it is left out of the listing.

**Breaking response change: a paged object, not an array.** The listing returns `{ status, revision, totalCount, offset, truncated, nextOffset, beans }`. Read rows from `beans`; `totalCount` counts rows matching the stereotype and origin filters, not distinct bean identities.

**Origin is where the bean is declared, not where its type lives.** Every row with a known declaration carries `origin: "PROJECT"` or `origin: "LIBRARY"`; a project `@Bean` returning `java.time.Clock` is `PROJECT`. When the declaration is unavailable, `origin` is omitted, not guessed from `className` or `moduleName`. Optional `origin=PROJECT` or `origin=LIBRARY` (case-insensitive) keeps only that origin. Unknown-origin rows are then excluded and counted in `unknownOriginCount`, which is present only when at least one such row was excluded. Without an origin filter, unknown-origin rows remain and that count is absent. Listed inactive rows follow all other rows; within each group, rows are ordered PROJECT, LIBRARY, unknown, then by `beanName`, `className` and `moduleName`.

**Budget and paging.** `limit` defaults to **8** rows (range `1`–`50`) and `maxChars` to **1800** characters of compact JSON (range `512`–`16000`), including the envelope. A page can end before `limit` to fit the budget. Start at `offset: 0`; when `truncated` is true, continue with `offset` = `nextOffset` and `expectedRevision` = `revision`. A changed filter or model returns `RESULT_CHANGED`, and so does a static answer continued across a toggle of bean condition evaluation in the settings, so restart at zero rather than mixing pages. The last page has `truncated: false` and `nextOffset: null`. A row that cannot fit produces `RESPONSE_TOO_LARGE` rather than a truncated value or a silently skipped row.

**Every row names the model that answered.** A static-model row carries `{ beanName, className, moduleName, source }` plus `origin` when known, with `source: "STATIC"`, an estimate of the module. A row from a recorded context has `source: "NATIVE_SNAPSHOT"` and adds:

- `contextId` — which loaded context it comes from;
- `snapshotImportedAt` — when that context was last imported, in ISO-8601 UTC; absent when the IDE does not know.

A recorded context is never live: when your sources changed after `snapshotImportedAt`, pass `source=STATIC` for an answer read from them.

**`limitations` is about the row's own bean.** It appears only when that bean has one — `ALIASES_NOT_EXPORTED` means the context did not export the bean's aliases, so it may answer to more names than listed. Facts about the whole model follow from `source` and are not repeated on every row.

<details>
<summary>Example output (beanType = REPOSITORY, static model)</summary>

```json
{
  "status": "OK",
  "revision": "3d72f18b4a69c052",
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "beans": [
    {
      "beanName": "orderItemRepository",
      "className": "com.example.repo.OrderItemRepository",
      "moduleName": "orders-service.main",
      "source": "STATIC",
      "origin": "PROJECT"
    },
    {
      "beanName": "orderRepository",
      "className": "com.example.repo.OrderRepository",
      "moduleName": "orders-service.main",
      "source": "STATIC",
      "origin": "PROJECT"
    }
  ]
}
```
</details>

<details>
<summary>Example output (beanType = COMPONENT, recorded context)</summary>

```json
{
  "status": "OK",
  "revision": "921c0fd38a6e745b",
  "totalCount": 2,
  "offset": 0,
  "truncated": false,
  "nextOffset": null,
  "beans": [
    {
      "beanName": "orderService",
      "className": "com.example.service.OrderService",
      "moduleName": "orders-service.main",
      "source": "NATIVE_SNAPSHOT",
      "contextId": "orders-service",
      "snapshotImportedAt": "2026-10-01T18:42:07.412Z",
      "origin": "PROJECT"
    },
    {
      "beanName": "systemClock",
      "className": "java.time.Clock",
      "moduleName": "orders-service.main",
      "source": "NATIVE_SNAPSHOT",
      "contextId": "orders-service",
      "snapshotImportedAt": "2026-10-01T18:42:07.412Z",
      "limitations": [
        "ALIASES_NOT_EXPORTED"
      ],
      "origin": "PROJECT"
    }
  ]
}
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

**The answer is relative to a model, and says which one.** `source` (`AUTO`, `STATIC`, `NATIVE`, case-insensitive, default `AUTO`; any other value is refused as `INVALID_ARGUMENT` with the valid values) chooses it, and `model.source` names the one that answered:

- `STATIC` (`precision: MODULE_ESTIMATE`) — the IDE's static model, scoped to the application's module;
- `NATIVE_SNAPSHOT` (`precision: SELECTED_SNAPSHOT`) — a context recorded by [Native Context Mode](Native-Context-Mode). It is never live, so `NATIVE_SNAPSHOT_NOT_LIVE` appears in `model.limitations`, and `model.snapshotImportedAt` says when it was last imported (ISO-8601 UTC; absent when the IDE does not know).

`AUTO` prefers a loaded recorded context and **never switches to the static model by itself**. When your sources changed after `snapshotImportedAt`, pass `source=STATIC` for an answer read from them. **Neither model proves that the application starts or that injection succeeds** — they describe what the IDE knows, not a running container. Nothing is launched or refreshed to answer.

**Outcomes.** Uncertainty outranks counting: if the match could not be computed completely (`matchCompleteness: PARTIAL`), the outcome is `INDETERMINATE` whatever the number of candidates, and `model.limitations` says why.

**Static bean conditions.** A matching candidate whose `@Conditional` or `@Profile` cannot be decided carries `condition` with `state: UNDECIDED`, all undecided `reasons`, and `annotation`, `carrier` and `detail` from the first undecided condition. It makes the answer `PARTIAL` / `INDETERMINATE`, with `CONDITIONS_UNDECIDED` (and `PROFILE_NOT_DECIDABLE` for an undecidable profile) in `model.limitations`. With bean condition evaluation disabled in the settings, the limitations include `CONDITIONS_NOT_EVALUATED` instead, and only `@Profile` exclusions are reported.

Matching beans excluded by a `@Conditional` or an inactive `@Profile` do not count toward the outcome or active `totalCount`: when any match, `inactiveCount` reports their count on every page. On the first page only, `inactiveCandidates` samples at most three, each with `condition: {state: INACTIVE, annotation, carrier, detail}`; the sample gives way to the first active candidate and uses at most half of `maxChars`, so it can be cut down to none, and `inactiveCandidatesTruncated: true` says not all were included. A bean inactive by `@Profile` is sampled with `annotation: "org.springframework.context.annotation.Profile"`, the member carrying the profile as `carrier` and the declared profile expressions in `detail`; a bean a `@Conditional` excludes keeps that condition even when its `@Profile` is inactive too. Native snapshot answers are unchanged.

**The uncertainty belongs to this query, not to the whole snapshot.** A recorded context can hold beans whose class no longer resolves — renamed or deleted since the import. Such a record makes the answer `PARTIAL` only if it **could answer the query**. That is decided by the fully qualified type the context recorded for the bean, never by a simple name. The record counts when:

- the context recorded no type for it;
- its recorded type is declared more than once in scope;
- its recorded type is the queried type;
- its recorded type is still declared somewhere in the project and inherits from the queried type.

Any other unreadable record is left out, so a stale bean elsewhere does not turn a question about a healthy type into `INDETERMINATE`. `unresolvedCount` counts the records that could answer and could not be decided. `model.limitations` holds what the model cannot promise as a whole, plus the limitations of those records and of the returned candidates — never the limitations of unrelated beans.

| Mode / shape | 0 candidates | 1 candidate | Several |
|---|---|---|---|
| `LOOKUP` | `NONE` | `SINGLE` | `MULTIPLE` |
| `INJECTION` `SINGLE`/`OPTIONAL` | `NO_CANDIDATE` | `RESOLVED` | `AMBIGUOUS` |
| `INJECTION` `COLLECTION` | `CANDIDATE_SET` | `CANDIDATE_SET` | `CANDIDATE_SET` |
| `INJECTION` `PROVIDER` | `DEFERRED` | `DEFERRED` | `DEFERRED` |

Three answers are easy to confuse and mean different things:

- `NONE` / `NO_CANDIDATE` — **nothing matched in this model.** Not proof that no declaration exists anywhere: a bean excluded by a condition is not an active candidate (see `inactiveCount` above), and one belonging to another application is outside this set.
- `INDETERMINATE` — **not established.** A subtype that could not be resolved, an unsupported form, an identity a native export did not preserve. The known candidates are still returned; the verdict is withheld rather than guessed.
- `CANDIDATE_SET` describes what a `List<T>` would receive in this model, and `DEFERRED` says an `ObjectProvider<T>` resolves later — neither is "ambiguous", and neither promises that a later `getObject()` succeeds.

A type search returns **every** compatible bean: `@Primary` does not shorten an inventory. `@Primary`, `@Qualifier` and priority are applied for an injection point, where they are the rule Spring itself uses.

**`required` and `hasDefaultValue` are independent facts**, reported next to the candidates and never derived from them. `null` means *unknown*, not *optional*. This is what makes the Kotlin case answerable: for `clock: Clock = Clock.systemUTC()`, no bean gives `NO_CANDIDATE` with `required: false, hasDefaultValue: true` — a working constructor, not a failure — while one bean gives `RESOLVED`, because a default does not stop Spring from injecting one. `basis` names the evidence behind the pair; the default expression is never evaluated.

**Budget and paging.** The default answer targets **1800 characters** of JSON (`maxChars`, range `512`–`16000`) with `limit: 5` candidates per page (range `1`–`50`). Continue with `offset` plus the `revision` you received as `expectedRevision`; `revision` fingerprints both the model and the normalized query, so changing the selector, the context or `includeDetails` between pages is refused with `RESULT_CHANGED` rather than answered from a mixed set. `limit` and `maxChars` may change freely between pages. A static answer continued across a toggle of bean condition evaluation in the settings is refused with `RESULT_CHANGED` too. If even one candidate cannot fit, you get a small `RESPONSE_TOO_LARGE` naming the `maxChars` that serves the first active candidate — values are never truncated and no candidate is silently skipped.

**`includeDetails: true`** adds a `details` object per candidate with the declaration evidence: `aliases`, `qualifiers`, `primary`, `profiles`, `conditions` (annotation FQNs with their constant attributes) and `module`. These are *declarations*, not condition outcomes — `profiles` is not the set of active profiles. A known-absent list stays `[]` and a known `primary: false` stays `false`, while an unknown field is omitted, so "the model did not look" is never rendered as "the declaration says no".

<details>
<summary>Example output (LOOKUP by name, matched through an alias)</summary>

```json
{
  "status": "OK",
  "mode": "LOOKUP",
  "model": {
    "source": "NATIVE_SNAPSHOT",
    "precision": "SELECTED_SNAPSHOT",
    "application": "com.example.OrdersApplication",
    "module": "orders-service.main",
    "contextId": "orders-service",
    "snapshotImportedAt": "2026-10-01T18:42:07.412Z",
    "limitations": [
      "NATIVE_SNAPSHOT_NOT_LIVE"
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

`name` is the canonical name and `matchedName` the one you asked by. `kind` is one of `COMPONENT`, `BEAN_METHOD`, `REGISTERED`, `LIBRARY`, `UNKNOWN`. A library declaration has `filePath: null` and names its jar in `library` (the former `sourceUrl` field is removed — no answer carries an absolute path of the machine); a bean with no declaration at all keeps its row without the `declaration` field. The answer is `COMPLETE` even if the recorded context holds stale beans of unrelated types: only `NATIVE_SNAPSHOT_NOT_LIVE` remains in `model.limitations`.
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
  "candidates": [],
  "inactiveCount": 1,
  "inactiveCandidates": [
    {
      "id": "b-conditional-clock",
      "name": "systemClock",
      "type": "java.time.Clock",
      "kind": "BEAN_METHOD",
      "declaration": {
        "filePath": "src/main/java/com/example/config/TimeConfig.java",
        "line": 18
      },
      "condition": {
        "state": "INACTIVE",
        "annotation": "org.springframework.boot.autoconfigure.condition.ConditionalOnProperty",
        "carrier": "com.example.config.TimeConfig#systemClock",
        "detail": "clock.enabled is missing"
      }
    }
  ]
}
```

Read the two halves together: there is no active bean, **and** the parameter does not need one. The excluded clock appears separately in `inactiveCandidates` and does not change `NO_CANDIDATE`. The same parameter with one matching bean answers `RESOLVED` — a default does not stop Spring from injecting.
</details>

> **Not supported.** Reverse lookup — "which injection points consume this bean?" — is not part of this tool, and no answer here promises anything about a running container.

---

## Endpoints

### `explyt_find_spring_endpoint`
**Turn a URL into the exact handler method.** This is the most common entry point for backend work: almost every full-stack task starts from a URL (a browser, frontend code, a bug report).

**When to call it.** When a task starts from a URL — and **right after adding or changing a mapping**, to confirm that the composed path and the bound parameters registered as intended. The second moment is the one agents miss: while writing a route they do not think of themselves as *finding* one, yet a class-level prefix can silently give the new method a different URL than the one written on it.

**Problem it solves.** A plain search for `orders/{orderId}/items` returns **0 results** when the path is composed from a class-level `@RequestMapping` plus a method-level `@GetMapping`. The agent then burns several calls guessing controller file names and reading them.

**Input:** a `urlPattern`, an optional `httpMethod` filter (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` or `OPTIONS`, case-insensitive; any other value is rejected, see [Choice arguments](#choice-arguments)), the paging arguments `offset`, `maxChars` and `expectedRevision`, and the project path. Matching is forgiving — it matches against the **composed** path, supports substring matching, and ignores path-variable names (`{orderId}` matches `{id}` matches any segment).

**A deployed URL can be pasted as is.** A URL copied from a browser, a log line or a curl — `https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2` — is reduced to its request path: the scheme, host, query and fragment are ignored.

**Matches across all endpoint types:** Spring MVC, WebFlux, JAX-RS, HttpExchange, OpenFeign, OpenAPI, message brokers (Kafka/RabbitMQ listeners), event listeners, and [Actuator](#actuator-endpoints) — the project's own `@Endpoint` classes and the built-in ones such as `/actuator/health`. An endpoint declared in an OpenAPI document is found with `endpointType: "OpenAPI"`, and its contract is `PARTIAL`. [`explyt_get_spring_http_endpoints`](#explyt_get_spring_http_endpoints) lists HTTP handlers only and leaves the OpenAPI, message-broker and event-listener endpoints out.

**Returns** `{ status, basePath, assumedPrefix, sharedPrefix, nearestByPrefix, revision, totalCount, offset, truncated, nextOffset, endpoints }`. While bean condition evaluation is disabled in the settings, every page also carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` (see [Actuator endpoints](#actuator-endpoints)); the key is absent while conditions are evaluated.

- `endpointType` names the stack that serves the route. An annotated controller (`@RestController`, `@Controller`) is `Spring MVC` in a servlet application and `WebFlux` in a reactive one, decided the way Spring Boot decides it: a module is reactive only when `DispatcherHandler` is on its classpath without `DispatcherServlet`, so a classpath carrying both stacks — WebFlux kept only for `WebClient` — stays `Spring MVC`. A functional route is typed by the `RouterFunction` it builds.
- `endpoints` is ordered by how closely each route answers the URL — an exact path, then one matching it as a pattern, then one merely containing it — and within each group **by path specificity, the way Spring ranks path patterns**: a literal route before a `{template}` one, fewer wildcards first, a `/**` catch-all last. A `/**` or a `{*name}` segment matches any number of segments, none included. So when routes with different paths match one URL, the first element is the one that dispatches. This is the answer to "`/orders/export` matches both `/orders/{id}` and `/orders/export`, which one runs?".
- **The order says nothing about handlers that share a path.** Two handlers can map the same verb and path and differ only in `consumes`, `produces`, `headers` or `params` — say a `POST /api/orders/import` taking `application/json` and another taking `multipart/form-data`. Spring then picks one by the request's `Content-Type`, `Accept` or headers, not by position. Each record carries `consumes` and `produces` when its mapping declares media types, so such a pair reads as two handlers for two media types, not as a duplicate mapping. A record without them declares none and accepts any media type. `headers` and `params` conditions are not reported.
- **Budget and paging.** A page holds at most 50 endpoints within `maxChars` of compact JSON (range `512`–`16000`, 8000 by default) and can end earlier, because the budget is measured on the finished document. `totalCount` counts every matching endpoint and `truncated` is `true` when more remain after this page: repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`, and every endpoint is reached page by page. `nextOffset` is `null` on the last page. Another `urlPattern` or `httpMethod`, or an edited project, answers `RESULT_CHANGED`; an `offset` above 0 without `expectedRevision` is refused as `INVALID_ARGUMENT`; one endpoint larger than `maxChars` answers `RESPONSE_TOO_LARGE`, naming the `maxChars` that fetches it. `nearestByPrefix` is served on the first page only, nearest routes first and as many as fit; `nearestByPrefixTruncated: true` says some were left out, and the key is absent otherwise.
- `fullPath` is the path the application serves. A mapping declared with a configuration placeholder, such as `@RequestMapping("${shop.receipts-path:/r}")`, is reported with the placeholder replaced by its value from the module's configuration files — an active profile over the profile-less file, production over test resources — else by its default; a placeholder with neither stays as written. `pathTemplate` then carries the endpoint path with mapping prefixes and values joined and normalised, before configuration placeholders are resolved — not a verbatim annotation string. The key is present only when the two differ, so an endpoint without a placeholder keeps its usual shape. The value is read from configuration files, not from a running application, so a profile or an environment variable can still override it at runtime. Placeholders are resolved for annotated controllers and OpenFeign clients, whose paths Spring resolves too; a JAX-RS, `@HttpExchange` or functional route is reported as declared.
- **An `@HttpExchange` client method is read as Spring reads it.** A composed annotation such as `@GetExchange`, or one of your own, contributes its `@AliasFor` defaults, the values set where it is used and the values fixed on its meta-annotation; a same-named attribute without `@AliasFor` counts only up to Spring Framework 6. A composed `@HttpExchange` on the interface is the prefix of its methods. From spring-web 6.1.4, Spring refuses to create a client whose method or interface carries two `@HttpExchange` annotations that differ in any attribute, so such a method is not listed, and an interface whose own annotations differ lists none of its methods. Before 6.1.4, and when the Spring version is unknown, the one annotation Spring reads is listed: a direct `@HttpExchange`, else the first declared composed one. A method with a value the IDE cannot read is listed from its declared values, as before.
- `line` is the line the handler's **name** is declared on, not the first line of its KDoc or Javadoc — the same line `explyt_trace_spring_call_chain` accepts and reports.
- **A URL is read three ways, and the first reading a route answers wins** — unless only catch-all routes (`/**`, or a `{*name}` capture of the rest of the path) answer it. A later reading answered by a specific route wins over it, so with a declared `/shop` context path `/shop/actuator/health` finds the health endpoint even when a root `/**` controller exists; the catch-all answer is kept only when no reading has a specific one:
  1. as written;
  2. under the **base path the application declares** — `server.servlet.context-path` followed by `spring.mvc.servlet.path` for a Spring MVC application, `spring.webflux.base-path` for a WebFlux one, with placeholders resolved. The URL has to start with it at a segment boundary, a longer base path is tried before a shorter one, and only the routes of a module that declares that very base path count — another application does not serve under it. The stripped part is reported as `basePath`, a declared fact;
  3. under a **guessed prefix** — a gateway prefix, or a context path set only in deployment configuration, which no route and no configuration file declares. Leading segments are dropped one at a time until a route answers, and the dropped part is reported as `assumedPrefix` — `"/ctx"` for the URL above. Treat it as a guess, not as a declared context path.

  Both are `null` when the path matched as written, and at most one of them is set. Three more rules keep a stripped prefix from inventing a match:
  - under a guessed prefix, a route counts only if it opens with the same **literal** segment as the rest of the URL — a route opening with a `{template}` would otherwise absorb whatever the dropped prefix left;
  - once a prefix is stripped, declared or guessed, only a whole-path match counts, never a substring — the fragment was cut by the tool, not typed by you;
  - the reading is settled by the path **before** the `httpMethod` filter applies, so a URL that exists only for another verb reports no match instead of dropping one more segment and answering a different URL.
- **When `endpoints` is empty**, no route answers the URL in any of the three readings. `nearestByPrefix` then lists the existing routes that share the longest leading path with it (in compact form — no `parameters`/`returnType`). It is read the way that shares the most, so a URL carrying a context path still gets its neighbourhood, and `basePath` or `assumedPrefix` names what was stripped for it. `sharedPrefix` names the shared path the way the routes declare it, with their `{templates}` rather than the values from your URL. That is the controller a new route belongs to and the conventions it has to follow, without a second call. A pattern that shares no leading segment with any route gets an empty `nearestByPrefix` and a `null` `sharedPrefix`.
- Parameters report `source` and `required` the way Spring binds and enforces them; see [`explyt_get_spring_endpoint_contract`](#explyt_get_spring_endpoint_contract) for the rules.
- **A Kotlin `suspend` handler is reported as declared.** Its compiled method takes one more, last parameter — the coroutine continuation `$completion` — and returns `Object`. Spring supplies the continuation itself and answers with the type the function declares. So `parameters` lists only the declared parameters, and `returnType` is the declared type: `org.springframework.http.ResponseEntity<com.example.api.dto.OrderResponse>` for `suspend fun create(…): ResponseEntity<OrderResponse>`, and `void` for a function returning `Unit`.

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
<summary>Example output for a deployed URL whose context path nothing declares (<code>https://shop.example.com/ctx/api/stores/42/orders/7/items?page=2</code>)</summary>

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

**Cost:** ~3–5 exploratory calls today → **1 call**.

**Test-source endpoints and inherited mappings.** An endpoint declared in a test source root (a probe controller in a test) is listed after every production endpoint and carries `testSource: true`; the key is absent otherwise. Two controllers inheriting the same mapping from a common base are both listed, each under its own class. Paths are project-relative; a module outside the project directory gets a `../` path, which every tool also accepts as input.

### `explyt_get_spring_http_endpoints`
Lists the HTTP endpoints of **one controller** (`controllerFilter`) or of the whole project.

**When to call it.** Before extending an existing controller: the listing shows its class-level prefix, its sibling routes and the parameter conventions a new route has to match — and a literal route that would compete with a `{template}` sibling for the same URL. With `compact=true`, for a first inventory of an API surface you do not know yet.

| Argument | Purpose |
|---|---|
| `controllerFilter` | Substring match on the controller class name. |
| `endpointType` | One of `SPRING_MVC` (annotated controllers of a servlet application, and Spring MVC functional routes), `SPRING_WEBFLUX` (annotated controllers of a reactive application, and WebFlux functional routes), `SPRING_JAX_RS`, `SPRING_HTTP_EXCHANGE`, `SPRING_OPEN_FEIGN` or `ACTUATOR` (see [Actuator endpoints](#actuator-endpoints)). Leave it empty for all. Matched case-insensitively; any other value, `SPRING_BOOT` and `OPENAPI` included, is rejected with an error naming the valid ones (see [Choice arguments](#choice-arguments)). |
| `offset` / `limit` | Page through a large project — `limit` is 500 by default and at most 2000; continue with `offset` = `nextOffset`. |
| `maxChars` | Budget of the whole compact JSON answer, `512`–`16000`, 16000 by default. |
| `expectedRevision` | The `revision` of the previous page, to keep continuing the same answer; a different one answers `RESULT_CHANGED`. Optional for this tool. |
| `compact` | Omit `parameters` and `returnType` from every entry. |

**Returns** `endpoints` (a per-endpoint summary: HTTP methods, full path, controller, method name, parameters, return type, file location, endpoint type, `consumes`/`produces` when the mapping declares media types or an Actuator operation answers with some, and `producesSource`, `exposed` and `access` on an Actuator record, plus `beanCondition` when its bean is inactive or undecidable — in the compact form too), `status`, `revision`, `totalCount` (how many matched the filters), `offset` (the index this page starts at), `truncated` (`true` when more matches remain after this page) and `nextOffset` (`null` on the last page), plus `limitations: ["CONDITIONS_NOT_EVALUATED"]` on every page while bean condition evaluation is disabled. Two handlers sharing a path and a verb are told apart by `consumes` and `produces`, not by their order. Parameters are extracted the same way as in [`explyt_get_spring_endpoint_contract`](#explyt_get_spring_endpoint_contract), so `source` and `required` follow the same rules, and a Kotlin `suspend` handler is reported without its continuation and with its declared return type. `fullPath` has configuration placeholders resolved, and `pathTemplate` carries the joined, normalised path before placeholder resolution only when it differs, exactly as in [`explyt_find_spring_endpoint`](#explyt_find_spring_endpoint) — in the compact form too. A page holds at most `limit` endpoints within `maxChars` and can end earlier, because the budget is measured on the finished document. When `truncated` is `true`, either narrow the result with the filters or repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`; another filter, another `compact` or an edited project answers `RESULT_CHANGED`, and one endpoint larger than `maxChars` answers `RESPONSE_TOO_LARGE`, naming the `maxChars` that fetches it. Endpoints come in a stable order, so pages never overlap: production before test sources, then by controller class, file and declaration position, path and HTTP methods, then application. The listing covers HTTP handlers only: endpoints declared in an OpenAPI document, message-broker listeners and event listeners are left out, although [`explyt_find_spring_endpoint`](#explyt_find_spring_endpoint) finds them. `@HttpExchange` client methods are listed by the same rules as there: merged composed values, and no row for a method or interface Spring cannot create a client for.

> **Reach for `compact` on the first call.** The `parameters` arrays are the bulk of the payload — on a 136-endpoint project the full form is roughly 120 KB of JSON, many pages at the default budget — and the filters cannot help you before you know which controllers exist. `compact` omits `parameters` and `returnType` (**absent**, not empty, so a projection is never mistaken for an endpoint that takes no parameters) and skips computing them, so it is faster as well as smaller. Then call `explyt_get_spring_endpoint_contract` on the handful of endpoints you actually care about.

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

### Choice arguments

The arguments that take one of a fixed set of values — `endpointType` of `explyt_get_spring_http_endpoints`, `httpMethod` of `explyt_find_spring_endpoint` and `explyt_get_spring_endpoint_contract`, and `beanType` and `source` of the bean tools — are trimmed and matched case-insensitively; where the argument is optional, an empty value means "no filter". **Any other value is rejected** with the valid values named, instead of being answered with nothing: an agent whose tool schema was read before a value was dropped would otherwise read an empty list as "this project has none". `SPRING_BOOT`, which the listing once advertised and which never matched anything, is rejected the same way rather than kept as an alias. A route that answers every HTTP method — one shown as `httpMethods: ["ALL"]` — matches any `httpMethod` filter value, so it is returned for every verb passed.

<details>
<summary>Example error (<code>endpointType = SPRING_BOOT</code>)</summary>

```text
Unknown endpointType 'SPRING_BOOT'. Valid values: SPRING_MVC, SPRING_HTTP_EXCHANGE, SPRING_JAX_RS, SPRING_WEBFLUX, SPRING_OPEN_FEIGN, ACTUATOR.
```
</details>

### Actuator endpoints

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

Each operation is one entry, under `management.endpoints.web.base-path` (`/actuator` by default) and its `path-mapping`, and like every other endpoint it can be found under the application's declared base path: with `server.servlet.context-path: /shop`, `https://shop.example.com/shop/actuator/health` resolves with `basePath: "/shop"`. A JMX-only endpoint has no URL and is not listed.

- **An operation's verb** is the one Boot maps it to: `GET` for `@ReadOperation`, `POST` for `@WriteOperation`, `DELETE` for `@DeleteOperation`; a `@Selector` argument adds a path segment, as in `/actuator/loggers/{name}`, and a last `@Selector(match = ALL_REMAINING)` captures the rest of the path, as in `/actuator/health/{*path}` — which answers `/actuator/health/db` and `/actuator/health/db/primary` alike.
- **A controller endpoint** — `@ControllerEndpoint` or `@RestControllerEndpoint` — declares its operations with `@GetMapping`/`@RequestMapping` methods. Each mapping method is its own record under the endpoint path, with the verbs its mapping declares, and points at the method.
- **An operation of a project `@EndpointWebExtension`** is listed under the endpoint the extension extends and points at the extension method. The extended endpoint is read as Boot discovers it: through a composed annotation, with an `@AliasFor` value or default taking precedence over the value fixed on the meta-annotation, and from an annotation declared on a superclass of the extension; a same-named attribute without `@AliasFor` counts only up to Spring Framework 6. An extension whose bean condition does not match, an inactive `@Profile` included, leaves the endpoint's operations as they are. It replaces the endpoint's own operation when both have the same verb, the same path — path variables compared by position, whatever their names — the same `produces` and the same request-body use, as Boot merges them; otherwise both are listed. A write operation reads a request body when it takes an argument that is not a `@Selector`, so an endpoint write operation taking a body and an extension one taking none stay two operations, which Boot tells apart by the consumed media type. An extension declared in test sources applies only to an endpoint declared in test sources. Web extensions shipped in libraries are not read.
- **An endpoint that declares no operation is not listed**, because Boot does not serve it: it answers 404 and has no link under `/actuator`. The same holds for a controller endpoint without mapping methods. A `@ServletEndpoint` is the exception: Boot serves it under its path for any verb, so it is listed with an empty verb list, which the endpoint tools show as `["ALL"]`, as they do for a controller's bare `@RequestMapping`.
- **`produces`** lists the media types Boot answers the operation with, and **`producesSource`** says where they come from:
  - `DECLARED` — the operation's `produces` or `producesFrom`, e.g. `text/plain;charset=UTF-8` for the text form of `/actuator/threaddump`;
  - `NONE` — a `void` (or `Unit`) operation, which answers without a body and so lists no media type;
  - `RESOURCE` — an operation returning a `Resource` or a `WebEndpointResponse<Resource>`: `application/octet-stream`;
  - `BOOT_DEFAULT` — any other operation: `application/vnd.spring-boot.actuator.v3+json`, `application/vnd.spring-boot.actuator.v2+json` and `application/json`;
  - `CUSTOM_ENDPOINT_MEDIA_TYPES` — the same defaults, but the application declares its own `EndpointMediaTypes` bean, whose types are not read and may differ.

  `producesSource` is present on Actuator operations only.
- **Parameters** are bound the way Boot's web operation mapping binds them: a `@Selector` argument is `PATH`, the other arguments of a `@WriteOperation` are `BODY` (fields of its JSON request body), those of a `@ReadOperation` or `@DeleteOperation` are `QUERY`, and an argument Boot supplies itself — the security context, `Principal`, the server namespace, a producible media type, the API version — is `FRAMEWORK`. An argument is `required: false` when it is nullable, as Boot decides it; `FRAMEWORK` arguments have `required: null`.

**`exposed` says whether the configuration publishes the endpoint over HTTP.** It is present on Actuator records only, and absent on every other endpoint:

- `EXPOSED` / `NOT_EXPOSED` — decided from `management.endpoints.web.exposure.include` and `exclude` the way Spring Boot does it: an id is exposed when it is included and not excluded, so an exclusion always wins; an empty `include` means the default set, which is `health` alone; `*` matches every id; ids are compared as Boot's `EndpointId` compares them, so `heap-dump` matches `heapdump`. The value may be a YAML list, a comma-separated string or indexed keys.
- `UNKNOWN` — the configuration holds an item the IDE cannot read, such as a placeholder no configuration file resolves. An id the readable items already decide keeps its answer; the ids they leave open are `UNKNOWN`.

**`access` says which requests the configuration grants.** It is present on Actuator records only, next to `exposed`, and is decided per operation:

1. `management.endpoint.<id>.access`, else the legacy `management.endpoint.<id>.enabled`;
2. else `management.endpoints.access.default`, else the legacy `management.endpoints.enabled-by-default`;
3. else the endpoint's own `@Endpoint(defaultAccess)` — `NONE` for the built-in `shutdown` and `heapdump`, `UNRESTRICTED` when the annotation leaves it out — or `NONE` for `enableByDefault = false` in Boot 3.x;
4. capped by `management.endpoints.access.max-permitted`, which defaults to `UNRESTRICTED`.

A legacy `enabled` value reads `true` as `UNRESTRICTED` and `false` as `NONE`; setting an `access` key together with its legacy twin makes Boot refuse to start, so that configuration reads `UNKNOWN`, as does a value the IDE cannot read. Under `READ_ONLY` Boot serves read operations alone, so a write or delete operation of that endpoint reads `NONE` while its read operations read `READ_ONLY`. Before Boot 3.4 there are no `access` keys, and only the legacy ones decide.

**Exposure and access are independent configuration gates, not proof of bean existence.** Provided the endpoint bean exists, Boot serves an operation only when it passes both: an exposed operation with `access: NONE` answers 404, and so does an unexposed one with `UNRESTRICTED`. With `exposure.include: "*"`, `shutdown` is `EXPOSED` and `NONE` at once until `management.endpoint.shutdown.access` grants it.

**`beanCondition` describes the bean separately.** In all three endpoint tools — find (including `nearestByPrefix`), list (compact and full), and contract — a project Actuator endpoint stays listed when a condition or an inactive `@Profile` excludes its bean, with `beanCondition: {state: INACTIVE, annotation, carrier, detail}` naming the excluding condition — `org.springframework.context.annotation.Profile` with the declared profile expressions in `detail` for a profile. An undecidable bean has `state: UNDECIDED` and `reasons` for every undecided condition; `annotation`, `carrier` and `detail` describe the first undecided condition. A project web extension whose condition cannot be decided is applied, and the endpoint's `beanCondition` then reads `UNDECIDED`, naming the extension. The key is absent for an active bean and when no verdict exists (including built-ins and non-Actuator endpoints). While bean condition evaluation is disabled in the settings only an inactive `@Profile` is reported, and every page of the three tools carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` in its envelope, as `explyt_get_spring_beans` does, so a missing `beanCondition` does not mean the bean is active. `exposed` and `access` describe configured exposure and access, not whether the bean exists.

**Nothing is hidden.** Exposure and access are read from configuration files, and a profile or an environment variable can change them at run time, so an endpoint that is not exposed or has no access is listed and found like any other — read `exposed` and `access` instead of concluding that the endpoint does not exist.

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

### `explyt_get_spring_endpoint_contract`
Returns the **full API contract** for one endpoint — ideal for backend/frontend integration work. Includes **every declared handler parameter** with its type, the **response schema as Jackson writes it, recursively expanded up to 3 levels** (see [Response schema](#response-schema)), the `produces`/`consumes` media types — always present here, empty when the mapping declares none, and read from a composed mapping annotation the way Spring merges it, `@AliasFor` defaults included — and the calls the handler makes on injected project beans (see [Service calls](#service-calls)). An [Actuator](#actuator-endpoints) contract also carries `producesSource`, `exposed` and `access`, plus `beanCondition` when its bean is inactive or undecidable.

Each parameter carries a `source` saying what binds it:

| `source` | Bound by | `name` and `required` |
|---|---|---|
| `PATH`, `QUERY`, `PART`, `BODY`, `HEADER`, `COOKIE`, `MODEL` | The matching Spring annotation. `PART` is a multipart part: a `@RequestPart`, or a `@RequestParam` of a `MultipartFile` or `Part` type in a servlet application. | `name` is the **wire** name, not the Java one — `@CookieValue("sid") String sessionId` is reported as `sid`. `required` is what the annotation declares, except for a `@RequestParam` (`QUERY`, or `PART` for a multipart value) and a `@RequestHeader` (`HEADER`): there it is `false` whenever Spring accepts a request without the value — a `defaultValue` (whatever `required` says), an `Optional`, a `@Nullable` parameter, a Kotlin nullable type or a Kotlin default value. `defaultValue` carries the declared default, `null` when there is none. |
| `QUERY`, `MODEL` without an annotation | Spring's own default for a parameter no annotation claims: `QUERY`, named after the parameter, when its type is simple, and `MODEL` — a form or query object bound field by field — for any other type, a `List` included. | `required` is `null`. |
| `FRAMEWORK` | The container, according to the servlet MVC or WebFlux resolver table below — not every framework type on the classpath. | `required` is `null`. |
| `UNKNOWN` | A parameter whose binding cannot be told: its type does not resolve, it carries an annotation a project-local `HandlerMethodArgumentResolver` may claim, or it is `HttpEntity`, `Pageable` or `Sort`. | `required` is `null`. |

> **`UNKNOWN` does not mean "ignore this".** It means the parameter exists and its wire format has to be read from the source. This matters for auditing: a parameter that is simply *missing* from a contract is indistinguishable from one that was never declared, and those have opposite meanings when the parameter is the one carrying authorization. Every declared parameter is now listed, so absence is real absence.
>
> `Pageable`, `Sort` and `HttpEntity` are reported as `UNKNOWN` rather than `FRAMEWORK` on purpose: Spring resolves them, but they carry a client-visible wire format (`?page=&size=&sort=`, the request body), and calling them framework-supplied would suggest there is nothing to send.

`required` is `null` wherever nothing declares it, rather than defaulting to a plausible-looking `true` or `false`.

**An unannotated parameter not claimed by the type-based rules below follows Spring’s default binding** — the tail of the resolver chain is the same on servlet MVC and WebFlux. A type is simple as Spring's `BeanUtils.isSimpleProperty` defines it: a primitive or its wrapper; `Enum`, `CharSequence`, `Number`, `Date`, `Temporal`, `ZoneId`, `TimeZone`, `File`, `Path`, `Charset`, `Currency` or `InetAddress` and their subtypes; exactly `URI`, `URL`, `UUID`, `Locale`, `Pattern` or `Class`; or an array of any of these. `Optional<T>` is read as `T`. So `int page` and `String[] tags` are `QUERY`, while `OrderFilter filter` and `List<String> tags` are `MODEL`. Validation, formatting and nullability annotations (`@Valid`, `@DateTimeFormat`, `@Nullable`, …) leave the default in place; any other annotation makes the parameter `UNKNOWN`, since a custom resolver may claim it. A project `HandlerMethodArgumentResolver` registered for a type can still claim a `QUERY` or `MODEL` parameter.

**Framework-supplied means a resolver accepts this type on this stack.** Subtypes are accepted only where Spring accepts them; exact-type rules do not automatically include subclasses.

| Stack | Resolver classification |
|---|---|
| Servlet MVC | `WebRequest`, `ServletRequest`/`ServletResponse`, `MultipartRequest`, `HttpSession`, `PushBuilder`, `Principal`, streams/readers/writers, `Model`, `RedirectAttributes` and `Errors` accept subtypes as `FRAMEWORK`. `HttpMethod`, `Locale`, `TimeZone`, `ZoneId` and `ServletUriComponentsBuilder` require an exact type. |
| WebFlux | `ServerWebExchange`, reactive `ServerHttpRequest`/`ServerHttpResponse`, `WebSession`, `Principal`, `Errors` and `Model` accept subtypes as `FRAMEWORK`. `HttpMethod`, `Locale`, `TimeZone`, `ZoneId` and `UriBuilder` require an exact type. Servlet request/session/response types are not framework-supplied on this stack: a resolved, otherwise unclaimed complex type falls to `MODEL`. `ModelMap` and its subtypes are `UNKNOWN`. |
| Both | Exact `SessionStatus` and `UriComponentsBuilder` are `FRAMEWORK`; Spring 7’s exact `SemanticApiVersionParser.Version` is too, including `Optional<Version>`. WebFlux also accepts a reactive adapter wrapper around `WebSession`, `Principal` or `Errors`, such as `Mono<WebSession>`. |

An unannotated servlet multipart `Part` is `PART`, not `FRAMEWORK`; outside a known servlet stack it is `UNKNOWN`. Exact-type rules matter: `SimpleTimeZone` and `ZoneOffset` fall through to simple-value `QUERY`, not `FRAMEWORK`.

**Map arguments require no runtime-visible parameter annotation.** On servlet MVC, exact `Map` and `ModelMap` subtypes are `FRAMEWORK`, but a plain `HashMap` falls to `MODEL`. On WebFlux, `Map` subtypes other than `ModelMap` are `FRAMEWORK`, including `HashMap`. A runtime-retained annotation applicable to a parameter prevents this Map rule: `@Valid Map` falls to `MODEL`, and `@MatrixVariable Map` is `UNKNOWN`. JSpecify type-use nullness and Lombok class-retained nullness do not count as runtime parameter annotations; Kotlin’s synthetic nullness does not disqualify a plain Map either.

**A mapping declared on an implemented interface** is served by the controller method that overrides it, so the contract points at that override. Its bindings are read the way Spring's `AnnotatedMethod` reads them: a parameter annotation declared on the interface method — `@RequestPart`, `@CookieValue("sid")` under its wire name, or an annotation a custom resolver may claim, which makes the parameter `UNKNOWN` — counts as if written on the override, and `consumes`/`produces` come from the interface's mapping.

**`type` is the declared type.** A primitive parameter is reported as `int`, not `java.lang.Integer`: only the wrapper may be absent from a request.

**Servlet or reactive is decided the way Spring Boot decides it.** A `@RequestParam MultipartFile file` binds a multipart part only in a servlet application, so `PART` depends on the web stack. A module is a servlet application whenever `DispatcherServlet` is on its classpath — also when WebFlux is there too, as it often is only for `WebClient` — which is the order of Boot's `WebApplicationType.deduce()`. Only `DispatcherHandler` without `DispatcherServlet` makes it reactive, and there the same parameter is `QUERY`. The `spring.main.web-application-type` property is not read.

A **Kotlin `suspend` handler** is read through its declaration: the coroutine continuation `$completion`, which the compiled method takes as one more parameter and which Spring supplies itself, is not listed, and `returnType` and `responseSchema` describe the type the function declares instead of `Object` — `void` for `Unit`.

An OpenFeign client method whose `@RequestMapping` names no `method` is listed with `httpMethods: ["GET"]`, the verb Feign sends for it.

A Kotlin two-argument `path("/x", handler)` route is listed with `httpMethods: ["ALL"]`, and its contract includes the handler as a `serviceCalls` entry. A call-chain trace started at that route reports `ALL /x`, and its `testUrlReferences` list the test requests to `/x` of every HTTP method. A Kotlin router DSL route written as a bare path string, `"/x" { handler }`, or on a `String` constant, `ITEMS { handler }`, is listed with `httpMethods: ["ALL"]` too. A functional route nested under a verb predicate — `PUT("/a").nest { }`, `nest(RequestPredicates.PUT("/a"), …)`, a `method(PUT)` or `methods(PUT, POST)` nest — is listed only with the verbs Spring serves for it: a route answering any verb takes the nest's verbs instead of `ALL`, a route of another verb is not listed at all, and nested verb predicates narrow each other. A verb argument the IDE cannot read restricts nothing.

> **Why `required` follows Spring rather than the attribute.** `@RequestParam(required = true, defaultValue = "7d")` reads as mandatory, but Spring fills in `7d` and never rejects the request. A client or an OpenAPI description generated from `required: true` would make a caller send a value the endpoint does not need.

**Returns** the same `{ status, basePath, assumedPrefix, sharedPrefix, nearestByPrefix, revision, totalCount, offset, truncated, nextOffset, endpoints }` object as `explyt_find_spring_endpoint`, with a contract in place of each endpoint, paged the same way; a contract is large, so `maxChars` defaults to 16000 here. A deployed URL is read the same three ways, so the URL of a failing request can be inspected as it was sent: `basePath` names a context path the configuration declares, `assumedPrefix` a guessed one. `fullPath` and `pathTemplate` follow the same rules too. If several routes match, the most specific path comes first; handlers that share a path and differ only in `consumes`/`produces` are told apart by the `consumes` and `produces` of each record, and the request's `Content-Type` and `Accept` decide between them. If none match, `nearestByPrefix` names the routes around the pattern.

`contractStatus` is `COMPLETE` when a handler method declares the endpoint, and `PARTIAL` for a functional route (`coRouter`, `router`, `RouterFunctions.route`) or an endpoint declared in an OpenAPI document, which have no handler signature. A `PARTIAL` contract reports what the declaration states — the path, the verb, the declaring element, the handler function it delegates to (as the one entry of `serviceCalls`) and the path variables its URL template names — and `contractUnavailableReason` says where the rest has to be read. Its empty `parameters` mean "not declared here", never "the endpoint takes nothing".

#### Response schema

`responseSchema` describes the value **as Jackson writes it to the wire**, not as the class stores it. A client generated from the stored fields would expect the wrong shape.

- A DTO is `{ className, fields }`, and each field is `{ name, type, nullable, nested }`, with `nested` the field's own schema up to three levels (each field uses one level; a container keeps the current level).
- **A Java bean is described by what Jackson writes:** its public getters — `getX`, or `isX` returning `boolean` — under Jackson's default property naming, which lower-cases the whole leading run of capitals (`getVetList` → `vetList`, `getURL` → `url`), plus its public fields. In bean-property reading, a private field without a getter is not listed, and a field named differently from its getter is listed under the getter's name. An annotation on the getter or on a same-name eligible field applies to the property. A project Java class with no visible bean properties falls back to field reading, for example for accessors generated by an annotation processor the IDE does not model. A library Java bean never falls back to private fields; records, Kotlin classes and project interfaces keep their own readers.
- `transient` fields, enabled `@JsonIgnore` members and fields declared by a `java.*` class are left out of the schema; public bean getters are read separately.
- A member renamed with `@JsonProperty("order_id")` is listed under that wire name, and `declaredName` carries the name it is declared with. The key is present only when the two differ. The annotation is read from the Java field or getter, a Kotlin `@get:` getter, or the constructor parameter that declares a Kotlin property.
- **The naming strategy a project declares renames the rest.** A field without `@JsonProperty` takes the name Jackson's strategy gives it, translated the way Jackson translates it — in snake case `orderId` is `order_id` and `URLValue` is `urlvalue`. The strategy comes from `@JsonNaming` on the class or a superclass, else from `spring.jackson.property-naming-strategy` in the module's configuration, which also applies to nested classes that declare no `@JsonNaming` of their own; `@JsonProperty` always wins. The schema of a renamed class reports `namingStrategy` — a `PropertyNamingStrategies` constant such as `SNAKE_CASE` — and `namingStrategySource` — `@JsonNaming` or `spring.jackson.property-naming-strategy`. A strategy class the tool cannot translate, such as a project's own, is reported as `UNKNOWN` and leaves the names as declared. **A strategy set in code is not read yet.** A mapper, mapper-builder or builder-customizer bean declared in the project's production sources makes the configured strategy `UNKNOWN`, with `namingStrategySource` naming that declaration (and the property it may override); names stay as declared unless `@JsonProperty` or a class-level `@JsonNaming` supplies them.
- **`nullable`** is `false` for a primitive, a Kotlin non-null type or a `@NotNull`-family annotation; `true` for a Kotlin `T?` or a `@Nullable`-family annotation; and `null` — unknown — for an unannotated Java reference, which a client must not read as a guarantee either way.
- **An enum has no `fields`**, because Jackson writes it as a value, not as an object:
  - without annotations, `enumValues` lists what is written for each constant — its name, or the value of a `@JsonProperty` on that constant;
  - with a `@JsonValue` method, field or Kotlin property, `jsonValue` names that member and `valueType` its type. The values are computed in code, so `enumValues` is deliberately absent rather than guessed. `enumConstants` lists the Java constant names, so a client knows how many variants there are — they are **not** the wire values. A plain enum has no `enumConstants`: its `enumValues` already are the wire values.
  - a naming strategy does not rename enum values: Jackson writes the constant, not a property.
- **A non-generic library class is described like a project DTO**, for example Actuator `LoggersEndpoint.LoggersDescriptor` or Spring `ProblemDetail`, subject to the omissions below. A library Java bean exposes only public getters and public fields, not a fallback through private fields.
- **A container is described by its payload, its first type argument:** library `java.`/`kotlin.` types, generic `org.springframework.` types such as `ResponseEntity<T>`, and Reactor `Mono`/`Flux` and Kotlin `Flow`. Spring Data `Page`/`Slice` are exceptions described by their wire envelopes below. Types such as `String` or `Instant` without a type argument have no schema of their own. A class declared in the project is never a container, even under `org.springframework.`.
- **Spring Data `Page` and `Slice` describe the wire envelope**, with `content` carrying the element schema, rather than reducing the response to its element type:
  - `wireShape: PAGE_DIRECT` has the 11 `PageImpl` keys: `content`, `pageable`, `totalPages`, `totalElements`, `last`, `size`, `number`, `sort`, `numberOfElements`, `first`, `empty`. Nested `pageable` describes `pageNumber`, `pageSize`, `sort`, `offset`, `paged`, `unpaged`; nested `sort` describes `empty`, `sorted`, `unsorted`, within the schema depth limit.
  - `wireShape: PAGED_MODEL` describes `{content, page: {size, number, totalElements, totalPages}}` under `VIA_DTO`, and for a handler that declares Spring Data's `PagedModel<T>` (`org.springframework.data.web.PagedModel`) as its response in any mode, with `wireShapeSource: DECLARED_TYPE`. Spring HATEOAS `PagedModel` is not described this way.
  - `wireShape: SLICE_DIRECT` describes the direct slice envelope: the same keys as `PAGE_DIRECT` without `totalElements` and `totalPages`.
  - `wireShapeSource` names where the page mode was read: `DECLARED_TYPE` for a declared `PagedModel<T>`, `@EnableSpringDataWebSupport on <class>`, `spring.data.web.pageable.serialization-mode`, `DEFAULT`, or `UNKNOWN`. On a servlet application, a production `@EnableSpringDataWebSupport` overrides the property; if several declare a mode, any `VIA_DTO` wins, else any unreadable one makes the source `UNKNOWN`. A class carrying a composed annotation meta-annotated with `@EnableSpringDataWebSupport` counts as declaring it, and the mode is read from the attributes set where the composed annotation is used. The source is `UNKNOWN` when a composed annotation on the way declares its own `pageSerializationMode` without `@AliasFor`, or declares an alias of the mode that neither its use site nor any annotation above it sets: Spring Data versions read such defaults differently. Otherwise the property is read with the same profile and placeholder rules as `@ConditionalOnProperty`; parsing ignores case and non-alphanumeric separators, and a blank value is Boot's `DIRECT` default with source `DEFAULT`. On WebFlux the property is ignored, and the annotation makes the mode `UNKNOWN`. An unreadable mode reports `UNKNOWN` with the `PAGE_DIRECT` shape, not a guarantee of the runtime shape. Slices have no page-mode source.
  - `wireShapeAssumed: true` marks a declared `Page` or `Slice` taken for `PageImpl` or `SliceImpl`, and the nested `pageable` schema, since `Pageable.unpaged()` writes the string `INSTANCE` instead. The flag is absent when that assumption is not made.
  - `VIA_DTO` also wraps `PageImpl` subclasses, removing their extra getters from the response; otherwise they keep `PAGE_DIRECT` under their own class name, with their own getters after the page keys. Custom implementations of `Page` and `SliceImpl` subclasses stay direct; a declared `Page` cannot reveal a custom runtime implementation. The remaining limitations, such as page-mode configuration declared in a library jar or in another application module, are tracked in [#639](https://github.com/explyt/spring-plugin/issues/639).
- **Polymorphic project types describe their Jackson variants.** An abstract, interface, sealed or `@JsonSubTypes` type carries `polymorphic: true`. When `@JsonTypeInfo` applies, `discriminator` has `use`, `include` and `property`; `property` is omitted for `WRAPPER_OBJECT` and `WRAPPER_ARRAY`, while `include` and `property` are omitted for `DEDUCTION`, and `NONE` produces no discriminator. A subtype annotation with `use = NONE` overrides inherited type information. `variants` lists known Kotlin sealed subclasses and `@JsonSubTypes` entries with their Jackson `typeId`; Java `permits` subclasses are not listed. Variants beyond the three-level schema depth are stubs with `className`, `typeId` and `schemaOmitted: DEPTH_LIMIT`. For example, a sealed `Payment` response can expose its wire variants as follows:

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

- **An omitted library object schema keeps `className` and reports `schemaOmitted`, with no `fields`.** After container unwrapping and enum handling, the first applicable reason wins in this evaluation order:
  1. `LIBRARY_INFRASTRUCTURE` — a rendered, streamed or bound Spring type: `ModelAndView`, `View`, `Rendering`, `Resource`, `StreamingResponseBody`, `ResponseBodyEmitter` (including `SseEmitter`), `Model` or `ModelMap`.
  2. `JSON_TREE` — a Jackson 2 or Jackson 3 `JsonNode` tree rather than a bean.
  3. `CUSTOM_SERIALIZATION` — a Jackson self-serializing type, a class with `@JsonSerialize` or `@JsonFormat`, or a type with an enabled `@JsonValue` method.
  4. `MAP_TYPE` — a `Map` or `MultiValueMap` subtype, whose entries are not bean properties.
  5. `COLLECTION_TYPE` — an `Iterable` subtype, whose elements are not bean properties.
  6. `ABSTRACT_TYPE` — an interface or abstract library class whose concrete wire shape is unknown.
  7. `NO_VISIBLE_PROPERTIES` — none of the above applies, but reading its visible properties produces no fields.
- **`ProblemDetail` has the five RFC 9457 members** — `type`, `title`, `status`, `detail` and `instance` — plus `additionalProperties: true`. Spring's Jackson mixin writes its extension-map entries alongside those members: there is **no `properties` field** in the schema. This flag is currently modeled for `ProblemDetail`, not arbitrary `@JsonAnyGetter` declarations.

In short, the contract tool describes:

> a non-generic library class such as an Actuator descriptor is expanded like a project DTO, and a library object type that is not carries 'schemaOmitted': LIBRARY_INFRASTRUCTURE, JSON_TREE, CUSTOM_SERIALIZATION, MAP_TYPE, COLLECTION_TYPE, ABSTRACT_TYPE or NO_VISIBLE_PROPERTIES; 'additionalProperties': true when a @JsonAnyGetter map, such as ProblemDetail's, is written next to the fields; a Spring Data Page or Slice is described as Spring Data writes it, with `wireShape`, the page mode in `wireShapeSource`, and `wireShapeAssumed: true` when a declared Page or Slice is taken for PageImpl or SliceImpl, and on the pageable schema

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

`@JsonNaming` turns `placedAt` into `placed_at`; `@JsonProperty("id")` wins over it for `orderId`, and the single-word `status` and `channel` read the same in snake case. On the wire, `status` is `"PAID"`, `"SHIPPED"` or `"on_hold"` — the strategy does not rename enum values — and `channel` is `"web"` or `"in-store"`. Those last two values are computed by `wireName`, so the schema names the member instead of listing them, and `enumConstants` names the two constants behind them.
</details>

**An application-configured mapper makes the naming unknown.** When the application's production sources declare an `ObjectMapper`, a mapper builder or a builder customizer bean, Boot yields to it and what it sets is not read: `namingStrategy` is `UNKNOWN` and `namingStrategySource` names that declaration.

#### Service calls

`serviceCalls` lists **every call the handler makes on an injected project bean, in source order**, one entry per callee and call line. Each entry has the `target` method, the `filePath` and `line` of the target's declaration, and `callLine`, the line of the call in the handler. Calls into the JDK, Kotlin and Spring libraries are never listed. **Project code is decided by where the callee is declared, not by its package:** a method declared in the project's sources is listed whatever its package, so a project under `org.springframework.` keeps its service calls, while a method a library declares on a type of its own, such as `toString`, is not. A handler commonly resolves a tenant, checks access or normalises an argument through another bean before it calls the service, so the list shows all of them in the order they happen.

- **A repository method the bean's interface inherits is listed**, named after the bean's type — `OwnerRepository.save` for a `save` that `OwnerRepository` inherits from `CrudRepository`. Its declaration lives in the Spring Data jar, so the entry has `filePath: null` and names the jar in `library`.
- **Calls made inside the handler's own helper methods are listed** where the helper makes them, in source order, so a handler that delegates to a private method of its controller does not hide its service calls.
- **A target is named as the source declares it:** a companion-object member after its outer class — `com.example.domain.VmId.parse`, not `VmId.Companion.parse` — and a Kotlin `internal` function without its JVM `$module` suffix. The handler entry of a functional route's `PARTIAL` contract is named the same way.
- **A call the IDE cannot resolve is still listed** — its library jar is not downloaded, or the method does not exist. It carries `resolved: false`, a `target` named after the declared type of the injected bean, and null `filePath` and `line`; the key is absent on every resolved call.

> "…a repository method the bean's interface inherits, named after the bean's type like 'OwnerRepository.save', and a call made inside the handler's own helper methods, listed where the helper makes it - in source order… A call on an injected bean whose method the IDE cannot resolve - a missing jar or a method that does not exist - is still listed, with 'resolved': false, a 'target' named after the declared type of the bean and null 'filePath' and 'line'; the key is absent on every resolved call."

`serviceCall` is the first entry of `serviceCalls`, kept for callers that read only it. It is often such a guard or resolver rather than the service that handles the request. To follow a request through the layers — including the calls the service makes in turn — call [`explyt_trace_spring_call_chain`](#explyt_trace_spring_call_chain) on the handler.

**A call through a local copy of an injected bean is listed too.** Kotlin code commonly copies a nullable bean into a local `val` to smart-cast it. A local counts as the bean when it can never hold anything else — a Kotlin `val`, or a Java local that is `final` or never written after its initializer. Its initializer is read through parentheses, a cast, `!!`, `requireNotNull`/`checkNotNull`/`Objects.requireNonNull`, and an elvis whose right side leaves the scope (`throw`, `return`, `error(…)`, `TODO()`). A `var`, a reassigned Java local, or `x ?: Default()`, which can hold either side, is not a copy. "Source order" is the order the handler is walked in: an outer call comes before the calls and references in its arguments. [`explyt_trace_spring_call_chain`](#explyt_trace_spring_call_chain) follows the same rule, so a library call on a copied injected dependency is an `EXTERNAL` leaf there.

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
<summary>Example output (abridged)</summary>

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
  - a library method called on an injected dependency, or on a local copy of one (see [Service calls](#service-calls)), e.g. `JdbcTemplate.queryForList` or `KafkaTemplate.send` — calls on an injected JDK or Kotlin type, such as a `Clock`, stay out;
  - a method the framework implements for a project interface, such as a Spring Data repository method. A query method declared in the repository and one inherited from `CrudRepository` look the same, named after the project repository: `OrderRepository.findById`.
- **A method passed as a callable reference is a call.** `input.use(validator::validate)`, `orders.forEach(orderStore::save)` or `names.map(this::normalize)` is listed in `callsInto` at the reference's line, with the same `kind` a written-out call would have. A reference qualified by a type is followed when it reaches a project method — `lines.map(OrderLine::render)` is a `PROJECT` call — and left out like any library call otherwise, as `String::trim` is. Property references (`OrderLine::label`) and constructor references (`::OrderLine`) are not calls.
- **A trace can start at a functional route.** Given a line that registers a route of `coRouter`, `router` or `RouterFunctions.route()` in a `@Bean` factory, the trace starts at the referenced handler method, or at the factory with only the route lambda's calls. The starting node carries `route`, such as `"GET /api/orders"`, including readable enclosing Kotlin `nest` prefixes. A Kotlin two-argument `path("/x", handler)` route reads `"ALL /x"` and lists test requests of every HTTP method in `testUrlReferences`; a method-specific route lists only requests of its own methods. Under a verb predicate a route reads the verbs Spring serves for it — `"PUT /a/b"` for a route answering any verb under `PUT("/a").nest { }`, several joined with `|`, such as `"PUT|POST /a/b"` under a `methods(PUT, POST)` nest — and lists only test requests of those verbs; a route Spring never serves, such as a `POST` route under a `PUT` nest, has neither `route` nor `testUrlReferences`. A Java builder route nested under `path()` or `nest()` reads its composed route, such as `"GET /a/x"`, and lists the test requests to that path in `testUrlReferences`; a builder route outside the chain the `@Bean` factory returns is not composed this way. A route under an unreadable Kotlin prefix has neither `route` nor `testUrlReferences`.
- **Interfaces are followed to their implementations.** A call written against an interface or an abstract method is followed to every implementation in the project, and `via` names the method it was written against.
- **`depth` counts calls into other classes** (default 3, at most 10). A call to the same class, a supertype, an enclosing or nested class such as a companion, or a top-level function of the same file is still the same unit of code: it costs nothing, and the method it reaches carries `reachedBy: INTERNAL`.
- **The chain is capped at 50 methods**; `chainLimitReached` is `true` when reachable methods were left out.

| Argument | Purpose |
|---|---|
| `filePath` | The project-relative source file of the starting method. |
| `line` | Any line of the starting method. A line that belongs to no method is refused with the nearest method declarations in that file. |
| `depth` | How many calls into other classes to follow — 3 by default; values outside 1–10 are clamped. |
| `includeTests` | Whether to search the tests that depend on each traced method — `true` by default. |
| `offset` / `limit` / `maxChars` / `expectedRevision` | Page through a long chain; see **Budget and paging** below. |

**`includeTests: true`** (the default) is the key option: it tells the agent which tests a change to each traced method breaks, so it updates every `mock { on { … } }` / `verify(repo).…(…)` up front and avoids the "edit → compile → fail → fix → repeat" cycle.

- `testReferences`, on **every node**: the test files and lines that refer to the method itself (`via: null`), or to the interface or abstract method a call reached it through (`via` names that method). A test that mocks an interface-typed bean holds the second kind. A line already found directly is not listed again through the interface. The test sources searched are those of the starting method's module and of the modules that depend on it.
- `testUrlReferences`, on the **starting node only**: the test requests whose URL addresses the endpoint the starting method handles — the same requests the endpoint gutter's "Navigate To Endpoint Usage" lists, see [which test requests count](Spring-Web-&-OpenApi-rest-client#test-requests-count-as-endpoint-usages):
  - **MockMvc** requests, to any host: MockMvc dispatches inside the JVM, so a host such as `http://brand-a.example` only becomes the request's server name;
  - **WebTestClient**, `java.net.http`, `RestTemplate`, `TestRestTemplate` and `RestClient` requests to this machine only — a relative path, or an absolute URL naming `localhost`, `127.0.0.1`, `0.0.0.0` or `[::1]` with any port. A request to another host is a call to another service.

  A path under the base path the application declares counts too, and the URL may be built from a string template, a concatenation or `URI.create(...)`. A URL assembled inside a test's own helper from a parameter is not detected. `endpointPath` is the route as the endpoint declares it, not the literal URL the test sends. It is an empty list when the starting method handles no endpoint. A URL match is weaker evidence than a resolved reference, which is why it has a field of its own.
- **A request is listed once.** A request listed in `testUrlReferences` is not repeated in that node's `testReferences`, even when a URL reference on it resolves to the handler — the bundled JetBrains Spring MVC plugin of IntelliJ IDEA Ultimate puts one on a MockMvc URL string. A direct call of the handler, such as `controller.create(…)`, stays in `testReferences`, even on the same line as a request.
- **Absent means "not requested", empty means "none found".** With `includeTests: false` both keys are absent from every node; with `includeTests: true` an empty list means that no test was found.

**Budget and paging.** The answer is `{ status, chainLimitReached, revision, totalCount, offset, truncated, nextOffset, chain }`. A page holds at most `limit` nodes (20 by default, range `1`–`50`) within `maxChars` of compact JSON (8000 by default, range `512`–`16000`), measured on the finished document, so a page can end before `limit` is reached. The chain is built once per call, and test references are searched only for the nodes a page attempts to serve. When `truncated` is `true`, repeat the call with `offset` = `nextOffset` and `expectedRevision` = `revision`: the pages together serve every node once, and a `node` id on one page refers to the same chain on another. `revision` fingerprints the PSI state and the normalized query — `filePath`, `line`, `depth` and `includeTests` — so a code change or another query between pages is answered with `RESULT_CHANGED` instead of a slice of a different chain; `limit` and `maxChars` may change freely between pages. A negative `offset`, a `limit` or `maxChars` out of range, or an `offset` above 0 without `expectedRevision` is refused as `INVALID_ARGUMENT`. A single node too large for the budget is answered with `RESPONSE_TOO_LARGE`, which names the `maxChars` that would fetch it.

> **Shape change.** Earlier builds answered `{ chain, truncated, testReferences }`: `truncated` flagged the 50-method cap, and the test references were listed once for the whole chain. The cap is now `chainLimitReached`, `truncated` belongs to the page, and the test references sit on each node.

<details>
<summary>Example output (abridged)</summary>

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
</details>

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

Each `chain` node carries:

- `id` — its position in the chain;
- `layer` — the stereotype of its class;
- `reachedBy` — `INTERNAL` for a helper of the class that called it, `PROJECT` for a method reached from another class, `null` for the method the trace started from;
- `className`, `methodName`, `filePath` and `line` — the method name is the one in the source, so a Kotlin `internal` function appears as `itemsSql`, not as the JVM's `itemsSql$module_name`, `line` is the line of that name, and the class of a Kotlin companion member is its outer class — `com.example.domain.VmId`, not `com.example.domain.VmId.Companion`;
- `parameters` — as declared: no `$this$…` receiver of an extension function, no `$completion` of a `suspend` function;
- `receiver` — on an extension function only, its receiver type as written in the source: `BillingAccount`, `T`, `String?`;
- `aop` — the annotations Spring applies through a proxy: `@Transactional` (Spring's, or `jakarta.transaction`/`javax.transaction`), `@Async`, `@Cacheable`, `@CachePut`, `@CacheEvict`, `@CacheConfig` and `@Caching`, declared on the method (`declaredOn: METHOD`) or on its class (`declaredOn: CLASS`), the method's own first. A project annotation meta-annotated with one of them is reported as the annotation it stands for. An empty list means none is declared. **A self-invocation bypasses the proxy:** when a node is reached through a call of `kind: INTERNAL` — `reachedBy: INTERNAL` — its `aop` annotations do not take effect for that call;
- `callsInto` — every call the method makes, including a method passed as a callable reference:
  - `target` — the class and method it reaches, a companion-object member named after its outer class (`VmId.parse`);
  - `kind` — `INTERNAL`, `PROJECT` or `EXTERNAL`;
  - `line` — the line of the **call itself**, where a new argument is threaded through;
  - `node` — the `id` of the chain node it reaches, `null` for an `EXTERNAL` call or a method the trace did not expand;
  - `via` — the interface method it was written against;
- `testReferences` and `testUrlReferences` — see `includeTests` above;
- `route` — on the starting node of a trace started at a functional route, its verb and path; `ALL /x` for a Kotlin two-argument `path("/x", handler)` route that no verb predicate encloses; the verbs Spring serves joined with `|`, such as `PUT|POST /a/b`, for a route served for several methods; absent otherwise, and for a route Spring never serves. `testUrlReferences` is absent on a trace started at a route only when the route's path or methods cannot be read, or when Spring never serves the route.

Methods are listed in the order they were expanded, nearest first, so a helper appears right after its caller.

---

**Depth, accessors and unresolved calls.** `depth` counts calls into other classes from the starting method: `depth: 1` reaches the methods its calls into other classes land in and stops there. A call to a trivial accessor of a project class — a getter or setter that only reads or writes a field, a Kotlin default accessor, or an ordinary Lombok-generated getter or setter — carries `accessor: true`: it is listed, not followed, and not counted against the 50-method limit. A generated member with no source range is reported on the line of the field it was generated from, rather than line 1. A getter generated with `@Getter(lazy = true)` and a method generated for a `@lombok.experimental.Delegate` field are traced like any other project method, not marked `accessor`. A call on an injected dependency the IDE cannot resolve (its jar is not downloaded, or the method does not exist) is listed as an `EXTERNAL` leaf named after the declared type with `resolved: false`; the key is absent on resolved calls.

## Data model

### `explyt_get_spring_data_entities`
**Pick an entity from an inventory, then ask for its schema.** Answers in two steps: by default a compact list of the project's JPA `@Entity` classes (`jakarta.persistence` and `javax.persistence` alike) carrying only what you need to choose one, and — with `includeDetails: true` — that entity's columns, relationships and indexes.

**When to call it.** Before writing a query, a migration, a DTO or a projection, and before adding a field to an entity.

**Problem it solves.** A column whose name differs from its field, and a relationship's owning side, are exactly what a query written from the Java field names gets wrong. `search_for_text("@Entity")` returns raw lines, and each file then has to be read to recover the table name, the columns and the wiring.

> **Breaking change.** This tool used to answer with a bare array of fully expanded entities. It now answers `{status, revision, totalCount, offset, truncated, nextOffset, entities}`, and a listing record no longer carries `fields`/`indexes` unless you ask. A client that indexed the old top-level array has to read `entities` instead.

**The inventory carries** `name`, `className`, `tableName` (from `@Table`, then `@Entity(name=…)`, then the class name) and the source location as `filePath`/`line` — enough to select an entity without expanding any schema. A listing record has **no** `fields` and **no** `indexes` key at all, so "not requested" can never be read as "this entity has none".

**Details add** `fields` — each with `column`, `type`, `primaryKey` (`@Id`, `@EmbeddedId`, a `@MapsId` association), `nullable`, and, for an association, `relationship` (`ONE_TO_ONE`, `ONE_TO_MANY`, `MANY_TO_ONE`, `MANY_TO_MANY`) with its `joinColumn`/`mappedBy` and, when the field declares `@JoinTable`, `joinTable` — and `indexes` from `@Table(indexes = […])`. `nullable` is **absent** for a field the owner table has no column for: a to-many association, an `@ElementCollection` and the inverse side of a one-to-one (`mappedBy`). `joinTable` is `{ name, joinColumns, inverseJoinColumns }`, each column `{ name }`, in declaration order; it appears only on a relationship that declares `@JoinTable` — next to `mappedBy` when both are written — and a default join table name is not computed. `nullable` describes the mapped column, not whether the property can hold null before persistence; the rules below cover keys, associations, primitive properties and `@Basic`. `static`, `transient` and `@Transient` fields are left out. An entity that genuinely declares no index keeps `"indexes": []`.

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
        { "name": "id", "type": "java.lang.Long", "column": "id", "primaryKey": true, "nullable": false,
          "relationship": null, "joinColumn": null, "mappedBy": null },
        { "name": "reference", "type": "java.lang.String", "column": "reference", "primaryKey": false, "nullable": false,
          "relationship": null, "joinColumn": null, "mappedBy": null },
        { "name": "demo", "type": "com.example.domain.DemoEntity", "column": null, "primaryKey": false, "nullable": true,
          "relationship": "MANY_TO_ONE", "joinColumn": "demo_id", "mappedBy": null },
        { "name": "tags", "type": "java.util.Set<com.example.domain.Tag>", "column": null, "primaryKey": false,
          "relationship": "MANY_TO_MANY", "joinColumn": null, "mappedBy": null,
          "joinTable": { "name": "order_tags", "joinColumns": [{ "name": "order_id" }], "inverseJoinColumns": [{ "name": "tag_id" }] } }
      ],
      "indexes": [
        { "name": "ix_orders_placed_at", "columns": ["placed_at"], "unique": false },
        { "name": "ux_orders_reference", "columns": ["reference"], "unique": true }
      ]
    }
  ]
}
```

The `demo` field is an association, so it has no `column` of its own: `joinColumn` names the foreign key it owns. `id` is a primary key, so it is never nullable; `@Column(nullable = false)` on `reference` is what makes that column `false`. `tags` lives in the `order_tags` join table, so it has no `nullable` at all.
</details>

Why it's valuable: the inventory answers "which entities exist and which tables they map to" without paying for every schema in the project, and the details then bridge field names ↔ SQL columns for repository work, expose the owning side that drives correct JOINs, and surface existing indexes before a migration conflicts with one.

---

**Column nullability.** A primary key (`@Id`, `@EmbeddedId`, a `@MapsId` association) is never `nullable`, even for a Kotlin `Long?` id. A to-one association is not nullable when it declares `optional = false`; for its foreign key, a declared `@JoinColumn(nullable = false)` makes it not nullable unless a written `@Column(nullable = …)` takes precedence. `@Basic(optional = false)` forces NOT NULL for any type, also over `@Column(nullable = true)`. A primitive property with neither `@Column` nor `@Basic` maps to a NOT NULL column. An optional or bare `@Basic` does not force NOT NULL by itself. An explicit `@Column` on a primitive keeps its own nullability (default `true`): for example, `@Column(name = "deleted") boolean deleted` reports `nullable: true`, matching Hibernate's schema, unless another mandatory rule applies. After these mandatory rules, the tool reads a written `@Column(nullable = …)`, then a written `@JoinColumn(nullable = …)`, then whether an annotation named `NotNull` is present. Without any of those, a reference column is nullable; Kotlin type nullability alone does not decide the column's nullability.

**SINGLE_TABLE inheritance.** Rows of sibling types share one table, so a column a subclass declares has to accept null. For an entity below the root of a `SINGLE_TABLE` hierarchy — the default when the root declares no `@Inheritance` — its own columns, and those of a `@MappedSuperclass` between it and the root, are `nullable: true`, marked `nullableReason: "SINGLE_TABLE_SUBCLASS"` when a rule above would have made them NOT NULL. A primary key, a to-one `optional = false`, and an explicit `@Column(nullable = false)` or `@JoinColumn(nullable = false)` keep the column NOT NULL, as Hibernate does. `nullableReason` is absent everywhere else.

**Quoted names.** A name declared between backticks, double quotes or square brackets is reported without them and flagged `tableQuoted`, `columnQuoted` or `joinColumnQuoted` (`true`, absent otherwise) — a join table name and its columns with `quoted`; `hibernate.globally_quoted_identifiers` is not read. Index columns are reported unquoted too.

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
