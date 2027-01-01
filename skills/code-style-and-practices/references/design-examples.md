# Design decisions in context

## Let callers choose how to obtain data

Suppose an optimizer takes a directory, scans files, loads all the scores into memory and then starts searching. A simulator already has the scores in memory. Having it write temporary files forces it to reproduce file naming rules and pay for a second copy.

Start by separating the operation both paths share.

```python
scores = load_scores(directory)
result = optimize(scores, budget=budget, seed=seed)
```

A simulation can now call `optimize` directly. Keep the existing directory entry point if people rely on it. If many workers share an expensive input, decide how long the loaded data should live before reaching for a global cache. Streaming needs a separate design if a search must revisit the same observations.

Test the two paths with the same model identifiers and predictions, including an ordering case in which lexicographic sorting would swap models 2 and 10. Verify the selected model by identity. A score alone might stay the same even if the wrong identifier is returned.

## Prefer a small public surface

If a function has several flags, write out the meaningful combinations. Two independent options may be perfectly clear. If three flags encode a choice among three mutually exclusive modes, naming the modes explicitly prevents invalid combinations. Introduce a configuration object when callers need to validate, reuse or persist the settings together.

## Examples worth reading

These are specific design choices to study. Check that the same constraints apply to the project at hand.

- [HTTPX 0.28.1, MockTransport](https://github.com/encode/httpx/blob/0.28.1/httpx/_transports/mock.py#L15-L36) accepts a handler at the transport boundary. This makes request handling replaceable while keeping the client code in the test.
- [scikit-learn 1.7.2, BaseEstimator](https://github.com/scikit-learn/scikit-learn/blob/1.7.2/sklearn/base.py#L156-L196) shows constructor parameters and attributes created during fitting. The distinction helps when several trained instances share the same settings.
- [pytest 8.4.2, parametrized tests](https://github.com/pytest-dev/pytest/blob/8.4.2/doc/en/how-to/parametrize.rst#L27-L54) shows how a short table of inputs and expected values can expose a rule. Separate tests are easier to read when the cases require different setup or tell different stories.
