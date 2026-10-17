# MCP Tools: Data Entities

Part of [MCP Tools](MCP-Tools). Example I/O is representative; exact fields may evolve.

## `explyt_get_spring_data_entities`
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
