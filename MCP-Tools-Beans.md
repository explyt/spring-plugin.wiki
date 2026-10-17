# MCP Tools: Beans

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## `explyt_get_spring_boot_applications`

Lists Spring Boot applications in the current workspace, including detected Spring Boot versions and starters. An application is a class annotated with `@SpringBootApplication` or `@EnableAutoConfiguration`, directly or through a meta-annotation; annotation types themselves are excluded. Production-source applications are listed before applications declared in test sources; a test-source application carries `testSource: true`. The bean tools and the built-in [Actuator endpoints](MCP-Tools-Actuator#actuator-endpoints) accept both kinds. As in Spring Boot, a class with `@EnableAutoConfiguration` alone scans packages only when it also carries `@ComponentScan`. Use it when an agent first enters a multi-module workspace and needs the right application context before calling the other tools.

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

## `explyt_get_spring_beans`

**Condition-aware listing.** Project and unknown-origin beans excluded by a condition or by an inactive `@Profile` are listed last with `condition: {state: INACTIVE, annotation, carrier, detail}`. Without an origin filter, excluded library beans are counted only in `inactiveLibraryCount` (absent when zero), not in `totalCount`. With `origin=LIBRARY`, they are listed after active library rows and count toward `totalCount`; `origin=PROJECT` omits them without that count. An undecidable condition keeps its row in normal order with `condition: {state: UNDECIDED, reasons, annotation, carrier, detail}`. Active beans have no `condition`. A bean inactive by `@Profile` has `annotation: "org.springframework.context.annotation.Profile"`, the class or `@Bean` method carrying the profile as `carrier` — the configuration class for the `@Bean` methods of a profile-inactive configuration — and the declared profile expressions in `detail`, such as `no active profile matches 'dev'`. A bean excluded by a `@Conditional` keeps that condition as its reason even when its `@Profile` is inactive too. Native snapshot answers are unchanged. If static condition evaluation is disabled, the envelope carries `limitations: ["CONDITIONS_NOT_EVALUATED"]` and only `@Profile` exclusions are listed as inactive; otherwise that envelope field is absent.
> Formerly `explyt_get_project_beans_by_spring_boot_application`; renamed so MCP clients that cap a prefixed tool name at 64 characters do not truncate it. No alias is kept — a saved allow-list or prompt has to use the new name.

Returns the beans for a selected Spring Boot application, filtered by a bean type — `CONTROLLER`, `REPOSITORY`, `CONFIGURATION`, `COMPONENT`, `CONFIGURATION_PROPERTIES`, `AUTO_CONFIGURATION`, `ASPECT`, or `MESSAGE_MAPPING` — without searching every source file for stereotypes. Pass the application's fully-qualified class name (from `explyt_get_spring_boot_applications`) and the `beanType`. A nested application class may be written either way Java spells it — the binary `Outer$Inner` of a stack trace or a run configuration, or the canonical `Outer.Inner` — and `explyt_find_spring_bean` accepts both too. An unknown `beanType` or `source` is rejected with the valid values (see [Choice arguments](MCP-Tools-Endpoints#choice-arguments)).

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

## `explyt_find_spring_bean`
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
