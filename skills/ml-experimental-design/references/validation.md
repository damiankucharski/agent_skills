# Where a valid-looking split can fail

## Segmentation in a new region

A random split of tiles can place overlapping crops of the same scene on both sides. A scene split can still put two acquisitions of the same location in different folds. For a new-region claim, reserve geographic areas first and check footprint overlap across boundaries. Choose any buffer using the observation geometry and deployment target. Retain the source scene and acquisition IDs through tiling.

For a rare target, report how many independent scenes contain positives. If the evaluation set has no positive scenes, recall for that population is unmeasured. Include false alarms on negative scenes and state how empty masks enter the score.

## Forecasting with delayed labels

Suppose a model predicts failures over the following seven days. At a training cutoff of 1 June, some windows starting in May still require outcomes in June. A check on the feature timestamp alone misses the leak. Require both the features and the complete training labels to be available by the training cutoff. At prediction time, use the historical version of any table that gets revised later.

## A stacker trained on saved predictions

For each outer split, hold out the evaluation units first.

1. Partition the remaining units into inner folds consistent with the deployment claim. Fit each base pipeline on the inner training units and predict its held-out fold. Any tuning of a base model for those predictions also belongs inside the inner training units.
2. Join the out-of-fold predictions by stable example ID. Verify class order and model identity, and check that each predicted unit was excluded from the corresponding training run. For temporal splits, retain only rows with genuine forward predictions.
3. Fit the stacker on those predictions and labels. If selecting between stackers, repeat the full pipeline within development splits or reserve a separate validation set. A naive split of the prediction matrix can leak labels through overlapping base-model training sets.
4. Refit the base pipelines on the outer training units or use a prespecified fold ensemble. Apply the same class mapping and feature order. Score the frozen combination on the outer evaluation units.

With pretrained models, a separate fusion dataset can replace inner cross-fitting if its examples were excluded from base training and tuning. If the training membership of a downloaded prediction file is unknown, record that limitation.

For ranked prefix averaging, order the models by the chosen fitting metric, evaluate the mean of the top one, two and so on using development labels, and select the best prefix with a fixed tie rule. The test set is used to measure the selected rule. Distinguish this procedure from greedy selection that reranks candidates after every addition.

## Small samples and repeated development

If the target is performance on new hospitals and there are only three hospitals, thousands of patient rows do not provide thousands of independent hospital transfers. Show the held-out results by hospital. A pooled score may answer a different question about a patient drawn from the observed mixture.

## Further reading

- scikit-learn, [Common pitfalls, data leakage](https://github.com/scikit-learn/scikit-learn/blob/1.7.2/doc/common_pitfalls.rst#L77-L120), on where preprocessing belongs.
- scikit-learn, [Cross-validation with grouped data](https://github.com/scikit-learn/scikit-learn/blob/1.7.2/doc/modules/cross_validation.rst#L653-L711), on group separation and the trade-offs of stratification.
