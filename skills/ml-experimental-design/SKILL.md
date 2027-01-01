---
name: ml-experimental-design
description: Design, implement or review machine learning experiments, datasets, validation splits, baselines, training, ablations and model evaluation. Use for leakage audits, domain shift, class imbalance, small samples, model selection, stacking and transfer claims. Pair with preregistered scientific research when testing a prediction.
---

# Machine learning development and experimental design

Start with the decision the model will support. Write down what it predicts, when it predicts it, what information is available then and what must be new at deployment. Those choices determine how to build the dataset and which result would count as success.

## 1. Audit the dataset before choosing the architecture

Use the [data and experiment record](assets/experiment.md) to capture decisions once. Reuse an existing study plan when available.

- Trace features and labels back to their sources. Check label definitions, delays, missingness, annotation quality and changes in collection policy. Inspect representative training examples, rare cases and suspiciously easy cases.
- Count independent units alongside rows. Record class support, positive groups, coverage by site or time period, duplicates and exclusions. Ten thousand patches from one image can provide many training examples and very little evidence about new images.
- Determine how observations are related before assigning splits. Track parent samples through cropping, augmentation, joins, feature extraction and cached predictions. Keep related observations together wherever their separation would leak information or distort the target claim.
- Confirm that every feature, including metadata and derived statistics, would be available at prediction time. Check which data were used to train upstream models and how labels entered their outputs.

If lineage or label quality is uncertain, resolve the highest-impact issue first. More elaborate modeling can hide defects in the dataset.

## 2. Make the split match the claim

| Target | Design and primary check |
| --- | --- |
| New independent examples from a stable population | Split independent units and verify duplicate and class coverage. Stratify where appropriate. |
| New patients, objects, scenes or documents | Hold out entire entities, including their derived rows. Check the original IDs after joining all sources. |
| Future predictions | Use chronological or rolling evaluation. Respect label availability and remove overlapping windows where they would expose future information. |
| New hospitals, sensors, languages or regions | Reserve complete domains and report each target separately. Check whether entities also cross those domains. |
| Several shifts at once | Enforce the combination implied by deployment. Add simpler comparisons to separate the causes of degradation. |

Save a versioned split manifest. Run assertions for the intended disjointness, parent lineage, date boundaries and row alignment **before training**. Inspect test integrity through a predefined audit that keeps test outcomes away from development. Stratification can preserve class proportions even when the same patient appears on both sides. If the audit fails, correct the split and regenerate all affected features, predictions and caches before comparing methods.

Fit imputation, scaling, feature selection, resampling, learned representations and other data-dependent steps inside each training fold. Choose thresholds, calibration, early stopping and hyperparameters using development data with predictions from models that did not train on the corresponding evaluation rows. Keep augmentation and oversampling inside training. Preserve the target prevalence for final evaluation or explicitly account for a different sampling design.

For limited data, consider grouped or nested cross-validation. In nested evaluation, repeat the entire selection procedure inside each outer training set. A fresh seed on a reused test set is still a measurement on that set. If test feedback influenced a choice, record the exposure and seek a new independent assessment for the resulting method.

See [worked split and leakage examples](references/validation.md) for segmentation, forecasting, stacking and small datasets.

## 3. Establish what a simple method can do

Choose an appropriate trivial predictor and a credible simple competitor or current production method. Compare them on identical examples with the same access to information. For classification ensembles, include the arithmetic mean, ranked prefix averaging and logistic stacking on the same base predictions.

Check the full pipeline on a small development sample. Verify metric direction, label encoding and alignment by hand. A tiny overfit test can expose a broken training loop. An appropriate negative control, such as a label permutation that respects the sampling design, can reveal unintended signal. Investigate suspicious results before tuning.

Pick a primary metric tied to the decision and a practically important change. For rare events, report event counts and the cost of false positives and misses at a threshold chosen on development data. For probability forecasts, measure probability quality and calibration. For segmentation, specify the averaging unit and treatment of empty masks. Distinguish model quality from a change of decision threshold.

## 4. Test one explanation at a time

Before the run, state the expected effect, the best competing explanation and what each outcome would change. Fix the data version, comparison, budget, seed policy, stopping rule, analysis and failure handling. Save that plan before looking at the result. For a fuller protocol use `preregistered-scientific-research` when available.

Start from the measured baseline and change one factor. Keep preprocessing, data splits, evaluation and tuning opportunities comparable. When an interaction is the hypothesis, plan the combinations needed to estimate it. Separate a comparison of complete systems from an ablation that can attribute a gain to a component.

Use paired evaluations on the same independent units. Repeat training to measure optimizer variability and vary the data draw or domains to study sampling variability. Aggregate repeated fits within each draw. Estimate uncertainty at the level of the independent units, accounting for shared training sets or overlapping folds. Report individual results when there are too few domains for a credible population interval.

## 5. Decide what the evidence supports

Lock the chosen pipeline and analysis before final evaluation. Report the baseline, absolute change, uncertainty, costs, failed attempts, regressions and domains where the effect reverses. Keep the split and data versions, code, configuration, environment, seeds, training logs and permitted prediction artifacts sufficient for a rerun.

If the effect vanishes, check the planned controls before proposing a cause. A new explanation needs its own prediction and new evidence. If simulations informed the change, test it on independent real examples before claiming application performance.
