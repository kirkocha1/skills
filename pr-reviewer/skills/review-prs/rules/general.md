# General rules

Applies to every PR, in any language. In TypeScript, `null`, `undefined` and optional props stand in for Python's `None` / `Optional`.

## PR shape
- **PR-1** The PR fixes or implements one semantic task. Judge this from the diff as a whole, not from file count or size: group the changes by the purpose they serve, and if they serve more than one task (e.g. a feature plus an unrelated fix, a refactor mixed with a behaviour change, drive-by renames or cleanups elsewhere), flag it. Name each task you found with its files, and say how to split the PR. Changes the main task needs (its tests, migrations, config, docs, call-site updates) are part of that task, not separate ones.
- **PR-2** The description says why the change exists, and its meaning matches the diff. Flag a description that contradicts the diff or leaves out a significant change.
- **PR-3** The description shows the change in use: a call, a request with its response, or the steps a user takes. Flag a behaviour change that has no example. A change with nothing to call or click (CI, a refactor, a dependency bump) needs none.

## Code
- **GEN-1** No docstrings or comments unless the code would be impossible to understand without one, and then it explains why, not what.
- **GEN-2** No new terms. Names use the vocabulary the codebase already uses for the same concept.
- **GEN-3** As few `None` / `null` / `undefined` / optional values as possible. Prefer required fields, empty collections, or a separate type.
- **GEN-4** As few default values as possible. Prefer required parameters that callers pass explicitly.
- **GEN-5** Composition over inheritance.
- **GEN-6** Avoid recursion. Walk nested data with a loop and an explicit stack or queue; flag a recursive function unless the code would be much harder to follow without it.
- **GEN-7** Data from outside the process (HTTP bodies, webhooks, provider APIs, files, queue messages, `localStorage`, URL params, LLM output) is parsed into a typed model once, where it enters. Code past that point never passes an untyped map (`dict[str, Any]`, `Record<string, any>`, raw JSON) across a function or layer boundary.
- **GEN-8** Money is never a binary float. Amounts are `Decimal` or integer minor units, always carried with their currency, and rounded in one named place. Flag `float(amount)`, `parseFloat`, `Number(amount)` or arithmetic on JS `number` for money, and sums across currencies without a conversion.
- **GEN-9** Every read and write is scoped to the caller. A lookup by an id that came from the request also filters by the owner (user, workspace, account). Flag any endpoint, job or tool that could return or change another user's data by passing a different id.
- **GEN-10** No secrets, tokens, bank data or other personal data in code, fixtures, logs, error messages or analytics events. Errors returned to a client carry no stack traces, SQL or provider responses.
- **GEN-11** Replaced code is deleted in the same PR: no commented-out code, unused functions, dead branches, or flags nobody reads.
