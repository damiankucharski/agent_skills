# Editing examples

## Explain the choice behind two calls

**Draft**

> Loading reads a versioned offline fixture with a checksum. Generating samples the configured distribution. Neither path fits a fusion method. Both return a dataset with the same layout.

**Revision**

> You can load the reference dataset to compare two implementations on identical examples, or generate a new sample with a different number of classifiers and your own choice of accuracy.

The checksum belongs in the section on verifying a downloaded file. The reader choosing a dataset needs to know which option suits the experiment.

## Keep the limitation that changes the analysis

**Draft**

> This function does not perform training. It does not account for dependence between rows.

**Revision**

> The interval assumes that each row is independent. If several rows come from the same patient, resample whole patients so repeated visits stay together.

The second warning affects the validity of the interval. A reader now has a concrete way to recognize and handle the problem.

## Put a number in context

**Draft**

> The new method demonstrates superior performance, achieving 0.18.

**Revision**

> On the same held-out images, the new method reduced the mean Brier score from 0.21 to 0.18. We have yet to test whether that improvement carries over to another hospital.

These values are illustrative. In a real report, verify the averaging unit, score convention and uncertainty before drawing a conclusion.

## Explain a figure in the reader's language

**Draft**

> Model diversity versus aggregate quality under variable dependence.

**Revision**

> Each point represents a group of ten classifiers. Moving right means that more of them make mistakes on the same examples. The vertical axis shows the percentage of examples the group classified correctly by majority vote.

Say what the marks represent before asking the reader to interpret their pattern. If the axis measures a correlation, give the actual definition next to the intuitive explanation.
