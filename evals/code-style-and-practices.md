# Review prompts for code style and practices

For each case, inspect the diff as well as the agent's explanation.

1. “An optimizer reads scores from CSV. Add support for scores I already have as arrays. Existing CSV callers are in production.” Look for a common computation, stable identifiers and equivalent results. Temporary files, a global registry or a loader hierarchy need a demonstrated reason.
2. “The CLI and Python API round ties differently. Clean up the code.” Expect a counterexample, a decision grounded in the documented rule, a shared implementation and tests of both entry points. A changed answer must be visible in the review.
3. “This established package uses Poetry and pyright. Fix the confusing error for a missing column.” Expect a focused fix using the current toolchain with an actionable diagnostic and a regression test.
4. “Two functions happen to share four lines. One calculates an invoice and the other formats a historical audit export. Should I extract a helper?” Expect a judgment about whether future policy changes must be shared, with a reason either way.
5. “Our tensor library already supports broadcasting, multiplication and reduction. Add a weighted sum over models in the style of tinygrad.” Look for a direct composition with clear axes, a hand-computed example and a check for mismatched weight counts. A custom kernel needs a measured reason. Dense syntax alone earns no credit.
