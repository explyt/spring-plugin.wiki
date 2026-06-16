# Spring Debugger

A dedicated Spring debug experience for IntelliJ IDEA Community. Explyt attaches a lightweight javaagent and enriches the debugger with Spring-aware information.

## What you get

1. **Show all active beans** from the current context.
2. **Current transaction info** — the active transaction is shown in the debugger tree.
3. **Spring Context in Evaluate Expression** — access the live context in the Evaluate dialog.
4. **Run Spring Data JPA methods directly in Debug mode** — inline run markers on repository methods auto-populate Evaluate Expression.
5. **Special variables** in the Evaluate dialog: `Explyt.context`, `Explyt.getBeanFactory()`, `Explyt.getEnvironment()`.

## Also

- **Remote debugger** — attach to a running JVM started with JDWP plus the Explyt javaagent; breakpoints, runtime `PropertySource` resolution, `BeanDefinition` view, transaction info, and auto Web URL detection.
- **Runtime property value Code Vision** in `.properties`/`.yml` — shows the actual runtime value and helps locate the `PropertySource` that provided it.
- Build/run is automatically patched to attach the agent and reverted after debug.
- Inactive beans are visually indicated to highlight context membership.
- Legacy debug mode supports IntelliJ IDEA 2024.1 / 2024.2 (builds 241 / 242).

<!-- ASSET-TODO [P3] Debugger tree — Spring Context + Active Transaction nodes (screenshot)
     Capture: a debug session paused at a breakpoint showing the Explyt "Spring Context" and "Active Transaction" nodes in the Variables tree
     Format: PNG | Theme: Darcula | Asset: drag-drop->user-attachments. Alt: "Spring Context and Active Transaction nodes in the debugger tree" -->
<!-- ASSET-TODO [P3] Runtime property value Code Vision (screenshot)
     Capture: an .yml/.properties file during an Explyt debug session showing the actual runtime value inlay + the PropertySource hint
     Format: PNG | Theme: Darcula | Asset: drag-drop->user-attachments. Alt: "Runtime property value shown as Code Vision during debug" -->

## Demo

https://github.com/user-attachments/assets/32b55ef0-2a0b-4761-9da4-e6c1a0d85e44

## Learn more

- [Explyt Spring Debugger (RU)](https://habr.com/ru/companies/explyt/articles/933158/)

See also: [Native Context Mode](Native-Context-Mode) · [Features](Features) · [Usage](Usage)
