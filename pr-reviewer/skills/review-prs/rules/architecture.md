# Backend architecture rules

Applies to server-side code in any language: API handlers and views, services, gateways and repositories, workers and jobs, Next.js route handlers and server actions. The project profile names the layers; the defaults below use the common names.

- **ARCH-1** Dependencies point only from higher layers to lower ones: API → Service → Repository / Gateway. A lower layer never imports or calls a higher one, and a feature module reaches another only through its service interface.
- **ARCH-2** The API layer is thin: it parses and validates input, calls a service, and maps the result to the response. Business rules, branching on domain state, and calls to more than one collaborator belong in a service.
- **ARCH-3** Dependencies are injected through the constructor. No collaborators created inside the class, no globals, module-level or cached singletons, or request/app state used to find a collaborator. Wiring lives in one place (the composition root the profile names).
- **ARCH-4** Exceptions don't cross layers. Each layer catches the lower layer's errors and raises or returns its own type; ORM, driver and provider SDK errors never reach a handler or the client.
- **ARCH-5** Types don't leak upward. ORM models, query rows and gateway/provider response objects stay in the layer that produced them; the layer above gets a DTO it owns. An ORM instance or provider payload must never appear in an API response.
- **ARCH-6** Every network call (provider APIs, other services, LLMs, object storage) has an explicit timeout. Retries are bounded, back off, and only wrap calls that are safe to repeat.
- **ARCH-7** Configuration comes from the environment at startup and is read in one place, not with `os.environ` / `process.env` scattered through business code. A missing required value fails at startup, not at first use.
