---
name: code-style-and-practices
description: Guide code style, design and review when implementing features, fixing bugs, reorganizing modules, designing APIs or evaluating maintainability. Apply across languages, with Python preferences for new projects. Use when deciding what to extract, what to keep simple and how to verify the change.
---

# Code style, taste and good practices

Start with a real caller. Write down what it should be able to do after the change, then trace the current path from input to result. For a small fix this may take only a few lines of code inspection. For a public interface, sketch the common call and one likely failure before choosing the types.

## Use tinygrad as a starting point for design

George Hotz’s [tinygrad](https://github.com/tinygrad/tinygrad) is a primary influence on the coding style here. When adding a feature, first try to express it as a composition of operations the project already understands. If that turns out to be awkward, look for a simpler underlying operation that would make both the existing and new cases easy to express.

Before adding a special case, check which differences are essential. Sometimes normalizing the inputs once lets you delete several branches. Sometimes the special case protects numerical accuracy or performance. Keep it when you can demonstrate the need and test it against the simpler path.

Judge the result by how much a reader has to understand to change the behavior. A few named intermediate values can make a calculation much easier to verify. Packing the same decisions into a one-liner saves the reader no work. When a small refactor makes the feature almost trivial, make that refactor easy to review on its own.

See [how tinygrad implements a linear layer](references/design-examples.md#how-tinygrad-implements-a-linear-layer) for a concrete example.

## Decide what belongs together

Read the project's instructions, adjacent tests, build configuration and a representative implementation. Follow local conventions where they work. If an existing convention causes the problem, explain the cost and make a deliberate change at its source.

- Keep calculations close to the domain concepts they implement. Let the caller choose where data comes from, when to persist it and how to report progress. A small input should be easy to exercise in memory.
- Give each rule one clear owner. A CLI and a Python API should resolve the same defaults and validation. If the defaults legitimately differ, make that choice explicit at the boundary.
- Extract a function when it gives a meaningful name to a decision, isolates a side effect or centralizes a rule that must stay consistent. Similar-looking code can belong to different policies. Ask whether both callers would need the same future change.
- Use a class when state has a lifetime or several operations must preserve an invariant. Prefer a function for a calculation and a small data type for related values. Before adding a factory, registry, plugin interface or inheritance layer, show the concrete variation it handles.
- Make dependencies visible in signatures or constructors. Choose a narrow callable when a caller only needs to supply one operation. Keep mutable state, random generators and caches scoped to the job that owns them.

See [design examples and source links](references/design-examples.md) when choosing between interfaces.

## Make the implementation easy to inspect

Choose names from the problem. A reader should be able to tell from the call which values are counts, durations, probabilities or identifiers. Explain units, shape, ordering, ownership and missing-value behavior where a wrong assumption would change the result.

Keep the usual path visible. Handle invalid inputs where you have enough context to explain the problem. Include the failing field and expected condition in errors, preserve the original exception when it helps diagnosis, and keep sensitive values out of logs. Catch errors when you can recover, release resources or provide useful context.

Use comments to explain why an obvious simplification would be wrong, where a formula came from or which numerical detail affects the result. Remove comments that merely repeat the next statement. Update examples when behavior changes.

## Check the change at its boundary

1. Reproduce a defect with a small failing example when feasible. For a feature, specify an observable success case and the most costly plausible misuse.
2. Test the public behavior with independently derived expectations. Include relevant edge cases such as ties, repeated calls, partial failures or unexpected input order. For numerical work, state the tolerance and why it fits the error being measured.
3. For a refactor, compare old and new behavior on representative inputs. Keep intentional mathematical changes separately reviewable. If a correctness test exposes an old bug, preserve the counterexample and explain the expected difference.
4. Check the installed package or real integration when the change crosses a boundary. Measure performance on the relevant workload before claiming a speedup, including memory and setup costs where they matter.
5. Read the final diff from a maintainer's perspective. Remove unrelated edits, dead paths, speculative options and tests tied to private call order. Report the checks that ran and any remaining risk to callers.

## Python defaults for new work

Use the repository's existing toolchain when present. For a new Python library, prefer a `src/` layout, `pyproject.toml`, uv for environments and locking, Ruff for formatting and linting, ty for static checks and pytest for behavior. Keep the public API typed. Put development tools and documentation in their own dependency groups and keep heavy integrations optional.

Choose the smallest change that leaves a coherent API. If an API break is justified, show callers how to migrate and respect the project's compatibility commitments. Add a compatibility layer only when there are consumers it needs to serve.
