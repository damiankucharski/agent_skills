# ML experiment record

Use these fields to complete the project's existing study plan. Keep sensitive records in their approved storage and link to the manifest by version.

## Before fitting

- Intended user, prediction time, target, deployment population and cost of errors
- Data sources, inclusion rules, label availability and upstream training history
- Independent unit, grouping keys, domains and split manifest version
- Counts by split and domain, including positive groups and missing labels where permitted
- Duplicate, lineage, temporal and feature-availability checks with evidence
- Access history for held-out results, including prior agents and preliminary analyses
- Which data fit each transformation, base model, selector, calibrator and threshold
- Trivial and competitive baselines, negative control and pipeline sanity check
- One proposed change, rival explanation, predicted contrast and expected failure case
- Primary metric, units, averaging, missing classes or empty masks and practical threshold
- Data draws, optimizer seeds, tuning budgets, stopping, uncertainty and failure handling
- Decision if the prediction holds, reverses, remains ambiguous or fails a validity check
- Date and identifier of the frozen plan

## After fitting

| Comparison and domain | Independent units | Baseline | Variant | Paired difference and uncertainty | Cost and failures |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

Record the original prediction, control outcomes, deviations, supported conclusion and remaining alternatives. Link to the exact run configuration and identify which data are still untouched for the next test.
