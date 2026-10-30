# Native Context Mode

Native context mode is what sets Explyt Spring apart. Instead of analyzing source code only, the plugin runs a **lightweight version of your application** and uses a **javaagent + declarative bytecode patching** to hook into Spring's startup and extract bean metadata early — without fully starting the app.

<!-- ASSET-TODO [P1] Native Context Mode hero GIF (same asset as the README hero)
     Capture: Load Beans -> bean tree fills -> click a @Conditional/profile bean -> jump to its declaration
     Format: looping GIF ~15-25s | Theme: Darcula | Asset: reuse images/hero-native-context.gif or drag-drop->user-attachments
     Alt: "Explyt Spring loading real Spring beans via Native Context Mode" -->

## Why it matters

Static analysis breaks down on real-world Spring applications. Native context mode gives you the **actual** bean model, so the plugin understands:

- `@Conditional` beans and profile-activated beans
- Beans created by factory methods and `@Bean` configuration
- Complex / custom `@ComponentScan` setups
- XML configuration (no extra setup required in native mode)
- **Library beans** — beans contributed by your dependencies, not just project sources
- Projects with **multiple `ApplicationContext`s**

The payoff:

- **Accurate bean detection**, including conditionally loaded and dynamically defined beans.
- **Better inspections** — real bean data means fewer false warnings.
- **Improved navigation & completion** based on actual bean definitions.

## How it works

1. **Link** a Spring Boot run configuration in the **Explyt Spring** tool window (**Link Explyt Spring Boot Project From RunConfiguration**).
2. The plugin attaches a lightweight **javaagent** and starts a minimal load of your app.
3. The agent uses **declarative bytecode patching** to intercept Spring startup and read `BeanDefinition` metadata.
4. Metadata flows back into the IDE to power the bean tree, inspections, navigation, and completion.

Build/run configuration is patched automatically for the load and reverted afterwards.

The load needs a compiled project and a module JDK. A sync started while the build tool is still importing the project fails at once with *No JDK for module '<module>'* and tells you to assign a JDK in Project Structure or to wait for the import; it does not hang on an application that never starts. Other failures are listed under [Troubleshooting](Installation-Guide#troubleshooting).

## Native context mode vs static analysis

| | Static analysis | Native context mode |
|---|---|---|
| Availability | Immediately on project open | After a compile + lightweight load (**Load Beans**) |
| Accuracy | Good for quick feedback; Quarkus | Highest — conditional, profile, factory, library beans |
| Best for | Fast iteration, Quarkus projects | Authoritative autowiring checks, bean navigation, tool-window data |

<!-- ASSET-TODO [P2] Static analysis vs Native mode — side-by-side proof
     Capture: a conditional/factory bean shown as a false "no bean" warning under static analysis -> after Load Beans the warning clears and autowiring resolves
     Format: split PNG or short MP4 | Theme: Darcula | Asset: drag-drop->user-attachments (reuse README images/static-vs-native.png if made)
     Caption: "Left: static-analysis false warning. Right: resolved after Native Context Mode." -->

**Tips for large projects**

- Link only the run configurations you actually need.
- Prefer **Refresh** over re-linking when possible.
- Use **Detach All Spring Boot Projects** when you temporarily don't need native data.
- For Spring Boot **< 2.4**, try enabling the registry key `explyt.spring.native.old`.

## See it

A short video of native context mode loading beans in the **Explyt Spring** tool window:

https://github.com/user-attachments/assets/db380852-d239-4e0f-a1b2-15a3a2659f53

## Learn more

- [Stop playing catch-up with Spring — Explyt Spring plugin for IDEA Community (EN)](https://medium.com/@explytspring/stop-playing-catch-up-with-spring-introducing-the-explyt-spring-plugin-for-idea-community-0be380b36a75)
- [Patching Spring bytecode to enhance application context recognition (EN)](https://medium.com/@explytspring/explyt-spring-plugin-patching-spring-bytecode-to-enhance-application-context-recognition-0817fb52b056)

See also: [Usage](Usage) · [Features](Features) · [Installation Guide](Installation-Guide)
