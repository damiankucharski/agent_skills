# Did the longer search overfit?

Imagine that an evolutionary algorithm searches for a tree that combines several classifiers. At each generation it scores candidate trees on the same set of labeled examples and uses those scores to decide which trees survive.

Suppose we saved the leading tree halfway through the search and again at the end. Compared with the first tree, the second scored better on the selection sample and worse on a test set from a different population. The search may have learned quirks of the examples it kept seeing, or it may have picked up a pattern that genuinely helps in the original population but carries over poorly to the new one.

## A plan for the next comparison

> I suspect the later tree learned quirks of the selection sample. If I’m right, its advantage should disappear on fresh examples from the same population. If the change in population explains the reversal, the later tree should still win on those examples.
>
> I’ll evaluate the two saved trees on the same untouched sample from the original population. I’ll use the same label definition, class order, preprocessing and loss as in the earlier run. Before opening the scores, I’ll check that the sample comes from the intended source and shares no subjects with any data used to train or select the models.

The new sample is the key to this experiment. Trying another search seed on the old examples would tell us how sensitive the search is to its starting point. It would leave the original question unanswered.

## Deciding what the evidence would mean

Suppose the outcome is Brier loss, where lower is better. Define the gain as the earlier tree’s loss minus the later tree’s loss. For this example, assume one observation per independent subject and an existing reserve sample of fixed size. With a sufficiently large sample, we can use all eligible subjects once and compute a 95% t interval for the mean of the paired differences. We will analyze the sample once, after scoring both trees.

| Result on the fresh sample | What we could conclude |
| --- | --- |
| The interval lies above zero. | The later tree retains an advantage in the original population. Some of the original gain could still be due to overfitting. |
| The interval lies below zero. | The later tree performs worse even in the original population. A difference between populations alone cannot explain the reversal. |
| The interval includes zero. | The direction remains uncertain. Check whether the interval is narrow enough to rule out a gain that would matter in practice. |
| The reserve sample contains subjects used for selection. | Resolve the overlap before treating the sample as independent. If scores were already visible, document the exposure and any change to the plan. |

For example, an interval from −0.008 to 0.014 would allow both a loss of 0.008 and a gain of 0.014. Calling that “no improvement” could hide a useful gain. In a real study, decide how large a gain would justify the longer search and check whether the sample can resolve it. Save that threshold, the tree IDs, data revision, eligibility criteria and exact scoring procedure with the plan.

## A possible follow-up

Suppose the later tree wins on the fresh sample. When we inspect the tree, we notice that it relies heavily on a classifier that performs well for a rare class. Perhaps the later tree benefits mainly on that class, and the class is less common in the target population.

That idea came from inspecting the result. For the next experiment we can make a specific prediction. If we reduce the weight of the rare class while keeping the examples within each class fixed, the later tree’s advantage should shrink. We can test that prediction on fresh labeled examples and separately check whether the class really is less common in the target population.

Even a clear result concerns these two trees. To learn whether longer searches generally hurt, we would need to repeat the training and selection procedure on independent samples with both search budgets chosen in advance.
