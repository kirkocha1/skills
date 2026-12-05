# TypeScript rules

Applies to `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs` and `.cjs` files.

- **TS-1** No `any`, no `as` casts to silence the compiler, and no non-null `!` without a check the reader can see. Use `unknown` and narrow it.
- **TS-2** States are modelled as discriminated unions, handled with an exhaustive `switch` that ends in a `never` check, not as several booleans or optional fields that allow impossible combinations.
- **TS-3** No floating promises. Every promise is awaited, returned, or handled with `.catch`; an async event handler catches its errors.
- **TS-4** A type is declared once and imported. Flag API response or domain types redefined by hand in a component, or drifting from the backend schema they mirror.
- **TS-5** Props, state and arguments are never mutated. Use `const`, `readonly` and new objects.
- **TS-6** Prefer string-literal unions over `enum`, and named exports over default exports, unless the framework requires a default export (Next.js pages, layouts, route segments).
