# Features

The complete Explyt Spring feature list. For the headline summary, see the [README](https://github.com/explyt/spring-plugin/blob/main/README.md); for the differentiator, see [Native Context Mode](Native-Context-Mode). Visual gallery: [Screenshots](Screenshots) · [Videos](Videos).

## Contents

- [Tool windows](#tool-windows)
- [Bean detection & context analysis](#bean-detection--context-analysis)
- [Spring Core & Boot enhancements](#spring-core--boot-enhancements)
- [Spring Web enhancements](#spring-web-enhancements)
- [HTTP client](#http-client)
- [Spring Debugger](#spring-debugger)
- [Spring Data support](#spring-data-support)
- [Spring AOP enhancements](#spring-aop-enhancements)
- [Inlay hints & Code Vision](#inlay-hints--code-vision)
- [Code generation](#code-generation)
- [Spring Initializr](#spring-initializr)
- [Docker Compose & Kubernetes](#docker-compose--kubernetes)
- [Quarkus support](#quarkus-support)
- [Spring AI](#spring-ai)
- [MCP Server tools](#mcp-server-tools)
- [Kotlin support](#kotlin-support)
- [Additional inspections & features](#additional-inspections--features)

---

## Tool windows

- **Explyt Spring** — load real bean metadata, browse contexts, navigate beans, view aspects, and open **Bean Analyzer**. Entry point for native context mode.
- **Explyt Endpoints** — view and navigate endpoints for MVC/WebFlux, router functions, message brokers (Kafka/RabbitMQ listeners) and Spring Boot Actuator.

Walkthroughs and demos: [Usage](Usage) · [Videos](Videos).

<!-- ASSET-TODO [P2] Endpoints tool window — static screenshot
     Capture: the Explyt Endpoints panel with MVC routes + a Kafka/Rabbit listener visible; filter box in view
     Format: PNG | Theme: Darcula | Asset: drag-drop->user-attachments
     Alt: "Explyt Endpoints tool window listing web and message-broker endpoints" -->
<!-- ASSET-TODO [P2] Beans in Search Everywhere — short GIF
     Capture: press Shift Shift -> Beans tab -> type a bean name -> navigate to its declaration
     Format: GIF ~8-12s | Theme: Darcula | Asset: drag-drop->user-attachments
     Alt: "Navigating to a Spring bean via the Beans tab in Search Everywhere" -->

## Bean detection & context analysis

- Detects beans via annotations, factory methods, and conditional logic (`@Conditional`, profiles, complex scans).
- **Default package** — an application or a `@ComponentScan` class in the default package scans every package, as in Spring, so its components in named packages are beans and its entities and Spring Data repositories are not reported as outside the scan. Spring Boot warns that such an application is unlikely to start, because the scan also reaches library configurations; the IDE does not model that.
- Follows a scan into a dependency module: when `scanBasePackageClasses` (or a scan root) reaches a configuration in a module the application depends on, the components that configuration's own `@ComponentScan` adds are part of the application — for the autowiring inspection, the bean gutters, Search Everywhere and the MCP bean tools. Only scans of configurations the application itself reaches count; a library's own `@SpringBootApplication` root stays with that other application.
- **Test-source applications** — a `@SpringBootApplication` or `@ComponentScan` declared in test sources, such as a local launcher in a broad package, does not widen the beans of production code. Production gutters, Search Everywhere, the autowiring inspection and the MCP bean tools follow only the production application's scan. An injection point in test sources also sees the beans that the test-source scans add.
- **Applications** — a class annotated with `@SpringBootApplication` or with `@EnableAutoConfiguration`, directly or through a meta-annotation, is an application; an `@EnableAutoConfiguration` class scans its package only when it also carries `@ComponentScan`.
- **Profiles** — the values of `@Profile({"a", "b"})` are alternatives, as in Spring: a bean is active when any value matches, also across a direct `@Profile` and one from a meta-annotation, and an empty `@Profile({})` keeps the bean. A value is read by its constant value, so `@Profile(Profiles.DEV)` works; a value that cannot be evaluated keeps the bean rather than hiding it. Profiles added by `spring.profiles.group.<name>` are active whenever their group is. A bean whose profile is not active is not dropped silently: Search Everywhere shows it with the inactive bean icon, and the [MCP bean tools](MCP-Tools) list it as inactive, naming the `@Profile` that excludes it.
- **`@ConditionalOnProperty`** is evaluated the way Spring Boot evaluates it: every repeated annotation and every listed name must match, `havingValue` is compared ignoring case, `false` does not match without `havingValue`, `matchIfMissing` applies only to a missing key, and `@ConditionalOnBooleanProperty` is evaluated too. The value comes from the configuration files — an active profile file over the default one, a multi-document file by its `spring.config.activate.on-profile` sections, `${VAR:default}` by its default — and a value the IDE cannot resolve keeps the bean.
- **Class conditions** — Kotlin `@ConditionalOnClass` class literals and `@ConditionalOnMissingClass` names are read from source like Java; a bean guarded by `@ConditionalOnClass(Missing::class)` is excluded when that class cannot resolve.
- **Web application type** — `@ConditionalOnWebApplication` and `@ConditionalOnNotWebApplication` follow the type Spring Boot deduces for the application: servlet, reactive or none, from the application's run-time classpath and `spring.main.web-application-type`.
- A servlet application that has WebFlux only for `WebClient` stays a servlet application, a reactive application does not get its servlet beans, and an application with only the HTTP client is not a web application.
- **Registrar beans** — Spring Integration `@MessagingGateway` interfaces are beans only inside `@IntegrationComponentScan` packages, or the application's packages under Boot's integration auto-configuration, and they take the gateway's `name`.
- MyBatis mapper interfaces are beans: every interface in the packages of `@MapperScan`, narrowed by `annotationClass` and `markerInterface`, or — without `@MapperScan` — the `@Mapper` interfaces in the application's packages, as the MyBatis Spring Boot auto-configuration registers them.
- **Generic types** — an injection point with type arguments finds the beans whose type arguments match, including arguments a bean inherits from a supertype: a `@Bean TestGenericV1` whose class extends `TestGeneric<String>` is a candidate for `TestGeneric<String>`, also inside `List`, `Optional`, `ObjectProvider` and `Map`, and a `TestGeneric<Integer>` bean is not. The bean gutters, the autowiring inspection and `explyt_find_spring_bean` use this rule. Known gaps ([#816](https://github.com/explyt/spring-plugin/issues/816)): a `@Bean` factory method with its own type variable, such as `<T> TestGeneric<T>`, is not found, and a raw `@Bean TestGeneric` is offered next to a typed `TestGeneric<String>` bean, although Spring injects only the typed one.
- **Bean names** — `@Bean(name = "x")` names the bean `x` (the first of several names is the bean name, the rest are aliases), so `@Qualifier("x")` finds it; a `@Bean` method overridden in a subclass is one bean, not two, and an override that narrows the return type keeps the superclass declaration's name and annotations and autowires by the narrower type, and `@Qualifier` completion and references offer it for an injection point of that type. A composed `@Bean` annotation can name the bean through `@AliasFor(annotation = Bean.class, attribute = "name")` (or `"value"`): an explicit alias wins, and an empty alias falls back to the method name. Convention mapping of a same-named `name` attribute applies only before Spring Framework 7 and only without an explicit alias; an unknown spring-core version uses explicit aliases only.
- **Abstract components** — an abstract class without a `@Lookup` method and a non-static inner class are not beans, even when annotated as components; a component interface still is a candidate. An abstract component gets its own gutter icon listing the beans implementing it and the injection points of its type, and the usages gutter of a bean also lists injection points declared in its abstract base classes. Both gutters list consumers declared in modules that depend on the bean's module, and count as injection points only the constructors Spring injects through: the `@Autowired` ones, otherwise the only constructor when it takes parameters, or a Kotlin primary constructor next to one no-arg secondary constructor. The implementing beans include a generic `@Bean` factory whose type parameter is bounded by the abstract class, unless a condition excludes the factory or its configuration, and targets that share a name are listed in a stable order: name, then declaring class, file and position.
- **Composed annotations** are read as Spring merges them — `@AliasFor` defaults, convention-named overrides before Spring Framework 7 and the nearest meta-annotation chain — for `@Bean` names, `@Profile`, `@Import`, `@SpringBootTest(classes)`, method-level Spring MVC and Actuator mappings, class-level controller prefixes and the endpoint an Actuator web extension extends, so a composed `@RequestMapping` whose `path` defaults to `/reports` maps `/reports`. As in Spring, only the nearest `@RequestMapping` of a controller class sets its prefix: a direct one wins over a composed one. A handler method is mapped by one annotation too, the one Spring registers: a direct `@RequestMapping`, else the nearest composed mapping annotation, the first in source order on a tie, so of `@GetMapping("/a") @PostMapping("/b")` only `GET /a` is an endpoint — in the Endpoints tool window, the endpoint gutters, Swagger UI, the generated OpenAPI, the duplicate-endpoint check and the MCP tools. A mapping path that is declared but cannot be read lists no endpoint rather than one at the class prefix. Bean conditions read composed values too: `@ConditionalOnBean`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` and `@ConditionalOnWebApplication` declared through a composed annotation decide the bean's verdict with their merged values; `@ConditionalOnClass` reads declared values only, as Spring does. An `@HttpExchange` client is read the same way ([details](Spring-Web-&-OpenApi-rest-client#httpexchange-clients)).
- Native context mode eliminates many false positives by using real Spring logic.
- Supports projects with **multiple application contexts**.
- Autowiring/inspections also consider **library beans** (from dependencies), not only project sources. Library beans come from the application module's run-time classpath, so a starter that is only a `runtimeOnly` dependency, or a transitive `implementation` dependency of another module, contributes its auto-configured beans, and injecting one of them does not report "No beans".
- A library `@Controller`, `@Service` or other stereotype class is a bean only when the application's component scan covers its package, as in Spring; otherwise only the `@Bean` factory that registers it, such as Spring Boot's `basicErrorController`, counts. Library `@Configuration` and `@ConfigurationProperties` classes are listed as before.
- A class outside the component scan that a project configuration registers with `@Import` or `@EnableConfigurationProperties` follows that configuration's conditions: it is a bean when any registering configuration is active. A class named only in `@EnableConfigurationProperties` is a bean too. Library configurations and `@ConfigurationProperties` from dependencies are not covered yet.
- **Bean names follow how a bean is registered**, as in Spring: a scanned component gets the default name (a class starting with two capitals such as `URLService` keeps its name, a nested class is `outer.Inner`); a class registered by `@Import` is named by its fully-qualified class name; a class registered by `@EnableConfigurationProperties` is named `<prefix>-<fully-qualified name>`, or just the fully-qualified name without a prefix. A `@Qualifier`, the autowiring inspection and the MCP bean tools use these names.
- A scanned component that is also listed in `@EnableConfigurationProperties` is **two beans**, as in Spring: the scanned one and `<prefix>-<fully-qualified name>`, so injecting it by type is ambiguous unless a qualifier or the injection point's name picks one. A plain `@ConfigurationProperties` class listed there stays one bean.
- A `@ConfigurationProperties` class without `@Component` is a bean only when `@EnableConfigurationProperties` or `@ConfigurationPropertiesScan` registers it, named `<prefix>-<fully-qualified name>`, as in Spring; the component scan alone does not make it a bean.

See [Native Context Mode](Native-Context-Mode) for how this works.

## Spring Core & Boot enhancements

**Inspections & quick fixes**
- **Property key validations** — unused properties, duplicate keys, and kebab-case convention checks.
- **`@ConfigurationProperties` support** — navigate, complete, and validate; nullable-parameter checks; empty/duplicate/invalid prefix detection; registration verification; smarter quick-fixes.
- **Bean autowiring checks** — no candidate found, ambiguous candidates, invalid `@Autowired` usage.
- **Bean names in `@Lookup`, `@DependsOn`, cache annotations and `@WithUserDetails`** are checked only where Spring reads them: on a bean (or an abstract base or interface of one) and, for `@WithUserDetails`, on a Spring test class such as `@SpringBootTest`. A class Spring never registers is not reported.
- **Proxy method usage** — warns about incorrect proxy-method use when `proxyBeanMethods = false`.
- **Resource reference validation** — file/classpath references in annotations like `@Value`.
- **AOP self-invocation** — alerts when AOP-advised methods are called within the same class.
- **Stereotype annotation on an abstract class** — `@Component`, `@Service`, `@Configuration` or a custom stereotype on an abstract class without a `@Lookup` method has no effect, because Spring registers only concrete subclasses; a quick fix removes the annotation. `@Controller`, `@ControllerAdvice`, `@Repository` and stereotypes meta-annotated with them are not reported.
- **Duplicate `@Bean` name in a configuration class hierarchy** — two differently named `@Bean` methods declaring the same bean name, in one configuration class or inherited from its superclasses and interfaces, are reported by what the module's Spring Framework version does with them. An inherited method is named as `Base.method`; when both methods are inherited, the problem sits on the name of the class that inherits them, unless a superclass declaring both is itself a component on which the problem is already reported. Unless `spring.main.allow-bean-definition-overriding=true`, Spring Framework 6.2.0 and later fail at startup, an error. When the name is the primary bean name of both methods (the first declared name, else the method name), Spring Framework before 6.2.0 starts and silently ignores one of the two methods whatever the property says, a warning. An alias shared by both methods fails on every version unless overriding is allowed; a name that is the primary name of one method and an alias of the other fails from Spring Framework 6.0 and is a warning before it. On Spring Framework 7 a collision of primary names in a `@Configuration` class with `enforceUniqueMethods` stays an error even when overriding is allowed. When overriding is allowed and Spring starts, it registers only one of the two methods and never calls the other, a weak warning that names no kept method: for primary names on Spring Framework 6.2.x, in a lite class, or with `enforceUniqueMethods = false`; for a primary name and an alias from Spring Framework 6.2.7 when the method with the primary name is declared first (declared second, both run and nothing is reported). Below 6.2.7, across the class hierarchy, or on an unknown version, that warning says Spring *may* register only one method; an alias shared by both methods is not reported, since Spring calls both. When the Spring Framework version cannot be determined and overriding is not allowed, a collision of primary names, or of a primary name and an alias, is a warning that names both outcomes; when the property value cannot be resolved, an error becomes a warning that says so, except for that Spring 7 case. A `@Bean` method that a registered `@Configuration` subclass overrides is a collision too when the base class is a registered configuration as well: Spring registers two definitions under one name. Unless overriding is allowed, startup fails on every Spring Framework version, an error on the overriding method; when overriding is allowed, Spring keeps only one of them, a weak warning. An abstract base class, or a base class that is not a bean, is not reported. Overloads of one method name and methods carrying `@Profile` or another `@Conditional` such as `@ConditionalOnProperty` are not reported.
- **Composed `@Bean` name conflicts with its meta-annotation** — a composed `@Bean` annotation whose `name` attribute has no `@AliasFor` to `@Bean` and is set at the use site to a value that differs from the meta `@Bean("…")` value makes Spring Framework 6 fail at startup with `AnnotationConfigurationException: Different @AliasFor mirror values`. Reported only when the module's Spring Framework version is known and below 7.
- **Meta-annotation retention** — a custom annotation used as a Spring meta-annotation must be retained at runtime, or Spring never sees it ("Spring meta-annotation retention policy"). A Kotlin annotation class counts as runtime-retained with `@Retention(AnnotationRetention.RUNTIME)` or with no `@Retention` at all, the Kotlin default; one meta-annotated by another Kotlin annotation is checked through it, as in Java.

**Completion & navigation**
- Property files — relaxed binding and nested properties.
- Annotation attributes — e.g. package completion/navigation in `@ComponentScan`; keys of `@ConditionalOnProperty` and `@ConditionalOnBooleanProperty` complete, navigate and count as usages of the configuration key.
- Bean methods — navigate from usage to definition across configuration classes.
- Query languages — JPQL plus basic SQL DML out of the box (no external plugin): `JdbcTemplate`, `@Query(nativeQuery = true)`, `@NamedNativeQuery`, inline strings, and `JdbcClient` parameter inspections.

**Other**
- XML configuration support in native context mode (no extra setup).
- Multi-context support, library beans DI, and SPI bean navigation/line markers.
- Search Everywhere **Beans** tab; **Mark directory as Spring Application Property Folder**.
- One-click converter between `.properties` and `.yml`.
- **Spellchecking in configuration files** — in Spring `.yml` and `.properties` files, the key segments the configuration model declares (a property, a group leading to properties, or a member reached below a list index) are not spellchecked, so `spring.security.oauth2.resourceserver` is not offered a "fix" that breaks the binding. Keys the application invents, and misspelled ones, still are; other YAML and properties files are untouched.
- **YAML value types in configuration files** — the bundled YAML check that compares the scalar types of one key across list items (`enabled: true` next to `enabled: "${FLAG:false}"`) is suppressed in Spring configuration files, because Spring converts both to the declared type. Each value is still validated against its property type.

## Spring Web enhancements

- **Endpoints tool window** for Spring MVC, WebFlux, router functions, Kotlin `coRouter`, message brokers (`@KafkaListener`, `@RabbitListener`) and Spring Boot Actuator — the project's `@Endpoint` classes and the built-in `health`, `info`, `metrics` and the rest, once per Spring Boot application. The annotated controllers of a WebFlux application are grouped under WebFlux; a classpath with both stacks runs, and is shown as, Spring MVC. An Actuator controller endpoint (`@RestControllerEndpoint`) lists each mapping method with its verbs, a project `@EndpointWebExtension` adds its operations to the endpoint it extends, and an Actuator endpoint without operations is not listed, since Boot does not serve it. A route that answers any HTTP method — a controller's bare `@RequestMapping`, a Kotlin `path("/x", handler)` or `"/x" { handler }` route — is one `ALL` row that every verb filter keeps; a verbless OpenFeign method is listed as `GET`. An Actuator endpoint that `management.endpoints.web.exposure` does not publish is still listed, in grey with *not exposed over HTTP*, and so is one the configuration grants no access to, with *access none*. Its search accepts a path or a URL pasted from a browser, a log line or a curl: `/api/stores/42/orders` finds `/api/stores/{storeId}/orders`, and the scheme, host, query, the declared base path and — failing that — a leading prefix only the deployment knows are ignored.
- **Resolved mapping paths** — a property placeholder in a Spring MVC or OpenFeign mapping (`@RequestMapping("${shop.receipts-path:/r}")`) is resolved from the module's configuration, else from its default, for the tool window, Swagger UI, the generated OpenAPI and the MCP tools, and for URL navigation to controllers. JAX-RS `@Path` and `@HttpExchange` paths are shown as written, because Spring does not resolve them either without extra configuration.
- **Mappings declared on an interface** — a `@Controller` implementing an interface (or extending a class) whose methods carry the request mappings serves them from its own override: the endpoint, its class-level prefix, the inherited parameter annotations (`@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`) and `consumes`/`produces` are read as Spring reads them, and the Swagger and endpoint gutters sit on the override. A JAX-RS resource implementing an annotated interface, also one declared in another module, is listed under the resource class.
- **Functional route prefixes** — Kotlin router DSLs and Java builders use one predicate rule: literal `path("/a")`, string receivers, verb predicates, and composed `and` predicates contribute prefixes; path-free `accept`, `contentType`, `headers`, `method`/`methods`, `all`, `param`/`queryParam` and Spring 7 `version` keep the inner path. An undecidable variable, helper, `or`, `negate` or unresolved condition hides only that nest, siblings remain listed, and one-argument verb predicates are not routes. Kotlin two-argument `path("/x", handler)` routes and routes written as a bare path string, `"/x" { handler }` or `ITEMS { handler }` on a `String` constant, are listed for all HTTP methods, with `nest` prefixes applied. Prefixes join as Spring joins them (`"/a".nest { GET("b") }` serves `/a/b`), and a `nest` producing more than 100 prefix × path combinations is undecidable, in the Kotlin DSL and the Java builder. A verb predicate restricts the routes nested under it: an inner route of another verb is not listed and has no gutter, and an any-verb route is listed with the nest's verbs. A Java builder route nested under `path()` or `nest()` shows its composed path in its gutter and in the MCP trace.
- **Inspections** — duplicate endpoint detection; controller checks (missing `@PathVariable`, unsupported signatures); OpenAPI validation (JSON/YAML, `$ref` navigation, version compatibility). Generate OpenAPI documentation reads and writes JSON and YAML, merges only missing operations into an existing path, preserves specification parameter names when template names differ, and leaves flow-style YAML or non-object `paths` untouched. A route that answers any HTTP method, such as a bare `@RequestMapping` or a Kotlin `path("/x", handler)`, is written as the seven operations springdoc generates for it (no `trace`), minus the verbs a listed handler of the same path serves; "Generate OpenApi Doc" stays offered while one of them is undocumented and adds only the missing ones. **Controller bean name looks like a request path** reports `@RestController("/app")`: the value is the bean name, so no prefix is added to the mappings, and on Spring MVC a request to exactly `/app` fails with HTTP 500. Its quick fixes move the value to a class-level `@RequestMapping`, or only remove the bean name when the class hierarchy already declares a type-level mapping. **Duplicate Actuator web extension** reports an Actuator endpoint extended by more than one `@EndpointWebExtension` bean, which fails startup only when the endpoint is exposed over HTTP ([details](Spring-Web-&-OpenApi-rest-client#actuator-endpoints-are-endpoints-too)).
- **Completion & navigation** — WebClient/WebTestClient, Router Functions (`RouterFunctions`, `coRouter`), MockMvc multipart handling. A URL string in a MockMvc, WebClient or WebTestClient call navigates to its handler — a controller, a functional route or an Actuator endpoint — when it is relative, absolute against this machine (`http://localhost:8080/api/orders`) or written under the base path the application declares; a URL naming another host belongs to another service and stays unresolved. URL completion labels a route that answers any HTTP method `[ALL]` — a bare `@RequestMapping` or a Kotlin two-argument `path("/x", handler)` — and offers and resolves it inside any verb-specific call, such as MockMvc `get("/x")`, `post("/x")` or `request(HttpMethod.PUT, "/x")`, a WebClient or WebTestClient request, or an OpenAPI operation key such as `get:`; a route that lists its verbs is still matched by the exact verb, compared case-insensitively, so `post("/x")` never reaches a `@GetMapping("/x")`. **Navigate To Endpoint Usage** on an endpoint's gutter lists the tests that call it: MockMvc requests to any host, and WebTestClient, `java.net.http`, `RestTemplate`, `TestRestTemplate` and `RestClient` requests to this machine, with URLs built from templates, concatenation, `URI.create(…)` or a `UriBuilder` lambda (`uri { it.path("/api/orders").build() }`) — see [test requests](Spring-Web-&-OpenApi-rest-client#test-requests-count-as-endpoint-usages).
- **Line markers** for controller methods and router functions, and on the `@ReadOperation`/`@WriteOperation`/`@DeleteOperation` methods of a project `@Endpoint`, listing the test requests to that operation.

## HTTP client

Two ways to test requests — Swagger UI from Spring annotations ([Spring Web & OpenAPI REST client](Spring-Web-&-OpenApi-rest-client)) and `.http`/`.rest` runners ([Rest Client RFC 7230](Rest-Client-RFC-7230)).

## Spring Debugger

Spring context data, active transactions, and runtime property values right in the debugger. Full page: [Spring Debugger](Spring-Debugger).

## Spring Data support

- Repository method-name validation and autocomplete (prefixes like `findBy`/`countBy`/`existsBy`, operators like `Between`/`Like`/`In`, sorting/limits like `OrderBy…Asc`/`Top`/`Distinct`).
- Return type and parameter checks; JPQL & SQL language injection; repository bean recognition.
- **Generate `equals`/`hashCode` for JPA entities** — proxy-safe Hibernate approach (`final`, type check, non-null `@Id`). See [Code Generations](Code-Generations).
- **Spring Data 4.0 AOT navigation** — jump from repository methods to AOT-generated artifacts and back.

## Spring AOP enhancements

- Line markers for aspects, pointcuts, and advice methods.
- Inspection for self-invocation of AOP-advised methods (`@Transactional`, `@Async`).

## Inlay hints & Code Vision

- `@Profile` inlay hints show the computed result of profile expressions (e.g. `"prod & !cloud"` → `true/false`).
- `@Scheduled` cron completion + readable hints (including the `zone` attribute).
- Runtime property value Code Vision during Explyt debug sessions (see [Spring Debugger](Spring-Debugger)).

## Code generation

From **Code → Generate** (`Alt+Insert` / `⌘N`): Spring Web Method from URL/cURL, standalone `java.net.http.HttpClient` method, JPA `equals`/`hashCode`, OpenAPI generation, and Properties ↔ YAML conversion. Demos: [Code Generations](Code-Generations).

## Spring Initializr

Create Spring Boot projects (Java/Kotlin) directly from IDEA Community with improved templates from [start.spring.io](https://start.spring.io/), always up to date. The wizard uses the IDE's embedded browser (JCEF), so IDEs without JCEF, such as Android Studio, do not offer it.

## Docker Compose & Kubernetes

- Completion for Spring properties **as environment variables** in `docker-compose.yml` (`environment:`) and Kubernetes manifests (`env.name:`).
- Converts keys to `ENVIRONMENT_VARIABLE_FORM` (e.g. `server.port` → `SERVER_PORT`).
- Go-to-declaration jumps into `application.properties` / `application.yml`.

## Quarkus support

- **CDI/DI** — detect and navigate `@Inject`, qualifiers, scopes, and producers (`@Produces`) both ways.
- **AOP** — interceptors and decorators with gutter markers and navigation.
- **Web (JAX-RS)** — Endpoints tool window for REST resources, navigation to handlers, duplicate-path checks, and a Swagger UI–based HTTP client.
- Works by static analysis — most features are available just by opening a Quarkus project, no app run required.

## Spring AI

Optional integration with the Explyt AI platform for Spring tasks inside the IDE. AI-augmented actions (when the Explyt AI plugin is installed): DB schema → JPA entity, entity ↔ DTO, controller ↔ OpenAPI round-trips, Spring config generators (Kafka/Security), curl/Postman → `.http`, and Properties ↔ YAML. Works with OpenAI-compatible providers or local models; requires IntelliJ Platform **2025.1+**. Full page: [Explyt AI Actions](Explyt-AI-Actions).

## MCP Server tools

8 Spring-aware MCP tools for agentic AI clients on the bundled JetBrains MCP Server (IDEA 2025.2+). Full reference: [MCP Tools](MCP-Tools).

## Kotlin support

- Spring-specific handling of the `internal` modifier and constructor validations.
- Warns against using an `object` as a Spring `@Component` (with a convert-to-class quick-fix).
- Alerts when `internal` bean methods need explicit bean names (JVM name mangling).
- Kotlin `coRouter` / Router Function endpoints and Kotlin code generation.
- `@Qualifier("…")` values complete and resolve bean names as in Java — on a property, a `@field:` use site, a constructor `val` or a function parameter, and in a custom qualifier annotation meta-annotated with `@Qualifier`; a string template that interpolates a value gets no reference.
- Kotlin `suspend` handlers are read through their declaration — the declared response type instead of `Object`, no coroutine continuation among the parameters — in the gutter, Swagger UI, the generated OpenAPI and the MCP tools ([details](Spring-Web-&-OpenApi-rest-client#kotlin-suspend-handlers)).

## Additional inspections & features

- **Configuration metadata** — completion/validation in `additional-spring-configuration-metadata.json` and schema support.
- **Profile validation** — checks `@Profile` for errors, empty profiles, and operator misuse.
- **Async return type** — `@Async` methods must return `void` or a `Future` inheritor.
- **Cache annotations** — reports incorrect usage on interfaces; suggests classes/methods.
- **Dependency Analyzer** — analyze and navigate bean relationships.
- **Experimental Scala support** — create and develop projects using Scala.

See also: [Native Context Mode](Native-Context-Mode) · [Spring Debugger](Spring-Debugger) · [MCP Tools](MCP-Tools) · [Usage](Usage)
