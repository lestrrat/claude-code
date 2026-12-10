# Debugging

## Multi-Component Bug → Find the Failing Unit

Goal: when a bug spans several functions or components, or the cause is unclear, find the first unit that produces a
wrong result before changing code. A fix aimed at the symptom in a composed call often lands in the wrong layer.

Done when:

- You can name the unit whose output first goes wrong, with the input that shows it.
- A test reproduces the bug and fails before the fix. Reuse an existing test when one covers it.
- That test passes after the fix, and so does the full operation the bug was reported against.

Splitting the work by structure usually finds the unit fastest: for `foo(bar(baz()))` test `baz()` first, and for
a pipeline `A → B → C` check each step's output in order. Skip the split when a stack trace, log, or bisect already
points at the unit.

### Isolated Test Rules

- One unit per test. Assert only that unit's behavior.
- Share expensive deterministic fixtures within one test process only when cached objects stay immutable after construction.
- Key shared fixtures by every input that affects construction; verify equal inputs reuse one fixture and differing inputs do not.
- Clone or rebuild fixtures before mutation; never share mutable state across tests.
- Do not parallelize tests that share fixtures until the fixture and its dependencies are concurrency-safe and measured.
- Name after behavior: `TestBazReturnsValidToken` not `TestBaz`.
