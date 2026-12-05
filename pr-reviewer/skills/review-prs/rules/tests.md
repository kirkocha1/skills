# Test rules

Applies to every PR. A behaviour change with no test that would fail without it is a finding under **Other issues**.

- **TEST-1** Each test checks meaningful behaviour, not the implementation or coverage padding.
- **TEST-2** Arrange, act, assert, in that order, separated by blank lines; one behaviour per test, named after that behaviour.
- **TEST-3** Each assertion follows from the input the test sets up for it. Flag a test that proves a behaviour only through something its input leaves out (e.g. an asset missing from a search result); that behaviour needs its own test whose input shows it.
- **TEST-4** Every id, key or value an assertion relies on is visible in the test or named by a constant. Flag values a helper derives silently (e.g. object keys built as `{asset_id}/{version}`); they should be named constants with a `why:` comment naming the code that builds them.
- **TEST-5** Test helpers with several arguments of the same kind use required keyword-only arguments named after their role, never positional dicts.
- **TEST-6** Inputs are built in the arrange step; the act step is one short call to the code under test.
- **TEST-7** Results are asserted one by one under readable names (e.g. `logo, banner = folder.assets`), not as one positional list compared to a list of literals.
- **TEST-8** Non-obvious numbers in a test have a one-line `why:` comment saying why they were chosen.
- **TEST-9** Mock only at the edge of the system: external APIs, the clock, randomness. Flag a test that mocks the code under test or its own collaborators in the same module, so that it would still pass if the behaviour broke.
- **TEST-10** Tests don't depend on order, wall-clock time, network or each other. Time is frozen or injected; external calls are faked.
