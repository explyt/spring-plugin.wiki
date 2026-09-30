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

## Requests go where the application serves them

The generated OpenAPI describes the paths and servers the running application answers on, not the literal text of the annotations:

- **Property placeholders in mapping paths are resolved.** `@RequestMapping("${shop.receipts-path:/r}")` on a controller is read the way Spring registers it: the value of `shop.receipts-path` from the module's configuration files — an active profile's file over the profile-less one, production resources over test resources — else the default after the colon (`/r`). A placeholder with neither stays as written. The value comes from configuration files, not from a running application, so a profile or an environment variable can still override it at runtime.
- **The servers carry the application's base path.** For a Spring MVC application the offered servers are `http://localhost:<port>` for each configured `server.port` (and `8080`), followed by `server.servlet.context-path` and then `spring.mvc.servlet.path`; for a WebFlux application, by `spring.webflux.base-path`. With `server.servlet.context-path: /shop`, a request to `/api/orders` goes to `http://localhost:8080/shop/api/orders` instead of answering 404. A placeholder in the base path is resolved the same way; a root `/`, a value only an environment variable supplies, and a key of the other web stack are not used as a prefix. A plain `http://localhost:8080` is still listed after these servers.
- **Optional parameters are not marked required.** A `@RequestParam` or `@RequestHeader` with a `defaultValue` — whatever its `required` attribute says — or one declared `Optional`, `@Nullable`, as a Kotlin nullable type or with a Kotlin default value, is written with `required: false`, next to its `default`. Spring accepts a request without such a value, and a client generated from `required: true` would make the caller send one it does not need.

The same resolved paths are shown in the [Explyt Endpoints](Usage#explyt-endpoints) tool window and by the [MCP tools](MCP-Tools), and URL navigation from MockMvc and WebClient calls reaches controllers declared this way; the same base path is offered by the `.http` URL completion ([Rest Client RFC 7230](Rest-Client-RFC-7230)). Placeholders are resolved in Spring MVC and WebFlux `@RequestMapping` paths and in OpenFeign clients, whose paths Spring resolves too; JAX-RS `@Path` and `@HttpExchange` paths are used as written.

## Generate OpenAPI doc from Spring Web controllers/methods

https://github.com/user-attachments/assets/ea20293c-a75e-488a-8687-5f04f075456a

## Use OpenAPI & Swagger as a REST client

https://github.com/user-attachments/assets/f2087617-21bc-4f32-834e-9fb7ecf80d54

## Prefer plain request files?

If you'd rather write requests directly, use `.http`/`.rest` files — see [Rest Client RFC 7230](Rest-Client-RFC-7230).

## Learn more

- [HTTP client via annotations and Swagger UI (RU)](https://habr.com/ru/companies/explyt/articles/874236/)

See also: [Code Generations](Code-Generations) · [Features](Features) · [Usage](Usage)
